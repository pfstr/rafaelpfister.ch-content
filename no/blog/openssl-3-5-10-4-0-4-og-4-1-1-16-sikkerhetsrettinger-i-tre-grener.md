---
title: "OpenSSL 3.5.10, 4.0.4 og 4.1.1: 16 sikkerhetsrettinger i tre grener"
navTitle: "OpenSSL 4.1.1"
description: "OpenSSL 4.1.1, 4.0.4 og LTS-utgivelsen 3.5.10 ble utgitt 1. desember 2026 og retter opptil 16 CVE-er, hovedsakelig i QUIC, ECH, AES-GCM-SIV og sertifikatvalidering. Driftsansvarlige og pakkeansvarlige bør oppdatere til den nye versjonen i sin gren; 3.6 er ikke lenger oppført blant de støttede versjonene."
date: "2026-12-01"
kategorie: "sikkerhet"
timeToRead: "6 min lesetid"
themen:
  - e-mail-verschluesselung
produkte:
  - "openssl"
protokolle:
  - "releases"
  - "tls"
slug: "openssl-3-5-10-4-0-4-og-4-1-1-16-sikkerhetsrettinger-i-tre-grener"
translationId: article-4025ee079d05a9ce
translationOf: openssl-4-1-1
translationSourceHash: f1e788275eb23a043eb0458a5ea74bbcaae9c29f855a934dc586248fd826bdc8
translationModel: gpt-5.6-terra
translatedAt: 2026-12-01T16:16:25.145Z
translationReview: required
url: https://rafaelpfister.ch/no/blog/openssl-3-5-10-4-0-4-og-4-1-1-16-sikkerhetsrettinger-i-tre-grener
---

# OpenSSL 3.5.10, 4.0.4 og 4.1.1: 16 sikkerhetsrettinger i tre grener

OpenSSL-prosjektet publiserte versjonene 4.1.1, 4.0.4 og 3.5.10 den 1. desember 2026. Dette er rene patch-utgivelser: 4.1.1 og 4.0.4 retter 16 CVE-er hver, mens 3.5.10 retter 13. Tre sårbarheter i 4.1.1 og 4.0.4 gjelder Encrypted Client Hello (ECH) og ASN.1-koding, mens de øvrige gjelder QUIC, AES-GCM-SIV, AES-SIV, DANE, CMS og CRL-kontroll. Prosjektet vurderer den mest alvorlige rettede sårbarheten som «Moderate» i 4.1.1 og 4.0.4, og som «Low» i 3.5.10. I tillegg retter 4.1.1 to kjente DTLS-1.3-problemer fra 4.1.0. Utgivelsene er rettet mot alle som bygger OpenSSL selv eller leverer det med applikasjoner, samt driftsansvarlige for systemer og apparater der produsenten integrerer OpenSSL; for e-postgatewayer som SEPPmail kommer de nye versjonene først med en fastvareoppdatering fra produsenten (se for eksempel [SEPPmail 15.0.7, 15.1.0 og 15.1.0.1](/blog/seppmail-releases-15-1-0-1), der OpenSSL 3.5.8 ble introdusert).

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| 3.5.10 | 01.12.2026 | Patch-utgivelse (LTS) | 13 CVE-er, høyeste alvorlighetsgrad «Low», støtte til 08.04.2030 |
| 4.0.4 | 01.12.2026 | Patch-utgivelse | 16 CVE-er, inkludert ECH og ASN.1, høyeste alvorlighetsgrad «Moderate», støtte til 14.05.2027 |
| 4.1.1 | 01.12.2026 | Patch-utgivelse | som 4.0.4, i tillegg to DTLS-1.3-rettinger (Known Issues fra 4.1.0), støtte til 23.11.2027 |

## Sikkerhetsrettinger varslet på forhånd

OpenSSL publiserte allerede tolv av sårbarhetene før utgivelsen i tre advisories (10., 17. og 24. november 2026), og varslet samtidig at utgivelsene med rettingene ville følge 1. desember 2026. Frem til da var rettingene bare tilgjengelige i Git-repositoriet. Alle tolv er vurdert som «Low» og gjelder grenene 4.1, 4.0 og 3.5. Ifølge advisories ligger den berørte koden i alle tilfeller utenfor FIPS-modulgrensen; FIPS-modulene er ikke berørt.

**QUIC:**

- **CVE-2026-88822:** Automatisk gjenkjenning av peer-adressen bruker uinitialiserte bytes på stacken. Dette kan føre til en ugyldig adresse, forstyrrede forbindelser og mulig eksponering av stack-data for observatører i nettverket.
- **CVE-2026-95691:** En ondsinnet server kan utløse en use-after-free-lesing i QUIC-klienten gjennom gjentatte `CRYPTO`-rammer (Denial of Service eller lekkasje av noen få byte med heap-data).
- **CVE-2026-124709:** En QUIC-server som avviser strømmer åpnet av motparten, beholder tilstanden deres til forbindelsen avsluttes dersom peeren tilbakestiller dem. En klient kan dermed la serverens minnebruk vokse ubegrenset; standardkonfigurasjonen når denne kodebanen. CISA vurderer sårbarheten i CVE-oppføringen til CVSS 3.1 7.5, utnyttelse «none».
- **CVE-2026-84785:** Mange strømfragmenter utenfor rekkefølge kan tømme minnet på en server. Bare applikasjoner som aksepterer innkommende strømmer er berørt; standardpolicyen avviser dem. CISA-vurdering i CVE-oppføringen: CVSS 3.1 6.5, utnyttelse «none».
- **CVE-2026-107494:** En ubegrenset kø for `RETIRE_CONNECTION_ID`-rammer lar en ondsinnet peer utløse en out-of-memory-tilstand.

**Kryptografi og sertifikater:**

- **CVE-2026-88823:** AES-GCM-SIV behandler en AAD-oppdatering med lengde null som en tilbakestilling av alle tidligere overleverte Additional Authenticated Data. Disse dataene er da ikke lenger beskyttet og kan forfalskes.
- **CVE-2026-95692:** AES-GCM-SIV leser utenfor bufferen ved en for kort IV og forkorter en for lang IV i stedet for å avvise den. Dette svekker bindingen mellom IV og tag.
- **CVE-2026-107496:** `CMS_encrypt()` havner i en uendelig løkke når et manipulert EC-sertifikat oppgir gruppeorden 1. Fra 4.0 er bare bygg med `enable-ec_explicit_curves` berørt. Sårbarheten gjelder også 3.0, 1.1.1 og 1.0.2; rettinger for disse (3.0.24, 1.1.1zk, 1.0.2zt) er bare tilgjengelige for kunder med Premium Support.
- **CVE-2026-121482:** Applikasjoner som verifiserer CMS- eller PKCS#7-SignedData med aktivert CRL-kontroll, kan drives til høy CPU-belastning med en manipulert melding. For gatewayer som validerer S/MIME-signaturer med CRL-kontroll, er dette den mest relevante sårbarheten i pakken.
- **CVE-2026-107493:** Use-after-free i `PEM_X509_INFO_read_bio_ex()` når en applikasjon overleverer en eksisterende stack og fortsetter å bruke den etter en mislykket leseoperasjon. OpenSSLs egne kallere er ikke berørt.

**TLS og DANE:**

- **CVE-2026-35190:** Servere som setter `SSL_CTX_set_cert_flags()` med `SSL_CERT_FLAG_SUITEB_128_LOS` og lar TLS 1.3 være aktivert, leser forbi en statisk matrise under behandlingen av key share. Data sendes ikke til klienten; i herdede bygg kan prosessen krasje. Standardkonfigurasjoner når ikke koden.
- **CVE-2026-84786:** TLS-klienter som kombinerer DANE med klassisk PKI, kan krasje på grunn av en NULL-dereferering. DANE-klienter for SMTP er ifølge advisoryet ikke berørt.

## Sårbarheter publisert sammen med utgivelsen

Fire CVE-er er nevnt i release notes på GitHub, uten at det per 1. desember 2026 finnes en oppføring på OpenSSLs advisory-side eller en publisert CVE-oppføring. Det mangler derfor fortsatt en vurdering per CVE; kun høyeste vurdering per utgivelse er kjent.

- **CVE-2026-120665:** Omgåelse av kontrollen av servernavnet ved ECH etter en `HelloRetryRequest` (4.1.1, 4.0.4).
- **CVE-2026-123780:** Ubegrenset vekst i ECH-transkriptbufferen gjennom gjentatte `ClientHello`-meldinger (4.1.1, 4.0.4).
- **CVE-2026-120667:** Heap-buffer-overløp ved ny koding av bufrede ASN.1-elementer over `INT_MAX` (4.1.1, 4.0.4).
- **CVE-2026-120666:** AES-SIV ignorerer Additional Authenticated Data som overleveres etter klarteksten (4.1.1, 4.0.4, 3.5.10).

Siden 3.5.10 også inneholder CVE-2026-120666 og der høyst når «Low», kommer vurderingen «Moderate» i 4.1.1 og 4.0.4 fra én av de tre sårbarhetene som bare gjelder 4-grenene. Hvilken det er, fremgår foreløpig ikke av kildene (per 1. desember 2026).

## DTLS-rettinger i 4.1.1

4.1.1 retter to feil i DTLS 1.3 som var oppført som Known Issues for 4.1.0: behandlingen av innkommende `KeyUpdate`-meldinger mens egne meldinger som `KeyUpdate`, `NewSessionTicket` eller `CertificateRequest` fortsatt venter (Issue #32878), og tilfeller der en `ACK` ankommer den første sendte flighten før motpartens første flight (Issue #33242). 4.0.4 og 3.5.10 inneholder ikke disse endringene.

## Støttestatus for grenene

Ifølge OpenSSLs Release Strategy (per 1. desember 2026) støttes tre grener: 3.5 som LTS til 8. april 2030, 4.0 til 14. mai 2027 og 4.1 til 23. november 2027. 3.0, 1.1.1 og 1.0.2 får bare sikkerhetsrettinger gjennom den betalte Extended Support. 3.6 er verken oppført som en støttet versjon på Release Strategy-siden eller i nedlastingstabellen, og advisoryene fra november 2026 fastslår at 3.6 ikke ble analysert. Siste versjon i denne grenen var 3.6.5 fra 29. september 2026. De åpne kildene oppgir ikke en uttrykkelig end-of-life-dato for 3.6.

## Kjente problemer

De to Known Issues fra 4.1.0 for DTLS 1.3 (#32878 og #33242) er rettet i 4.1.1. Release notes for de tre versjonene nevner ingen åpne Known Issues (per 1. desember 2026).

## Anbefalt fremgangsmåte

Oppdater innenfor grenen din: 3.5.x til 3.5.10, 4.0.x til 4.0.4 og 4.1.0 til 4.1.1. For systemer som skal driftes over lang tid, er 3.5 det nærliggende valget som eneste LTS-gren. Systemer med OpenSSL 3.6 bør flyttes til en støttet gren, siden 3.6 ikke får noen av disse rettingene. Prioriter tjenester som tilbyr QUIC som server, bruker ECH eller verifiserer CMS- og S/MIME-signaturer med CRL-kontroll. For apparater og distribusjonspakker kommer rettingen gjennom oppdateringen fra den aktuelle produsenten eller distribusjonen; kontroller der hvilken OpenSSL-versjon neste fastvare eller pakke inneholder.

## Kilder

1.  [GitHub: OpenSSL 4.1.1](https://github.com/openssl/openssl/releases/tag/openssl-4.1.1): Release notes med 16 CVE-er, høyeste vurdering «Moderate» og DTLS-1.3-rettingene.

2.  [GitHub: OpenSSL Releases](https://github.com/openssl/openssl/releases): Release notes og dato for 4.0.4 og 3.5.10.

3.  [OpenSSL: Vulnerabilities](https://openssl-library.org/news/vulnerabilities/): Advisories fra 10., 17. og 24. november 2026 med påvirkning, berørte versjoner og FIPS-status.

4.  [OpenSSL Security Advisory fra 10. november 2026](https://openssl-library.org/news/secadv/20261110.txt): fem sårbarheter, varsling av utgivelsene for 1. desember 2026, ikke analyserte grener.

5.  [CVE.org: CVE-2026-124709](https://www.cve.org/CVERecord?id=CVE-2026-124709): QUIC-minnevekst ved avviste strømmer, CISA-ADP CVSS 3.1 7.5.

6.  [CVE.org: CVE-2026-84785](https://www.cve.org/CVERecord?id=CVE-2026-84785): QUIC-fragmentreassembly, CISA-ADP CVSS 3.1 6.5.

7.  [OpenSSL: Release Strategy](https://openssl-library.org/policies/releasestrat/): støttefrister for 3.5 (LTS), 4.0 og 4.1.

8.  [OpenSSL: Downloads](https://openssl-library.org/source/): støttede grener og informasjon om at versjoner som ikke er oppført, ikke lenger får støtte.

9.  [SEPPmail 15.0.7, 15.1.0 og 15.1.0.1](/blog/seppmail-releases-15-1-0-1): eksempel på et apparat som leverer OpenSSL 3.5 med fastvareoppdateringen.

10.  [Teste SMTP under Linux](/blog/smtp-verbindung-testen-linux): TLS-tester mot e-postservere med OpenSSL-verktøy.
