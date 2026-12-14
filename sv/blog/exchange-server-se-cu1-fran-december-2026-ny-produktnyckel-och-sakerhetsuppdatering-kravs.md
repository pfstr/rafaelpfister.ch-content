---
title: "Exchange Server SE CU1 från december 2026: Ny produktnyckel och säkerhetsuppdatering krävs"
navTitle: "Exchange SE CU1"
description: "Exchange Server SE CU1 och säkerhetsuppdateringen KB5133456 släpptes den 10 december 2026. CU1 inför bland annat en ny produktnyckel; därefter måste SU installeras, vilket åtgärdar 13 sårbarheter som anges i Security Update Guide."
date: "2026-12-10"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "10 min lästid"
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
translationSourceHash: 13ff91998db8479dea6ee8f2a8b7e384149e1ca23198861147e0418850c63b7e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-11T10:55:16.710Z
translationReview: automatic
aktualisiert: 2026-12-11
url: https://rafaelpfister.ch/sv/blog/exchange-server-se-cu1-fran-december-2026-ny-produktnyckel-och-sakerhetsuppdatering-kravs
---

# Exchange Server SE CU1 från december 2026: Ny produktnyckel och säkerhetsuppdatering krävs

Microsoft släppte den 10 december 2026 Cumulative Update 1 (CU1) för Exchange Server SE samt säkerhetsuppdateringen KB5133456. Security Update Guide anger 13 åtgärdade sårbarheter för versionen; ingen av dem var offentligt känd i förväg eller utnyttjas aktivt. En särskildhet för denna utgåva är att CU1 i sig inte skyddar mot dessa sårbarheter – efter CU1-uppgraderingen krävs dessutom säkerhetsuppdateringen.

## Vilka Exchange-versioner uppdateringen är tillgänglig för

Den 10 december 2026 finns följande versioner tillgängliga för Exchange Server SE:

- **Exchange Server SE, Exchange Server SE CU1 Dec26SU**: KB5133456, version 15.02.2956.6 (15.02.2956.006).
- **Exchange Server SE, Exchange Server SE CU1**: KB5086984, version 15.02.2956.4 (15.02.2956.004).

Du kan jämföra din egen version med översikten över [Exchange-versionnummer](/tools/exchange-builds).

Exchange Server 2016 och Exchange Server 2019 får inte längre några uppdateringar, och Period 2 ESU-programmet har avslutats. Microsoft klassar båda versionerna som permanent sårbara och rekommenderar Exchange Server SE för lokala installationer.

## Översikt över sårbarheterna

| CVE | Typ | CVSS |
| --- | --- | --- |
| CVE-2026-118155 | Privilege escalation | 8.8 |
| CVE-2026-118158 | Fjärrkörning av kod | 9.8 |
| CVE-2026-132569 | Fjärrkörning av kod | 8.1 |
| CVE-2026-132570 | Privilege escalation | 6.5 |
| CVE-2026-132571 | Informationsläckage | 5.9 |
| CVE-2026-132572 | Fjärrkörning av kod | 8.1 |
| CVE-2026-132573 | Förfalskning | 9.3 |
| CVE-2026-132575 | Fjärrkörning av kod | 9.8 |
| CVE-2026-132576 | Privilege escalation | 6.5 |
| CVE-2026-132577 | Överbelastningsattack | 7.5 |
| CVE-2026-132578 | Förfalskning | 7.4 |
| CVE-2026-139917 | Privilege escalation | 7.4 |
| CVE-2026-139921 | Privilege escalation | 5.4 |

[CVE-2026-118158](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) och [CVE-2026-132575](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) är kritiska sårbarheter för fjärrkörning av kod med CVSS 9.8. Microsoft anger för båda ett use-after-free-fel (CWE-416), genom vilket en oautentiserad angripare kan köra kod över nätverket.

För [CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569) bedömer Microsoft att exploatering är mer sannolik i den aktuella programvaruversionen. Sårbarheten har CVSS 8.1 och bygger på en heap-baserad buffertöverskridning (CWE-122). Enligt FAQ kan en oautentiserad angripare skicka en manipulerad e-postbilaga till en berörd server och köra kod på servern utan användarinteraktion.

[CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) är en sårbarhet för privilege escalation med CVSS 8.8. Microsoft beskriver felaktig auktorisering (CWE-863), genom vilken en autentiserad angripare kan höja sina behörigheter över nätverket. För samtliga 13 CVE:er rapporterar Microsoft varken offentliggörande eller aktiv exploatering.

## Installera CU1 och säkerhetsuppdateringen i rätt ordning

CU1 innehåller korrigeringar för icke-säkerhetsrelaterade problem och nya funktioner. Microsoft nämner bland annat korrigeringar för felaktiga eDiscovery-sökresultat, dekryptering av IRM-meddelanden efter aktivering av UseMSIPC, certifikatkonfigurationen för POP och IMAP efter en uppgradering samt ett Active Directory-replikeringsfel vid Exchange SE PrepareSchema på en Windows Server 2025-schemaägare.

Med CU1 ändras även förutsättningar och licensiering. CU1 kräver .NET Framework, Visual C++ 14 Redistributable och IIS URL Rewrite; UCMA samt Visual C++ Redistributables 2012 och 2013 behövs inte längre. Enligt Exchange-teamets tillkännagivande kan du ta bort de äldre Redistributables efter uppgraderingen, förutsatt att ingen annan programvara på servern använder dem.

### Ny produktnyckel

Exchange SE RTM accepterade fortfarande Exchange 2019-nyckeln. Från och med CU1 krävs en separat produktnyckel för Exchange SE, både vid varje uppgradering på plats från Exchange Server 2019 eller Exchange SE RTM med Standard- eller Enterprise-nyckel och vid varje nyinstallation av CU1. Utan den nya nyckeln körs servern i utvärderingsläge med begränsad funktionalitet. Enligt Microsoft hittar du volymlicensnyckeln i Microsoft 365 Admin Center under **Billing > Your products > View downloads and keys** (tyskt gränssnitt: Abrechnung > Ihre Produkte).

Setup frågar efter nyckeln efter lyckad kontroll av förutsättningarna. Vid en obevakad uppgradering anger du den som parameter:

```powershell
.\Setup.exe /m:Upgrade /IAcceptExchangeServerLicenseTerms_DiagnosticDataON /ProductKey:"<Produktkey>"
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `.\Setup.exe` | Startar Setup från den aktuella katalogen. Microsoft kräver den fullständiga sökvägen eller prefixet `.\`, se [Installation och efterarbete](#installation-und-nachbereitung). |
| `/m:Upgrade` | Uppgraderar den befintliga Exchange-installationen till CU1. |
| `/IAcceptExchangeServerLicenseTerms_DiagnosticDataON` | Accepterar licensvillkoren och aktiverar sändning av diagnostikdata; med `_DiagnosticDataOFF` förblir den avstängd. Den gamla växeln utan tillägg har inte fungerat sedan CU:erna från september 2021. |
| `/ProductKey:"<Produktkey>"` | Anger den nya Exchange SE-nyckeln. Med `0000-0000-0000-0000-0000` fortsätter servern i utvärderingsläge. |

</details>

Enligt Microsoft är bytet engångsvis: när en server har CU1 eller senare behöver du inte ange nyckeln igen vid senare CU:er. Microsoft nämner ett undantag för servrar som endast används för hybridadministration: uppgraderingen på plats kräver ingen ny nyckel, och vid en nyinstallation kan du välja utvärderingsläget på 180 dagar under Setup och därefter köra Hybrid Configuration Wizard.

### Säkerhetsuppdatering efter CU1

Security Update Guide besvarar skyddsfrågan uttryckligen: CU1 utan december-SU skyddar inte mot de nämnda sårbarheterna. Installera därför KB5133456 efter KB5086984. SU åtgärdar dessutom ett problem med felaktig ledig/upptagen-information från Microsoft Graph i en Exchange SE-hybridmiljö.

### TLS 1.3, certifikat och ActiveSync

CU1 stöder TLS 1.3 på Windows Server 2022 och 2025 för alla protokoll, nu även för SMTP; Windows Server 2019 har inte TLS 1.3. Vid en nyinstallation av CU1 på dessa operativsystem är TLS 1.3 aktiverat som standard. En uppgradering till CU1 ändrar enligt Exchange-teamet inte befintliga TLS-inställningar. För SMTP aktiveras endast inkommande TLS 1.3 automatiskt på Mailbox-serverns frontend. För utgående anslutningar ställer du in `FrontendProxyEnabled` på sändningsanslutningen; för Edge Transport-servrar krävs ett registervärde:

```powershell
# Mailbox-server: utgående SMTP via TLS 1.3
Set-SendConnector "Name des Connectors" -FrontendProxyEnabled $true

# Edge Transport-server: SMTP via TLS 1.3
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\ExchangeServer\v15\Diagnostics" -Name "Tls13AdditionalProcesses" -Value "EdgeTransport" -Type String
```

<details class="options-details">
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `-FrontendProxyEnabled $true` | Dirigerar anslutningens utgående e-post via frontendtransporttjänsten, som stöder TLS 1.3. Detta ändrar e-postflödet; kontrollera därför leveransen efteråt. |
| `Tls13AdditionalProcesses` = `EdgeTransport` | Aktiverar dessutom TLS 1.3 för Edge-serverns transportprocess. |

</details>

ECC-certifikat är aktiverade som standard från CU1; registernyckeln som ECC tidigare behövde krävs inte längre. För Federation Trust, Exchange OAuth-certifikatet och vid konfigurerad AD FS-anspråksbaserad autentisering anger Microsoft fortfarande RSA-certifikat som ett krav.

Exchange-teamets tillkännagivande nämner dessutom två mindre nyheter. Giltighetstiden för självsignerade certifikat var tidigare fast inställd på fem år; `New-ExchangeCertificate` får med CU1 parametrarna `-NotBefore` och `-NotAfter`, med vilka du själv anger början och slutet av giltighetstiden. Dessutom kan mycket gamla eller ej stödda Exchange ActiveSync-klienter nu spärras via Setting Override utifrån sin klientversion. Dokumentationen för båda funktionerna var ännu inte tillgänglig den 11 december 2026: Cmdlet-referensen listar ännu inte de två parametrarna och den länkade anvisningen om EAS-spärren går ännu inte att nå. Microsoft påpekar i själva tillkännagivandet att dokumentationen kan vara ofullständig vid releasen.

## Kända problem

KB-artiklarna för CU1 och SU innehåller, per den 10 december 2026, inget avsnitt om kända problem. Exchange-teamets tillkännagivande från den 8 december behandlar endast SU för Exchange SE RTM; ett separat primärt tillkännagivande för CU1 och KB5133456 var vid denna tidpunkt inte dokumenterat.

Den öppna OWA-sårbarheten CVE-2026-145693 påverkas inte av den nya SU:n. Den permanenta korrigeringen ska komma i en framtida Exchange SE-uppdatering. Mitigeringen M2.1.0 är därför fortfarande nödvändig, enligt beskrivningen i [artikeln om säkerhetsuppdateringarna från december](/blog/exchange-security-updates-dezember-2026). Servrar med mitigeringen för CVE-2026-42897 är redan mitigierade för CVE-2026-145693. Skyddet gäller inte OWA-åtkomst med Internet Explorer eller Microsoft Edge i Internet Explorer-läge. M2.1.0 måste visas under `MitigationsApplied` och får inte stå under `MitigationsBlocked`.

## Installation och efterarbete

Kontrollera före och efter installationen uppdateringsstatus och ytterligare nödvändiga åtgärder med [Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker). Microsoft rekommenderar att starta om servern före installationen av en uppdatering så att väntande Windows-uppdateringar slutförs helt. Testa om möjligt först CU1 i en labbmiljö. Vid en obevakad installation ska du starta Setup med den fullständiga sökvägen till `Setup.exe` eller, från CU-katalogen, med prefixet `.\`. Annars kan Setup enligt Exchange-teamet rapportera att det lyckats trots att installationen inte har körts igenom. Installera CU1 om servern ännu inte har denna version, och därefter KB5133456. Starta om servern när Setup är klar och kontrollera att alla Exchange-tjänster har startats. Inaktiverade tjänster tyder enligt Microsoft på en avbruten installation. Vid fel under eller efter installationen nämner Microsoft [SetupAssist-skriptet](https://aka.ms/ExSetupAssist).

Exchange Online är enligt Microsoft redan skyddat mot sårbarheterna som åtgärdas med SU. SU måste ändå installeras på Exchange-servrar samt på servrar och arbetsstationer med Exchange Management Tools. Om du ändrar Auth-certifikatet efter en SU-installation ska du köra Hybrid Configuration Wizard igen. Säkerhetsuppdateringar är kumulativa; Microsoft avråder från att avinstallera dem.

## Rekommenderat tillvägagångssätt

Planera CU1-uppgraderingen med den nödvändiga produktnyckeln och de nya förutsättningarna; på Windows Server 2022 och 2025 ska du dessutom kontrollera om du vill aktivera TLS 1.3 för utgående SMTP och på Edge-servrar. Installera därefter KB5133456 på alla Exchange SE-servrar och system med Exchange Management Tools, kontrollera version 15.02.2956.6 samt tjänsterna och låt mitigeringen M2.1.0 förbli aktiv. För Exchange Server 2016 och 2019 krävs migrering till Exchange Server SE eftersom dessa versioner inte längre får säkerhetsuppdateringar. Exchange SE RTM förblir stödd enligt N-1-regeln och får enligt Exchange-teamet säkerhetsuppdateringar tills nästa CU släpps. Hybridmiljöer och molnarkiv för lokala postlådor kräver däremot alltid den senaste CU:n.

## Källor

1.  [Cumulative Update 1 for Exchange Server Subscription Edition: December 10, 2026 (KB5086984)](https://support.microsoft.com/help/5086984): CU1, åtgärdade icke-säkerhetsrelaterade problem och nedladdningspaket.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition CU1: December 10, 2026 (KB5133456)](https://support.microsoft.com/help/5133456): Säkerhetsuppdatering, CVE-lista, hybridkorrigering och hänvisning till Health Checker.

3.  [December 2026 Security Updates](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec): CVSS, sårbarhetstyper, exploateringsbedömningar, CWE och FAQ om de 13 CVE:erna.

4.  [Exchange Server build numbers and release dates](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): Versioner för CU1 och CU1 Dec26SU samt supportstatus för äldre versioner.

5.  [Release notes for Exchange Server Subscription Edition (SE)](https://learn.microsoft.com/en-us/exchange/release-notes): Nya förutsättningar, licensiering, TLS 1.3 och ECC-certifikat i CU1.

6.  [Upgrade to Exchange Server SE CU1 Product Key](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1): Krav på produktnyckel och undantag för hybridadministrationsservrar.

7.  [Released: December 2026 Exchange Server Security Updates](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442): Installationsanvisningar, Health Checker, Exchange Management Tools och väntande korrigering för CVE-2026-145693.

8.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server](https://cert.europa.eu/publications/security-advisories/2026-023/): Fortsatt OWA-mitigering M2.1.0 och begränsning för Internet Explorer-klienter.

9.  [Released: Exchange Subscription Edition (SE) Cumulative Update 1 – Microsoft Community Hub](https://techcommunity.microsoft.com/blog/exchange/released-exchange-subscription-edition-se-cumulative-update-1/4581076): Tillkännagivande från den 10 december 2026 med produktnyckel, förutsättningar, TLS 1.3, certifikatgiltighetstid, EAS-klientspärr, installationsanvisningar och supportregler.

10. [Exchange Server TLS configuration best practices – Microsoft Learn](https://learn.microsoft.com/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-tls-configuration): TLS 1.3-stöd per operativsystem samt kommandon för utgående SMTP och Edge Transport.

11. [Upgrade Exchange to the latest Cumulative Update – Microsoft Learn](https://learn.microsoft.com/exchange/plan-and-deploy/install-cumulative-updates): Syntax för obevakade uppgraderingar och licensväxlar.
