---
title: "Exchange Server SE CU1 fra desember 2026: Ny produktnøkkel og sikkerhetsoppdatering kreves"
navTitle: "Exchange SE CU1"
description: "Exchange Server SE CU1 og sikkerhetsoppdateringen KB5133456 ble utgitt 10. desember 2026. CU1 innfører blant annet en ny produktnøkkel; deretter må SU installeres, som retter 13 sårbarheter oppført i Security Update Guide."
date: "2026-12-10"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "8 min lesetid"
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
slug: "exchange-server-se-cu1-fra-desember-2026-ny-produktnokkel-og-sikkerhetsoppdatering-kreves"
translationId: article-08b353519fc8cb25
translationOf: exchange-se-cu1-dezember-2026
url: https://rafaelpfister.ch/no/blog/exchange-server-se-cu1-fra-desember-2026-ny-produktnokkel-og-sikkerhetsoppdatering-kreves
translationSourceHash: 2849aa1bae1a84493018d14e2b46df96b8195ac5bcb90fedee01e7b2101c9d5b
translationModel: gpt-5.6-terra
translatedAt: 2026-12-11T03:21:25.624Z
translationReview: automatic
---

# Exchange Server SE CU1 fra desember 2026: Ny produktnøkkel og sikkerhetsoppdatering kreves

Microsoft utga 10. desember 2026 Cumulative Update 1 (CU1) for Exchange Server SE samt sikkerhetsoppdateringen KB5133456. Security Update Guide oppgir 13 rettede sårbarheter i denne utgivelsen; ingen av dem var offentlig kjent på forhånd eller blir aktivt utnyttet. Det særegne ved denne utgivelsen: CU1 alene beskytter ikke mot disse sårbarhetene, og sikkerhetsoppdateringen kreves i tillegg etter CU1-oppgraderingen.

## Hvilke Exchange-versjoner oppdateringen er tilgjengelig for

10. desember 2026 er følgende bygg tilgjengelige for Exchange Server SE:

- **Exchange Server SE, Exchange Server SE CU1 Dec26SU**: KB5133456, build 15.02.2956.6 (15.02.2956.006).
- **Exchange Server SE, Exchange Server SE CU1**: KB5086984, build 15.02.2956.4 (15.02.2956.004).

Du kan sammenligne din egen versjon med oversikten over [Exchange-byggnumre](/tools/exchange-builds).

Exchange Server 2016 og Exchange Server 2019 mottar ikke lenger oppdateringer, og Period 2 ESU-programmet er avsluttet. Microsoft vurderer begge versjonene som permanent sårbare og anbefaler Exchange Server SE for lokale installasjoner.

## Oversikt over sårbarhetene

| CVE | Type | CVSS |
| --- | --- | --- |
| CVE-2026-118155 | Privilegiereskalering | 8.8 |
| CVE-2026-118158 | Ekstern kjøring av kode | 9.8 |
| CVE-2026-132569 | Ekstern kjøring av kode | 8.1 |
| CVE-2026-132570 | Privilegiereskalering | 6.5 |
| CVE-2026-132571 | Informasjonsavsløring | 5.9 |
| CVE-2026-132572 | Ekstern kjøring av kode | 8.1 |
| CVE-2026-132573 | Forfalskning | 9.3 |
| CVE-2026-132575 | Ekstern kjøring av kode | 9.8 |
| CVE-2026-132576 | Privilegiereskalering | 6.5 |
| CVE-2026-132577 | Tjenestenekt | 7.5 |
| CVE-2026-132578 | Forfalskning | 7.4 |
| CVE-2026-139917 | Privilegiereskalering | 7.4 |
| CVE-2026-139921 | Privilegiereskalering | 5.4 |

[CVE-2026-118158](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) og [CVE-2026-132575](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) er kritiske sårbarheter for ekstern kjøring av kode med CVSS 9.8. Microsoft oppgir en use-after-free-feil (CWE-416) for begge, som gjør at en uautentisert angriper kan kjøre kode over nettverket.

For [CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569) vurderer Microsoft utnyttelse som mer sannsynlig i den gjeldende programvareversjonen. Sårbarheten har CVSS 8.1 og skyldes en heap-basert bufferoverflyt (CWE-122). Ifølge FAQ-en kan en uautentisert angriper sende et manipulert e-postvedlegg til en berørt server og kjøre kode på serveren uten brukerinteraksjon.

[CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) er en sårbarhet for privilegiereskalering med CVSS 8.8. Microsoft beskriver en feilaktig autorisering (CWE-863), som gjør at en autentisert angriper kan øke sine rettigheter over nettverket. For alle de 13 CVE-ene oppgir Microsoft verken offentliggjøring eller aktiv utnyttelse.

## Installer CU1 og sikkerhetsoppdateringen i riktig rekkefølge

CU1 inneholder rettelser for ikke-sikkerhetsrelaterte problemer og nye funksjoner. Microsoft nevner blant annet rettelser for feilaktige eDiscovery-søkeresultater, dekryptering av IRM-meldinger etter aktivering av UseMSIPC, sertifikatkonfigurasjon for POP og IMAP etter en oppgradering samt en Active Directory-replikeringsfeil ved Exchange SE PrepareSchema på en Windows Server 2025-skjema-master.

Med CU1 endres også forutsetninger og lisensiering. CU1 krever .NET Framework, Visual C++ 14 Redistributable og IIS URL Rewrite; UCMA samt Visual C++ Redistributable 2012 og 2013 kreves ikke lenger. Ved oppgradering fra Exchange Server 2019 eller Exchange SE RTM til CU1 kreves det som hovedregel en ny Exchange SE-produktnøkkel. Microsoft oppgir et unntak for servere som kun brukes til hybridadministrasjon. Ved en nyinstallasjon for hybridadministrasjon kan 180-dagers evalueringsmodus velges under installasjonen, og deretter kan Hybrid Configuration Wizard kjøres.

Security Update Guide besvarer spørsmålet om beskyttelse uttrykkelig: CU1 uten desember-SU beskytter ikke mot de nevnte sårbarhetene. Installer derfor KB5133456 etter KB5086984. SU-en retter i tillegg et problem med feil opptatt/ledig-informasjon fra Microsoft Graph i et Exchange SE-hybridmiljø.

CU1 støtter TLS 1.3 for SMTP. Innkommende SMTP er aktivert som standard, mens utgående SMTP og Edge Transport krever ytterligere konfigurasjon. ECC-sertifikater er aktivert som standard fra CU1. For Federation Trust, Exchange OAuth-sertifikatet og ved konfigurert AD FS-kravbasert autentisering oppgir Microsoft fortsatt RSA-sertifikater som en forutsetning.

## Kjente problemer

KB-artiklene for CU1 og SU-en inneholder per 10. desember 2026 ingen seksjon om kjente problemer. Exchange-teamets kunngjøring fra 8. desember omhandler kun SU-en for Exchange SE RTM; en separat primær kunngjøring for CU1 og KB5133456 var ikke dokumentert på dette tidspunktet.

Den åpne OWA-sårbarheten CVE-2026-145693 påvirkes ikke av den nye SU-en. Den permanente rettelsen skal komme i en fremtidig Exchange SE-oppdatering. Mitigeringen M2.1.0 er derfor fortsatt nødvendig, som beskrevet i [artikkelen om sikkerhetsoppdateringene fra desember](/blog/exchange-security-updates-dezember-2026). Servere med mitigeringen for CVE-2026-42897 er allerede mitigert for CVE-2026-145693. Beskyttelsen gjelder ikke for OWA-tilgang med Internet Explorer eller Microsoft Edge i Internet Explorer-modus. M2.1.0 må vises under `MitigationsApplied` og må ikke stå under `MitigationsBlocked`.

## Installasjon og etterarbeid

Kontroller før og etter installasjonen oppdateringsstatusen og andre nødvendige tiltak med [Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker). Microsoft anbefaler å starte serveren på nytt før en oppdatering installeres. Installer CU1 dersom serveren ennå ikke er på denne versjonen, og deretter KB5133456. Start serveren på nytt etter at installasjonen er fullført, og kontroller at alle Exchange-tjenester er startet. Deaktiverte tjenester tyder ifølge Microsoft på en avbrutt installasjon. Ved feil under eller etter installasjonen viser Microsoft til [SetupAssist-skriptet](https://aka.ms/ExSetupAssist).

Ifølge Microsoft er Exchange Online allerede beskyttet mot sårbarhetene som rettes med SU-en. SU-en må likevel installeres på Exchange-servere samt på servere og arbeidsstasjoner med Exchange Management Tools. Endre Auth-sertifikatet etter en SU-installasjon og kjør Hybrid Configuration Wizard på nytt. Sikkerhetsoppdateringer er kumulative; Microsoft fraråder å avinstallere dem.

## Anbefalt fremgangsmåte

Planlegg CU1-oppgraderingen med nødvendig produktnøkkel og de nye forutsetningene. Installer deretter KB5133456 på alle Exchange SE-servere og systemer med Exchange Management Tools, kontroller build 15.02.2956.6 samt tjenestene, og la mitigeringen M2.1.0 være aktiv. For Exchange Server 2016 og 2019 kreves migrering til Exchange Server SE, ettersom disse versjonene ikke lenger mottar sikkerhetsoppdateringer.

## Kilder

1.  [Cumulative Update 1 for Exchange Server Subscription Edition: December 10, 2026 (KB5086984)](https://support.microsoft.com/help/5086984): CU1, rettede ikke-sikkerhetsrelaterte problemer og nedlastingspakke.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition CU1: December 10, 2026 (KB5133456)](https://support.microsoft.com/help/5133456): Sikkerhetsoppdatering, CVE-liste, hybridrettelse og merknad om Health Checker.

3.  [December 2026 Security Updates](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec): CVSS, sårbarhetstyper, vurderinger av utnyttelse, CWE og FAQ om de 13 CVE-ene.

4.  [Exchange Server build numbers and release dates](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): Bygg for CU1 og CU1 Dec26SU samt supportstatus for eldre versjoner.

5.  [Release notes for Exchange Server Subscription Edition (SE)](https://learn.microsoft.com/en-us/exchange/release-notes): Nye forutsetninger, lisensiering, TLS 1.3 og ECC-sertifikater i CU1.

6.  [Upgrade to Exchange Server SE CU1 Product Key](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1): Krav til produktnøkkel og unntak for hybridadministrasjonsservere.

7.  [Released: December 2026 Exchange Server Security Updates](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442): Installasjonsmerknader, Health Checker, Exchange Management Tools og ventende rettelse for CVE-2026-145693.

8.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server](https://cert.europa.eu/publications/security-advisories/2026-023/): Fortsatt OWA-mitigering M2.1.0 og begrensning for Internet Explorer-klienter.
