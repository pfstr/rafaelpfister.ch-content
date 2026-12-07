---
slug: "entra-connect-sync-2-6-84-0-vad-som-forandras-och-vem-som-bor-uppdatera-nu"
title: "Entra Connect Sync 2.6.84.0: Vad som förändras och vem som bör uppdatera nu"
navTitle: "Entra Connect 2.6.84"
description: "Säkerhetsversionen ger stöd för passkeys och ändringar i appautentisering, PowerShell och Password Hash Sync. Föregående version drogs tillbaka; därför kräver uppdateringen ett stegvis beslut."
date: "2026-07-17"
kategorie: "Microsoft Entra"
timeToRead: "11 min lästid"
themen:
  - microsoft-entra
  - active-directory-entra
draft: false
translationOf: "entra-connect-2-6-84-0"
translationId: article-85bd27acb917e406
translationReview: required
translationSourceHash: 4e86004e407daebf40b699b8d68db7ba6deace4a27e31e29e727635342d2dfd0
translatedAt: 2026-12-07T03:30:01.622Z
translationModel: gpt-5.6-terra
url: https://rafaelpfister.ch/sv/blog/entra-connect-sync-2-6-84-0-vad-som-forandras-och-vem-som-bor-uppdatera-nu
---

# Entra Connect Sync 2.6.84.0: Vad som förändras och vem som bör uppdatera nu

Microsoft släppte Entra Connect Sync 2.6.84.0 som en säkerhetsversion den 7 juli 2026 och rekommenderar en snabb uppgradering. Samtidigt drogs den direkta föregångaren 2.6.79.0 tillbaka på grund av ett installationsproblem som upptäcktes i efterhand. Slutsatsen är varken ”installera omedelbart överallt” eller ”vänta och ignorera”: berörda system och system som snart faller ur support bör byta skyndsamt, medan övriga först kan testa uppdateringen under kontrollerade former.

## Varför denna version kräver särskild försiktighet

2.6-serien av Entra Connect Sync har haft en skakig start. En kort tillbakablick, eftersom den är relevant för uppdateringsbeslutet:

- **2.6.1.0** (februari 2026) åtgärdade bland annat ett fel där redigering av Entra ID-anslutningskonfigurationen i Synchronization Service Manager raderade parametrarna för Application-Based Authentication, vilket gjorde att guiden och certifikatrotationen misslyckades. Därför gällde den anmärkningsvärda rekommendationen för alla 2.5-versioner att helt enkelt inte använda produktens administrationsgränssnitt.
- **2.6.3.0** (mars 2026) var en snabbkorrigering för ett problem där Auto-Upgrade kunde stoppa Entra Connect-servern oväntat. Den dåvarande nödlösningen: Auto-Upgrade upptäcker manuellt ändrade konfigurationsfiler och hoppar helt enkelt över sådana servrar.
- **2.6.79.0** (juni 2026) drogs tillbaka helt efter lanseringen. Installationsprogrammet är inte längre tillgängligt; enligt Microsoft bör den som har installerat versionen avinstallera den och installera 2.6.84.0. Microsoft dokumenterar inte vad problemet exakt var.

Version 2.6.84.0 finns i dag endast tillgänglig för nedladdning via Microsoft Entra Admin Center (”Released for download”). En utrullning av Auto-Upgrade har ännu inte annonserats. Även det är en signal: Microsoft distribuerar ännu inte versionen brett till befintliga installationer.

## Nya funktioner

### Phishingresistent inloggning i installationsguiden (förhandsversion)

Installationsguiden har nu stöd för inloggning med passkeys och FIDO2-säkerhetsnycklar via Windows Web Account Manager (WAM). Bakgrunden är att Microsoft sedan 2024/2025 stegvis kräver MFA för inloggningar till Azure- och Entra-administrationsgränssnitt, och många organisationer har begränsat sina administratörskonton med Conditional Access till phishingresistenta metoder (FIDO2, passkeys, certifikatbaserad autentisering). Just dessa väl skyddade konton kunde tidigare inte logga in i Entra Connect-guiden, eftersom den inbäddade inloggningsdialogen inte stödde metoderna. I praktiken ledde det till oattraktiva lösningar: exempelvis separata ”installationskonton” med svagare autentiseringskrav, bara för att guiden skulle kunna köras klart. Denna lucka stängs nu, även om det tills vidare är en förhandsversion.

### Stöd för den franska suveräna molnmiljön

2.6.84.0 ger stöd för den franska Sovereign Cloud-miljön, inklusive Pass-through Authentication, Seamless Single Sign-On, Password Writeback och övervakning med Health Agent. I samband med detta har ett fel åtgärdats där Application Proxy-molnnamnet i France Cloud inte löstes korrekt och PTA-registreringen misslyckades med ”EnvironmentName attribute is invalid”.

## Beteendeförändringar i detalj

Den mest intressanta delen av versionen är inte de nya funktionerna utan de förändrade beteendena. Flera av dem rättar till designbeslut som har orsakat överraskningar i praktiken.

### Auto-Upgrade förstör inte längre anpassade konfigurationsfiler

Detta är förändringen med längst förhistoria. Tidigare skrev Auto-Upgrade över filen `miiserver.exe.config` helt vid uppdatering. Manuella anpassningar gick förlorade. Det låter som ett specialfall, men det var det inte: Microsoft hade självt instruerat administratörer i FIPS-miljöer att redigera just denna fil, så att Password Hash Synchronization fungerar med FIPS-läge aktiverat. Den som följde den officiella instruktionen hade alltså en ”modifierad” konfigurationsfil.

Konsekvenserna visade sig vid uppgradering till 2.5.190.0 och 2.6.1.0 som ett känt problem: om installationsprogrammet upptäcker en ändrad `miiserver.exe.config`, lämnar det filen orörd; då saknas dock den nya assembly-bindningen, och synkroniseringstjänsten misslyckas efter uppgraderingen med `System.IO.FileLoadException: Could not load file or assembly 'System.Diagnostics.DiagnosticSource, Version=6.0.0.1'`. Den dokumenterade lösningen: lägg manuellt till en bindingRedirect i sektionen `assemblyBinding` i `miiserver.exe.config` (under `%programfiles%\Microsoft Azure AD Sync\Bin`):

```xml
<dependentAssembly>
  <assemblyIdentity name="System.Diagnostics.DiagnosticSource" publicKeyToken="cc7b13ffcd2ddd51" culture="neutral" />
  <bindingRedirect oldVersion="0.0.0.0-8.0.0.0" newVersion="8.0.0.0" />
</dependentAssembly>
```

Starta sedan om ADSync-tjänsten. Snabbkorrigeringen 2.6.3.0 mildrade problemet endast för Auto-Upgrade: berörda servrar hoppades helt enkelt över och stannade kvar på den gamla versionen. Med 2.6.84.0 kommer den egentliga lösningen: uppgraderingsprocessen sammanfogar kundanpassningar med den nya konfigurationen och validerar resultatet innan det tillämpas. Den som uppgraderar manuellt från en berörd version bör ändå kontrollera statusen för sin `miiserver.exe.config` i förväg och säkerhetskopiera filen: sammanslagningsmekanismen är ny och därmed ännu inte beprövad i praktiken.

### Application-Based Authentication: slut på tyst återgång och tyst omställning

Som påminnelse: sedan 2.5.76.0 är Application-Based Authentication (ABA) allmänt tillgänglig och standard. I stället för det gamla Directory Synchronization Account (ett molnkonto med ett lagrat lösenord) autentiserar synkroniseringsservern sig som en Entra ID-applikation med ett certifikat, helst TPM-skyddat. Det är en betydligt robustare arkitektur: inget lösenord som kan läcka och en autentiseringsuppgift som är bunden till maskinen.

2.6.84.0 tar itu med två beteenden som har undergrävt denna säkerhetsvinst:

**Ingen tyst återgång längre.** Om ABA-konfigurationen misslyckades i guiden återgick installationen tidigare utan kommentar till det äldre kontot. Resultatet: administratören trodde att certifikatbaserad inloggning användes, men servern körde i själva verket med det gamla lösenordskontot. Ett klassiskt fail-open-mönster. Nu avbryts guiden med ett tydligt felmeddelande (”Microsoft Entra Connect could not configure application-based authentication for this server. Setup cannot continue.”), så att den verkliga orsaken åtgärdas i stället för att döljas.

**Ingen automatisk omställning i bakgrunden längre.** Tidigare ställde Entra Connect självständigt om befintliga servrar från det äldre kontot till ABA under pågående synkronisering. Välmenat ur säkerhetssynpunkt, men en betydande risk driftsmässigt: en autentiseringsmetod byts utan förfrågan, utan ändringsfönster och utan att någon vet om det. Och om något går fel (TPM-problem, Conditional Access-konflikter, brandvägg) stannar synkroniseringen. Nu gäller följande: endast nya installationer konfigurerar ABA automatiskt; befintliga servrar byter först när en administratör startar guiden och uttryckligen väljer **Configure application-based authentication to Microsoft Entra ID**. Bytet hamnar därmed åter där det hör hemma: i en planerad ändring.

Dessutom har TPM-hanteringen förbättrats: installationen testar nu ett certifikats signeringsförmåga i förväg och hanterar TPM-signaturverifieringen korrekt. På servrar med felaktig TPM-firmware, som inte kan skapa en giltig signatur, återgår installationen kontrollerat till ett programvarubaserat certifikat. Även detta har en förhistoria: TPM-relaterade ABA-fel förekom i flera tidigare versioner (2.5.79.0, 2.5.190.0), bland annat på grund av inkompatibiliteter mellan TPM-implementeringar och MSAL-bibliotekets standardsigneringsmetod.

### PowerShell-cmdlets kräver nu en explicit administratörsinloggning

En ändring som skriptoperatörer måste känna till: cmdletarna `Set-ADSyncAADCompanyFeature` och `Set-ADSyncAADPasswordSyncState`, som ändrar molnkonfigurationen, kräver nu parametern `-AADUsername` för interaktiv administratörsautentisering. Även själva guiden skriver inte längre molnändringar med lagrade tjänsteautentiseringsuppgifter, utan via en interaktiv MSAL-inloggning. Avinstallationsguiden frågar dessutom efter administratörsautentiseringsuppgifter för att rensa molnkonfigurationen; om man hoppar över det rensas endast den lokala miljön.

Bakgrunden är samma röda tråd som för ABA: åtgärder mot klientorganisationen ska kunna kopplas till en verklig, spårbar administratörsidentitet i stället för ett anonymt tjänstkonto. Det passar ihop med en felkorrigering i samma version: tidigare loggade administratörsgranskningen vid ändringar av synkroniseringsregler tjänstkontots identitet i stället för den administratör som faktiskt utförde ändringen – ett granskningsspår som missar sitt syfte. Först tillsammans ger båda förändringarna användbar granskning. Den praktiska konsekvensen: den som hittills har anropat dessa cmdlets obevakat i skript måste bygga om dessa flöden; interaktiv autentisering och automatisering går inte ihop.

### PHS-självläkning borttagen

Den mest diskreta men konceptuellt intressanta förändringen: Password Hash Synchronization återaktiverar inte längre sin molnfunktionsflagga självständigt i bakgrunden. Om flaggan är inaktiverad måste en administratör uttryckligen slå på den igen.

Tidigare gällde följande: om PHS inaktiverades på klientorganisationsnivå (medvetet eller av misstag) ”läkte” funktionen sig själv och aktiverade sig igen. För miljöer som avsiktligt hade inaktiverat PHS – exempelvis av efterlevnadsskäl, eftersom inga lösenordshashar får skickas till molnet, eller under en migreringsfas – var det en funktion som satte sig över ett dokumenterat administratörsbeslut. Att just en mekanism som synkroniserar lösenordshashar återaktiverade sig på eget initiativ var svårt att motivera.

Men nackdelen får inte utelämnas: självläkningen har också räddat miljöer där flaggan inaktiverades av ett fel eller ett misslyckat skript utan att någon märkte det. Detta skydd försvinner nu. Den som använder PHS i produktion – även om det bara är som reserv för nödinloggning – bör framöver aktivt övervaka PHS-statusen, exempelvis via Entra Connect Health eller genom att kontrollera synkroniseringens heartbeat-värden.

### Uppdaterade komponenter: SQL LocalDB 2022, MSAL, VC++-runtime

Mindre spektakulär men efterlängtad är moderniseringen av de medföljande komponenterna:

- **SQL Server LocalDB 2019 → 2022.** Den interna databasen i Entra Connect baserades tidigare på SQL Server 2019 Express LocalDB (en version vars mainstream-support upphörde i februari 2025). Med SQL Server 2022 använder installationen åter en version med aktiv support.
- **MSAL 4.64.1 → 4.83.3.** Microsoft Authentication Library är den centrala komponenten för all tokenhämtning (ABA, guideinloggning, PowerShell). Hoppet över omkring tjugo mindre versioner för med sig bibliotekets samlade korrigeringar och förbättringar.
- **Visual C++ Redistributable 2013 → 2015–2022 (14.42).** Det anmärkningsvärda här är mindre uppdateringen än det gamla arvet: fram till denna version krävde Entra Connect en runtime-miljö vars support upphörde i april 2024. Beroendet av VC++ 2013 är nu helt borttaget.

Detta stämmer överens med den generella noteringen i versionsinformationen om att ”multiple security vulnerabilities in bundled third-party dependencies” har åtgärdats. Det är sannolikt huvudskälet till klassificeringen som säkerhetsversion: föråldrade medföljande komponenter är inte ett kosmetiskt problem i en produkt som körs med rättigheter nära Domain Admin i centrum av identitetsinfrastrukturen.

## Övriga felkorrigeringar

För fullständighetens skull, de återstående korrigeringarna:

- **Metaverse-sökning i Synchronization Service Manager** har reparerats. Efter varningen att över huvud taget inte använda gränssnittet i äldre versioner verkar det nu åter underhållas.
- **PowerShell-diagnosrapporten (HTML)** återges korrekt igen; relevant för alla som använder `Invoke-ADSyncDiagnostics` för supportärenden.
- **Generic SQL Connector:** Profiler kunde inte skapas eftersom obligatoriska parametrar inte fylldes i vid konfigurationen. Berör miljöer som ansluter ytterligare kataloger via GSQL-anslutningen.
- **China Cloud:** Instansnamnet löstes inte korrekt av Discovery Endpoint API, vilket kunde göra att identifieringen av molninstansen misslyckades.
- **Administratörsgranskning** loggar nu den faktiska administratören i stället för tjänstkontot vid ändringar av synkroniseringsregler (se ovan).

## Supporttider: vem som ändå måste agera nu

Sedan mars 2023 gäller en strikt avvecklingspolicy för Entra Connect Sync 2.x: varje version faller ur support tolv månader efter att efterföljande version har släppts. Aktuella tidsfrister:

| Version | Supportslut |
| --- | --- |
| 2.5.3.0 | **31 juli 2026** |
| 2.5.76.0 | 1 september 2026 |
| 2.5.79.0 | 23 oktober 2026 |
| 2.5.190.0 | 2 februari 2027 |
| 2.6.1.0 | 10 mars 2027 |
| 2.6.3.0 | 7 juli 2027 |

Den som fortfarande använder 2.5.3.0 har alltså bara två veckors support kvar. Här är frågan inte om, utan bara till vilken version man ska uppdatera. Microsoft betonar dessutom att versioner som har fallit ur support kan sluta fungera ”unexpectedly”; för de avvecklade 1.x-versionerna har synkroniseringen numera faktiskt stängts av på serversidan. Minimikraven är fortfarande .NET Framework 4.7.2 och TLS 1.2; installationsprogrammet finns endast i Entra Admin Center (Entra ID → Entra Connect → Get started), inte längre i Download Center.

## Rekommendation efter utgångsversion

Microsoft rekommenderar att uppdatera ”så snart som möjligt”. Den rekommendationen stod dock ordagrant även för version 2.6.79.0, den version som sedan drogs tillbaka. Den senaste versionshistoriken (tillbakadraget installationsprogram, snabbkorrigering på grund av stoppade servrar, UI-varningar över flera versioner) motiverar en saklig avvägning snarare än en reflex.

Min bedömning för typiska miljöer:

**Det är försvarbart att vänta några veckor** om du kör en fortfarande stödd version (2.5.190.0 eller senare), inget av de åtgärdade problemen påverkar dig akut och ingen av de nya funktionerna behövs. Enligt versionsinformationen finns de åtgärdade säkerhetsbristerna i medföljande tredjepartskomponenter; en Entra Connect-server bör ändå vara så väl isolerad – ingen internetåtkomst utöver Microsofts slutpunkter, inga interaktiva inloggningar, Tier 0-hantering – att tidsfönstret kan motiveras. Om versionen förblir utan återkallelse i några veckor och Microsoft påbörjar Auto-Upgrade-utrullningen är det en betydligt bättre kvalitetssignal än varje enskilt tillkännagivande.

**Du bör agera skyndsamt** om någon av följande punkter gäller:

- **Du har 2.6.79.0 installerad.** Då är instruktionen tydlig: avinstallera och installera 2.6.84.0, vänta inte.
- **Du kör 2.5.3.0** (supportslut 31 juli 2026) eller en ännu äldre version som redan har gått ur support.
- **Ett av de åtgärdade problemen berör dig konkret**, exempelvis ABA-konfiguration på TPM-servrar, GSQL-anslutningen eller granskningskravet att regeländringar ska kopplas till rätt administratör.

För själva uppgraderingen gäller det vanliga arbetssättet, vilket särskilt rekommenderas med denna versionshistorik: exportera konfigurationen i förväg (guiden erbjuder **View or export current configuration**), installera först uppdateringen på en server i stagingläge och kontrollera synkroniseringscykler, guide och certifikatrotation där, och uppdatera först därefter den aktiva servern. Den som har en anpassad `miiserver.exe.config` säkerhetskopierar den före uppdateringen och kontrollerar sedan om den nya sammanslagningsmekanismen har tagit över anpassningarna korrekt. Den som kör skript med `Set-ADSyncAADCompanyFeature` eller `Set-ADSyncAADPasswordSyncState` testar dem före produktionsutrullningen; annars misslyckas de på den nya obligatoriska parametern.

## Källor

1. [Microsoft Entra Connect: Version release history – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/reference-connect-version-history): Officiella versionsanteckningar för 2.6.84.0, inklusive information om återkallelsen av 2.6.79.0, avvecklingstabellen och det kända problemet med modifierad miiserver.exe.config.
1. [Microsoft Entra Connect: Upgrade from a previous version to the latest – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-upgrade-previous-version): Uppgraderingsförfarande inklusive swing-migrering via en server i stagingläge.
1. [Authenticate to Microsoft Entra ID by using application identity – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/authenticate-application-id): Så fungerar Application-Based Authentication, som ersätter det äldre tjänstkontot.
1. [Microsoft Entra Connect: Phishing-resistant authentication – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-passwordless-authentication): Den nya passkey-/FIDO2-inloggningen i installationsguiden via Windows Web Account Manager.
1. [Microsoft Entra Connect: Automatic upgrade – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-automatic-upgrade): Mekanismen och förutsättningarna för Auto-Upgrade, vars utrullning för 2.6.84.0 fortfarande väntar.
1. [Auditing administrator events in Microsoft Entra Connect Sync – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/admin-audit-logging): Administratörsgranskningen vars identitetskoppling för synkroniseringsregler korrigerades i denna version.
1. [SQL Server 2019 – Microsoft Lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/sql-server-2019): Supportdatum för den tidigare medföljande LocalDB-basen, vars mainstream-support upphörde i februari 2025.
