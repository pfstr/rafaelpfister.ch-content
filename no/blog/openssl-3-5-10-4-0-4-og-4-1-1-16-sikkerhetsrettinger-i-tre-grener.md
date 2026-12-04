---
title: "OpenSSL 3.5.10, 4.0.4 og 4.1.1: 16 sikkerhetsfikser i tre grener"
navTitle: "OpenSSL 4.1.1"
description: "OpenSSL 4.1.1, 4.0.4 og LTS-utgaven 3.5.10 ble lansert 1. desember 2026 og retter opptil 16 CVE-er, særlig i QUIC, ECH, AES-GCM-SIV og sertifikatkontroll. Operatører og pakkeansvarlige bør oppdatere til den nye versjonen i sin gren; 3.6 er ikke lenger oppført blant de støttede versjonene."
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
translationSourceHash: 9e8845a9e3a363827f8994c29681976ec7c38f819af69edb1ef1242bbba478aa
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:23:19.464Z
translationReview: required
url: https://rafaelpfister.ch/no/blog/openssl-3-5-10-4-0-4-og-4-1-1-16-sikkerhetsrettinger-i-tre-grener
---

# OpenSSL 3.5.10, 4.0.4 og 4.1.1: 16 sikkerhetsfikser i tre grener

OpenSSL-prosjektet lanserte versjonene 4.1.1, 4.0.4 og 3.5.10 1. desember 2026. Dette er rene patch-utgivelser: 4.1.1 og 4.0.4 retter 16 CVE-er hver, mens 3.5.10 retter 13. Tre sårbarheter i 4.1.1 og 4.0.4 gjelder Encrypted Client Hello (ECH) og ASN.1-koding, mens de øvrige gjelder QUIC, AES-GCM-SIV, AES-SIV, DANE, CMS og CRL-kontroll. Prosjektet klassifiserer den alvorligste rettede sårbarheten som «Moderate» i 4.1.1 og 4.0.4, og som «Low» i 3.5.10. 4.1.1 retter i tillegg to kjente DTLS-1.3-problemer fra 4.1.0. Utgivelsene er rettet mot alle som bygger OpenSSL selv eller leverer det med applikasjoner, samt operatører av systemer og appliances der produsenten inkluderer OpenSSL; for e-postgatewayer som SEPPmail kommer de nye versjonene først med en fastvareoppdatering fra produsenten (se for eksempel [SEPPmail 15.0.7, 15.1.0 og 15.1.0.1](/blog/seppmail-releases-15-1-0-1), der OpenSSL 3.5.8 ble introdusert).

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| 3.5.10 | 01.12.2026 | Patch-utgivelse (LTS) | 13 CVE-er, høyeste klassifisering «Low», støtte til 08.04.2030 |
| 4.0.4 | 01.12.2026 | Patch-utgivelse | 16 CVE-er inkludert ECH og ASN.1, høyeste klassifisering «Moderate», støtte til 14.05.2027 |
| 4.1.1 | 01.12.2026 | Patch-utgivelse | som 4.0.4, i tillegg to DTLS-1.3-fikser (Known Issues fra 4.1.0), støtte til 23.11.2027 |

## Sikkerhetsfikser annonsert på forhånd

OpenSSL publiserte allerede før utgivelsen tolv av sårbarhetene i tre rådgivninger (10., 17. og 24. november 2026), og kunngjorde at utgivelsene med fiksene ville følge 1. desember 2026. Frem til da var fiksene bare tilgjengelige i Git-repositoriet. Alle tolv er klassifisert som «Low» og gjelder grenene 4.1, 4.0 og 3.5. Ifølge rådgivningene ligger den berørte koden utenfor FIPS-modulgrensen i alle tilfellene; FIPS-modulene er ikke berørt.

**QUIC:**

- **CVE-2026-88822:** Automatisk gjenkjenning av peer-adressen bruker uinitialiserte stack-bytes. Følgene er en ugyldig adresse, forstyrrede forbindelser og mulig eksponering av stack-data overfor observatører i nettverket.
- **CVE-2026-95691:** En ondsinnet server kan utløse en use-after-free-lesetilgang i QUIC-klienten via gjentatte `CRYPTO`-rammer (denial of service eller lekkasje av noen få byte med heap-data).
- **CVE-2026-124709:** En QUIC-server som avviser strømmer åpnet av motparten, beholder tilstanden deres til forbindelsen avsluttes dersom peeren tilbakestiller dem. En klient kan dermed la serverens minneforbruk vokse ubegrenset; standardkonfigurasjonen når denne koden. CISA vurderer sårbarheten i CVE-oppføringen til CVSS 3.1 7.5, utnyttelse «none».
- **CVE-2026-84785:** Mange strømfragmenter som kommer utenfor rekkefølge, kan tømme en servers minne. Bare applikasjoner som aksepterer innkommende strømmer er berørt; standardpolicyen avviser dem. CISA-vurdering i CVE-oppføringen: CVSS 3.1 6.5, utnyttelse «none».
- **CVE-2026-107494:** En ubegrenset kø for `RETIRE_CONNECTION_ID`-rammer gjør at en ondsinnet peer kan forårsake en out-of-memory-tilstand.

**Kryptografi og sertifikater:**

- **CVE-2026-88823:** AES-GCM-SIV behandler en AAD-oppdatering med lengde null som en tilbakestilling av alle tidligere overførte Additional Authenticated Data. Disse dataene er da ikke lenger beskyttet og kan forfalskes.
- **CVE-2026-95692:** AES-GCM-SIV leser utenfor bufferen ved en for kort IV og avkorter en for lang IV i stedet for å avvise den. Det svekker bindingen mellom IV og tag.
- **CVE-2026-107496:** `CMS_encrypt()` havner i en uendelig løkke dersom et manipulert EC-sertifikat angir gruppeorden 1. Fra 4.0 er kun bygg med `enable-ec_explicit_curves` berørt. Sårbarheten gjelder også 3.0, 1.1.1 og 1.0.2; fiksene for disse (3.0.24, 1.1.1zk, 1.0.2zt) får bare kunder med Premium Support.
- **CVE-2026-121482:** Applikasjoner som verifiserer CMS- eller PKCS#7-SignedData med aktivert CRL-kontroll, kan med en preparert melding drives til høy CPU-belastning. For gatewayer som validerer S/MIME-signaturer med CRL-kontroll, er denne sårbarheten den mest relevante i pakken.
- **CVE-2026-107493:** Use-after-free i `PEM_X509_INFO_read_bio_ex()` når en applikasjon overleverer en eksisterende stack og fortsetter å bruke den etter en mislykket leseoperasjon. OpenSSLs egne kallere er ikke berørt.

**TLS og DANE:**

- **CVE-2026-35190:** Servere som setter `SSL_CTX_set_cert_flags()` med `SSL_CERT_FLAG_SUITEB_128_LOS` og lar TLS 1.3 være aktivert, leser forbi et statisk array under key-share-behandling. Data sendes ikke til klienten; i herdede bygg kan prosessen krasje. Standardkonfigurasjoner når ikke koden.
- **CVE-2026-84786:** TLS-klienter som kombinerer DANE med klassisk PKI, kan krasje på grunn av en NULL-dereferering. DANE-klienter for SMTP er ifølge rådgivningen ikke berørt.

## Sårbarheter publisert sammen med utgivelsen

Fire CVE-er er oppført i utgivelsesnotatene på GitHub, uten at det per 1. desember 2026 finnes en oppføring om dem på OpenSSLs rådgivningsside eller en publisert CVE-oppføring. Derfor mangler fortsatt en klassifisering per CVE; bare den høyeste klassifiseringen per utgivelse er kjent.

- **CVE-2026-120665:** Omgåelse av kontrollen av servernavnet ved ECH etter en `HelloRetryRequest` (4.1.1, 4.0.4).
- **CVE-2026-123780:** Ubegrenset vekst i ECH-transkriptbufferen gjennom gjentatte `ClientHello`-meldinger (4.1.1, 4.0.4).
- **CVE-2026-120667:** Heap-bufferoverløp ved ny koding av mellomlagrede ASN.1-elementer over `INT_MAX` (4.1.1, 4.0.4).
- **CVE-2026-120666:** AES-SIV ignorerer Additional Authenticated Data som overføres etter klarteksten (4.1.1, 4.0.4, 3.5.10).

Siden 3.5.10 også inneholder CVE-2026-120666 og der høyst oppnår «Low», kommer klassifiseringen «Moderate» i 4.1.1 og 4.0.4 fra én av de tre sårbarhetene som bare gjelder 4-grenene. Hvilken det er, fremgår ennå ikke av kildene (per 1. desember 2026).

## DTLS-fikser i 4.1.1

4.1.1 retter to feil i DTLS 1.3 som var ført opp som Known Issues for 4.1.0: håndteringen av innkommende `KeyUpdate`-meldinger så lenge egne meldinger som `KeyUpdate`, `NewSessionTicket` eller `CertificateRequest` fortsatt venter (Issue #32878), og tilfellet der en `ACK` ankommer den første sendte flighten før motpartens første flight (Issue #33242). 4.0.4 og 3.5.10 inneholder ikke disse endringene.

## Støttestatus for grenene

Ifølge OpenSSLs Release Strategy (per 1. desember 2026) støttes tre grener: 3.5 som LTS til 8. april 2030, 4.0 til 14. mai 2027 og 4.1 til 23. november 2027. 3.0, 1.1.1 og 1.0.2 får kun sikkerhetsfikser gjennom den betalte Extended Support. 3.6 er verken oppført som støttet versjon på Release Strategy-siden eller i nedlastingstabellen, og rådgivningene fra november 2026 slår fast at 3.6 ikke ble analysert. Den siste versjonen i denne grenen var 3.6.5 fra 29. september 2026. De åpne kildene oppgir ingen uttrykkelig end-of-life-dato for 3.6.

## Kjente problemer

De to Known Issues fra 4.1.0 knyttet til DTLS 1.3 (#32878 og #33242) er rettet i 4.1.1. Utgivelsesnotatene for de tre versjonene nevner ingen åpne Known Issues (per 1. desember 2026).

## Anbefalt fremgangsmåte

Oppdater innenfor grenen din: 3.5.x til 3.5.10, 4.0.x til 4.0.4 og 4.1.0 til 4.1.1. For systemer som skal driftes langsiktig, er 3.5 som eneste LTS-gren det naturlige valget. Systemer med OpenSSL 3.6 bør flyttes til en støttet gren, siden 3.6 ikke får noen av disse fiksene. Prioriter tjenester som tilbyr QUIC som server, bruker ECH eller verifiserer CMS- og S/MIME-signaturer med CRL-kontroll. For appliances og distribusjonspakker kommer fiksen gjennom oppdateringen fra den aktuelle produsenten eller distribusjonen; kontroller der hvilken OpenSSL-versjon neste fastvare eller pakke inneholder.

## Kilder

1.  [GitHub: OpenSSL 4.1.1](https://github.com/openssl/openssl/releases/tag/openssl-4.1.1): Utgivelsesnotater med 16 CVE-er, høyeste klassifisering «Moderate» og DTLS-1.3-fiksene.

2.  [GitHub: OpenSSL Releases](https://github.com/openssl/openssl/releases): Utgivelsesnotater og dato for 4.0.4 og 3.5.10.

3.  [OpenSSL: Vulnerabilities](https://openssl-library.org/news/vulnerabilities/): Rådgivninger fra 10., 17. og 24. november 2026 med påvirkning, berørte versjoner og FIPS-status.

4.  [OpenSSL Security Advisory fra 10. november 2026](https://openssl-library.org/news/secadv/20261110.txt): fem sårbarheter, kunngjøring av utgivelsene 1. desember 2026, ikke-analyserte grener.

5.  [CVE.org: CVE-2026-124709](https://www.cve.org/CVERecord?id=CVE-2026-124709): QUIC-minnevekst ved avviste strømmer, CISA-ADP CVSS 3.1 7.5.

6.  [CVE.org: CVE-2026-84785](https://www.cve.org/CVERecord?id=CVE-2026-84785): QUIC-fragmentgjenoppbygging, CISA-ADP CVSS 3.1 6.5.

7.  [OpenSSL: Release Strategy](https://openssl-library.org/policies/releasestrat/): Støttefrister for 3.5 (LTS), 4.0 og 4.1.

8.  [OpenSSL: Downloads](https://openssl-library.org/source/): Støttede grener og merknad om at versjoner som ikke er oppført, ikke lenger får støtte.

9.  [SEPPmail 15.0.7, 15.1.0 og 15.1.0.1](/blog/seppmail-releases-15-1-0-1): Eksempel på en appliance som leverer OpenSSL 3.5 med fastvareoppdateringen.

10.  [Teste SMTP under Linux](/blog/smtp-verbindung-testen-linux): TLS-tester mot e-postservere med OpenSSL-verktøy.
