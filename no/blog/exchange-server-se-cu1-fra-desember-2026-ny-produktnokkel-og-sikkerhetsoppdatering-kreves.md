---
title: "Exchange Server SE CU1 fra desember 2026: Ny produktnøkkel og sikkerhetsoppdatering kreves"
navTitle: "Exchange SE CU1"
description: "Exchange Server SE CU1 og sikkerhetsoppdateringen KB5133456 ble utgitt 10. desember 2026. CU1 innfører blant annet en ny produktnøkkel; deretter må SU-en installeres, som utbedrer 13 sårbarheter oppført i Security Update Guide."
date: "2026-12-10"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "10 min lesetid"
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
translationSourceHash: 13ff91998db8479dea6ee8f2a8b7e384149e1ca23198861147e0418850c63b7e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-11T10:55:49.430Z
translationReview: automatic
aktualisiert: 2026-12-11
url: https://rafaelpfister.ch/no/blog/exchange-server-se-cu1-fra-desember-2026-ny-produktnokkel-og-sikkerhetsoppdatering-kreves
---

# Exchange Server SE CU1 fra desember 2026: Ny produktnøkkel og sikkerhetsoppdatering kreves

Microsoft publiserte 10. desember 2026 Cumulative Update 1 (CU1) for Exchange Server SE samt sikkerhetsoppdateringen KB5133456. Security Update Guide oppgir 13 utbedrede sårbarheter for utgivelsen; ingen av dem var offentlig kjent på forhånd eller blir aktivt utnyttet. Det særegne ved denne utgivelsen: CU1 alene beskytter ikke mot disse sårbarhetene, og sikkerhetsoppdateringen kreves i tillegg etter CU1-oppgraderingen.

## Hvilke Exchange-versjoner oppdateringen er tilgjengelig for

10. desember 2026 er følgende bygg tilgjengelige for Exchange Server SE:

- **Exchange Server SE, Exchange Server SE CU1 Dec26SU**: KB5133456, bygg 15.02.2956.6 (15.02.2956.006).
- **Exchange Server SE, Exchange Server SE CU1**: KB5086984, bygg 15.02.2956.4 (15.02.2956.004).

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

[CVE-2026-118158](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) og [CVE-2026-132575](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) er kritiske sårbarheter for ekstern kjøring av kode med CVSS 9.8. Microsoft oppgir en use-after-free-feil (CWE-416) for begge, som en ikke-autentisert angriper kan bruke til å kjøre kode over nettverket.

For [CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569) vurderer Microsoft at utnyttelse er mer sannsynlig i gjeldende programvareversjon. Sårbarheten har CVSS 8.1 og skyldes et heap-basert bufferoverløp (CWE-122). Ifølge FAQ-en kan en ikke-autentisert angriper sende et manipulert e-postvedlegg til en berørt server og kjøre kode på serveren uten brukerinteraksjon.

[CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) er en sårbarhet for privilegiereskalering med CVSS 8.8. Microsoft beskriver feilaktig autorisering (CWE-863), som en autentisert angriper kan bruke til å øke sine rettigheter over nettverket. For alle 13 CVE-ene oppgir Microsoft verken offentliggjøring eller aktiv utnyttelse.

## Installer CU1 og sikkerhetsoppdateringen i riktig rekkefølge

CU1 inneholder rettelser for ikke-sikkerhetsrelaterte problemer og nye funksjoner. Microsoft nevner blant annet rettelser for feilaktige eDiscovery-søkeresultater, dekryptering av IRM-meldinger etter aktivering av UseMSIPC, sertifikatkonfigurasjonen for POP og IMAP etter en oppgradering samt en Active Directory-replikeringsfeil ved Exchange SE PrepareSchema på en Windows Server 2025-skjema-master.

Med CU1 endres også forutsetninger og lisensiering. CU1 krever .NET Framework, Visual C++ 14 Redistributable og IIS URL Rewrite; UCMA samt Visual C++ Redistributables 2012 og 2013 er ikke lenger nødvendig. Ifølge kunngjøringen fra Exchange-teamet kan du fjerne de eldre redistribuerbare pakkene etter oppgraderingen, forutsatt at ingen annen programvare på serveren bruker dem.

### Ny produktnøkkel

Exchange SE RTM godtok fortsatt Exchange 2019-nøkkelen. Fra CU1 kreves en egen produktnøkkel for Exchange SE, ved enhver in-place-oppgradering fra Exchange Server 2019 eller Exchange SE RTM med Standard- eller Enterprise-nøkkel og ved enhver nyinstallasjon av CU1. Uten den nye nøkkelen kjører serveren i evalueringsmodus med begrenset funksjonalitet. Ifølge Microsoft finner du volumlisensnøkkelen i Microsoft 365 Admin Center under **Billing > Your products > View downloads and keys** (tysk grensesnitt: Abrechnung > Ihre Produkte).

Setup ber om nøkkelen etter vellykket kontroll av forutsetningene. Ved en uovervåket oppgradering angir du den som parameter:

```powershell
.\Setup.exe /m:Upgrade /IAcceptExchangeServerLicenseTerms_DiagnosticDataON /ProductKey:"<Produktkey>"
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `.\Setup.exe` | Starter Setup fra gjeldende katalog. Microsoft krever hele banen eller prefikset `.\`, se [Installasjon og etterarbeid](#installation-und-nachbereitung). |
| `/m:Upgrade` | Oppdaterer den eksisterende Exchange-installasjonen til CU1. |
| `/IAcceptExchangeServerLicenseTerms_DiagnosticDataON` | Godtar lisensvilkårene og aktiverer sending av diagnostiske data; med `_DiagnosticDataOFF` forblir dette deaktivert. Den gamle bryteren uten tillegg har ikke fungert siden CU-ene fra september 2021. |
| `/ProductKey:"<Produktkey>"` | Legger inn den nye Exchange SE-nøkkelen. Med `0000-0000-0000-0000-0000` fortsetter serveren å kjøre i evalueringsmodus. |

</details>

Ifølge Microsoft er overgangen engangs: Når en server er på CU1 eller nyere, trenger du ikke å oppgi nøkkelen på nytt ved senere CU-er. Microsoft nevner et unntak for servere som bare brukes til hybridadministrasjon: In-place-oppgraderingen krever ingen ny nøkkel, og ved en nyinstallasjon kan du velge 180-dagers evalueringsmodus under Setup og deretter kjøre Hybrid Configuration Wizard.

### Sikkerhetsoppdatering etter CU1

Security Update Guide besvarer eksplisitt spørsmålet om beskyttelse: CU1 uten desember-SU-en beskytter ikke mot de nevnte sårbarhetene. Installer derfor KB5133456 etter KB5086984. SU-en retter også et problem med feil ledig/opptatt-informasjon fra Microsoft Graph i et Exchange SE-hybridmiljø.

### TLS 1.3, sertifikater og ActiveSync

CU1 støtter TLS 1.3 på Windows Server 2022 og 2025 for alle protokoller, nå også for SMTP; Windows Server 2019 har ikke TLS 1.3. Ved nyinstallasjon av CU1 på disse operativsystemene er TLS 1.3 aktivert som standard. Ifølge Exchange-teamet endrer en oppgradering til CU1 ikke eksisterende TLS-innstillinger. For SMTP er bare innkommende TLS 1.3 på frontend på postboksserveren aktivert automatisk. For utgående forbindelser angir du `FrontendProxyEnabled` på sendekonnektoren; for Edge Transport-servere kreves en registerverdi:

```powershell
# Postboksserver: utgående SMTP via TLS 1.3
Set-SendConnector "Name des Connectors" -FrontendProxyEnabled $true

# Edge Transport-server: SMTP via TLS 1.3
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\ExchangeServer\v15\Diagnostics" -Name "Tls13AdditionalProcesses" -Value "EdgeTransport" -Type String
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `-FrontendProxyEnabled $true` | Sender utgående e-post fra konnektoren via frontend-transporttjenesten, som støtter TLS 1.3. Dette endrer e-postflyten; kontroller leveringen etterpå. |
| `Tls13AdditionalProcesses` = `EdgeTransport` | Aktiverer TLS 1.3 i tillegg for transportprosessen på Edge-serveren. |

</details>

ECC-sertifikater er aktivert som standard fra CU1; registernøkkelen som ECC tidligere krevde, er ikke lenger nødvendig. For Federation Trust, Exchange OAuth-sertifikatet og ved konfigurert AD FS-kravbasert autentisering oppgir Microsoft fortsatt RSA-sertifikater som en forutsetning.

Kunngjøringen fra Exchange-teamet nevner i tillegg to mindre nyheter. Gyldighetsperioden for selvsignerte sertifikater var tidligere fast satt til fem år; `New-ExchangeCertificate` får med CU1 parameterne `-NotBefore` og `-NotAfter`, som lar deg angi start og slutt for gyldigheten selv. I tillegg kan svært gamle eller ikke-støttede Exchange ActiveSync-klienter nå blokkeres med Setting Override basert på klientversjonen. Dokumentasjonen for begge funksjonene var fortsatt ikke tilgjengelig 11. desember 2026: Cmdlet-referansen oppfører fortsatt ikke de to parameterne, og den lenkede veiledningen for EAS-blokkering var fortsatt ikke tilgjengelig. Microsoft påpeker selv i kunngjøringen at dokumentasjonen kan være ufullstendig ved utgivelse.

## Kjente problemer

KB-artiklene for CU1 og SU-en inneholder per 10. desember 2026 ingen seksjon om kjente problemer. Kunngjøringen fra Exchange-teamet av 8. desember omhandler bare SU-en for Exchange SE RTM; en separat primær kunngjøring for CU1 og KB5133456 var ikke dokumentert på dette tidspunktet.

Den åpne OWA-sårbarheten CVE-2026-145693 påvirkes ikke av den nye SU-en. Den permanente rettelsen skal komme i en fremtidig Exchange SE-oppdatering. Mitigeringen M2.1.0 er derfor fortsatt nødvendig, som beskrevet i [artikkelen om sikkerhetsoppdateringene fra desember](/blog/exchange-security-updates-dezember-2026). Servere med mitigeringen for CVE-2026-42897 er allerede mitigert for CVE-2026-145693. Beskyttelsen gjelder ikke for OWA-tilganger med Internet Explorer eller Microsoft Edge i Internet Explorer-modus. M2.1.0 må vises under `MitigationsApplied` og må ikke stå under `MitigationsBlocked`.

## Installasjon og etterarbeid

Kontroller oppdateringsstatusen og andre nødvendige tiltak før og etter installasjonen med [Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker). Microsoft anbefaler å starte serveren på nytt før installasjon av en oppdatering, slik at ventende Windows-oppdateringer fullføres. Test om mulig CU1 først i et laboratoriemiljø. Ved en uovervåket installasjon starter du Setup med hele banen til `Setup.exe` eller, fra CU-katalogen, med prefikset `.\`. Ellers kan Setup ifølge Exchange-teamet rapportere suksess selv om installasjonen ikke er gjennomført. Installer CU1 dersom serveren ennå ikke er på dette nivået, og deretter KB5133456. Start serveren på nytt etter at Setup er fullført, og kontroller at alle Exchange-tjenester er startet. Ifølge Microsoft indikerer deaktiverte tjenester en avbrutt installasjon. Ved feil under eller etter installasjonen nevner Microsoft [SetupAssist-skriptet](https://aka.ms/ExSetupAssist).

Ifølge Microsoft er Exchange Online allerede beskyttet mot sårbarhetene som utbedres med SU-en. SU-en må likevel installeres på Exchange-servere samt på servere og arbeidsstasjoner med Exchange Management Tools. Hvis du endrer Auth-sertifikatet etter en SU-installasjon, kjører du Hybrid Configuration Wizard på nytt. Sikkerhetsoppdateringer er kumulative; Microsoft fraråder å avinstallere dem.

## Anbefalt fremgangsmåte

Planlegg CU1-oppgraderingen med nødvendig produktnøkkel og de nye forutsetningene; på Windows Server 2022 og 2025 bør du også vurdere om du vil aktivere TLS 1.3 for utgående SMTP og på Edge-servere. Installer deretter KB5133456 på alle Exchange SE-servere og systemer med Exchange Management Tools, kontroller bygg 15.02.2956.6 samt tjenestene, og behold mitigeringen M2.1.0 aktiv. For Exchange Server 2016 og 2019 er migrering til Exchange Server SE nødvendig, siden disse versjonene ikke lenger mottar sikkerhetsoppdateringer. Exchange SE RTM forblir støttet etter N-1-regelen og mottar ifølge Exchange-teamet sikkerhetsoppdateringer til neste CU utgis. Hybridmiljøer og skyarkiver for lokale postbokser krever derimot alltid nyeste CU.

## Kilder

1.  [Cumulative Update 1 for Exchange Server Subscription Edition: December 10, 2026 (KB5086984)](https://support.microsoft.com/help/5086984): CU1, utbedrede ikke-sikkerhetsrelaterte problemer og nedlastingspakke.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition CU1: December 10, 2026 (KB5133456)](https://support.microsoft.com/help/5133456): Sikkerhetsoppdatering, CVE-liste, hybridrettelse og henvisning til Health Checker.

3.  [December 2026 Security Updates](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec): CVSS, sårbarhetstyper, vurderinger av utnyttelse, CWE og FAQ om de 13 CVE-ene.

4.  [Exchange Server build numbers and release dates](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): Bygg for CU1 og CU1 Dec26SU samt støttestatus for eldre versjoner.

5.  [Release notes for Exchange Server Subscription Edition (SE)](https://learn.microsoft.com/en-us/exchange/release-notes): Nye forutsetninger, lisensiering, TLS 1.3 og ECC-sertifikater i CU1.

6.  [Upgrade to Exchange Server SE CU1 Product Key](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1): Krav til produktnøkkel og unntak for hybridadministrasjonsservere.

7.  [Released: December 2026 Exchange Server Security Updates](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442): Installasjonsmerknader, Health Checker, Exchange Management Tools og ventende rettelse for CVE-2026-145693.

8.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server](https://cert.europa.eu/publications/security-advisories/2026-023/): Fortsatt OWA-mitigering M2.1.0 og begrensning for Internet Explorer-klienter.

9.  [Released: Exchange Subscription Edition (SE) Cumulative Update 1 – Microsoft Community Hub](https://techcommunity.microsoft.com/blog/exchange/released-exchange-subscription-edition-se-cumulative-update-1/4581076): Kunngjøring fra 10. desember 2026 med produktnøkkel, forutsetninger, TLS 1.3, sertifikatgyldighet, blokkering av EAS-klienter, installasjonsmerknader og støtteregler.

10. [Exchange Server TLS configuration best practices – Microsoft Learn](https://learn.microsoft.com/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-tls-configuration): TLS 1.3-støtte etter operativsystem samt kommandoer for utgående SMTP og Edge Transport.

11. [Upgrade Exchange to the latest Cumulative Update – Microsoft Learn](https://learn.microsoft.com/exchange/plan-and-deploy/install-cumulative-updates): Syntaks for uovervåkede oppgraderinger og lisensbrytere.
