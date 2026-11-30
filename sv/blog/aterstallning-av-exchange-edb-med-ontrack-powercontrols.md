---
title: "Återställning av Exchange-EDB med Ontrack PowerControls"
navTitle: "EDB-återställning med PowerControls"
description: "Återställ enskilda e-postmeddelanden, mappar eller hela postlådor från en Exchange-EDB utan att montera databasen: tillhandahåll filer, öppna EDB, anslut målet (Exchange, Exchange Online, PST), återställ och exportera."
date: "2026-11-27"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "12 min lästid"
themen:
  - exchange-onprem-hybrid
  - microsoft-365-exchange
hauptthema: "exchange-onprem-hybrid"
produkte:
  - "exchange-on-premises"
  - "exchange-online"
protokolle:
  - "backup-dr"
  - "powershell"
slug: "aterstallning-av-exchange-edb-med-ontrack-powercontrols"
translationId: "article-ed21bfa955fa52d2"
draft: false
translationOf: ontrack-powercontrols-exchange-edb-restore
url: https://rafaelpfister.ch/sv/blog/aterstallning-av-exchange-edb-med-ontrack-powercontrols
translationSourceHash: 6ba235adbad255372d3dcc4f02c8e1fbee0ae03f6cd2ce4bb749cec5fa35261e
translationModel: gpt-5.6-terra
translatedAt: 2026-11-27T15:01:51.651Z
translationReview: required
---

Kort slutsats: Ontrack PowerControls öppnar en Exchange-databas (`.edb`) direkt som fil, utan Exchange-server och utan montering. Postlådor, mappar och enskilda objekt kan sökas igenom och återföras via copy-paste till en Exchange-postlåda, en Exchange Online-postlåda eller en PST-fil. Guiden avser PowerControls 9.6.4 (oktober 2025), den första versionen med stöd för Exchange Server SE, Outlook 2024 och Windows Server 2025.

## När PowerControls i stället för Recovery Database

Exchange har ett eget förfarande med Recovery Database (RDB): återställ databasen från säkerhetskopian, montera den som RDB och kopiera den till en produktionspostlåda med `New-MailboxRestoreRequest`. Det kräver en Exchange-server med rätt version, tillräckligt med lagringsutrymme på postlådeservern och en konsekvent databas.

PowerControls är det bättre valet i följande fall:

- **Ingen lämplig Exchange finns kvar:** Databasen kommer från en utfasad version, exempelvis från en arkivsäkerhetskopia av Exchange 2010, och miljön kör nu Exchange Server SE eller Exchange Online.
- **Granulär sökning:** Ett visst e-postmeddelande ska hittas över flera postlådor eller flera säkerhetskopior, med filter för ämne, innehåll, bilaga och datum.
- **Export i stället för återställning:** Resultat ska levereras som PST eller MSG till jurister, revisionen eller användaren, inte återföras till postlådan.
- **Återställning till Exchange Online:** EDB-filen finns endast kvar från tiden med lokal drift och postlådan har redan migrerats.

PowerControls ändrar inte `.edb` eller tillhörande loggfiler. Vid första öppningen skapas endast indexfiler (`.idx`, `.dat`) i den temporära sökvägen.

## Förutsättningar

| Punkt | Krav |
|---|---|
| Version | PowerControls 9.6.4 för Exchange Server SE som källa eller mål |
| Återställningsdator | Windows-klient eller Windows Server med Outlook (Outlook 2016 och senare ansluter endast via Autodiscover) |
| Licens | Testversionen fungerar i 30 dagar. Den öppnar källor och mål, söker, kontrollerar och skapar rapporter, men kopierar och exporterar inte |
| Rättigheter för lokal Exchange | Full Access till varje målpostlåda som ska återställas |
| Rättigheter för att skapa postlådor | AD-rättigheter för att skapa postlådor samt Exchange Management Tools i samma version och CU som målservern |
| Rättigheter för Exchange Online | Appregistrering i Entra ID med `full_access_as_app` (EWS), se avsnittet Exchange Online |
| Lagringsutrymme | Utrymme för EDB-kopian samt temporära indexfiler i samma storleksordning som loggfilerna |

Den fullständiga listan över operativsystem, Outlook-versioner och Exchange-versioner som stöds finns i installationspaketets Readme.

### Kontrollera versionen innan öppning

Kontrollera under **Help > About** vilken PowerControls-version som är installerad och jämför den med build-numret för de Exchange-servrar som databasen kommer från:

```powershell
Get-ExchangeServer | Format-Table Name, AdminDisplayVersion -AutoSize
```

| Build | Version | PowerControls |
|---|---|---|
| `15.2.1544` och lägre | Exchange 2019 CU14 och äldre | från 9.2 |
| `15.2.1748` | Exchange 2019 CU15 (februari 2025) | nyare än 9.6.2 |
| `15.2.2562` och senare | Exchange Server SE | 9.6.4 |

Om PowerControls visar mappstrukturen efter öppning, men inga objekt i någon mapp, är en för gammal PowerControls-version den första orsaken du bör utesluta.

### Installera uppdatering

PowerControls har ingen inbyggd uppdateringsfunktion. En ny version installeras ovanpå den befintliga:

1. Begär installationspaketet från Ontrack-supporten med licensnumret från **Help > About > License Info**. Alternativt skickas det via e-post genom testformuläret på Ontracks webbplats. Test- och fullversionen är samma paket; skillnaden är licensfilen.
2. Stäng öppna källor och mål med **Close Store** och avsluta PowerControls. Säkerhetskopiera licensfilen.
3. Kör installationsprogrammet som administratör.
4. Kontrollera version och licens under **Help > About**. Om PowerControls därefter körs som Free Trial, installera licensfilen igen.
5. Radera de gamla `.idx`- och `.dat`-filerna i den temporära sökvägen så att den nya versionen bygger om indexet.

Om du använder Ontrack Administrative Server (OAS) för behörighetshantering eller granskning måste OAS först uppdateras till 9.6.3 före uppdateringen till 9.6.4.

## Tillhandahåll databasfiler

Först måste databasfilerna finnas tillgängliga som filer. Vid en image- eller VSS-säkerhetskopia (Veeam, Rubrik, Windows Server Backup, Datto) återställer du filerna via filnivååterställning till en arbetskatalog eller ansluter ögonblicksbilden som en volym på återställningsdatorn. En ansluten ögonblicksbild är oftast skrivskyddad. Det räcker eftersom PowerControls inte ändrar EDB-filen eller loggarna; den temporära sökvägen måste då ligga på en skrivbar enhet. För klassiska band- och agentbaserade säkerhetskopior (Backup Exec, NetBackup, Commvault, Data Protector, NetWorker, IBM TSM, Arcserve) extraherar den separat licensierade Ontrack ExtractWizard EDB-filen direkt ur säkerhetskopian.

Placera filerna så här:

```text
D:\Restore\DB01\DB01.edb
D:\Restore\DB01\Logs\E00.chk
D:\Restore\DB01\Logs\E00*.log
D:\Restore\Temp\
```

- `.edb` i en katalog, `.log` och `.chk` i en annan katalog. De två katalogerna får vara olika.
- Loggfilerna är inte obligatoriska, men utan dem saknas transaktioner som ännu inte hade skrivits till EDB-filen vid tidpunkten för säkerhetskopian. Beroende på databasens tillstånd rapporterar PowerControls då korruptionsfel.
- Placera den temporära sökvägen på en volym med tillräckligt ledigt utrymme, inte på systemdisken. Från Exchange 2007 är varje loggfil 1 MB stor; 3 000 loggar kräver alltså cirka 3 GB i den temporära sökvägen.

Om databasen kommer från en DAG innehåller loggkatalogen ytterligare underkataloger utöver de aktuella loggarna. För PowerControls är endast huvudkatalogen med `E00.chk` och `E00*.log`-filerna relevant:

| Innehåll | Betydelse | För PowerControls |
|---|---|---|
| `E00.chk`, `E00*.log` i huvudkatalogen | Aktuella checkpoint- och loggfiler | Välj denna katalog |
| `*.jrs` i huvudkatalogen | Reservloggar för databasmotorn | Behövs inte, men stör inte |
| `IgnoredLogs` | Loggar från en passiv kopia som replikerings­tjänsten har förkastat | Välj inte |
| `<Zeitstempel>E00OutOfDate` | Gamla loggar efter en reseed eller en divergerande loggström | Välj inte |
| `incseedInspect` | Arbetskatalog för inkrementell reseed | Välj inte |

En räkning per filändelse visar om huvudkatalogen innehåller de förväntade filerna:

```powershell
Get-ChildItem "D:\Restore\DB01\Logs" -File |
  Group-Object Extension | Select-Object Name, Count
```

Du kan kontrollera databasens tillstånd i förväg med `eseutil`. `eseutil.exe` finns i `Bin`-katalogen i varje Exchange-installation:

```powershell
eseutil /mh "D:\Restore\DB01\DB01.edb"
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `/m` | File-dump-läge: läser metadata från filen utan att ändra den |
| `h` | Visar databashuvudet, inklusive `State` och `Log Required` |
| `"D:\…\DB01.edb"` | Sökväg till databasfilen |

</details>

`State: Clean Shutdown` betyder att databasen är konsekvent utan loggfiler. Vid `Dirty Shutdown` visar `Log Required` intervallet av loggfiler som fortfarande måste spelas in. Dessa loggar ska då placeras i loggkatalogen. PowerControls spelar in dem själv vid öppning. Ett `eseutil /r` eller `eseutil /p` på databasen behövs inte för detta. Kör aldrig `eseutil /p` på den enda kopian: Hard Repair tar permanent bort skadade sidor.

## Öppna EDB som källa

Vid start öppnar PowerControls Data Wizard. Alternativt startar du den via **File > Use Wizard** eller öppnar källan direkt via **File > Open Source**.

1. På sidan **Source Selection**, under **Select Source**, väljer du posten **EDB File (\*.edb)**.
2. Under **EDB Path (\*.edb)** väljer du databasfilen.
3. Under **Log File Path (\*.log, \*.pat, \*.chk)** anger du loggkatalogen. PowerControls ställer automatiskt detta fält till EDB-filens katalog efter val av EDB, även om loggarna finns någon annanstans. Fyll därför i fältet först efter EDB-filen och kontrollera det före **Next**. Dialogrutan **Browse For Folder** visar endast mappar, inga `.chk`- eller `.log`-filer; välj mappen där de finns. Du kan också klistra in sökvägen direkt i fältet.
4. Under **Temporary File Path (\*.idx, \*.dat, \*.lkp)** anger du den förberedda tempkatalogen.
5. Begränsa vid behov visningen under **Mailbox Criteria** till vissa postlådor. För databaser med många postlådor går det snabbare att arbeta vidare.
6. Välj **Next**.

På sidan **Now Processing Data File** bearbetar PowerControls databasen i tre steg:

1. Förskanning av loggfilerna (integritetskontroll)
2. Inspelning av loggfilerna
3. Hashning av EDB-filen (uppbyggnad av mapphierarkin)

Om meddelandet **No log files found** visas står vanligtvis fortfarande EDB-katalogen i fältet **Log File Path**. Avbryt då med **Cancel** och korrigera sökvägen. Med **OK** öppnar PowerControls databasen utan loggar; för en databas i tillståndet `Dirty Shutdown` saknas då de senaste transaktionerna före säkerhetskopian. Vid `Clean Shutdown` är **OK** ofarligt.

Om loggfiler är skadade eller saknas erbjuder PowerControls också att fortsätta utan loggar. Det fungerar för en första granskning. För en fullständig återställning bör du hellre hämta de saknade loggarna från säkerhetskopian. Nästa gång samma EDB öppnas använder PowerControls redan skapade indexfiler, vilket gör processen avsevärt snabbare.

## Anslut mål

Efter källan frågar guiden efter målet på sidan **Target Selection**. Senare lägger du till mål via **File > Open\Create Target**. Käll- och målområden kan innehålla flera databaser, PST-filer och postlådor samtidigt.

| Mål | Användning |
|---|---|
| **Outlook Data File (\*.pst)** | Export för användare, revision eller import till Exchange Online |
| **Single Mailbox (on-premise)** | Återställning till en enskild postlåda i lokal Exchange |
| **All Mailboxes (on-premise)** | Återställning av flera eller alla postlådor i en organisation, valfritt med skapande av postlådor |
| **Specified Mailboxes (on-premise)** | som ovan, filtrerat efter Hosted Organization eller Address Book Policy |
| **Single Mailbox (Office 365)** | Återställning till en Exchange Online-postlåda via EWS med Modern Authentication |

### Exchange On-Premises

För **Single Mailbox (on-premise)** anger du den fullständiga e-postadressen till målpostlådan och lämnar **Connect using Autodiscover** aktiverat. Från Exchange 2013 är direkt RPC-åtkomst inte längre möjlig: PowerControls ansluter via Outlook Anywhere respektive MAPI over HTTP med inställningarna från Autodiscover. Om återställningsdatorn inte är medlem i domänen frågar PowerControls efter användarnamn, lösenord och domän för ett konto med full åtkomst till målpostlådan.

För **All Mailboxes (on-premise)** anger du en Domain Controller och valfri Exchange-server från version 2013, eller lämnar servernamnet tomt. PowerControls öppnar alla postlådor som finns i AD på angiven DC och som det inloggade kontot har åtkomst till.

Återställningskontot behöver Full Access till varje målpostlåda. För en tidsbegränsad återställning kan du tilldela behörigheten specifikt och sedan ta bort den igen:

```powershell
$recht = @{
  Identity     = "anna.muster@example.com"
  User         = "EXAMPLE\svc-restore"
  AccessRights = "FullAccess"
  AutoMapping  = $false
}
Add-MailboxPermission @recht
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `-Identity` | Målpostlåda som återställs till |
| `-User` | Kontot som PowerControls körs under |
| `-AccessRights FullAccess` | Full åtkomst till postlådan, krävs av PowerControls för kopieringsåtgärder |
| `-AutoMapping $false` | Hindrar Outlook från att automatiskt ansluta postlådan till återställningskontot |

</details>

Efter återställningen tar du bort behörigheten med `Remove-MailboxPermission` och samma värden för `Identity`, `User` och `AccessRights`.

### Exchange Online

För **Single Mailbox (Office 365)** ansluter PowerControls till Exchange Web Services (EWS) via OAuth. Det kräver en appregistrering i Entra ID:

1. Skapa en ny registrering i Entra Admin Center under **App registrations**, exempelvis `PowerControls-Restore`.
2. Lägg till plattformen **Mobile and desktop applications** under **Authentication** med omdirigerings-URI:n `https://login.microsoftonline.com/common/oauth2/nativeclient`.
3. Lägg till Application Permission **Office 365 Exchange Online > full_access_as_app** under **API permissions** och ge Admin Consent.
4. Skapa ett Client Secret med kort giltighetstid under **Certificates & secrets**.
5. Ange **Application (client) ID**, **Directory (tenant) ID** och hemlighetens värde i PowerControls under **Client ID**, **Tenant ID** och **Client Secret**.

`full_access_as_app` ger appen åtkomst till varje postlåda i klientorganisationen. Begränsa åtkomsten med en Application Access Policy till en e-postaktiverad säkerhetsgrupp som endast innehåller målpostlådorna:

```powershell
$policy = @{
  AppId              = "<Application-ID>"
  PolicyScopeGroupId = "restore-ziele@example.com"
  AccessRight        = "RestrictAccess"
  Description        = "PowerControls Restore"
}
New-ApplicationAccessPolicy @policy
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `-AppId` | Application (client) ID för appregistreringen |
| `-PolicyScopeGroupId` | E-postaktiverad säkerhetsgrupp med tillåtna målpostlådor |
| `-AccessRight RestrictAccess` | Appen får endast åtkomst till postlådor i denna grupp |
| `-Description` | Fritext för dokumentation |

</details>

Använd `Test-ApplicationAccessPolicy -AppId "<Application-ID>" -Identity "anna.muster@example.com"` för att kontrollera att principen tillämpas. Efter avslutad återställning raderar du Client Secret eller hela appregistreringen.

#### Observera avstängningen av EWS i Exchange Online

Microsoft avvecklar EWS i Exchange Online stegvis. Från den 10 oktober 2026 gäller följande i klientorganisationer med `EWSEnabled = True`: Endast appar vars app-ID finns i `EwsAllowedAppIDs` får använda EWS. Om app-ID:t för PowerControls saknas i listan misslyckas anslutningen till Office 365-målet. Ändringen träder i kraft först efter upp till 24 timmar.

Listan kan inte kompletteras inkrementellt. `Set-OrganizationConfig` skriver över hela värdet. Läs därför först ut den befintliga listan och skriv tillbaka den med tillägget:

```powershell
$aktuell = Get-OrganizationConfig -RetrieveEwsOperationAccessPolicy |
  Select-Object -ExpandProperty EwsAllowedAppIDs
$neu = "<Application-ID>"
$liste = @($aktuell, $neu) | Where-Object { $_ }
Set-OrganizationConfig -EwsAllowedAppIDs ($liste -join ",")
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `-RetrieveEwsOperationAccessPolicy` | Läser ut EWS-åtkomstinställningarna inklusive `EwsAllowedAppIDs` |
| `-ExpandProperty EwsAllowedAppIDs` | Returnerar den befintliga listan som värde i stället för som objekt |
| `Where-Object { $_ }` | Tar bort en tom post om det ännu inte finns någon lista |
| `-EwsAllowedAppIDs` | Anger den fullständiga, kommaseparerade listan över tillåtna app-ID:n |

</details>

Enligt Message Center MC1485116 ska avvecklingen vara klar i början av juli 2027. Därefter är direkt återställning till Exchange Online via EWS inte längre möjlig, om Ontrack inte dessförinnan levererar en Graph-baserad anslutning. Alternativet är fortfarande PST: exportera till en PST i PowerControls och importera PST-filen till postlådan via Purview Import eller Outlook.

## Sök efter objekt

För enskilda e-postmeddelanden går sökningen snabbare än att bläddra igenom mapparna. Markera databasen, en postlåda eller en mapp i källområdet och öppna sökningen via **Search** i verktygsfältet. Fönstret **Find in Source** erbjuder:

- **Search for words** och **Exclude words** för söktermer och undantag
- **Search In** med **Message Subject**, **Message Body**, **Attachment File Name(s)** och **Attachment Text**
- Datumfilter för **Received**, **Sent** eller **Due** med **After** och **Before**

Du kopierar hittade objekt direkt från resultatlistan. Under **Edit > Preferences > General** undertrycker **Check for duplicate messages during search** dubbletter från flera källor. Alternativet gör sökningen långsammare.

## Återställ

Själva återställningen är en copy-paste från käll- till målområdet. Avgörande är valet mellan **Paste** och **Paste Special**:

| Kopieras | Klistra in med | Resultat |
|---|---|---|
| Enskilda e-postmeddelanden | **Paste** (`Ctrl+V`) | E-postmeddelanden infogas utan undermappar i den markerade målmappen |
| Enskilda e-postmeddelanden | **Paste Special** (`Ctrl+Y`) | Den ursprungliga mappstrukturen återskapas i målet |
| Mapp, postlåda, hela EDB | **Paste** eller drag-and-drop | Mappstrukturen behålls alltid |

För träffar från **Find in Source** använder du alltid **Paste Special**: resultaten kommer oftast från olika mappar, och utan Paste Special går kopplingen förlorad.

Typiska scenarier:

- **Återställa en användares borttagna mapp:** Kopiera mappen i källområdet och klistra in den på postlådan i målområdet eller i en undermapp som `Restore 2026-11-27`.
- **Återställa en hel postlåda:** Kopiera postlådan i källområdet och klistra in den i målpostlådan. PowerControls skapar en mapp med postlådans namn om den inte finns.
- **Skriva tillbaka hela databasen:** Dra EDB-filen till Exchange-rot­noden för målet. PowerControls matchar postlådorna utifrån namnen. Med **Allow mailbox creation during copy** under **Edit > Preferences > Target Options** skapas saknade postlådor; utan alternativet hoppar programmet över dem.

En egen återställningsmapp i målpostlådan rekommenderas: användaren ser tydligt vilka objekt som kommer från säkerhetskopian och dubbletter i inkorgen undviks. Om mappen `Recoverable Items` kopieras byter PowerControls namn på den med datumet, exempelvis `Recoverable Items (27.11.2026)`.

Efter varje kopieringsåtgärd öppnas fönstret **Copy Progress** med antal objekt, fel och de postlådor som kunde eller inte kunde anslutas. Vid återställning till serverns rotnod behandlar PowerControls en postlåda i taget. Endast detta fönster visar om alla postlådor har överförts. Spara rapporten via **Save** för dokumentation.

Med **Check for duplicate messages during copy and export** i de allmänna inställningarna hoppar PowerControls över e-postmeddelanden som redan finns i målmappen. Det är praktiskt vid upprepade återställningar till samma mapp, men gör kopieringen långsammare.

## Exportera till PST

För överlämning utanför Exchange är export rätt funktion. Högerklicka på postlådan eller mappen och välj sedan **Export**. I fönstret **Export Mailbox** respektive **Export Folder** väljer du PST, MSG eller TXT under **Format**, vid behov med **Export Subfolders**.

- Aktivera alternativet **Create Unicode PSTs** under **Edit > Preferences > Target Options**. Äldre PST-filer i ANSI-format är begränsade till 2 GB.
- **Limit maximum PST file size** delar automatiskt upp stora exporter i flera filer (`_001.pst`, `_002.pst` och så vidare). Det underlättar senare import till Exchange Online.
- För ANSI-PST-filer skapar PowerControls automatiskt följdmappar som `Inbox (1)` från 16 383 objekt per mapp.

Om Outlook rapporterar «File access is denied» när den exporterade PST-filen öppnas saknar Outlook skrivåtkomst till filen. Outlook behöver den även för ren läsning. Vanliga orsaker:

- **PST-filen är fortfarande öppen i PowerControls.** PowerControls håller mål-PST-filer öppna via MAPI tills de stängs med **Close Store** eller programmet avslutas.
- **PowerControls kördes under ett annat konto.** Filen ägs då av detta konto. Kontrollera med `icacls` och ge Outlook-användaren ändringsbehörighet.
- **Skrivskyddsattribut.** Ta bort det med `attrib -R <Datei>`.

```powershell
icacls "D:\Restore\anna.pst"
icacls "D:\Restore" /grant "EXAMPLE\anna.muster:(OI)(CI)M" /T
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `icacls <Datei>` | Visar filens behörigheter |
| `/grant "<Konto>:…"` | Ger kontot ytterligare rättigheter |
| `(OI)(CI)` | Arv till filer (Object Inherit) och underkataloger (Container Inherit) |
| `M` | Ändra (Modify): läsa, skriva, ta bort |
| `/T` | Tillämpa på alla befintliga filer och underkataloger |

</details>

Om målet ändå är en postlåda kan du spara omvägen via PST: kopiera mappar direkt från källan till målpostlådan, enligt beskrivningen i avsnittet Återställ.

## Kommandorad

Återkommande eller stora exporter kan köras via kommandoraden. Följande exempel kopierar en postlådas inkorg inklusive undermappar till en PST-fil och skriver en rapport:

```powershell
$argumente = @(
  "-copy", "-r", "-o", "D:\Restore\report.txt"
  "D:\Restore\DB01\DB01.edb"
  "-l", "D:\Restore\DB01\Logs"
  "-t", "D:\Restore\Temp"
  "anna.muster\Inbox"
  "D:\Restore\anna.pst", '$ROOT'
)
powercontrols @argumente
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `-copy` | Kopieringsåtgärd (alternativ: `-export`, `-list`, `-integ`) |
| `-r` | Inkludera undermappar |
| `-o D:\Restore\report.txt` | Rapportfil; om den finns lägger PowerControls till innehåll |
| `D:\Restore\DB01\DB01.edb` | Källdatabas |
| `-l D:\Restore\DB01\Logs` | Katalog med loggfiler |
| `-t D:\Restore\Temp` | Temporär sökväg för indexfiler |
| `"anna.muster\Inbox"` | Källsökväg: postlåda (visningsnamn eller UPN) och mapp |
| `D:\Restore\anna.pst` | Mål: PST-fil eller `Server;Postfach` |
| `$ROOT` | Målmapp: målets rot |

</details>

Med `-d:received -a:<mm/dd/yyyy> -b:<mm/dd/yyyy>` begränsar du åtgärden till en period, och med `-list` skriver du ut databasens postlådor i förväg. Den fullständiga syntaxen visas av `powercontrols -h`.

## Efter återställningen

- Spara rapporten från **Copy Progress** eller kommandoraden.
- Ta bort Full Access-behörigheter och Application Access Policy, radera Client Secret.
- Radera temporära indexfiler och EDB-arbetskopian. Kopian innehåller alla e-postmeddelanden från databasens samtliga postlådor.
- Ta bort app-ID:t från `EwsAllowedAppIDs` i Exchange Online om PowerControls inte används regelbundet.

## Källor

1.  [Ontrack PowerControls for Exchange User Guide (PDF)](https://download.ontrack.com/downloads/OPCEX_Manual.pdf): Handbok med Data Wizard, måltyper, copy-paste-regler, PST-gränser, kommandorad och EWS-konfiguration för Office 365.

2.  [Ontrack: PowerControls Current Version](https://ontrack.com/en-us/powercontrols/versions): Aktuell version med åtkomst till installationspaketet via testformuläret.

3.  [Ontrack ExtractWizard Readme (PDF)](https://download.ontrack.com/downloads/OPCEW_Readme.pdf): Säkerhetskopieringsformat som stöds och uppdateringsordning med Ontrack Administrative Server.

4.  [Ontrack: PowerControls Version Documentation](https://www.ontrack.com/en-us/blog/powercontrols-version): Versionshistorik; 9.6.4 från den 9 oktober 2025 med Exchange Server SE, Outlook 2024 och Windows Server 2025.

5.  [Ontrack: PowerControls for Exchange](https://www.ontrack.com/en-us/powercontrols/exchange): Produktsida med säkerhetskopieringsformat som stöds för ExtractWizard och PowerPacks.

6.  [Microsoft Learn: Recovery databases in Exchange Server](https://learn.microsoft.com/en-us/exchange/high-availability/disaster-recovery/recovery-databases): Microsofts eget förfarande med Recovery Database och `New-MailboxRestoreRequest`.

7.  [Microsoft Learn: Eseutil (Technical Reference)](https://learn.microsoft.com/en-us/previous-versions/tn-archive/bb123872(v=exchg.65)): Arkiverad referens till `eseutil /mh`, `/r` och `/p`; växlarna gäller oförändrat för aktuella versioner.

8.  [Microsoft Learn: Limiting application permissions to specific Exchange Online mailboxes](https://learn.microsoft.com/en-us/graph/auth-limit-mailbox-access): Application Access Policy för Graph och EWS.

9.  [Exchange Team Blog: Introducing EWSAllowedAppIDs](https://techcommunity.microsoft.com/blog/exchange/introducing-ewsallowedappids-preparing-final-phase-ews-retirement/4529471): Tillåtelselista för EWS-appar, syntax för att lägga till befintliga poster.

10.  [MC1485116: EWS enforcement update for EWSAllowedAppIDs](https://mc.merill.net/message/MC1485116): Krav på tillåtelselista från den 10 oktober 2026 och tidsplan till juli 2027.
