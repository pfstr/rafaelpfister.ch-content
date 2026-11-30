---
title: "Gjenoppretting av Exchange-EDB med Ontrack PowerControls"
navTitle: "EDB-gjenoppretting med PowerControls"
description: "Gjenopprett enkeltmeldinger, mapper eller hele postbokser fra en Exchange-EDB uten å mounte databasen: klargjør filer, åpne EDB, koble til mål (Exchange, Exchange Online, PST), gjenopprett og eksporter."
date: "2026-11-27"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "12 min lesetid"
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
slug: "gjenoppretting-av-exchange-edb-med-ontrack-powercontrols"
translationId: "article-ed21bfa955fa52d2"
draft: false
translationOf: ontrack-powercontrols-exchange-edb-restore
url: https://rafaelpfister.ch/no/blog/gjenoppretting-av-exchange-edb-med-ontrack-powercontrols
translationSourceHash: 6ba235adbad255372d3dcc4f02c8e1fbee0ae03f6cd2ce4bb749cec5fa35261e
translationModel: gpt-5.6-terra
translatedAt: 2026-11-27T15:02:55.747Z
translationReview: automatic
---

Kort oppsummert: Ontrack PowerControls åpner en Exchange-database (`.edb`) direkte som fil, uten Exchange-server og uten montering. Postbokser, mapper og enkeltobjekter kan søkes i og skrives tilbake til en Exchange-postboks, en Exchange Online-postboks eller en PST-fil via kopier og lim inn. Veiledningen gjelder PowerControls 9.6.4 (oktober 2025), den første versjonen med støtte for Exchange Server SE, Outlook 2024 og Windows Server 2025.

## Når PowerControls i stedet for Recovery Database

Exchange har sin egen metode med Recovery Database (RDB): Gjenopprett databasen fra sikkerhetskopien, monter den som RDB og kopier den til en produksjonspostboks med `New-MailboxRestoreRequest`. Dette krever en Exchange-server med riktig versjon, tilstrekkelig lagringsplass på postboksserveren og en konsistent database.

PowerControls er et bedre valg i disse tilfellene:

- **Ingen passende Exchange lenger:** Databasen kommer fra en utfaset versjon, for eksempel fra en arkivsikkerhetskopi av Exchange 2010, og miljøet kjører nå Exchange Server SE eller Exchange Online.
- **Granulært søk:** Det søkes etter en bestemt e-post på tvers av flere postbokser eller flere sikkerhetskopitidspunkter, med filter på emne, innhold, vedlegg og dato.
- **Eksport i stedet for gjenoppretting:** Resultatene skal leveres som PST eller MSG til jurister, revisjon eller brukeren, ikke tilbake til postboksen.
- **Gjenoppretting til Exchange Online:** EDB-en finnes bare fra tiden med lokal drift, og postboksen er allerede migrert.

PowerControls endrer ikke `.edb` eller de tilhørende loggfilene. Ved første åpning oppretter den bare indeksfiler (`.idx`, `.dat`) i den midlertidige banen.

## Forutsetninger

| Punkt | Krav |
|---|---|
| Versjon | PowerControls 9.6.4 for Exchange Server SE som kilde eller mål |
| Gjenopprettingsmaskin | Windows-klient eller Windows Server med Outlook (Outlook 2016 og nyere kobler kun til via Autodiscover) |
| Lisens | Prøveversjonen kjører i 30 dager. Den åpner kilder og mål, søker, kontrollerer og oppretter rapporter, men kopierer og eksporterer ikke |
| Rettigheter Exchange On-Premises | Full Access på hver målpostboks det gjenopprettes til |
| Rettigheter for postboksopprettelse | AD-rettigheter for å opprette postbokser og Exchange Management Tools i samme versjon og samme CU som målserveren |
| Rettigheter Exchange Online | Appregistrering i Entra ID med `full_access_as_app` (EWS), se avsnittet Exchange Online |
| Lagringsplass | Plass til EDB-kopien pluss midlertidige indeksfiler i størrelsesorden av loggfilene |

Den komplette listen over støttede operativsystemer, Outlook-versjoner og Exchange-versjoner finnes i Readme-filen i installasjonspakken.

### Kontroller versjonen før åpning

Kontroller under **Help > About** hvilken PowerControls-versjon som er installert, og sammenlign den med builden til Exchange-serverne databasen kommer fra:

```powershell
Get-ExchangeServer | Format-Table Name, AdminDisplayVersion -AutoSize
```

| Build | Versjon | PowerControls |
|---|---|---|
| `15.2.1544` og lavere | Exchange 2019 CU14 og eldre | fra 9.2 |
| `15.2.1748` | Exchange 2019 CU15 (februar 2025) | nyere enn 9.6.2 |
| `15.2.2562` og høyere | Exchange Server SE | 9.6.4 |

Hvis PowerControls viser mappestrukturen etter åpning, men ingen elementer i noen mappe, er en for gammel PowerControls-versjon den første årsaken du bør utelukke.

### Installer oppdatering

PowerControls har ingen innebygd oppdateringsfunksjon. En ny versjon installeres over den eksisterende:

1. Be om installasjonspakken fra Ontrack-supporten med lisensnummeret fra **Help > About > License Info**. Alternativt mottas den på e-post via prøveversjonsskjemaet på Ontrack-nettstedet. Prøve- og fullversjon er samme pakke; lisensfilen utgjør forskjellen.
2. Lukk åpne kilder og mål med **Close Store**, avslutt PowerControls og ta sikkerhetskopi av lisensfilen.
3. Kjør oppsettet som administrator.
4. Kontroller versjon og lisens under **Help > About**. Hvis PowerControls kjører som Free Trial etterpå, legger du inn lisensfilen på nytt.
5. Slett de gamle `.idx`- og `.dat`-filene i den midlertidige banen slik at den nye versjonen bygger indeksen på nytt.

Hvis du bruker Ontrack Administrative Server (OAS) for rettighetsadministrasjon eller revisjon, må OAS først oppdateres til 9.6.3 før oppdatering til 9.6.4.

## Klargjør databasefiler

Først må databasefilene foreligge som filer. Ved en image- eller VSS-sikkerhetskopi (Veeam, Rubrik, Windows Server Backup, Datto) gjenoppretter du filene via filnivågjenoppretting til en arbeidskatalog eller monterer øyeblikksbildet som et volum på gjenopprettingsmaskinen. Et montert øyeblikksbilde er vanligvis skrivebeskyttet. Det er tilstrekkelig, fordi PowerControls ikke endrer EDB-en eller loggene; den midlertidige banen må da ligge på en skrivbar stasjon. Ved klassiske tape- og agentbaserte sikkerhetskopier (Backup Exec, NetBackup, Commvault, Data Protector, NetWorker, IBM TSM, Arcserve) trekker den separat lisensierte Ontrack ExtractWizard ut EDB-en direkte fra sikkerhetskopisettet.

Legg filene slik:

```text
D:\Restore\DB01\DB01.edb
D:\Restore\DB01\Logs\E00.chk
D:\Restore\DB01\Logs\E00*.log
D:\Restore\Temp\
```

- `.edb` i én katalog, `.log` og `.chk` i en annen katalog. De to katalogene kan være ulike.
- Loggfilene er ikke obligatoriske, men uten dem mangler transaksjoner som ennå ikke var skrevet til EDB-en på tidspunktet for sikkerhetskopien. Avhengig av databasens tilstand rapporterer PowerControls da korrupsjonsfeil.
- Legg den midlertidige banen på et volum med tilstrekkelig ledig plass, ikke på systemstasjonen. Fra Exchange 2007 er hver loggfil 1 MB; 3000 logger krever dermed rundt 3 GB i den midlertidige banen.

Hvis databasen kommer fra en DAG, inneholder loggkatalogen flere underkataloger i tillegg til de gjeldende loggene. For PowerControls er det kun hovedkatalogen med `E00.chk` og `E00*.log`-filene som teller:

| Innhold | Betydning | For PowerControls |
|---|---|---|
| `E00.chk`, `E00*.log` i hovedkatalogen | Gjeldende kontrollpunkt- og loggfiler | Velg denne katalogen |
| `*.jrs` i hovedkatalogen | Reservelogger fra databaseprogrammet | Trengs ikke, men forstyrrer ikke |
| `IgnoredLogs` | Logger fra en passiv kopi forkastet av replikeringstjenesten | Ikke velg |
| `<Zeitstempel>E00OutOfDate` | Gamle logger etter reseed eller en avvikende loggstrøm | Ikke velg |
| `incseedInspect` | Arbeidskatalog for inkrementell reseed | Ikke velg |

En telling etter filendelse viser om hovedkatalogen inneholder de forventede filene:

```powershell
Get-ChildItem "D:\Restore\DB01\Logs" -File |
  Group-Object Extension | Select-Object Name, Count
```

Du kan på forhånd kontrollere databasens tilstand med `eseutil`. `eseutil.exe` ligger i `Bin`-katalogen i hver Exchange-installasjon:

```powershell
eseutil /mh "D:\Restore\DB01\DB01.edb"
```

<details class="options-details">
<summary>Alternativer forklart</summary>

| Alternativ | Virkning |
|---|---|
| `/m` | Fil-dumpmodus: Leser metadata fra filen uten å endre den |
| `h` | Viser databasehodet, inkludert `State` og `Log Required` |
| `"D:\…\DB01.edb"` | Bane til databasefilen |

</details>

`State: Clean Shutdown` betyr at databasen er konsistent uten loggfiler. Ved `Dirty Shutdown` viser `Log Required` området med loggfiler som fortsatt må spilles inn. Disse loggene skal da ligge i loggkatalogen. PowerControls spiller dem inn selv ved åpning. Det er ikke nødvendig å kjøre `eseutil /r` eller `eseutil /p` på databasen. Kjør aldri `eseutil /p` på den eneste kopien: Hard Repair fjerner skadede sider permanent.

## Åpne EDB som kilde

Ved oppstart åpner PowerControls Data Wizard. Du kan alternativt starte den via **File > Use Wizard** eller åpne kilden direkte via **File > Open Source**.

1. På siden **Source Selection**, velg **EDB File (\*.edb)** under **Select Source**.
2. Velg databasefilen under **EDB Path (\*.edb)**.
3. Angi loggkatalogen under **Log File Path (\*.log, \*.pat, \*.chk)**. PowerControls setter dette feltet automatisk til EDB-katalogen etter at EDB-en er valgt, selv om loggene ligger et annet sted. Fyll derfor ut feltet først etter EDB-en, og kontroller det før **Next**. Dialogen **Browse For Folder** viser kun kataloger, ingen `.chk`- eller `.log`-filer; velg katalogen de ligger i. Du kan også lime inn banen direkte i feltet.
4. Angi den forberedte temp-katalogen under **Temporary File Path (\*.idx, \*.dat, \*.lkp)**.
5. Begrens eventuelt visningen under **Mailbox Criteria** til bestemte postbokser. For databaser med mange postbokser gir dette raskere videre arbeid.
6. Velg **Next**.

På siden **Now Processing Data File** behandler PowerControls databasen i tre trinn:

1. Forhåndsskanning av loggfilene (integritetskontroll)
2. Innspilling av loggfilene
3. Hashing av EDB-en (oppbygging av mappehierarkiet)

Hvis meldingen **No log files found** vises, inneholder feltet **Log File Path** vanligvis fortsatt EDB-katalogen. Avbryt i så fall med **Cancel** og korriger banen. Med **OK** åpner PowerControls databasen uten logger; for en database i tilstanden `Dirty Shutdown` mangler da de siste transaksjonene før sikkerhetskopien. For `Clean Shutdown` er **OK** uproblematisk.

Hvis loggfiler er skadet eller mangler, tilbyr PowerControls også å fortsette uten logger. Det kan brukes til en første gjennomgang. For en fullstendig gjenoppretting er det bedre å hente de manglende loggene fra sikkerhetskopien. Neste gang samme EDB åpnes, bruker PowerControls de allerede opprettede indeksfilene, og prosessen går da betydelig raskere.

## Koble til mål

Etter kilden spør veiviseren etter målet på siden **Target Selection**. Senere legger du til mål via **File > Open\Create Target**. Kilde- og målområdet kan inneholde flere databaser, PST-filer og postbokser samtidig.

| Mål | Bruk |
|---|---|
| **Outlook Data File (\*.pst)** | Eksport for brukere, revisjon eller import til Exchange Online |
| **Single Mailbox (on-premise)** | Gjenoppretting til én enkelt postboks i Exchange On-Premises |
| **All Mailboxes (on-premise)** | Gjenoppretting av flere eller alle postbokser i en organisasjon, eventuelt med postboksopprettelse |
| **Specified Mailboxes (on-premise)** | Som over, filtrert etter Hosted Organization eller Address Book Policy |
| **Single Mailbox (Office 365)** | Gjenoppretting til en Exchange Online-postboks via EWS med Modern Authentication |

### Exchange On-Premises

For **Single Mailbox (on-premise)** angir du den fullstendige e-postadressen til målpostboksen og lar **Connect using Autodiscover** være aktivert. Fra Exchange 2013 er direkte RPC-tilgang ikke lenger mulig: PowerControls kobler til via Outlook Anywhere eller MAPI over HTTP med innstillingene fra Autodiscover. Hvis gjenopprettingsmaskinen ikke er medlem av domenet, ber PowerControls om brukernavn, passord og domene for en konto med full tilgang til målpostboksen.

For **All Mailboxes (on-premise)** angir du en Domain Controller og en valgfri Exchange-server fra versjon 2013, eller lar servernavnet stå tomt. PowerControls åpner alle postbokser som finnes i AD på den angitte DC-en og som er tilgjengelige for den innloggede kontoen.

Gjenopprettingskontoen trenger Full Access til hver målpostboks. For en tidsbegrenset gjenoppretting kan du tildele tillatelsen målrettet og fjerne den igjen etterpå:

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
<summary>Alternativer forklart</summary>

| Alternativ | Virkning |
|---|---|
| `-Identity` | Målpostboks som det gjenopprettes til |
| `-User` | Kontoen PowerControls kjører under |
| `-AccessRights FullAccess` | Full tilgang til postboksen, kreves av PowerControls for kopieringsoperasjoner |
| `-AutoMapping $false` | Hindrer Outlook i å koble postboksen automatisk til gjenopprettingskontoen |

</details>

Etter gjenopprettingen fjerner du tillatelsen med `Remove-MailboxPermission` og de samme verdiene for `Identity`, `User` og `AccessRights`.

### Exchange Online

For **Single Mailbox (Office 365)** kobler PowerControls til via Exchange Web Services (EWS) med OAuth. Dette krever en appregistrering i Entra ID:

1. Opprett en ny registrering under **App registrations** i Entra Admin Center, for eksempel `PowerControls-Restore`.
2. Legg til plattformen **Mobile and desktop applications** med omdirigerings-URI-en `https://login.microsoftonline.com/common/oauth2/nativeclient` under **Authentication**.
3. Legg til Application Permission **Office 365 Exchange Online > full_access_as_app** under **API permissions**, og gi Admin Consent.
4. Opprett en Client Secret med kort levetid under **Certificates & secrets**.
5. Angi **Application (client) ID**, **Directory (tenant) ID** og verdien for hemmeligheten i PowerControls under **Client ID**, **Tenant ID** og **Client Secret**.

`full_access_as_app` gir appen tilgang til alle postbokser i tenant-en. Begrens tilgangen med en Application Access Policy til en e-postaktivert sikkerhetsgruppe som kun inneholder målpostboksene:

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
<summary>Alternativer forklart</summary>

| Alternativ | Virkning |
|---|---|
| `-AppId` | Application (client) ID for appregistreringen |
| `-PolicyScopeGroupId` | E-postaktivert sikkerhetsgruppe med tillatte målpostbokser |
| `-AccessRight RestrictAccess` | Appen kan bare få tilgang til postbokser i denne gruppen |
| `-Description` | Fritekst for dokumentasjon |

</details>

Kontroller med `Test-ApplicationAccessPolicy -AppId "<Application-ID>" -Identity "anna.muster@example.com"` om policyen fungerer. Når gjenopprettingen er fullført, slett Client Secret eller hele appregistreringen.

#### Vær oppmerksom på avvikling av EWS i Exchange Online

Microsoft avvikler EWS i Exchange Online trinnvis. Fra 10. oktober 2026 gjelder følgende i tenanter med `EWSEnabled = True`: Bare apper hvis app-ID finnes i `EwsAllowedAppIDs` kan bruke EWS. Hvis app-ID-en til PowerControls mangler i denne listen, mislykkes tilkoblingen til Office 365-målet. Endringen trer først i kraft etter opptil 24 timer.

Listen kan ikke utvides inkrementelt. `Set-OrganizationConfig` overskriver hele verdien. Les derfor først ut den eksisterende listen og skriv den tilbake med tillegget:

```powershell
$aktuell = Get-OrganizationConfig -RetrieveEwsOperationAccessPolicy |
  Select-Object -ExpandProperty EwsAllowedAppIDs
$neu = "<Application-ID>"
$liste = @($aktuell, $neu) | Where-Object { $_ }
Set-OrganizationConfig -EwsAllowedAppIDs ($liste -join ",")
```

<details class="options-details">
<summary>Alternativer forklart</summary>

| Alternativ | Virkning |
|---|---|
| `-RetrieveEwsOperationAccessPolicy` | Leser EWS-tilgangsinnstillingene, inkludert `EwsAllowedAppIDs` |
| `-ExpandProperty EwsAllowedAppIDs` | Returnerer den eksisterende listen som verdi i stedet for objekt |
| `Where-Object { $_ }` | Fjerner en tom oppføring hvis det ennå ikke finnes en liste |
| `-EwsAllowedAppIDs` | Angir den komplette, kommadelte listen over tillatte app-ID-er |

</details>

Ifølge Message Center MC1485116 skal avviklingen være fullført innen begynnelsen av juli 2027. Etter det er direkte gjenoppretting til Exchange Online via EWS ikke lenger mulig, med mindre Ontrack innen da leverer en Graph-basert tilkobling. Alternativet er fortsatt PST: Eksporter til en PST i PowerControls og importer PST-en til postboksen via Purview-import eller Outlook.

## Søk etter elementer

For enkeltmeldinger er søk raskere enn å bla gjennom mapper. Marker databasen, en postboks eller en mappe i kildeområdet, og åpne søket via **Search** i verktøylinjen. Vinduet **Find in Source** tilbyr:

- **Search for words** og **Exclude words** for søkebegreper og utelukkelser
- **Search In** med **Message Subject**, **Message Body**, **Attachment File Name(s)** og **Attachment Text**
- Datofilter på **Received**, **Sent** eller **Due** med **After** og **Before**

Du kan kopiere funne elementer direkte fra resultatlisten. Under **Edit > Preferences > General** undertrykker **Check for duplicate messages during search** dupliserte treff fra flere kilder. Alternativet gjør søket langsommere.

## Gjenopprett

Selve gjenopprettingen er kopier og lim inn fra kilde- til målområdet. Valget mellom **Paste** og **Paste Special** er avgjørende:

| Kopiert | Lim inn med | Resultat |
|---|---|---|
| Enkeltmeldinger | **Paste** (`Ctrl+V`) | Meldinger settes inn uten undermapper i den markerte målmappen |
| Enkeltmeldinger | **Paste Special** (`Ctrl+Y`) | Den opprinnelige mappestrukturen gjenskapes i målet |
| Mapper, postboks, hel EDB | **Paste** eller dra og slipp | Mappestrukturen beholdes alltid |

For treff fra **Find in Source** skal du alltid bruke **Paste Special**: Resultatene kommer som regel fra forskjellige mapper, og uten Paste Special går tilordningen tapt.

Typiske scenarioer:

- **Hent tilbake en slettet brukermappe:** Kopier mappen i kildeområdet, og lim den inn i målområdet på postboksen eller i en undermappe som `Restore 2026-11-27`.
- **Gjenopprett en hel postboks:** Kopier postboksen i kildeområdet og lim den inn på målpostboksen. PowerControls oppretter en mappe med postboksnavnet hvis den ikke finnes.
- **Skriv tilbake hele databasen:** Dra EDB-en til Exchange-rotnoden i målet. PowerControls tilordner postboksene etter navn. Med **Allow mailbox creation during copy** under **Edit > Preferences > Target Options** oppretter den manglende postbokser; uten dette alternativet hopper den over dem.

En egen gjenopprettingsmappe i målpostboksen anbefales: Brukeren ser tydelig hvilke elementer som kommer fra sikkerhetskopien, og duplikater i innboksen unngås. Hvis mappen `Recoverable Items` kopieres, gir PowerControls den nytt navn med datoen, for eksempel `Recoverable Items (27.11.2026)`.

Etter hver kopiering åpnes vinduet **Copy Progress** med antall elementer, feil og postboksene som kunne kobles til eller der tilkoblingen mislyktes. Ved gjenoppretting til server-rotnoden behandler PowerControls én postboks om gangen. Kun dette vinduet viser om alle postbokser ble overført. Lagre rapporten med **Save** for dokumentasjon.

Med **Check for duplicate messages during copy and export** i de generelle innstillingene hopper PowerControls over meldinger som allerede finnes i målmappen. Dette er nyttig ved gjentatte gjenopprettinger til samme mappe, men gjør kopieringen langsommere.

## Eksporter til PST

For overlevering utenfor Exchange er eksport riktig funksjon. Høyreklikk på postboks eller mappe, og velg **Export**. I vinduet **Export Mailbox** eller **Export Folder** velger du PST, MSG eller TXT under **Format**, eventuelt med **Export Subfolders**.

- Aktiver alternativet **Create Unicode PSTs** under **Edit > Preferences > Target Options**. Eldre PST-er i ANSI-format er begrenset til 2 GB.
- **Limit maximum PST file size** deler store eksporter automatisk i flere filer (`_001.pst`, `_002.pst` og så videre). Dette er nyttig ved senere import til Exchange Online.
- For ANSI-PST-er oppretter PowerControls automatisk påfølgende mapper som `Inbox (1)` fra 16 383 elementer per mappe.

Hvis Outlook ved åpning av den eksporterte PST-en melder «File access is denied», mangler Outlook skrivetilgang til filen. Outlook trenger den også for ren lesing. Vanlige årsaker:

- **PST-en er fortsatt åpen i PowerControls.** PowerControls holder mål-PST-er åpne via MAPI til de lukkes med **Close Store** eller programmet avsluttes.
- **PowerControls kjørte under en annen konto.** Filen tilhører da denne kontoen. Kontroller med `icacls` og gi Outlook-brukeren endringsrettigheter.
- **Skrivebeskyttelsesattributt.** Fjern det med `attrib -R <Datei>`.

```powershell
icacls "D:\Restore\anna.pst"
icacls "D:\Restore" /grant "EXAMPLE\anna.muster:(OI)(CI)M" /T
```

<details class="options-details">
<summary>Alternativer forklart</summary>

| Alternativ | Virkning |
|---|---|
| `icacls <Datei>` | Viser filens tillatelser |
| `/grant "<Konto>:…"` | Gir kontoen ytterligere rettigheter |
| `(OI)(CI)` | Arv til filer (Object Inherit) og underkataloger (Container Inherit) |
| `M` | Endre (Modify): lese, skrive, slette |
| `/T` | Gjelder alle eksisterende filer og underkataloger |

</details>

Hvis målet uansett er en postboks, slipper du omveien via PST: Kopier mapper direkte fra kilden til målpostboksen, som beskrevet i avsnittet Gjenopprett.

## Kommandolinje

Gjentakende eller store eksporter kan utføres via kommandolinjen. Eksemplet nedenfor kopierer innboksen i en postboks inkludert undermapper til en PST og skriver en rapport:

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
<summary>Alternativer forklart</summary>

| Alternativ | Virkning |
|---|---|
| `-copy` | Kopieringsoperasjon (alternativer: `-export`, `-list`, `-integ`) |
| `-r` | Inkluder undermapper |
| `-o D:\Restore\report.txt` | Rapportfil; hvis den finnes, legger PowerControls til innhold |
| `D:\Restore\DB01\DB01.edb` | Kildedatabase |
| `-l D:\Restore\DB01\Logs` | Katalog for loggfiler |
| `-t D:\Restore\Temp` | Midlertidig bane for indeksfiler |
| `"anna.muster\Inbox"` | Kildebane: postboks (visningsnavn eller UPN) og mappe |
| `D:\Restore\anna.pst` | Mål: PST-fil eller `Server;Postfach` |
| `$ROOT` | Målmappe: roten av målet |

</details>

Med `-d:received -a:<mm/dd/yyyy> -b:<mm/dd/yyyy>` begrenser du operasjonen til et tidsrom, og med `-list` kan du på forhånd vise databasens postbokser. Fullstendig syntaks vises av `powercontrols -h`.

## Etter gjenopprettingen

- Arkiver rapporten fra **Copy Progress** eller kommandolinjen.
- Fjern Full Access-tillatelser og Application Access Policy, og slett Client Secret.
- Slett midlertidige indeksfiler og EDB-arbeidskopien. Kopien inneholder alle e-poster fra alle postbokser i databasen.
- For Exchange Online, fjern app-ID-en fra `EwsAllowedAppIDs` igjen hvis PowerControls ikke brukes regelmessig.

## Kilder

1.  [Ontrack PowerControls for Exchange User Guide (PDF)](https://download.ontrack.com/downloads/OPCEX_Manual.pdf): Håndbok med Data Wizard, måltyper, regler for kopier og lim inn, PST-grenser, kommandolinje og EWS-konfigurasjon for Office 365.

2.  [Ontrack: PowerControls Current Version](https://ontrack.com/en-us/powercontrols/versions): Gjeldende versjon med tilgang til installasjonspakken via prøveversjonsskjemaet.

3.  [Ontrack ExtractWizard Readme (PDF)](https://download.ontrack.com/downloads/OPCEW_Readme.pdf): Støttede sikkerhetskopiformater og oppdateringsrekkefølge med Ontrack Administrative Server.

4.  [Ontrack: PowerControls Version Documentation](https://www.ontrack.com/en-us/blog/powercontrols-version): Versjonshistorikk; 9.6.4 fra 9. oktober 2025 med Exchange Server SE, Outlook 2024 og Windows Server 2025.

5.  [Ontrack: PowerControls for Exchange](https://www.ontrack.com/en-us/powercontrols/exchange): Produktside med støttede sikkerhetskopiformater for ExtractWizard og PowerPacks.

6.  [Microsoft Learn: Recovery databases in Exchange Server](https://learn.microsoft.com/en-us/exchange/high-availability/disaster-recovery/recovery-databases): Microsofts egen metode med Recovery Database og `New-MailboxRestoreRequest`.

7.  [Microsoft Learn: Eseutil (Technical Reference)](https://learn.microsoft.com/en-us/previous-versions/tn-archive/bb123872(v=exchg.65)): Arkivert referanse til `eseutil /mh`, `/r` og `/p`; bryterne gjelder uendret for gjeldende versjoner.

8.  [Microsoft Learn: Limiting application permissions to specific Exchange Online mailboxes](https://learn.microsoft.com/en-us/graph/auth-limit-mailbox-access): Application Access Policy for Graph og EWS.

9.  [Exchange Team Blog: Introducing EWSAllowedAppIDs](https://techcommunity.microsoft.com/blog/exchange/introducing-ewsallowedappids-preparing-final-phase-ews-retirement/4529471): Tillatelsesliste for EWS-apper, syntaks for å legge til eksisterende oppføringer.

10.  [MC1485116: EWS enforcement update for EWSAllowedAppIDs](https://mc.merill.net/message/MC1485116): Krav om tillatelseslisten fra 10. oktober 2026 og tidsplan frem til juli 2027.
