---
title: "Kiteworks EPG 9.5.1: Fire offentlig dokumenterte sikkerhetsfikser"
navTitle: "Kiteworks EPG 9.5.1"
description: "Kiteworks Email Protection Gateway 9.5.1 retter fire offentlig dokumenterte sårbarheter, blant annet en konto-overtakelse med CVSS 9.4. Installasjoner før 9.5.1 bør oppdateres til denne eller en nyere versjon."
date: "2026-11-06"
kategorie: "Totemomail"
timeToRead: "3 min lesetid"
themen:
  - totemomail
produkte:
  - "totemomail"
protokolle:
  - "releases"
slug: "kiteworks-epg-9-5-1-fire-offentlig-dokumenterte-sikkerhetsrettinger"
translationId: article-d4b9d984c72a54ea
translationOf: kiteworks-epg-releases-9-5-1
translationSourceHash: 5d99c0b91a1b622246e929d7147f480e0fcc511700809c7e4ce1e01e8bd0e297
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:18:58.451Z
translationReview: automatic
url: https://rafaelpfister.ch/no/blog/kiteworks-epg-9-5-1-fire-offentlig-dokumenterte-sikkerhetsrettinger
---

# Kiteworks EPG 9.5.1: Fire offentlig dokumenterte sikkerhetsfikser

Kiteworks viderefører den tidligere totemo-teknologien som Email Protection Gateway (EPG). Versjon 9.5.1 var senest 25. september 2026 den gjeldende Kiteworks-versjonen; produsenten oppgir ingen offentlig publiseringsdato. Produsentens rådgivninger, publisert 30. september, dokumenterer fire fikser i EPG 9.5.1: en konto-overtakelse, to uautentiserte feil som henholdsvis gjør det mulig å skrive filer eller utløse tjenestenekt, samt en feil som tillot administratorer å skrive vilkårlige filer. Vurderingen for totemomail-versjonen med samme navn finnes i artikkelen om [totemomail 9.5.1](/blog/totemomail-9-5-1-sicherheitsupdate).

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| 9.5.1 | offentlig bekreftet senest 25.09.2026 | Sikkerhetsoppdatering | Fire offentlig dokumenterte EPG-fikser, inkludert CVE-2026-102149 med CVSS 9.4 |

## Sikkerhetsfikser i 9.5.1

Ifølge Kiteworks berører alle de fire rådgivningene samtlige EPG-versjoner før 9.5.1 og oppgir 9.5.1 som korrigert versjon. Rådgivningene ble publisert 30. september 2026. De beskriver sikkerhetsstatusen for utgivelsen i ettertid, ikke den nøyaktige publiseringsdatoen.

- **CVE-2026-102149, CVSS 9.4 (kritisk):** En svakhet i tilgangskontrollen kunne gi en angriper tilgang til brukerkontoer over nettverket. CVSS-vurderingen forutsetter verken rettigheter eller brukerinteraksjon. Kiteworks klassifiserer årsaken som CWE-306 (manglende autentisering for kritiske funksjoner) og CWE-639 (omgåelse av autorisasjon via en brukerkontrollert nøkkel).
- **CVE-2026-102143, CVSS 7.5 (høy):** En uautentisert angriper kunne skrive filer på appliance-en. Kiteworks oppgir et autentiseringsproblem samt CWE-306 og CWE-434 (ubegrenset opplasting av farlige filtyper).
- **CVE-2026-102146, CVSS 6.5 (middels):** En administrator kunne skrive vilkårlige filer. Kiteworks beskriver en rettighetsfeil; CVSS-metrikken krever høye rettigheter. Produsenten oppgir CWE-73 (ekstern styring av filnavn eller bane) og CWE-1336 (utilstrekkelig nøytralisering i en template engine) som svakheter.
- **CVE-2026-102144, CVSS 5.3 (middels):** En angriper i nettverket kunne utløse tjenestenekt. Rådgivningen oppgir manglende autentisering for kritiske funksjoner og ukontrollert ressursforbruk (CWE-306, CWE-400). Denne vurderingen forutsetter heller ikke rettigheter eller brukerinteraksjon.

For driftsansvarlige er konto-overtakelsen den mest prioriterte feilen, fordi den ifølge rådgivningen er mulig uten en eksisterende konto. De to andre feilene uten innlogging berører også alle versjoner før 9.5.1. Produsentens rådgivninger publiserer ingen tekniske detaljer om endepunkter, konfigurasjoner eller løsninger.

## Anbefalt fremgangsmåte

Oppdater EPG til minst 9.5.1 dersom en eldre versjon er i bruk. Kiteworks oppgir uttrykkelig oppgradering til 9.5.1 eller nyere som løsning for alle de fire rådgivningene. Dersom en nyere produsentversjon allerede er godkjent, oppfyller den også dette minimumskravet. Kiteworks har ikke publisert en offentlig oppdateringssti, kjente problemer eller supportfrister for EPG 9.5.1 i de åpne kildene.

## Kilder

1.  [Kiteworks: Precautionary Shutdown Advisory for Customers](https://www.kiteworks.com/company/press-releases/kiteworks-precautionary-shutdown-advisory/): Produsentmelding fra 25. september 2026 som oppgir 9.5.1 som gjeldende versjon.

2.  [Kiteworks Security Advisories](https://github.com/kiteworks/security-advisories/security/advisories): Offisiell oversikt over rådgivningene publisert 30. september 2026, inkludert EPG-oppføringene for 9.5.1.

3.  [GHSA-c9w5-4frw-7wqq: Account takeover (CVE-2026-102149)](https://github.com/kiteworks/security-advisories/security/advisories/GHSA-c9w5-4frw-7wqq): Kritisk svakhet i tilgangskontroll, CVSS 9.4, rettet i EPG 9.5.1.

4.  [GHSA-3p9g-jh62-8f89: Unauthorized file modification (CVE-2026-102143)](https://github.com/kiteworks/security-advisories/security/advisories/GHSA-3p9g-jh62-8f89): Uautentisert skriving av filer, CVSS 7.5, rettet i EPG 9.5.1.

5.  [GHSA-5pgq-v8g2-rg2f: Unauthorized file modification (CVE-2026-102146)](https://github.com/kiteworks/security-advisories/security/advisories/GHSA-5pgq-v8g2-rg2f): Skriving av vilkårlige filer med administratorrettigheter, CVSS 6.5, rettet i EPG 9.5.1.

6.  [GHSA-wwhf-5862-rjxq: Denial of service (CVE-2026-102144)](https://github.com/kiteworks/security-advisories/security/advisories/GHSA-wwhf-5862-rjxq): Uautentisert tjenestenekt, CVSS 5.3, rettet i EPG 9.5.1.

7.  [Kiteworks: EPG with totemo Integration](https://www.kiteworks.com/video-why-kiteworks-and-totemo-are-better-together/): Produsentopplysning om videreføringen og omdøpingen av totemo-teknologien til Email Protection Gateway.
