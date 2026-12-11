---
title: "Exchange Server SE CU1 från december 2026: Ny produktnyckel och säkerhetsuppdatering krävs"
navTitle: "Exchange SE CU1"
description: "Exchange Server SE CU1 och säkerhetsuppdateringen KB5133456 släpptes den 10 december 2026. CU1 inför bland annat en ny produktnyckel; därefter måste SU installeras, vilket åtgärdar 13 sårbarheter som anges i Security Update Guide."
date: "2026-12-10"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "8 min. lästid"
themen:
  - exchange-updates
  - exchange-onprem-hybrid
  - sicherheitsluecken
produkte:
  - "exchange-updates"
protokolle:
  - "releases"
  - "powershell"
  - "haertung"
slug: "exchange-server-se-cu1-fran-december-2026-ny-produktnyckel-och-sakerhetsuppdatering-kravs"
translationId: article-08b353519fc8cb25
translationOf: exchange-se-cu1-dezember-2026
url: https://rafaelpfister.ch/sv/blog/exchange-server-se-cu1-fran-december-2026-ny-produktnyckel-och-sakerhetsuppdatering-kravs
translationSourceHash: 2849aa1bae1a84493018d14e2b46df96b8195ac5bcb90fedee01e7b2101c9d5b
translationModel: gpt-5.6-terra
translatedAt: 2026-12-11T03:21:06.313Z
translationReview: automatic
---

# Exchange Server SE CU1 från december 2026: Ny produktnyckel och säkerhetsuppdatering krävs

Microsoft släppte den 10 december 2026 Cumulative Update 1 (CU1) för Exchange Server SE samt säkerhetsuppdateringen KB5133456. Security Update Guide anger 13 åtgärdade sårbarheter för versionen; ingen av dem var offentligt känd i förväg eller utnyttjas aktivt. Det särskilda med denna utgåva är att CU1 i sig inte skyddar mot dessa sårbarheter – efter CU1-uppgraderingen krävs dessutom säkerhetsuppdateringen.

## Vilka Exchange-versioner uppdateringen är tillgänglig för

Den 10 december 2026 finns följande versioner för Exchange Server SE tillgängliga:

- **Exchange Server SE, Exchange Server SE CU1 Dec26SU**: KB5133456, version 15.02.2956.6 (15.02.2956.006).
- **Exchange Server SE, Exchange Server SE CU1**: KB5086984, version 15.02.2956.4 (15.02.2956.004).

Du kan jämföra din egen version med översikten över [Exchange-versionnummer](/tools/exchange-builds).

Exchange Server 2016 och Exchange Server 2019 får inte längre några uppdateringar, och Period-2-ESU-programmet har avslutats. Microsoft bedömer båda versionerna som permanent sårbara och rekommenderar Exchange Server SE för lokala installationer.

## Översikt över sårbarheterna

| CVE | Typ | CVSS |
| --- | --- | --- |
| CVE-2026-118155 | Rättighetshöjning | 8.8 |
| CVE-2026-118158 | Fjärrkörning av kod | 9.8 |
| CVE-2026-132569 | Fjärrkörning av kod | 8.1 |
| CVE-2026-132570 | Rättighetshöjning | 6.5 |
| CVE-2026-132571 | Informationsläckage | 5.9 |
| CVE-2026-132572 | Fjärrkörning av kod | 8.1 |
| CVE-2026-132573 | Förfalskning | 9.3 |
| CVE-2026-132575 | Fjärrkörning av kod | 9.8 |
| CVE-2026-132576 | Rättighetshöjning | 6.5 |
| CVE-2026-132577 | Överbelastningsattack | 7.5 |
| CVE-2026-132578 | Förfalskning | 7.4 |
| CVE-2026-139917 | Rättighetshöjning | 7.4 |
| CVE-2026-139921 | Rättighetshöjning | 5.4 |

[CVE-2026-118158](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) och [CVE-2026-132575](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) är kritiska sårbarheter för fjärrkörning av kod med CVSS 9.8. Microsoft anger för båda ett use-after-free-fel (CWE-416), genom vilket en oautentiserad angripare kan köra kod via nätverket.

För [CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569) bedömer Microsoft att utnyttjande är mer sannolikt i den aktuella programvaruversionen. Sårbarheten har CVSS 8.1 och beror på en heap-baserad buffer overflow (CWE-122). Enligt FAQ kan en oautentiserad angripare skicka en manipulerad e-postbilaga till en berörd server och köra kod på servern utan användarinteraktion.

[CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) är en sårbarhet för rättighetshöjning med CVSS 8.8. Microsoft beskriver en felaktig auktorisering (CWE-863), genom vilken en autentiserad angripare kan höja sina behörigheter via nätverket. För samtliga 13 CVE:er rapporterar Microsoft varken offentliggörande eller aktivt utnyttjande.

## Installera CU1 och säkerhetsuppdateringen i rätt ordning

CU1 innehåller korrigeringar för icke säkerhetsrelaterade problem och nya funktioner. Microsoft nämner bland annat korrigeringar för felaktiga eDiscovery-sökresultat, dekryptering av IRM-meddelanden efter aktivering av UseMSIPC, certifikatkonfigurationen för POP och IMAP efter en uppgradering samt ett Active Directory-replikeringsfel vid Exchange SE PrepareSchema på en Windows Server 2025-schema-master.

Med CU1 ändras även förutsättningarna och licensieringen. CU1 kräver .NET Framework, Visual C++ 14 Redistributable och IIS URL Rewrite; UCMA samt Visual C++ Redistributables 2012 och 2013 behövs inte längre. Vid uppgradering från Exchange Server 2019 eller Exchange SE RTM till CU1 krävs i regel en ny produktnyckel för Exchange SE. Microsoft nämner ett undantag för servrar som endast används för hybridhantering. Vid en nyinstallation för hybridhantering kan 180-dagars utvärderingsläget väljas under Setup och därefter kan Hybrid Configuration Wizard köras.

Security Update Guide besvarar skyddsfrågan uttryckligen: CU1 utan december-SU skyddar inte mot de angivna sårbarheterna. Installera därför KB5133456 efter KB5086984. SU åtgärdar dessutom ett problem med felaktig ledig/upptagen-information från Microsoft Graph i en Exchange SE-hybridmiljö.

CU1 har stöd för TLS 1.3 för SMTP. Inkommande SMTP är aktiverat som standard; ytterligare konfiguration krävs för utgående SMTP och Edge Transport. ECC-certifikat är aktiverade som standard från och med CU1. Microsoft anger fortfarande RSA-certifikat som ett krav för Federation Trust, Exchange OAuth-certifikatet och vid konfigurerad AD FS-anspråksbaserad autentisering.

## Kända problem

KB-artiklarna för CU1 och SU innehåller, per den 10 december 2026, inget avsnitt om kända problem. Exchange-teamets tillkännagivande från den 8 december behandlar endast SU för Exchange SE RTM; något separat primärt tillkännagivande för CU1 och KB5133456 hade inte dokumenterats vid denna tidpunkt.

Den öppna OWA-sårbarheten CVE-2026-145693 påverkas inte av det nya SU. Den permanenta korrigeringen ska komma i en framtida Exchange SE-uppdatering. Mitigation M2.1.0 är därför fortfarande nödvändig, enligt beskrivningen i [artikeln om säkerhetsuppdateringarna från december](/blog/exchange-security-updates-dezember-2026). Servrar med mitigation för CVE-2026-42897 är redan skyddade mot CVE-2026-145693. Skyddet gäller inte för OWA-åtkomst med Internet Explorer eller Microsoft Edge i Internet Explorer-läge. M2.1.0 måste visas under `MitigationsApplied` och får inte visas under `MitigationsBlocked`.

## Installation och efterarbete

Kontrollera före och efter installationen med [Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker) uppdateringsstatusen och ytterligare nödvändiga åtgärder. Microsoft rekommenderar att starta om servern innan en uppdatering installeras. Installera CU1 om servern ännu inte har denna version, och installera sedan KB5133456. Starta om servern efter att Setup har slutförts och kontrollera att alla Exchange-tjänster har startats. Enligt Microsoft tyder inaktiverade tjänster på en avbruten installation. Vid fel under eller efter installationen hänvisar Microsoft till [SetupAssist-skriptet](https://aka.ms/ExSetupAssist).

Enligt Microsoft är Exchange Online redan skyddat mot de sårbarheter som åtgärdas med SU. SU måste ändå installeras på Exchange-servrar samt på servrar och arbetsstationer med Exchange Management Tools. Ändra Auth-certifikatet efter en SU-installation och kör Hybrid Configuration Wizard på nytt. Säkerhetsuppdateringar är kumulativa; Microsoft avråder från att avinstallera dem.

## Rekommenderat tillvägagångssätt

Planera CU1-uppgraderingen med den nödvändiga produktnyckeln och de nya förutsättningarna. Installera sedan KB5133456 på alla Exchange SE-servrar och system med Exchange Management Tools, kontrollera version 15.02.2956.6 samt tjänsterna och låt mitigation M2.1.0 vara aktiv. För Exchange Server 2016 och 2019 krävs migrering till Exchange Server SE, eftersom dessa versioner inte längre får säkerhetsuppdateringar.

## Källor

1.  [Cumulative Update 1 for Exchange Server Subscription Edition: December 10, 2026 (KB5086984)](https://support.microsoft.com/help/5086984): CU1, åtgärdade icke säkerhetsrelaterade problem och nedladdningspaket.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition CU1: December 10, 2026 (KB5133456)](https://support.microsoft.com/help/5133456): Säkerhetsuppdatering, CVE-lista, hybridkorrigering och anmärkning om Health Checker.

3.  [December 2026 Security Updates](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec): CVSS, sårbarhetstyper, bedömningar av utnyttjande, CWE och FAQ om de 13 CVE:erna.

4.  [Exchange Server build numbers and release dates](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): Versioner för CU1 och CU1 Dec26SU samt supportstatus för äldre versioner.

5.  [Release notes for Exchange Server Subscription Edition (SE)](https://learn.microsoft.com/en-us/exchange/release-notes): Nya förutsättningar, licensiering, TLS 1.3 och ECC-certifikat i CU1.

6.  [Upgrade to Exchange Server SE CU1 Product Key](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1): Krav på produktnyckel och undantag för hybridhanteringsservrar.

7.  [Released: December 2026 Exchange Server Security Updates](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442): Installationsanvisningar, Health Checker, Exchange Management Tools och väntande korrigering för CVE-2026-145693.

8.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server](https://cert.europa.eu/publications/security-advisories/2026-023/): Fortsatt OWA-mitigation M2.1.0 och begränsning för Internet Explorer-klienter.
