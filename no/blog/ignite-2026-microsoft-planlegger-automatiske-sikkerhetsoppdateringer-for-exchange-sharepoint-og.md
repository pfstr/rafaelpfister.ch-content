---
title: "Ignite 2026: Microsoft planlegger automatiske sikkerhetsoppdateringer for Exchange, SharePoint og Skype for Business lokalt"
navTitle: "Ignite: Sikre lokalt"
description: "I Ignite-økten BRK215 kunngjør Microsoft automatiske sikkerhetsoppdateringer for lokale servere fra desember 2026, en standard konfigurasjonsmodus og Emergency Mitigation Service 2.0 i første kvartal 2027. Artikkelen oppsummerer økten og viser hva Exchange-administratorer kan kontrollere i dag."
date: "2026-12-01"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "7 min. lesetid"
themen:
  - exchange-onprem-hybrid
produkte:
  - "exchange-on-premises"
protokolle:
  - "haertung"
  - "migration"
slug: "ignite-2026-microsoft-planlegger-automatiske-sikkerhetsoppdateringer-for-exchange-sharepoint-og"
translationId: article-d5b203708c04632f
translationOf: ignite-2026-on-prem-absichern
url: https://rafaelpfister.ch/no/blog/ignite-2026-microsoft-planlegger-automatiske-sikkerhetsoppdateringer-for-exchange-sharepoint-og
translationSourceHash: 8d6c752efe035133b4717f52ba06a4766d4f10fa1baaa8f5e9654134f859ade9
translationModel: gpt-5.6-terra
translatedAt: 2026-12-01T13:25:00.623Z
translationReview: automatic
---

# Ignite 2026: Microsoft planlegger automatiske sikkerhetsoppdateringer for Exchange, SharePoint og Skype for Business lokalt

På Microsoft Ignite 2026 forklarte Microsoft i økten BRK215 «Your On-prem estate: Act now. Reduce risk.» hvordan selskapet vil sikre lokale servere for Exchange, SharePoint og Skype for Business mot angrep. Økten fant sted 19. november 2026 og er tilgjengelig som opptak med lysbilder. Matt Swann (VP og Distinguished Engineer, ansvarlig for Application Security, Intrusion Detection og Incident Response for OneDrive og SharePoint) og John Bergin (Director, ansvarlig for Exchange Server og Skype for Business Server) holdt presentasjonen. Tre planlagte nyheter er relevante for administratorer: automatiske sikkerhetsoppdateringer fra desember 2026, en standard konfigurasjonsmodus og Emergency Mitigation Service 2.0, begge annonsert for første kvartal 2027.

## Utgangspunkt: Angrep mot tilgjengelige servere uten oppdateringer

Microsoft nevner tre statlig styrte grupper som angriper lokal infrastruktur:

| Gruppe | Fremgangsmåte ifølge Microsoft |
|---|---|
| Linen Typhoon | Utnytter sårbarheter i SharePoint-servere som er tilgjengelige fra internett, og oppretter varig tilgang. |
| Violet Typhoon | Skanner eksponert webinfrastruktur og installerer webskall etter vellykket utnyttelse. |
| Volt Typhoon | Angriper offentlig tilgjengelige edge-enheter, bruker eksisterende systemverktøy (Living off the Land) og forbereder senere tilgang. |

Det felles målet er ifølge lysbildet privilegert infrastruktur som er tilgjengelig fra internett og mottar sikkerhetsoppdateringer forsinket. Linen Typhoon og Violet Typhoon er gruppene Microsoft observerte i juli 2025 da de utnyttet SharePoint-sårbarhetene (ToolShell).

Som en annen faktor nevner Microsoft bruk av KI på angripersiden. Lysbildene viser til Anthropics rapport om operasjon GTG-1002, der en statsstøttet gruppe brukte KI til rekognosering, søk etter sårbarheter, utnyttelse og aktiviteter etter kompromittering, samt Googles observasjoner av KI-bruk gjennom hele angrepskjeden. I økten forteller foredragsholderne også at Microsoft mottar betydelig flere duplikate rapporter i bug bounty-programmet. Microsoft tolker dette som et tegn på at mange uavhengige forskere finner de samme sårbarhetene med KI-støtte.

Kombinasjonen av tilgjengelighet fra internett, kjente sårbarheter og forsinket patching beskriver Microsoft som den sentrale risikoen. Ifølge lysbildet blir sårbarheter i økende grad utnyttet innen timer etter at oppdateringen er utgitt, fordi angripere analyserer oppdateringene og rekonstruerer feilen som ble rettet.

## Patch-gapet og ansvarsfordelingen

Microsoft deler livssyklusen til en sårbarhet inn i fire faser: oppdagelse, utvikling av oppdateringen, publisering, installasjon. Frem til publisering er risikoen først og fremst at angripere selv finner sårbarheten. Fra publisering øker risikoen for utnyttelse, helt til oppdateringen er installert på alle servere.

| Ansvar | Oppgave |
|---|---|
| Microsoft | Analysere sårbarheten, utvikle en retting, teste, publisere; ved høy risiko raskere enn i den ordinære syklusen |
| Kunde | Installere rettingen på alle egne servere; frem til da bruke tilgjengelige avbøtende tiltak |

I økten nevner foredragsholderne tre gap de oftest ser i kundemiljøer:

1.  **Versjoner som ikke lenger støttes**: Standardstøtte og sikkerhetsoppdateringer er avsluttet. Ifølge foredragsholderne finner Microsoft fortsatt delvis Exchange 2007 i produksjon hos kunder. Siden november-SU-en mottar heller ikke Exchange 2016 og 2019 oppdateringer lenger (se [Exchange-sikkerhetsoppdateringer fra november 2026](/blog/exchange-security-updates-november-2026)).
2.  **Manglende oppdateringer**: Kjente sårbarheter forblir åpne fordi oppdateringer ikke installeres eller installeres sent.
3.  **Direkte tilgjengelighet fra internett og svake innstillinger**: Servere uten en reverse proxy med pre-authentication foran seg og med deaktiverte beskyttelsesfunksjoner. Interne servere må i tillegg beskyttes mot lateral movement.

## Hva Microsoft planlegger: Configure, Protect, Patch

Under navnet «On-Premises Baseline Security Mode» samler Microsoft tre arbeidsområder. De gjelder for de støttede versjonene av SharePoint Server, Exchange Server og Skype for Business Server.

| Område | Tilgjengelig i dag | Planlagt |
|---|---|---|
| Configure | Vurdering av konfigurasjonen | Standard konfigurasjonsmodus med sikkerhetsinnstillingene Microsoft anbefaler og registrering av avvik over tid (Configuration Drift) |
| Protect | Midlertidige avbøtende tiltak, for Exchange via Emergency Mitigation Service (EM-Service) | Emergency Mitigation Service 2.0, aktivert som standard og med utvidede kontrollmuligheter |
| Patch | Raskere sikkerhetsutgivelser ved høy risiko, ved behov utenfor den ordinære syklusen (Out of Band) | Automatisk installasjon av sikkerhetsoppdateringer når installasjonen forsinkes |

Lysbildene oppgir følgende tidspunkter:

| Tidspunkt | Nyhet | Produkter |
|---|---|---|
| Desember 2026 | Automatiske sikkerhetsoppdateringer | Tilkoblede («connected») installasjoner av SharePoint Server, Exchange Server og Skype for Business Server |
| Q1 2027 | Standard konfigurasjonsmodus | Støttede lokale arbeidsbelastninger |
| Q1 2027 | Emergency Mitigation Service 2.0 | Exchange Server og Skype for Business Server; SharePoint Server fra januar 2027 |

Microsoft skriver på selve lysbildet at tilgjengelighet og omfang følger opplysningene fra produktteamene. Dette er planlagte funksjoner. Microsoft forklarte ikke detaljert i økten hva «connected» teknisk forutsetter, eller hvordan automatiske oppdateringer kan forenes med vedlikeholdsvinduer og endringsprosesser. For miljøer med faste vedlikeholdsvinduer er dette det viktigste åpne spørsmålet. Artikkelen vil bli oppdatert så snart Microsoft publiserer dokumentasjonen om dette.

Foredragsholderne understreker at Microsoft fortsatt investerer i lokale produkter. Samtidig anbefaler de å migrere arbeidsbelastninger til Microsoft 365 der det er mulig. Som begrunnelse oppgir de at Microsoft kan distribuere avbøtende tiltak raskere i skyen, og at sentral telemetri er tilgjengelig der.

## Hva du kan kontrollere i dag

Microsoft anbefaler en rekkefølge med fire trinn: opprette inventar, migrere det som kan migreres, oppdatere gjenværende servere til støttede versjoner, og aktivere oppdateringer og beskyttelsesfunksjoner.

### Før inventar

For hver server anbefaler Microsoft å registrere følgende: produkt og build, installert oppdateringsnivå, utløp av støtte, rett til sikkerhetsoppdateringer, tilgjengelighet fra internett og ansvarlig person, neste tiltak med dato. Servere som er tilgjengelige fra internett eller har utløpt støtte, prioriteres.

For Exchange gir Exchange Health Checker de fleste av disse opplysningene, blant annet build, manglende oppdateringer, Extended Protection, AMSI og TLS-innstillinger:

```powershell
.\HealthChecker.ps1 -Server EX01
.\HealthChecker.ps1 -BuildHtmlServersReport
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `-Server EX01` | Kontrollerer den angitte Exchange-serveren. Uten angivelse kontrollerer skriptet den lokale serveren. |
| `-BuildHtmlServersReport` | Oppretter en HTML-rapport over alle kontrollerte servere fra XML-resultatene fra tidligere kjøringer. |

</details>

For SharePoint viser Microsoft til SharePoint Health Analyzer.

### Kontroller Emergency Mitigation Service

EM-Service for Exchange laster ned avbøtende tiltak for kjente sårbarheter fra Microsoft og anvender dem til sikkerhetsoppdateringen er installert. Disse kommandoene i Exchange Management Shell viser om den er aktiv og hvilke avbøtende tiltak som er brukt:

```powershell
Get-OrganizationConfig | Format-List MitigationsEnabled
Get-ExchangeServer |
    Format-Table Name, MitigationsEnabled, MitigationsApplied, MitigationsBlocked
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `MitigationsEnabled` (organisasjon) | Viser om EM-Service er aktivert for hele organisasjonen. |
| `MitigationsEnabled` (server) | Viser om EM-Service er aktivert på den enkelte serveren. |
| `MitigationsApplied` | Viser de avbøtende tiltakene som er anvendt på serveren. |
| `MitigationsBlocked` | Viser de avbøtende tiltakene som er blokkert for serveren. |

</details>

EM-Service krever en utgående forbindelse til Office Config Service (OCS). Hvis serveren drives uten internettilgang, kan den ikke hente avbøtende tiltak.

### Reduser tilgjengeligheten fra internett

Microsoft anbefaler å ikke gjøre OWA og SharePoint direkte tilgjengelige fra internett, men publisere dem via en støttet reverse proxy med pre-authentication. For de enkelte produktene nevner lysbildene følgende herdetiltak:

| Produkt | Tiltak |
|---|---|
| Exchange | Extended Protection, Download Domains, TLS-konfigurasjon |
| SharePoint | Administrasjon med minimale rettigheter, AMSI-integrasjon, TLS og sertifikatvedlikehold |
| Skype for Business | Rollebasert tilgang, TLS og Mutual TLS, sertifikatvedlikehold |

### AMSI og Defender Antivirus

Exchange og SharePoint sender HTTP-forespørsler via AMSI (Antimalware Scan Interface) til den installerte antivirusløsningen. Microsoft anbefaler å verifisere AMSI-kontrollen av Request Body for begge produktene og holde motoren og signaturene for Defender Antivirus oppdatert. Ifølge Microsoft gir avbøtende tiltak og AMSI tid; de erstatter ikke installasjon av sikkerhetsoppdateringer.

### Planlegg migrering

For arbeidsbelastninger som kan migreres, nevner Microsoft Mail Migration Advisor for Exchange og en skanning for SharePoint som første trinn. Berettigede kunder får støtte fra FastTrack til planlegging og gjennomføring. Etter migreringen skal de gamle serverne tas ut av drift og tilhørende tilganger fjernes.

## Vurdering

Det nye er først og fremst de automatiske sikkerhetsoppdateringene. Tidligere lå installasjonen fullt ut hos driftsansvarlig. Hvis Microsoft fremover installerer oppdateringer automatisk så snart en driftsansvarlig venter for lenge, flyttes kontrollen over tidspunktet. Dette er relevant for miljøer med avhengigheter til tredjepartsprodukter (krypteringsgatewayer, arkivløsninger, transportagenter), fordi oppdateringer tidligere gjentatte ganger har hatt bivirkninger. Avklar derfor, så snart dokumentasjonen foreligger, hvordan den automatiske installasjonen kan styres eller utsettes, og hva som klassifiserer en installasjon som «connected».

Uavhengig av dette gjelder anbefalingene fra økten fortsatt, og de forutsetter ingen ny funksjon: bruk bare støttede versjoner, installer sikkerhetsoppdateringer innen få dager, og ikke gjør servere direkte tilgjengelige fra internett.

## Kilder

1.  [Microsoft Ignite 2026, økt BRK215: Your On-prem estate: Act now. Reduce risk.](https://ignite.microsoft.com/en-US/sessions/1787856605632001EFai-1791588269349001CPgM): Øktside med opptak, lysbilder og transkripsjon; grunnlag for tidspunktene og anbefalingene i denne artikkelen.

2.  [Microsoft Learn: Exchange Emergency Mitigation Service](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service): Funksjon, forutsetninger og konfigurasjon av dagens EM-Service.

3.  [Microsoft Learn: Configure Windows Extended Protection in Exchange Server](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-extended-protection): Forutsetninger og konfigurasjon av Extended Protection.

4.  [CSS-Exchange: Exchange Health Checker](https://microsoft.github.io/CSS-Exchange/Diagnostics/HealthChecker/): Dokumentasjon og nedlasting av skriptet, inkludert alle parametere.

5.  [Microsoft Security Blog: Disrupting active exploitation of on-premises SharePoint vulnerabilities](https://www.microsoft.com/en-us/security/blog/2025/07/22/disrupting-active-exploitation-of-on-premises-sharepoint-vulnerabilities/): Analyse fra juli 2025 om Linen Typhoon og Violet Typhoon.

6.  [Anthropic: Disrupting the first reported AI-orchestrated cyber espionage campaign](https://www.anthropic.com/news/disrupting-AI-espionage): Rapport om operasjon GTG-1002, som lysbildene viser til.
