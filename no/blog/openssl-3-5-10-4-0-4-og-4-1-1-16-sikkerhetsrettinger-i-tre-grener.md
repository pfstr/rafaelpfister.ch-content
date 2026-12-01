---
title: "OpenSSL 3.5.10, 4.0.4 og 4.1.1: 16 sikkerhetsrettinger i tre grener"
navTitle: "OpenSSL 4.1.1"
description: "OpenSSL 4.1.1, 4.0.4 og LTS-utgivelsen 3.5.10 ble utgitt 1. desember 2026 og retter opptil 16 CVE-er, særlig i QUIC, ECH, AES-GCM-SIV og sertifikatkontroll. Driftsansvarlige og pakkeansvarlige bør oppdatere til den nye versjonen i sin gren; 3.6 er ikke lenger oppført blant de støttede versjonene."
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
url: https://rafaelpfister.ch/no/blog/openssl-3-5-10-4-0-4-og-4-1-1-16-sikkerhetsrettinger-i-tre-grener
translationSourceHash: 6a3c566ac84d425b220c7f7503a3cb3053ccb2b53a5788ce5342be337043b3e4
translationModel: gpt-5.6-terra
translatedAt: 2026-12-01T15:26:20.051Z
translationReview: required
---

# OpenSSL 3.5.10, 4.0.4 og 4.1.1: 16 sikkerhetsrettinger i tre grener

OpenSSL-prosjektet publiserte versjonene 4.1.1, 4.0.4 og 3.5.10 1. desember 2026. Dette er rene patchutgivelser: 4.1.1 og 4.0.4 retter 16 CVE-er hver, mens 3.5.10 retter 13. Tre sårbarheter i 4.1.1 og 4.0.4 gjelder Encrypted Client Hello (ECH) og ASN.1-koding, mens de øvrige gjelder QUIC, AES-GCM-SIV, AES-SIV, DANE, CMS og CRL-kontroll. Den mest alvorlige rettede sårbarheten er klassifisert av prosjektet som «Moderate» i 4.1.1 og 4.0.4, og som «Low» i 3.5.10. 4.1.1 retter i tillegg to kjente DTLS 1.3-problemer fra 4.1.0. Utgivelsene er rettet mot alle som bygger OpenSSL selv eller leverer det med applikasjoner, samt driftsansvarlige for systemer og apparater der produsenten integrerer OpenSSL; for e-postgatewayer som SEPPmail kommer de nye versjonene først med en fastvareoppdatering fra produsenten (se for eksempel [SEPPmail 15.0.7, 15.1.0 og 15.1.0.1](/blog/seppmail-releases-15-1-0-1), der OpenSSL 3.5.8 ble innført).

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| 3.5.10 | 01.12.2026 | Patchutgivelse (LTS) | 13 CVE-er, høyeste klassifisering «Low», støtte til 08.04.2030 |
| 4.0.4 | 01.12.2026 | Patchutgivelse | 16 CVE-er inkludert ECH og ASN.1, høyeste klassifisering «Moderate», støtte til 14.05.2027 |
| 4.1.1 | 01.12.2026 | Patchutgivelse | som 4.0.4, i tillegg to DTLS 1.3-rettinger (Known Issues fra 4.1.0), støtte til 23.11.2027 |

## Sikkerhetsrettinger kunngjort på forhånd

OpenSSL publiserte allerede tolv av sårbarhetene før utgivelsen i tre advisories (10., 17. og 24. november 2026), og kunngjorde samtidig at utgivelsene med rettingene ville følge 1. desember 2026. Frem til da var rettingene bare tilgjengelige i Git-repositoriet. Alle tolv er klassifisert som «Low» og gjelder grenene 4.1, 4.0 og 3.5. Ifølge advisoryene ligger den berørte koden utenfor FIPS-modulgrensen i alle tilfellene; FIPS-modulene er ikke berørt.

**QUIC:**

- **CVE-2026-88822:** Automatisk oppdagelse av peer-adressen bruker uinitialiserte bytes på stakken. Følgene er en ugyldig adresse, forstyrrede forbindelser og mulig eksponering av stakkdata for observatører i nettverket.
- **CVE-2026-95691:** En ondsinnet server kan utløse en use-after-free-lesetilgang i QUIC-klienten gjennom gjensendte `CRYPTO`-rammer (denial of service eller lekkasje av noen få byte med heap-data).
- **CVE-2026-124709:** En QUIC-server som avviser strømmer åpnet av motparten, beholder tilstanden deres til forbindelsen avsluttes dersom peeren tilbakestiller dem. En klient kan dermed la serverens minne vokse ubegrenset; standardkonfigurasjonen når denne koden. CISA vurderer sårbarheten i CVE-oppføringen til CVSS 3.1 7.5, Exploitation «none».
- **CVE-2026-84785:** Mange strømfragmenter utenfor rekkefølge kan tømme minnet på en server. Bare applikasjoner som godtar innkommende strømmer er berørt; standardpolicyen avviser dem. CISA-vurdering i CVE-oppføringen: CVSS 3.1 6.5, Exploitation «none».
- **CVE-2026-107494:** En ubegrenset kø for `RETIRE_CONNECTION_ID`-rammer gjør det mulig for en ondsinnet peer å utløse en out-of-memory-tilstand.

**Kryptografi og sertifikater:**

- **CVE-2026-88823:** AES-GCM-SIV behandler en AAD-oppdatering med lengde null som en tilbakestilling av alle tidligere overførte Additional Authenticated Data. Disse dataene er da ikke lenger beskyttet og kan forfalskes.
- **CVE-2026-95692:** AES-GCM-SIV leser utenfor bufferen ved en for kort IV og forkorter en for lang IV i stedet for å avvise den. Dette svekker bindingen mellom IV og tagg.
- **CVE-2026-107496:** `CMS_encrypt()` havner i en uendelig løkke dersom et manipulert EC-sertifikat angir gruppeorden 1. Fra 4.0 er bare bygg med `enable-ec_explicit_curves` berørt. Sårbarheten gjelder også 3.0, 1.1.1 og 1.0.2; rettinger for disse (3.0.24, 1.1.1zk, 1.0.2zt) får bare kunder med Premium Support.
- **CVE-2026-121482:** Applikasjoner som verifiserer CMS- eller PKCS#7-SignedData med aktivert CRL-kontroll, kan drives til høy CPU-belastning med en preparert melding. For gatewayer som validerer S/MIME-signaturer med CRL-kontroll, er denne sårbarheten den mest relevante i pakken.
- **CVE-2026-107493:** Use-after-free i `PEM_X509_INFO_read_bio_ex()` når en applikasjon overleverer en eksisterende stack og bruker den videre etter en mislykket leseoperasjon. OpenSSLs egne kallere er ikke berørt.

**TLS og DANE:**

- **CVE-2026-35190:** Servere som setter `SSL_CTX_set_cert_flags()` med `SSL_CERT_FLAG_SUITEB_128_LOS` og lar TLS 1.3 være aktivert, leser forbi en statisk matrise under behandling av key share. Data sendes ikke til klienten; i herdede bygg kan prosessen krasje. Standardkonfigurasjoner når ikke koden.
- **CVE-2026-84786:** TLS-klienter som kombinerer DANE med klassisk PKI, kan krasje på grunn av en NULL-dereferering. DANE-klienter for SMTP er ifølge advisoryen ikke berørt.

## Sårbarheter publisert sammen med utgivelsen

Release Notes på GitHub nevner fire CVE-er som per 1. desember 2026 ikke har en oppføring på OpenSSLs advisory-side eller en publisert CVE-oppføring. Derfor mangler det foreløpig en klassifisering per CVE; bare den høyeste klassifiseringen per utgivelse er kjent.

- **CVE-2026-120665:** Omgåelse av kontroll av servernavn ved ECH etter en `HelloRetryRequest` (4.1.1, 4.0.4).
- **CVE-2026-123780:** Ubegrenset vekst i ECH-transkriptbufferen ved gjentatte `ClientHello`-meldinger (4.1.1, 4.0.4).
- **CVE-2026-120667:** Heap-bufferoverløp ved ny koding av mellomlagrede ASN.1-elementer over `INT_MAX` (4.1.1, 4.0.4).
- **CVE-2026-120666:** AES-SIV ignorerer Additional Authenticated Data som overføres etter klarteksten (4.1.1, 4.0.4, 3.5.10).

Ettersom 3.5.10 også inneholder CVE-2026-120666 og der maksimalt når «Low», kommer klassifiseringen «Moderate» i 4.1.1 og 4.0.4 fra én av de tre sårbarhetene som bare gjelder 4-grenene. Hvilken det er, fremgår ennå ikke av kildene (per 1. desember 2026).

## DTLS-rettinger i 4.1.1

4.1.1 retter to feil i DTLS 1.3 som var oppført som Known Issues for 4.1.0: behandlingen av innkommende `KeyUpdate`-meldinger mens egne meldinger som `KeyUpdate`, `NewSessionTicket` eller `CertificateRequest` fortsatt venter (Issue #32878), og tilfellet der en `ACK` ankommer den første sendte flighten før motpartens første flight (Issue #33242). 4.0.4 og 3.5.10 inneholder ikke disse endringene.

## Støttestatus for grenene

Ifølge OpenSSLs Release Strategy (per 1. desember 2026) støttes tre grener: 3.5 som LTS til 8. april 2030, 4.0 til 14. mai 2027 og 4.1 til 23. november 2027. 3.0, 1.1.1 og 1.0.2 får sikkerhetsrettinger bare gjennom betalt Extended Support. 3.6 er verken oppført som en støttet versjon på Release Strategy-siden eller i nedlastingstabellen, og advisoryene fra november 2026 fastslår at 3.6 ikke ble analysert. Den siste versjonen av denne grenen var 3.6.5 fra 29. september 2026. De åpne kildene oppgir ingen uttrykkelig end-of-life-dato for 3.6.

## Kjente problemer

De to Known Issues fra 4.1.0 for DTLS 1.3 (#32878 og #33242) er rettet i 4.1.1. Release Notes for de tre versjonene oppgir ingen åpne Known Issues (per 1. desember 2026).

## Anbefalt fremgangsmåte

Oppdater innenfor grenen din: 3.5.x til 3.5.10, 4.0.x til 4.0.4 og 4.1.0 til 4.1.1. For systemer i langsiktig drift er 3.5 det nærliggende valget som eneste LTS-gren. Systemer med OpenSSL 3.6 bør flyttes til en støttet gren, siden 3.6 ikke får noen av disse rettingene. Prioriter tjenester som tilbyr QUIC som server, bruker ECH eller verifiserer CMS- og S/MIME-signaturer med CRL-kontroll. For apparater og distribusjonspakker kommer rettingen gjennom oppdateringen fra den aktuelle produsenten eller distribusjonen; kontroller der hvilken OpenSSL-versjon neste fastvare eller pakke inneholder.

## Kilder

1.  [GitHub: OpenSSL 4.1.1](https://github.com/openssl/openssl/releases/tag/openssl-4.1.1): Release Notes med 16 CVE-er, høyeste klassifisering «Moderate» og DTLS 1.3-rettingene.

2.  [GitHub: OpenSSL Releases](https://github.com/openssl/openssl/releases): Release Notes og dato for 4.0.4 og 3.5.10.

3.  [OpenSSL: Vulnerabilities](https://openssl-library.org/news/vulnerabilities/): Advisories fra 10., 17. og 24. november 2026 med påvirkning, berørte versjoner og FIPS-status.

4.  [OpenSSL Security Advisory fra 10. november 2026](https://openssl-library.org/news/secadv/20261110.txt): fem sårbarheter, kunngjøring av utgivelsene for 1. desember 2026, ikke analyserte grener.

5.  [CVE.org: CVE-2026-124709](https://www.cve.org/CVERecord?id=CVE-2026-124709): QUIC-minnevekst ved avviste strømmer, CISA-ADP CVSS 3.1 7.5.

6.  [CVE.org: CVE-2026-84785](https://www.cve.org/CVERecord?id=CVE-2026-84785): QUIC-fragmentreassemblering, CISA-ADP CVSS 3.1 6.5.

7.  [OpenSSL: Release Strategy](https://openssl-library.org/policies/releasestrat/): støttefrister for 3.5 (LTS), 4.0 og 4.1.

8.  [OpenSSL: Downloads](https://openssl-library.org/source/): støttede grener og merknad om at versjoner som ikke er oppført, ikke lenger får støtte.

9.  [SEPPmail 15.0.7, 15.1.0 og 15.1.0.1](/blog/seppmail-releases-15-1-0-1): eksempel på et apparat som leverer OpenSSL 3.5 med fastvareoppdateringen.

10.  [Teste SMTP på Linux](/blog/smtp-verbindung-testen-linux): TLS-tester mot e-postservere med OpenSSL-verktøy.
