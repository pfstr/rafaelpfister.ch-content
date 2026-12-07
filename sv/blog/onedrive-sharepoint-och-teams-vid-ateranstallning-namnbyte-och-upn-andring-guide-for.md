---
title: "OneDrive, SharePoint och Teams vid återanställning, namnbyte och UPN-ändring: Guide för administratörer"
navTitle: "Återanställning och namnbyte"
description: "Varför OneDrive, SharePoint och Teams visar åtkomstfel, dubbletter och ogiltiga länkar efter en återanställning eller namnändring, hur du åtgärdar fallen och hur en offboardingprocess kan förhindra dessa problem."
date: "2026-12-04"
kategorie: "OneDrive"
timeToRead: "12 min lästid"
themen:
  - onedrive
  - microsoft-entra
  - microsoft-teams
produkte:
  - "onedrive"
protokolle:
  - "troubleshooting"
  - "powershell"
hauptthema: "onedrive"
startseiteAb: "2026-12-25"
slug: "onedrive-sharepoint-och-teams-vid-ateranstallning-namnbyte-och-upn-andring-guide-for"
translationId: "article-66982eba9dc63ce2"
translationOf: onedrive-wiedereintritt-namenswechsel
url: https://rafaelpfister.ch/sv/blog/onedrive-sharepoint-och-teams-vid-ateranstallning-namnbyte-och-upn-andring-guide-for
translationSourceHash: fa8142060489982b100b00830c82d51dd04b94c2bc9b647873a13b7a8071f8bf
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T09:53:03.876Z
translationReview: automatic
---

# OneDrive, SharePoint och Teams vid återanställning, namnbyte och UPN-ändring: Guide för administratörer

Kort slutsats: OneDrive och SharePoint arbetar internt med ett kontos ID, inte med dess namn. Om ett konto tas bort och skapas på nytt med samma användarnamn ser Microsoft 365 en ny person. Om användarnamnet ändras ändras OneDrive-URL:en. Båda fallen leder till åtkomstfel, dubbletter och ogiltiga länkar. Mest effektivt är en offboardingprocess som spärrar konton i stället för att ta bort dem, och att endast ändra UPN där det behövs.

Frågorna uppstår regelbundet i praktiken: En medarbetare återvänder efter ett år och har inte längre åtkomst till några Teams-filer. Efter ett giftermål öppnar OneDrive-appen i Teams vänsterspalt fortfarande OneDrive under det gamla namnet, medan OneDrive i webbläsaren och Utforskaren redan använder den nya adressen. Den här guiden beskriver orsakerna, åtgärderna och förebyggandet för de vanligaste fallen.

## Vilka identifierare ett konto har

| Identifierare | Var den finns | Ändras vid |
|---|---|---|
| Object ID | Microsoft Entra | Nytt konto |
| PUID (NameId) | UserInfo-listan för varje SharePoint- och OneDrive-webbplats | Nytt konto |
| `userPrincipalName` (UPN) | Entra, inloggningsnamn | Namnbyte, domänbyte |
| OneDrive-URL | härleds från UPN, t.ex. `/personal/anna_meier_example_com` | varje UPN-ändring |
| `ImmutableId` / `sourceAnchor` | Entra, från `mS-DS-ConsistencyGuid` eller `objectGUID` i AD | nytt AD-konto (hybrid) |

Detta ger två felklasser. Vid ett nytt konto förblir namnet detsamma, men ID:na ändras. SharePoint har fortfarande kvar den gamla PUID:en i sina UserInfo-listor och nekar det nya kontot åtkomst. Vid en UPN-ändring förblir ID:na desamma, men OneDrive-URL:en ändras. Behörigheter finns kvar, men sparade länkar och genvägar gör det inte.

## Scenario 1: Avslutad anställning och återanställning

Typiskt förlopp: Kontot tas bort när anställningen avslutas. Månader senare återvänder personen och får ett nytt konto med samma UPN.

Symtom:

- ”Åtkomst nekad” på SharePoint-webbplatser och i Teams-kanaler, trots att personen finns i rätt grupp.
- Ett nytt OneDrive med ett suffix i URL:en, t.ex. `/personal/anna_meier_example_com1`, så länge det gamla OneDrive fortfarande omfattas av bevarande.
- På webbplatser visas ett andra, gammalt konto med samma e-postadress.
- Delningar som gavs till personen före avslutad anställning gäller det gamla objektet.

Microsoft kallar detta tillstånd **Site User ID Mismatch**: webbplatsens UserInfo-lista innehåller det gamla ID:t, medan det nya kontot har ett annat.

### Förebygg

Ta inte bort konton direkt när anställningen avslutas. Spärra inloggning, återkalla sessioner och ta bort licensen. Om personen återvänder aktiverar och licensierar du samma konto igen. Object ID, PUID, OneDrive och behörigheter förblir då oförändrade.

Observera reglerna för olicensierade OneDrive-konton: Efter 60 dagar utan licens blir OneDrive skrivskyddat, och efter 93 dagar arkiveras det. Med aktiverad fakturering förblir det avgiftsbelagt i arkivet, utan fakturering påbörjas borttagningen. För personer som väntas återvända (föräldraledighet, sabbatsår, säsongsanställningar) är det ändå värt att behålla kontot. För alla andra är det bättre att överföra data till ansvarig chef innan kontot tas bort.

### Återställ ett borttaget konto i stället för att skapa ett nytt

Borttagna användare ligger kvar i tillståndet ”soft-deleted” i 30 dagar och kan återställas med alla egenskaper. Därefter påbörjas den permanenta borttagningen; ett permanent borttaget konto kan ingen återställa, inte ens Microsoft-supporten. Om anställningen avslutades för mindre än 30 dagar sedan ska du återställa kontot i stället för att skapa ett nytt:

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All"
Get-MgDirectoryDeletedItemAsUser -All |
    Where-Object UserPrincipalName -like "*anna.meier*" |
    Select-Object Id, DisplayName, UserPrincipalName, DeletedDateTime
Restore-MgDirectoryDeletedItem -DirectoryObjectId "<Id>"
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `-Scopes "User.ReadWrite.All"` | Behörighet för att läsa och återställa borttagna användare |
| `-All` | Läser alla borttagna användare, inte bara första sidan |
| `Where-Object UserPrincipalName -like` | Filtrerar på det berörda kontot; borttagna UPN:er har ofta Object ID som prefix |
| `-DirectoryObjectId` | Object ID för det borttagna kontot från föregående fråga |

</details>

Återställningen återställer även de licenser som var tilldelade vid borttagningen, även om inga lediga licenser finns. Kontrollera sedan licensantalet. Om ett nytt konto med samma UPN redan har skapats måste du först ta bort det, annars misslyckas återställningen på grund av dubbelt UPN.

### Hämta tillbaka det gamla OneDrive

Om ett nytt konto redan har skapats finns det gamla OneDrive i bevarande för borttagna användare, som standard i 30 dagar. Med SharePoint Online Management Shell kan det hittas och återställas:

```powershell
Get-SPODeletedSite -IncludeOnlyPersonalSite |
    Where-Object Url -like "*anna_meier*"
$alt = "https://example-my.sharepoint.com/personal/anna_meier_example_com"
Restore-SPODeletedSite -Identity $alt
Set-SPOUser -Site $alt -LoginName "admin@example.com" -IsSiteCollectionAdmin $true
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `-IncludeOnlyPersonalSite` | Listar endast borttagna OneDrive-konton, inga teamwebbplatser |
| `Restore-SPODeletedSite -Identity` | Återställer webbplatsen under den ursprungliga URL:en |
| `Set-SPOUser -Site` | Webbplats där behörigheten anges |
| `-LoginName` | Konto som får åtkomst, här ett administratörskonto |
| `-IsSiteCollectionAdmin $true` | Gör kontot till administratör för webbplatssamlingen |

</details>

Kopiera sedan nödvändiga data till det nya OneDrive, exempelvis med SharePoint Migration Tool eller Migration Manager. Microsoft förbjuder uttryckligen administratörer att koppla ett OneDrive som tidigare ägdes av ett annat konto till ett nytt konto. Därför återstår endast att kopiera data.

### Åtgärda Site User ID Mismatch

Microsoft tillhandahåller diagnostiken **Site User Mismatch** i Microsoft 365 Admin Center. Den startas med ett SharePoint-administratörskonto via ”Run Tests” och kräver kontots UPN samt URL:en till den berörda webbplatsen. Om den hittar ett avvikande ID i UserInfo-listan erbjuder den sig att ta bort den gamla posten. Därefter tilldelar du behörigheterna för det nya kontot på nytt. Ändringen kan ta upp till 24 timmar. För OneDrive-webbplatser är diagnostiken enligt Microsoft den enda rekommenderade metoden; att manuellt ändra ägare eller profilegenskaper hjälper inte.

För enskilda SharePoint-webbplatser kan den gamla posten även tas bort med PowerShell:

```powershell
$site = "https://example.sharepoint.com/sites/Projekte"
Remove-SPOUser -Site $site -LoginName "anna.meier@example.com"
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `-Site` | URL till webbplatsen vars UserInfo-lista rensas |
| `-LoginName` | Kontots UPN; tar bort posten med det gamla ID:t |

</details>

Vid nästa åtkomst skapar SharePoint posten med det nya ID:t. I Teams gäller detta SharePoint-webbplatsen bakom varje team där personen var medlem. Vid många webbplatser går diagnostiken per webbplats snabbare än att söka efter alla poster.

## Scenario 2: Namnbyte (UPN-ändring)

Om efternamnet ändras justeras ofta även UPN, exempelvis från `anna.meier@` till `anna.keller@`. Object ID och PUID förblir desamma, och därmed även behörigheterna. OneDrive-URL:en ändras dock. Enligt Microsoft tar ändringen flera timmar innan den har slagit igenom överallt.

Konsekvenser av den nya OneDrive-URL:en:

| Område | Effekt | Åtgärd |
|---|---|---|
| Delade OneDrive-filer | Länkar till den gamla URL:en är ogiltiga | Dela filerna på nytt |
| OneDrive-appen i Teams (vänsterspalt) | Fortsätter att peka på den gamla OneDrive-URL:en och visar ”404 Files not found” eller OneDrive under det gamla namnet | Lösning nedan |
| Synkklient | Växlar automatiskt till den nya URL:en; tillfälligt fel ”You don't have permission to sync this library” | Starta om synkappen |
| OneNote | Anteckningsböcker i OneDrive går inte att nå | Stäng och öppna anteckningsböckerna igen |
| Favoriter, genvägar och ”Senast använda” i Office | Pekar på den gamla URL:en | Öppna filerna på nytt via OneDrive |
| Office Backstage | Visar fortfarande den gamla UPN:en | Logga ut och in igen i Office |
| Power Automate, Power Apps, arbetsflöden | Referenser till OneDrive-URL:en är ogiltiga | Anpassa URL:en |
| Sökning, Delve | Använder fortfarande den gamla URL:en under en tid | Vänta |

Microsoft beskriver länkar till den gamla URL:en som ogiltiga och förutsätter att personen delar de berörda filerna på nytt. För gamla chattmeddelanden finns ingen möjlighet att skriva om länkar samlat.

OneDrive-appen i Teams vänsterspalt (kortkommando Ctrl+8) är ofta det enda stället som fortfarande pekar på den gamla URL:en efter ändringen. Microsoft dokumenterar följande lösning: Den berörda personen öppnar en 1:1-chatt, bifogar en fil via ”Ladda upp från den här enheten”, skickar den och öppnar därefter OneDrive-appen i Teams. Då fastställs OneDrives lagringsplats på nytt. Om appen fortsätter att använda den gamla URL:en hjälper det att rensa Teams-cachen. Avsluta Teams helt och radera innehållet i denna mapp:

```powershell
$cache = "$env:LOCALAPPDATA\Packages\MSTeams_8wekyb3d8bbwe\LocalCache\Microsoft\MSTeams"
Remove-Item -Path "$cache\*" -Recurse -Force
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `-Path "$cache\*"` | Tar bort innehållet i cachemappen för den nya Teams-klienten, inte själva mappen |
| `-Recurse` | Inkluderar undermappar |
| `-Force` | Tar även bort dolda och skrivskyddade filer |

</details>

Microsoft avråder från att rensa cachen vid problem med chattar eller kanaler (saknade meddelanden, felaktiga räknare), eftersom diagnostikloggar går förlorade. För en föråldrad OneDrive-URL är den dock lämplig.

### Ändra UPN endast när det behövs

Vid ett namnbyte räcker det ofta att ändra visningsnamnet och den primära SMTP-adressen. Den gamla adressen finns kvar som ytterligare proxyadress och e-post till den fortsätter att levereras. UPN och därmed OneDrive-URL:en förblir oförändrade, och ingen länk blir ogiltig. Nackdelen är att personen fortsätter att logga in med det gamla namnet. Det är bäst att i förväg klargöra med personen om detta är acceptabelt.

Om UPN ändras ska du informera personen i förväg, lägga ändringen till en fredagkväll eller annan lugn tid och planera för att dela de viktigaste filerna på nytt. I hybridmiljöer ändrar du UPN i AD, inte i Entra; Entra Connect tar över den vid nästa synkronisering.

## Scenario 3: Domänbyte för många konton

Ett nytt företagsnamn eller en fusion ändrar UPN-suffixet för många konton samtidigt, exempelvis från `@alt.example` till `@neu.example`. Tekniskt sett är detta samma UPN-ändring som i scenario 2, men för alla konton samtidigt. Microsoft rekommenderar att utföra ändringarna i grupper och att starta dem före en helg eller utanför arbetstid.

Utöver punkterna i scenario 2 gäller följande:

- Kartlägg i förväg alla Power Automate-flöden, Power Apps och skript som innehåller OneDrive-URL:er.
- Informera användarna om att favoriter och genvägar till OneDrive-filer blir ogiltiga.
- Behåll den gamla domänen som accepterad domän och som proxyadress så att e-post till gamla adresser levereras.

## Scenario 4: Hybrid: Konto skapat på nytt i AD eller flyttat från synkroniseringsområdet

I miljöer med Entra Connect uppstår problemet från scenario 1 även utan borttagning i Admin Center:

- **Konto borttaget och skapat på nytt i AD:** Det nya AD-kontot har en ny `objectGUID` och därmed en ny `sourceAnchor`. Entra Connect skapar ett nytt Entra-objekt och det gamla tas bort.
- **Konto flyttat till en OU som inte synkroniseras:** Entra Connect tar bort Entra-objektet. Om kontot flyttas tillbaka inom 30 dagar återställer synkroniseringen det gamla objektet, eftersom `sourceAnchor` är samma. Efter 30 dagar skapas ett nytt objekt.

Inaktivera därför konton i AD när anställningen avslutas, i stället för att ta bort dem eller flytta dem från synkroniseringsområdet.

Om ett AD-konto redan har skapats på nytt och det gamla Entra-objektet fortfarande är i tillståndet ”soft-deleted” kan det nya AD-kontot anslutas till det gamla objektet genom Hard Match. Det görs genom att sätta `mS-DS-ConsistencyGuid` för det nya AD-kontot till värdet för det gamla `ImmutableId`. Återställ först det gamla Entra-objektet och ta bort ett eventuellt redan synkroniserat nytt Entra-objekt.

```powershell
$alt = Get-MgDirectoryDeletedItemAsUser -All -Property "Id,UserPrincipalName,OnPremisesImmutableId" |
    Where-Object UserPrincipalName -like "*anna.meier*"
$guid = [Convert]::FromBase64String($alt.OnPremisesImmutableId)
Set-ADUser -Identity "anna.meier" -Replace @{ "mS-DS-ConsistencyGuid" = $guid }
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `-Property "…OnPremisesImmutableId"` | Läser även ImmutableId för det borttagna objektet; annars returneras den inte |
| `[Convert]::FromBase64String()` | ImmutableId är Base64, AD-attributet förväntar sig byte |
| `Set-ADUser -Identity` | `sAMAccountName` för det nya AD-kontot |
| `-Replace @{ … }` | Skriver över `mS-DS-ConsistencyGuid` med det gamla värdet |

</details>

Vid nästa synkronisering hittar Entra Connect rätt `ImmutableId` och tar över det gamla objektet. Värdena från AD skriver då över värdena i molnet. Metoden förutsätter att Entra Connect använder `mS-DS-ConsistencyGuid` som `sourceAnchor`, vilket har varit standard i flera år. Sedan juli 2026 blockerar Entra en Hard Match i vissa fall, bland annat för konton med tilldelad eller berättigad privilegierad roll och för konton där `onPremisesObjectIdentifier` redan har angetts. Om synkroniseringen sedan rapporterar ett fel ska du kontrollera dessa villkor i Microsoft-dokumentationen om Entra Connect.

## Scenario 5: Tilldela en tidigare persons UPN till en annan person

Om en ny medarbetare med samma namn får UPN:en för en tidigare medarbetare gäller problemen från scenario 1, dessutom med en integritetsfråga: Delningar, gruppmedlemskap och referenser på webbplatser var avsedda för en annan person.

- Tilldela inte UPN:en för en person som har slutat till någon annan så länge det gamla OneDrive finns kvar i bevarande eller arkiv.
- Använd en åtskillnad i UPN vid samma namn, exempelvis `anna.meier2@` eller ett andra förnamn.
- Om UPN:en redan har tilldelats ska du rensa gamla poster med diagnostiken Site User Mismatch på alla webbplatser där den tidigare personen hade åtkomst.

## Rensa synkklienten på enheten

Efter att kontot har skapats på nytt är OneDrive-klienten på enheten fortfarande kopplad till det gamla kontot. Typiska följder är dubbletter med enhetsnamnet som suffix, synkfel och en lokal mapp som hör till det gamla OneDrive.

1. I OneDrive under Inställningar > Konto väljer du alternativet ”Ta bort länken till den här datorn”.
2. Byt namn på den lokala mappen `OneDrive - <Firma>`, exempelvis till `OneDrive - <Firma>_alt`.
3. Ta bort posterna `OneDrive Cached Credential` i Autentiseringshanteraren i Windows.
4. Logga in med det nya kontot och vänta på att synkroniseringen slutförs.
5. Kopiera endast tillbaka filer som saknas i det nya OneDrive från mappen `_alt` och ta sedan bort mappen.

Om klienten förblir i ett felaktigt tillstånd återställer detta kommando den utan att radera filer:

```powershell
& "$env:LOCALAPPDATA\Microsoft\OneDrive\OneDrive.exe" /reset
```

Vid en UPN-ändring behövs detta steg i regel inte; klienten växlar själv till den nya URL:en. Det räcker oftast att starta om synkappen.

## Förläng bevarandeperioden för borttagna OneDrive-konton

Standardperioden på 30 dagar är oftast för kort för återanställningar. Den kan förlängas till upp till 3650 dagar, i SharePoint Admin Center under Inställningar > OneDrive-bevarande eller via PowerShell:

```powershell
Set-SPOTenant -OrphanedPersonalSitesRetentionPeriod 365
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `-OrphanedPersonalSitesRetentionPeriod` | Antal dagar som ett OneDrive bevaras efter att kontot tagits bort; 30 till 3650 |

</details>

Inställningen gäller även konton som redan har tagits bort och fortfarande omfattas av bevarande. Bevarandeprinciper och Legal Holds från Microsoft Purview har företräde framför denna inställning.

## Checklista för offboarding och återanställning

| Steg | Offboarding | Återanställning |
|---|---|---|
| Konto | Spärra inloggning, återkalla sessioner, ta inte bort | Aktivera samma konto |
| Hybrid | Inaktivera AD-konto, behåll det i den synkroniserade OU:n | Aktivera AD-konto |
| Licens | Ta bort eller behåll för en förutsebar återkomst | Tilldela |
| OneDrive | Ge ansvarig chef åtkomst, överlämna viktiga data | Kontrollera om URL:en utan suffix är tillgänglig |
| Postlåda | Konvertera till delad postlåda eller vidarebefordra | Konvertera tillbaka |
| Borttaget konto | | Återställ inom 30 dagar, skapa inte ett nytt |
| Nytt konto oundvikligt | | Återställ och kopiera gammalt OneDrive, diagnostik Site User Mismatch, rensa synkklienten |
| Namnbyte | | Ändra visningsnamn och SMTP; UPN endast vid behov, dela då länkar på nytt |

## Källor

1.  [Microsoft Learn: How UPN changes affect the OneDrive URL and OneDrive features](https://learn.microsoft.com/en-us/sharepoint/upn-changes): Effekter av en UPN-ändring på OneDrive-URL, synkklient, OneNote, Teams och delningar, med en lösning för OneDrive-appen i Teams.

2.  [Microsoft Learn: Fix site user ID mismatch in SharePoint or OneDrive](https://learn.microsoft.com/en-us/troubleshoot/sharepoint/sharing-and-permissions/fix-site-user-id-mismatch): Orsak och symtom för ID-mismatch efter att ett konto skapats på nytt, körning av diagnostiken Site User Mismatch.

3.  [Microsoft Learn: Restore or remove a recently deleted user](https://learn.microsoft.com/en-us/entra/fundamentals/users-restore): Soft-delete-perioden på 30 dagar och återställning av borttagna användare i Microsoft Entra.

4.  [Microsoft Learn: Restore a deleted OneDrive](https://learn.microsoft.com/en-us/sharepoint/restore-deleted-onedrive): Återställning av borttagna OneDrive-konton med `Get-SPODeletedSite` och `Restore-SPODeletedSite`.

5.  [Microsoft Learn: Set the OneDrive retention for deleted users](https://learn.microsoft.com/en-us/sharepoint/set-retention): Bevarande av borttagna OneDrive-konton, standard 30 dagar, kan ställas in upp till 3650 dagar.

6.  [Microsoft Learn: Manage unlicensed OneDrive user accounts](https://learn.microsoft.com/en-us/sharepoint/unlicensed-onedrive-accounts): Skrivskydd efter 60 dagar och arkivering efter 93 dagar utan licens, beteende med och utan fakturering.

7.  [Microsoft Learn: Microsoft Entra Connect: When you have an existing tenant](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-existing-tenant): Soft Match och Hard Match via `sourceAnchor` och `mS-DS-ConsistencyGuid`, begränsningar sedan juli 2026.

8.  [Microsoft Learn: Clear the Teams client cache](https://learn.microsoft.com/en-us/microsoftteams/troubleshoot/teams-administration/clear-teams-cache): Cache-sökväg för den nya Teams-klienten och anvisningar om när rensning inte är lämplig.
