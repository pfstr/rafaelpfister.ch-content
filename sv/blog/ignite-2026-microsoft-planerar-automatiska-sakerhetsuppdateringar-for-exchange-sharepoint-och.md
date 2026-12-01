---
title: "Ignite 2026: Microsoft planerar automatiska säkerhetsuppdateringar för Exchange, SharePoint och Skype for Business lokalt"
navTitle: "Ignite: säkra lokala miljöer"
description: "I Ignite-sessionen BRK215 tillkännager Microsoft automatiska säkerhetsuppdateringar för lokala servrar från december 2026, ett standardkonfigurationsläge och Emergency Mitigation Service 2.0 under första kvartalet 2027. Artikeln sammanfattar sessionen och visar vad Exchange-administratörer kan kontrollera redan i dag."
date: "2026-12-01"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "7 min läsning"
themen:
  - exchange-onprem-hybrid
produkte:
  - "exchange-on-premises"
protokolle:
  - "haertung"
  - "migration"
slug: "ignite-2026-microsoft-planerar-automatiska-sakerhetsuppdateringar-for-exchange-sharepoint-och"
translationId: article-d5b203708c04632f
translationOf: ignite-2026-on-prem-absichern
url: https://rafaelpfister.ch/sv/blog/ignite-2026-microsoft-planerar-automatiska-sakerhetsuppdateringar-for-exchange-sharepoint-och
translationSourceHash: 8d6c752efe035133b4717f52ba06a4766d4f10fa1baaa8f5e9654134f859ade9
translationModel: gpt-5.6-terra
translatedAt: 2026-12-01T13:24:27.168Z
translationReview: automatic
---

# Ignite 2026: Microsoft planerar automatiska säkerhetsuppdateringar för Exchange, SharePoint och Skype for Business lokalt

Under Microsoft Ignite 2026 redogjorde Microsoft i sessionen BRK215 «Your On-prem estate: Act now. Reduce risk.» för hur företaget vill skydda lokala servrar för Exchange, SharePoint och Skype for Business mot attacker. Sessionen hölls den 19 november 2026 och finns tillgänglig som inspelning med bilder. Matt Swann (VP och Distinguished Engineer, ansvarig för Application Security, Intrusion Detection och Incident Response för OneDrive och SharePoint) och John Bergin (Director, ansvarig för Exchange Server och Skype for Business Server) medverkade. Tre planerade nyheter är relevanta för administratörer: automatiska säkerhetsuppdateringar från december 2026, ett standardkonfigurationsläge och Emergency Mitigation Service 2.0, där båda de senare har aviserats för första kvartalet 2027.

## Utgångsläge: attacker mot åtkomliga, ouppdaterade servrar

Microsoft nämner tre statligt styrda grupper som angriper lokal infrastruktur:

| Grupp | Tillvägagångssätt enligt Microsoft |
|---|---|
| Linen Typhoon | Utnyttjar sårbarheter i SharePoint-servrar som är åtkomliga från internet och etablerar varaktig åtkomst. |
| Violet Typhoon | Skannar exponerad webbinfrastruktur och installerar Web Shells efter framgångsrik exploatering. |
| Volt Typhoon | Angriper offentligt åtkomliga edge-enheter, använder befintliga systemverktyg (Living off the Land) och förbereder senare åtkomst. |

Det gemensamma målet är enligt bilden privilegierad infrastruktur som är åtkomlig från internet och får säkerhetsuppdateringar fördröjt. Linen Typhoon och Violet Typhoon är de grupper som Microsoft observerade utnyttja SharePoint-sårbarheterna (ToolShell) i juli 2025.

Som en andra faktor nämner Microsoft användningen av AI på angriparsidan. Bilderna hänvisar till Anthropics rapport om operation GTG-1002, där en statsstödd grupp använde AI för kartläggning, sökning efter sårbarheter, exploatering och aktiviteter efter kompromettering, samt till Googles observationer av AI-användning genom hela attackkedjan. I sessionen berättar talarna också att Microsoft får betydligt fler dubbla rapporter i sitt bug bounty-program. Microsoft tolkar detta som en indikation på att många oberoende forskare hittar samma sårbarheter med AI-stöd.

Kombinationen av åtkomlighet från internet, kända sårbarheter och fördröjd patchning beskriver Microsoft som den centrala risken. Enligt bilden utnyttjas sårbarheter i allt högre grad inom timmar efter att patchen har släppts, eftersom angripare analyserar uppdateringarna och återskapar det åtgärdade felet.

## Patchglappet och ansvarsfördelningen

Microsoft delar in en sårbarhets livscykel i fyra faser: upptäckt, framtagning av patchen, publicering, installation. Fram till publiceringen består risken främst i att angripare själva hittar sårbarheten. Efter publiceringen ökar risken för exploatering tills patchen har installerats på alla servrar.

| Ansvar | Uppgift |
|---|---|
| Microsoft | Analysera sårbarheten, skapa fixen, testa, publicera; vid hög risk snabbare än i den ordinarie cykeln |
| Kund | Installera fixen på alla egna servrar; fram till dess tillämpa tillgängliga mitigeringar |

I sessionen nämner talarna tre glapp som de oftast ser i kundmiljöer:

1.  **Versioner som inte längre stöds**: Standardstöd och säkerhetsuppdateringar har upphört. Enligt talarna stöter Microsoft fortfarande på Exchange 2007 i produktionsdrift i kundmiljöer. Sedan november-SU får även Exchange 2016 och 2019 inga uppdateringar längre (se [Exchange-säkerhetsuppdateringar från november 2026](/blog/exchange-security-updates-november-2026)).
2.  **Saknade uppdateringar**: Kända sårbarheter förblir öppna eftersom uppdateringar inte installeras eller installeras sent.
3.  **Direkt åtkomlighet från internet och svaga inställningar**: Servrar utan en föregående reverse proxy med Pre-Authentication och med inaktiverade skyddsfunktioner. Interna servrar måste dessutom skyddas mot Lateral Movement.

## Vad Microsoft planerar: Configure, Protect, Patch

Under namnet «On-Premises Baseline Security Mode» sammanfattar Microsoft tre arbetsområden. De gäller för de versioner av SharePoint Server, Exchange Server och Skype for Business Server som stöds.

| Område | Tillgängligt i dag | Planerat |
|---|---|---|
| Configure | Bedömning av konfigurationen | Standardkonfigurationsläge med de säkerhetsinställningar som Microsoft rekommenderar och identifiering av avvikelser över tid (Configuration Drift) |
| Protect | Interim-mitigeringar, för Exchange via Emergency Mitigation Service (EM-Service) | Emergency Mitigation Service 2.0, aktiverad som standard och med utökade kontrollmöjligheter |
| Patch | Snabbare säkerhetsutgåvor vid hög risk, vid behov utanför den ordinarie cykeln (Out of Band) | Automatisk installation av säkerhetsuppdateringar när installationen fördröjs |

Bilderna anger följande datum:

| Tidpunkt | Nyhet | Produkter |
|---|---|---|
| December 2026 | Automatiska säkerhetsuppdateringar | Anslutna («connected») installationer av SharePoint Server, Exchange Server och Skype for Business Server |
| Q1 2027 | Standardkonfigurationsläge | Lokala arbetsbelastningar som stöds |
| Q1 2027 | Emergency Mitigation Service 2.0 | Exchange Server och Skype for Business Server; SharePoint Server från januari 2027 |

Microsoft skriver på själva bilden att tillgänglighet och omfattning följer produktteamens information. Det handlar om planerade funktioner. Microsoft förklarade inte i detalj under sessionen vilka tekniska förutsättningar «connected» kräver eller hur de automatiska uppdateringarna kan förenas med underhållsfönster och change-processer. För miljöer med fasta underhållsfönster är detta den viktigaste öppna frågan. Artikeln kompletteras så snart Microsoft publicerar dokumentationen om detta.

Talarna betonar att Microsoft fortsätter att investera i de lokala produkterna. Samtidigt rekommenderar de att migrera arbetsbelastningar till Microsoft 365 där det är möjligt. Som skäl anger de att Microsoft kan distribuera mitigeringar snabbare i molnet och har central telemetri tillgänglig där.

## Vad du kan kontrollera i dag

Microsoft rekommenderar en ordning i fyra steg: skapa en inventering, migrera det som kan migreras, uppdatera återstående servrar till versioner som stöds, aktivera uppdateringar och skyddsfunktioner.

### Upprätthåll en inventering

För varje server rekommenderar Microsoft att följande uppgifter dokumenteras: produkt och build, installerad uppdateringsnivå, slutdatum för support, rätt till säkerhetsuppdateringar, åtkomlighet från internet och ansvarig person, nästa åtgärd med datum. Servrar som är åtkomliga från internet eller vars support har upphört har prioritet.

För Exchange ger Exchange Health Checker de flesta av dessa uppgifter, bland annat build, saknade uppdateringar, Extended Protection, AMSI och TLS-inställningar:

```powershell
.\HealthChecker.ps1 -Server EX01
.\HealthChecker.ps1 -BuildHtmlServersReport
```

<details class="options-details">
<summary>Förklarade alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `-Server EX01` | Kontrollerar den angivna Exchange-servern. Utan angivelse kontrollerar skriptet den lokala servern. |
| `-BuildHtmlServersReport` | Skapar en HTML-rapport över alla kontrollerade servrar från XML-resultaten från tidigare körningar. |

</details>

För SharePoint hänvisar Microsoft till SharePoint Health Analyzer.

### Kontrollera Emergency Mitigation Service

Exchange EM-Service hämtar mitigeringar för kända sårbarheter från Microsoft och tillämpar dem tills säkerhetsuppdateringen har installerats. Dessa kommandon i Exchange Management Shell visar om den är aktiv och vilka mitigeringar som har tillämpats:

```powershell
Get-OrganizationConfig | Format-List MitigationsEnabled
Get-ExchangeServer |
    Format-Table Name, MitigationsEnabled, MitigationsApplied, MitigationsBlocked
```

<details class="options-details">
<summary>Förklarade alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `MitigationsEnabled` (organisation) | Visar om EM-Service är aktiverad för hela organisationen. |
| `MitigationsEnabled` (server) | Visar om EM-Service är aktiverad på den enskilda servern. |
| `MitigationsApplied` | Listar de mitigeringar som tillämpas på servern. |
| `MitigationsBlocked` | Listar de mitigeringar som har blockerats för servern. |

</details>

EM-Service kräver en utgående anslutning till Office Config Service (OCS). Om servern drivs utan internetåtkomst kan den inte hämta mitigeringar.

### Minska åtkomligheten från internet

Microsoft rekommenderar att inte göra OWA och SharePoint direkt åtkomliga från internet, utan att publicera dem via en reverse proxy som stöds med Pre-Authentication. För de enskilda produkterna nämner bilderna följande härdningsåtgärder:

| Produkt | Åtgärder |
|---|---|
| Exchange | Extended Protection, Download Domains, TLS-konfiguration |
| SharePoint | Administration med minsta möjliga behörigheter, AMSI-integration, TLS och certifikathantering |
| Skype for Business | Rollbaserad åtkomst, TLS och Mutual TLS, certifikathantering |

### AMSI och Defender Antivirus

Exchange och SharePoint överlämnar HTTP-begäranden via AMSI (Antimalware Scan Interface) till den installerade antiviruslösningen. Microsoft rekommenderar att verifiera AMSI-granskningen av Request Body för båda produkterna och att hålla motor och signaturer för Defender Antivirus aktuella. Mitigeringar och AMSI ger enligt Microsoft tid; de ersätter inte installationen av säkerhetsuppdateringar.

### Planera migreringen

För arbetsbelastningar som kan migreras nämner Microsoft Mail Migration Advisor för Exchange och en scan för SharePoint som första steg. Berättigade kunder får stöd från FastTrack vid planering och genomförande. Efter migreringen ska de gamla servrarna tas ur drift och tillhörande åtkomster tas bort.

## Bedömning

Det nya är framför allt de automatiska säkerhetsuppdateringarna. Hittills har installationen helt legat hos operatören. Om Microsoft framöver installerar uppdateringar automatiskt när en operatör väntar för länge, förändras kontrollen över tidpunkten. Detta är relevant för miljöer med beroenden till tredjepartsprodukter (krypteringsgatewayer, arkivlösningar, Transport Agents), eftersom uppdateringar tidigare upprepade gånger har haft bieffekter. Klargör därför, så snart dokumentationen finns tillgänglig, hur den automatiska installationen kan styras eller fördröjas och vad som klassificerar en installation som «connected».

Oberoende av detta gäller rekommendationerna från sessionen som inte förutsätter någon ny funktion fortfarande: använd endast versioner som stöds, installera säkerhetsuppdateringar inom några dagar och gör inte servrar direkt åtkomliga från internet.

## Källor

1.  [Microsoft Ignite 2026, Session BRK215: Your On-prem estate: Act now. Reduce risk.](https://ignite.microsoft.com/en-US/sessions/1787856605632001EFai-1791588269349001CPgM): Sessionssida med inspelning, bilder och transkription; grund för datumen och rekommendationerna i denna artikel.

2.  [Microsoft Learn: Exchange Emergency Mitigation Service](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service): Funktion, förutsättningar och konfiguration för dagens EM-Service.

3.  [Microsoft Learn: Configure Windows Extended Protection in Exchange Server](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-extended-protection): Förutsättningar och konfiguration för Extended Protection.

4.  [CSS-Exchange: Exchange Health Checker](https://microsoft.github.io/CSS-Exchange/Diagnostics/HealthChecker/): Dokumentation och nedladdning av skriptet, inklusive alla parametrar.

5.  [Microsoft Security Blog: Disrupting active exploitation of on-premises SharePoint vulnerabilities](https://www.microsoft.com/en-us/security/blog/2025/07/22/disrupting-active-exploitation-of-on-premises-sharepoint-vulnerabilities/): Analys från juli 2025 om Linen Typhoon och Violet Typhoon.

6.  [Anthropic: Disrupting the first reported AI-orchestrated cyber espionage campaign](https://www.anthropic.com/news/disrupting-AI-espionage): Rapport om operation GTG-1002, som bilderna hänvisar till.
