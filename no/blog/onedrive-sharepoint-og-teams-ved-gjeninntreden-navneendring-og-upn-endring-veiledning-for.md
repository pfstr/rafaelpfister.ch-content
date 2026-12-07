---
title: "OneDrive, SharePoint og Teams ved gjeninntreden, navneendring og UPN-endring: Veiledning for administratorer"
navTitle: "Gjeninntreden og navneendring"
description: "Hvorfor OneDrive, SharePoint og Teams viser tilgangsfeil, duplikater og ugyldige lenker etter gjeninntreden eller navneendring, hvordan du løser tilfellene, og hvordan offboarding kan forhindre disse problemene."
date: "2026-12-04"
kategorie: "OneDrive"
timeToRead: "12 min lesetid"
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
slug: "onedrive-sharepoint-og-teams-ved-gjeninntreden-navneendring-og-upn-endring-veiledning-for"
translationId: "article-66982eba9dc63ce2"
translationOf: onedrive-wiedereintritt-namenswechsel
url: https://rafaelpfister.ch/no/blog/onedrive-sharepoint-og-teams-ved-gjeninntreden-navneendring-og-upn-endring-veiledning-for
translationSourceHash: fa8142060489982b100b00830c82d51dd04b94c2bc9b647873a13b7a8071f8bf
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T09:53:55.949Z
translationReview: automatic
---

# OneDrive, SharePoint og Teams ved gjeninntreden, navneendring og UPN-endring: Veiledning for administratorer

Kort oppsummert: OneDrive og SharePoint arbeider internt med ID-en til en konto, ikke med navnet. Hvis en konto slettes og opprettes på nytt med samme brukernavn, ser Microsoft 365 en ny person. Hvis brukernavnet endres, endres OneDrive-URL-en. Begge tilfeller fører til tilgangsfeil, duplikater og ugyldige lenker. Den mest effektive løsningen er en offboarding-prosess som sperrer kontoer i stedet for å slette dem, og som bare endrer UPN der det er nødvendig.

Spørsmål om dette oppstår regelmessig i praksis: En medarbeider kommer tilbake etter ett år og har ikke lenger tilgang til Teams-filer. Etter et ekteskap åpner OneDrive-appen i venstre linje i Teams fortsatt OneDrive med det gamle navnet, mens OneDrive i nettleseren og Filutforsker allerede bruker den nye adressen. Denne veiledningen beskriver årsakene, løsningen og forebyggingen for de vanligste tilfellene.

## Hvilke identifikatorer en konto har

| Identifikator | Hvor den finnes | Endres ved |
|---|---|---|
| Object ID | Microsoft Entra | Nyopprettelse av kontoen |
| PUID (NameId) | UserInfo-listen på hvert SharePoint- og OneDrive-nettsted | Nyopprettelse av kontoen |
| `userPrincipalName` (UPN) | Entra, påloggingsnavn | Navneendring, domeneendring |
| OneDrive-URL | avledes fra UPN, f.eks. `/personal/anna_meier_example_com` | enhver UPN-endring |
| `ImmutableId` / `sourceAnchor` | Entra, fra `mS-DS-ConsistencyGuid` eller `objectGUID` i AD | Nyopprettelse av AD-kontoen (hybrid) |

Dette gir to feilklasser. Ved nyopprettelse forblir navnet det samme, men ID-ene endres. SharePoint kjenner fortsatt den gamle PUID-en i UserInfo-listene og nekter den nye tilgang. Ved en UPN-endring forblir ID-ene de samme, men URL-en til OneDrive endres. Tillatelser beholdes, men lagrede lenker og snarveier gjør det ikke.

## Scenario 1: Fratredelse og gjeninntreden

Typisk forløp: Kontoen slettes ved fratredelse. Måneder senere kommer personen tilbake og får en ny konto med samme UPN.

Symptomer:

- «Tilgang nektet» på SharePoint-nettsteder og i Teams-kanaler, selv om personen er i riktig gruppe.
- En ny OneDrive med suffiks i URL-en, f.eks. `/personal/anna_meier_example_com1`, så lenge den gamle OneDrive fortsatt er i oppbevaring.
- På nettsteder vises en andre, gammel konto med samme e-postadresse.
- Delinger som ble gitt til personen før fratredelsen, gjelder det gamle objektet.

Microsoft omtaler denne tilstanden som **Site User ID Mismatch**: Nettstedets UserInfo-liste inneholder den gamle ID-en, mens den nye kontoen har en annen.

### Forebygging

Ikke slett kontoer umiddelbart ved fratredelse. Sperr pålogging, tilbakekall økter og fjern lisensen. Hvis personen kommer tilbake, aktiverer og lisensierer du den samme kontoen igjen. Object ID, PUID, OneDrive og tillatelser forblir da uendret.

Reglene for ulisensierte OneDrive-kontoer må følges: Etter 60 dager uten lisens setter Microsoft OneDrive i skrivebeskyttet modus, og etter 93 dager arkiveres den. Med aktivert fakturering forblir den betalingspliktig i arkivet, uten fakturering starter slettingen. For personer som forventes å komme tilbake (permisjon, sabbatsår, sesongstillinger) lønner det seg likevel å beholde kontoen. For alle andre er overføring av data til nærmeste leder før sletting den ryddigere løsningen.

### Gjenopprett slettet konto i stedet for å opprette en ny

Slettede brukere forblir i «soft-deleted»-tilstand i 30 dager og kan gjenopprettes med alle egenskaper. Deretter starter den endelige slettingen; ingen kan gjenopprette en permanent slettet konto, heller ikke Microsoft-støtte. Hvis fratredelsen var for mindre enn 30 dager siden, gjenopprett kontoen i stedet for å opprette en ny:

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All"
Get-MgDirectoryDeletedItemAsUser -All |
    Where-Object UserPrincipalName -like "*anna.meier*" |
    Select-Object Id, DisplayName, UserPrincipalName, DeletedDateTime
Restore-MgDirectoryDeletedItem -DirectoryObjectId "<Id>"
```

<details class="options-details">
<summary>Alternativer forklart</summary>

| Alternativ | Virkning |
|---|---|
| `-Scopes "User.ReadWrite.All"` | Tillatelse til å lese og gjenopprette slettede brukere |
| `-All` | leser alle slettede brukere, ikke bare første side |
| `Where-Object UserPrincipalName -like` | filtrerer på den berørte kontoen; slettede UPN-er har ofte Object ID som prefiks |
| `-DirectoryObjectId` | Object ID for den slettede kontoen fra forrige spørring |

</details>

Gjenopprettingen gjenoppretter også lisensene som var tildelt på slettetidspunktet, selv om det ikke finnes ledige lisenser. Kontroller deretter lisensantallet. Hvis det allerede er opprettet en ny konto med samme UPN, må du slette den først; ellers mislykkes gjenopprettingen på grunn av duplisert UPN.

### Hent tilbake gammel OneDrive

Hvis det allerede er opprettet en ny konto, ligger den gamle OneDrive i oppbevaring for slettede brukere, som standard i 30 dager. Med SharePoint Online Management Shell kan den finnes og gjenopprettes:

```powershell
Get-SPODeletedSite -IncludeOnlyPersonalSite |
    Where-Object Url -like "*anna_meier*"
$alt = "https://example-my.sharepoint.com/personal/anna_meier_example_com"
Restore-SPODeletedSite -Identity $alt
Set-SPOUser -Site $alt -LoginName "admin@example.com" -IsSiteCollectionAdmin $true
```

<details class="options-details">
<summary>Alternativer forklart</summary>

| Alternativ | Virkning |
|---|---|
| `-IncludeOnlyPersonalSite` | viser bare slettede OneDrive-kontoer, ikke Teams-nettsteder |
| `Restore-SPODeletedSite -Identity` | gjenoppretter nettstedet på den opprinnelige URL-en |
| `Set-SPOUser -Site` | nettstedet der tillatelsen settes |
| `-LoginName` | kontoen som får tilgang, her en administratorkonto |
| `-IsSiteCollectionAdmin $true` | gjør kontoen til administrator for nettstedssamlingen |

</details>

Kopier deretter nødvendige data til den nye OneDrive-kontoen, for eksempel med SharePoint Migration Tool eller Migration Manager. Microsoft forbyr uttrykkelig administratorer å tilordne en OneDrive som tidligere var eid av en annen konto, til en ny konto. Derfor er kopiering av data det eneste alternativet.

### Løs Site User ID Mismatch

Microsoft tilbyr diagnosen **Site User Mismatch** i Microsoft 365 Admin Center. Den startes med en SharePoint-administratorkonto via «Run Tests» og krever UPN-en til kontoen og URL-en til det berørte nettstedet. Hvis den finner en avvikende ID i UserInfo-listen, tilbyr den å fjerne den gamle oppføringen. Deretter tildeler du tillatelser til den nye kontoen på nytt. Endringen kan ta opptil 24 timer. For OneDrive-nettsteder er diagnosen ifølge Microsoft den eneste anbefalte metoden; manuell endring av eier eller profilegenskaper hjelper ikke.

For enkelte SharePoint-nettsteder kan den gamle oppføringen også fjernes med PowerShell:

```powershell
$site = "https://example.sharepoint.com/sites/Projekte"
Remove-SPOUser -Site $site -LoginName "anna.meier@example.com"
```

<details class="options-details">
<summary>Alternativer forklart</summary>

| Alternativ | Virkning |
|---|---|
| `-Site` | URL-en til nettstedet der UserInfo-listen ryddes opp |
| `-LoginName` | UPN-en til kontoen; fjerner oppføringen med den gamle ID-en |

</details>

Ved neste tilgang oppretter SharePoint oppføringen med den nye ID-en. I Teams gjelder dette SharePoint-nettstedet bak hvert team som personen var medlem av. Ved mange nettsteder er diagnosen per nettsted raskere enn å søke etter alle oppføringer.

## Scenario 2: Navneendring (UPN-endring)

Hvis etternavnet endres, blir ofte også UPN-en tilpasset, for eksempel fra `anna.meier@` til `anna.keller@`. Object ID og PUID forblir like, og det gjør også tillatelsene. OneDrive-URL-en endres imidlertid. Ifølge Microsoft tar endringen flere timer før den har slått gjennom overalt.

Konsekvenser av den nye OneDrive-URL-en:

| Område | Konsekvens | Tiltak |
|---|---|---|
| Delte OneDrive-filer | Lenker til den gamle URL-en er ugyldige | Del filene på nytt |
| OneDrive-appen i Teams (venstre linje) | peker fortsatt på den gamle OneDrive-URL-en og viser «404 Files not found» eller OneDrive under gammelt navn | Løsning nedenfor |
| Synkroniseringsklient | bytter automatisk til den nye URL-en; midlertidig feil «You don't have permission to sync this library» | Start synkroniseringsappen på nytt |
| OneNote | Notatblokker i OneDrive er ikke tilgjengelige | Lukk og åpne notatblokker på nytt |
| Favoritter, snarveier og «Nylig brukt» i Office | peker på den gamle URL-en | Åpne filene på nytt via OneDrive |
| Office Backstage | viser fortsatt den gamle UPN-en | Logg av og på igjen i Office |
| Power Automate, Power Apps, arbeidsflyter | referanser til OneDrive-URL-en er ugyldige | Tilpass URL-en |
| Søk, Delve | bruker fortsatt den gamle URL-en en stund | Vent |

Microsoft beskriver lenker til den gamle URL-en som ugyldige og forutsetter at personen deler de berørte filene på nytt. For gamle chatmeldinger finnes det ingen mulighet til å skrive om lenker samlet.

OneDrive-appen i venstre linje i Teams (hurtigtast Ctrl+8) er ofte det eneste stedet som fortsatt peker på den gamle URL-en etter endringen. Microsoft dokumenterer følgende løsning: Den berørte personen åpner en 1:1-chat, legger ved en fil via «Last opp fra denne enheten», sender den og åpner deretter OneDrive-appen i Teams. Da fastsettes lagringsplasseringen for OneDrive på nytt. Hvis appen fortsatt bruker den gamle URL-en, kan tømming av Teams-bufferen hjelpe. Avslutt Teams helt og slett innholdet i denne mappen:

```powershell
$cache = "$env:LOCALAPPDATA\Packages\MSTeams_8wekyb3d8bbwe\LocalCache\Microsoft\MSTeams"
Remove-Item -Path "$cache\*" -Recurse -Force
```

<details class="options-details">
<summary>Alternativer forklart</summary>

| Alternativ | Virkning |
|---|---|
| `-Path "$cache\*"` | sletter innholdet i cache-mappen for den nye Teams-klienten, ikke selve mappen |
| `-Recurse` | inkluderer undermapper |
| `-Force` | sletter også skjulte og skrivebeskyttede filer |

</details>

Microsoft fraråder å tømme bufferen ved problemer med chatter eller kanaler (manglende meldinger, feil tellere), fordi diagnoseloggene da går tapt. For en utdatert OneDrive-URL er den imidlertid egnet.

### Endre UPN bare når det er nødvendig

Ved en navneendring er det ofte tilstrekkelig å endre visningsnavnet og den primære SMTP-adressen. Den gamle adressen beholdes som en ekstra proxy-adresse, og e-post til den blir fortsatt levert. UPN-en og dermed OneDrive-URL-en forblir uendret, og ingen lenker blir ugyldige. Ulempen er at personen fortsatt logger på med det gamle navnet. Avklar gjerne på forhånd med personen om dette er akseptabelt.

Hvis UPN-en endres, informer personen på forhånd, legg endringen til fredag kveld eller et annet rolig tidspunkt, og planlegg ny deling av de viktigste filene. I hybride miljøer endrer du UPN-en i AD, ikke i Entra; Entra Connect overtar den ved neste synkronisering.

## Scenario 3: Domeneendring for mange kontoer

Et nytt firmanavn eller en fusjon endrer UPN-suffikset for mange kontoer samtidig, for eksempel fra `@alt.example` til `@neu.example`. Teknisk sett er dette den samme UPN-endringen som i scenario 2, bare for alle kontoer samtidig. Microsoft anbefaler å utføre endringene i grupper og starte dem før en helg eller utenfor arbeidstid.

I tillegg til punktene i scenario 2 gjelder følgende:

- Kartlegg på forhånd alle Power Automate-flyter, Power Apps og skript som inneholder OneDrive-URL-er.
- Informer brukerne om at favoritter og snarveier til OneDrive-filer blir ugyldige.
- Behold det gamle domenet som et godtatt domene og som proxy-adresse, slik at e-post til gamle adresser leveres.

## Scenario 4: Hybrid: Konto opprettet på nytt i AD eller flyttet ut av synkroniseringsområdet

I miljøer med Entra Connect oppstår problemet fra scenario 1 også uten sletting i administrasjonssenteret:

- **Konto slettet og opprettet på nytt i AD:** Den nye AD-kontoen har en ny `objectGUID` og dermed en ny `sourceAnchor`. Entra Connect oppretter et nytt Entra-objekt, og det gamle slettes.
- **Konto flyttet til en ikke-synkronisert OU:** Entra Connect sletter Entra-objektet. Hvis kontoen flyttes tilbake innen 30 dager, gjenoppretter synkroniseringen det gamle objektet, fordi `sourceAnchor` er den samme. Etter 30 dager oppstår et nytt objekt.

Deaktiver derfor kontoer i AD ved fratredelse, i stedet for å slette dem eller flytte dem ut av synkroniseringsområdet.

Hvis en AD-konto allerede er opprettet på nytt og det gamle Entra-objektet fortsatt er i «soft-deleted»-tilstand, kan den nye AD-kontoen kobles til det gamle objektet via Hard Match. Sett da `mS-DS-ConsistencyGuid` for den nye AD-kontoen til verdien av den gamle `ImmutableId`. Gjenopprett først det gamle Entra-objektet, og fjern et eventuelt allerede synkronisert nytt Entra-objekt.

```powershell
$alt = Get-MgDirectoryDeletedItemAsUser -All -Property "Id,UserPrincipalName,OnPremisesImmutableId" |
    Where-Object UserPrincipalName -like "*anna.meier*"
$guid = [Convert]::FromBase64String($alt.OnPremisesImmutableId)
Set-ADUser -Identity "anna.meier" -Replace @{ "mS-DS-ConsistencyGuid" = $guid }
```

<details class="options-details">
<summary>Alternativer forklart</summary>

| Alternativ | Virkning |
|---|---|
| `-Property "…OnPremisesImmutableId"` | leser også ImmutableId for det slettede objektet; den returneres ellers ikke |
| `[Convert]::FromBase64String()` | ImmutableId er Base64, AD-attributtet forventer byte |
| `Set-ADUser -Identity` | `sAMAccountName` for den nye AD-kontoen |
| `-Replace @{ … }` | overskriver `mS-DS-ConsistencyGuid` med den gamle verdien |

</details>

Ved neste synkronisering finner Entra Connect den riktige `ImmutableId` og overtar det gamle objektet. Verdiene fra AD overskriver da verdiene i skyen. Metoden forutsetter at Entra Connect bruker `mS-DS-ConsistencyGuid` som `sourceAnchor`, noe som har vært standard i mange år. Siden juli 2026 blokkerer Entra Hard Match i enkelte tilfeller, blant annet for kontoer med tildelt eller berettiget privilegert rolle og for kontoer der `onPremisesObjectIdentifier` allerede er satt. Hvis synkroniseringen deretter rapporterer en feil, kontroller disse betingelsene i Microsoft-dokumentasjonen for Entra Connect.

## Scenario 5: Tildel UPN-en til en tidligere person til en annen person

Hvis en ny medarbeider med samme navn får UPN-en til en tidligere medarbeider, gjelder problemene fra scenario 1, i tillegg til et personvernspørsmål: Delinger, gruppemedlemskap og referanser i nettsteder var ment for en annen person.

- Ikke tildel UPN-en til en fratredt person til noen andre så lenge den gamle OneDrive-kontoen er i oppbevaring eller arkiv.
- Bruk en forskjell i UPN ved like navn, for eksempel `anna.meier2@` eller et mellomnavn.
- Hvis UPN-en allerede er tildelt, rydd opp i de gamle oppføringene med diagnosen Site User Mismatch på alle nettsteder der den tidligere personen hadde tilgang.

## Rydd opp i synkroniseringsklienten på enheten

Etter nyopprettelse av kontoen er OneDrive-klienten på enheten fortsatt koblet til den gamle kontoen. Typiske konsekvenser er duplikater med enhetsnavnet som suffiks, synkroniseringsfeil og en lokal mappe som tilhører den gamle OneDrive-kontoen.

1. Velg «Koble fra denne PC-en» i OneDrive under Innstillinger > Konto.
2. Gi den lokale mappen `OneDrive - <Firma>` et nytt navn, for eksempel `OneDrive - <Firma>_alt`.
3. Slett oppføringene `OneDrive Cached Credential` i Windows legitimasjonsbehandling.
4. Logg på med den nye kontoen og vent til synkroniseringen er ferdig.
5. Kopier bare filer som mangler i den nye OneDrive-kontoen, tilbake fra mappen `_alt`, og slett deretter mappen.

Hvis klienten forblir i en feiltilstand, tilbakestiller denne kommandoen den uten å slette filer:

```powershell
& "$env:LOCALAPPDATA\Microsoft\OneDrive\OneDrive.exe" /reset
```

Ved en UPN-endring er dette trinnet vanligvis ikke nødvendig; klienten bytter selv til den nye URL-en. Det er som regel nok å starte synkroniseringsappen på nytt.

## Forleng oppbevaring for slettede OneDrive-kontoer

Standard oppbevaringstid på 30 dager er vanligvis for kort ved gjeninntreden. Den kan forlenges til opptil 3650 dager, i SharePoint Admin Center under Innstillinger > OneDrive-oppbevaring eller via PowerShell:

```powershell
Set-SPOTenant -OrphanedPersonalSitesRetentionPeriod 365
```

<details class="options-details">
<summary>Alternativer forklart</summary>

| Alternativ | Virkning |
|---|---|
| `-OrphanedPersonalSitesRetentionPeriod` | antall dager en OneDrive-konto beholdes etter at kontoen slettes; 30 til 3650 |

</details>

Innstillingen gjelder også kontoer som allerede er slettet og fortsatt er i oppbevaring. Oppbevaringspolicyer og Legal Holds fra Microsoft Purview har forrang over denne innstillingen.

## Sjekkliste for offboarding og gjeninntreden

| Trinn | Offboarding | Gjeninntreden |
|---|---|---|
| Konto | Sperr pålogging, tilbakekall økter, ikke slett | Aktiver samme konto |
| Hybrid | Deaktiver AD-kontoen, la den ligge i den synkroniserte OU-en | Aktiver AD-kontoen |
| Lisens | Fjern eller behold for forventet gjeninntreden | Tildel |
| OneDrive | Gi nærmeste leder tilgang, overfør viktige data | Kontroller at URL-en uten suffiks er tilgjengelig |
| Postboks | Konverter til delt postboks eller videresend | Konverter tilbake |
| Slettet konto | | Gjenopprett innen 30 dager, ikke opprett på nytt |
| Ny konto er uunngåelig | | Gjenopprett og kopier gammel OneDrive, diagnose Site User Mismatch, rydd opp i synkroniseringsklienten |
| Navneendring | | Endre visningsnavn og SMTP; UPN bare ved behov, del da lenker på nytt |

## Kilder

1.  [Microsoft Learn: How UPN changes affect the OneDrive URL and OneDrive features](https://learn.microsoft.com/en-us/sharepoint/upn-changes): Virkninger av en UPN-endring på OneDrive-URL, synkroniseringsklient, OneNote, Teams og delinger, med løsning for OneDrive-appen i Teams.

2.  [Microsoft Learn: Fix site user ID mismatch in SharePoint or OneDrive](https://learn.microsoft.com/en-us/troubleshoot/sharepoint/sharing-and-permissions/fix-site-user-id-mismatch): Årsak og symptomer på ID-mismatch etter nyopprettelse av en konto, kjøring av diagnosen Site User Mismatch.

3.  [Microsoft Learn: Restore or remove a recently deleted user](https://learn.microsoft.com/en-us/entra/fundamentals/users-restore): Soft-delete-periode på 30 dager og gjenoppretting av slettede brukere i Microsoft Entra.

4.  [Microsoft Learn: Restore a deleted OneDrive](https://learn.microsoft.com/en-us/sharepoint/restore-deleted-onedrive): Gjenoppretting av slettede OneDrive-kontoer med `Get-SPODeletedSite` og `Restore-SPODeletedSite`.

5.  [Microsoft Learn: Set the OneDrive retention for deleted users](https://learn.microsoft.com/en-us/sharepoint/set-retention): Oppbevaring av slettede OneDrive-kontoer, standard 30 dager, kan settes til opptil 3650 dager.

6.  [Microsoft Learn: Manage unlicensed OneDrive user accounts](https://learn.microsoft.com/en-us/sharepoint/unlicensed-onedrive-accounts): Skrivebeskyttet modus etter 60 dager og arkivering etter 93 dager uten lisens, med oppførsel med og uten fakturering.

7.  [Microsoft Learn: Microsoft Entra Connect: When you have an existing tenant](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-existing-tenant): Soft Match og Hard Match via `sourceAnchor` og `mS-DS-ConsistencyGuid`, begrensninger siden juli 2026.

8.  [Microsoft Learn: Clear the Teams client cache](https://learn.microsoft.com/en-us/microsoftteams/troubleshoot/teams-administration/clear-teams-cache): Cache-bane for den nye Teams-klienten og informasjon om når tømming ikke er hensiktsmessig.
