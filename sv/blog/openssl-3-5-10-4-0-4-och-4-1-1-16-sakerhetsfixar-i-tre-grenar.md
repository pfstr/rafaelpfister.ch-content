---
title: "OpenSSL 3.5.10, 4.0.4 och 4.1.1: 16 säkerhetsfixar i tre grenar"
navTitle: "OpenSSL 4.1.1"
description: "OpenSSL 4.1.1, 4.0.4 och LTS-versionen 3.5.10 släpptes den 1 december 2026 och åtgärdar upp till 16 CVE:er, framför allt i QUIC, ECH, AES-GCM-SIV och certifikatvalidering. Driftansvariga och paketansvariga bör uppdatera till den nya versionen i sin gren; 3.6 anges inte längre bland de versioner som stöds."
date: "2026-12-01"
kategorie: "säkerhet"
timeToRead: "6 min lästid"
themen:
  - e-mail-verschluesselung
produkte:
  - "openssl"
protokolle:
  - "releases"
  - "tls"
slug: "openssl-3-5-10-4-0-4-och-4-1-1-16-sakerhetsfixar-i-tre-grenar"
translationId: article-4025ee079d05a9ce
translationOf: openssl-4-1-1
translationSourceHash: 9e8845a9e3a363827f8994c29681976ec7c38f819af69edb1ef1242bbba478aa
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:22:52.400Z
translationReview: required
url: https://rafaelpfister.ch/sv/blog/openssl-3-5-10-4-0-4-och-4-1-1-16-sakerhetsfixar-i-tre-grenar
---

# OpenSSL 3.5.10, 4.0.4 och 4.1.1: 16 säkerhetsfixar i tre grenar

OpenSSL-projektet släppte versionerna 4.1.1, 4.0.4 och 3.5.10 den 1 december 2026. Det är rena patchversioner: 4.1.1 och 4.0.4 åtgärdar 16 CVE:er vardera, medan 3.5.10 åtgärdar 13. Tre sårbarheter i 4.1.1 och 4.0.4 berör Encrypted Client Hello (ECH) och ASN.1-kodning, medan de övriga berör QUIC, AES-GCM-SIV, AES-SIV, DANE, CMS och CRL-kontroll. Projektet klassar den allvarligaste åtgärdade sårbarheten som ”Moderate” i 4.1.1 och 4.0.4, och som ”Low” i 3.5.10. 4.1.1 åtgärdar dessutom två kända DTLS-1.3-problem från 4.1.0. Versionerna riktar sig till alla som bygger OpenSSL själva eller levererar det med applikationer, samt till driftansvariga för system och appliances vars tillverkare integrerar OpenSSL; för e-postgateways som SEPPmail kommer de nya versionerna först med en firmwareuppdatering från tillverkaren (se till exempel [SEPPmail 15.0.7, 15.1.0 och 15.1.0.1](/blog/seppmail-releases-15-1-0-1), där OpenSSL 3.5.8 introducerades).

## Versionerna i korthet

| Version | Datum | Typ | Huvudpunkter |
|---|---|---|---|
| 3.5.10 | 01.12.2026 | Patchversion (LTS) | 13 CVE:er, högsta klassificering ”Low”, support till 08.04.2030 |
| 4.0.4 | 01.12.2026 | Patchversion | 16 CVE:er inklusive ECH och ASN.1, högsta klassificering ”Moderate”, support till 14.05.2027 |
| 4.1.1 | 01.12.2026 | Patchversion | som 4.0.4, plus två DTLS-1.3-fixar (Known Issues från 4.1.0), support till 23.11.2027 |

## Säkerhetsfixar som tillkännagavs i förväg

Tolv av sårbarheterna publicerade OpenSSL redan före releasen i tre rådgivningar (10, 17 och 24 november 2026), med beskedet att versionerna med fixarna skulle följa den 1 december 2026. Fram till dess fanns fixarna endast i Git-repositoriet. Alla tolv klassas som ”Low” och berör respektive gren 4.1, 4.0 och 3.5. Enligt rådgivningarna ligger den berörda koden i samtliga fall utanför FIPS-modulgränsen; FIPS-modulerna påverkas inte.

**QUIC:**

- **CVE-2026-88822:** Automatisk identifiering av peer-adressen använder oinitierade stackbytes. Följden blir en ogiltig adress, störda anslutningar och möjlig exponering av stackdata för observatörer i nätverket.
- **CVE-2026-95691:** En skadlig server kan via återsända `CRYPTO`-ramar utlösa en use-after-free-läsning i QUIC-klienten (denial of service eller läckage av några få byte heapdata).
- **CVE-2026-124709:** En QUIC-server som avvisar strömmar som öppnas av motparten behåller deras tillstånd till anslutningens slut om peeren återställer dem. En klient kan därmed få serverns minnesanvändning att växa obegränsat; standardkonfigurationen når denna kodväg. CISA bedömer sårbarheten i CVE-posten till CVSS 3.1 7.5, Exploitation ”none”.
- **CVE-2026-84785:** Många fragment av strömmar i fel ordning kan tömma en servers minne. Endast applikationer som accepterar inkommande strömmar påverkas; standardpolicyn avvisar dem. CISA-bedömning i CVE-posten: CVSS 3.1 6.5, Exploitation ”none”.
- **CVE-2026-107494:** En obegränsad kö för `RETIRE_CONNECTION_ID`-ramar gör att en skadlig peer kan orsaka ett out-of-memory-tillstånd.

**Kryptografi och certifikat:**

- **CVE-2026-88823:** AES-GCM-SIV behandlar en AAD-uppdatering med längden noll som en återställning av alla tidigare överlämnade Additional Authenticated Data. Dessa data skyddas då inte längre och kan förfalskas.
- **CVE-2026-95692:** AES-GCM-SIV läser utanför bufferten vid ett för kort IV och kapar ett för långt IV i stället för att avvisa det. Det försvagar bindningen mellan IV och tagg.
- **CVE-2026-107496:** `CMS_encrypt()` hamnar i en oändlig slinga när ett manipulerat EC-certifikat anger gruppordningen 1. Från och med 4.0 påverkas endast byggen med `enable-ec_explicit_curves`. Sårbarheten berör även 3.0, 1.1.1 och 1.0.2; fixar för dessa (3.0.24, 1.1.1zk, 1.0.2zt) får endast kunder med Premium Support.
- **CVE-2026-121482:** Applikationer som verifierar CMS- eller PKCS#7-SignedData med aktiverad CRL-kontroll kan med ett preparerat meddelande drivas till hög CPU-belastning. För gateways som validerar S/MIME-signaturer med CRL-kontroll är detta den mest relevanta sårbarheten i paketet.
- **CVE-2026-107493:** Use-after-free i `PEM_X509_INFO_read_bio_ex()` när en applikation överlämnar en befintlig stack och fortsätter att använda den efter en misslyckad läsoperation. OpenSSL:s egna anropare påverkas inte.

**TLS och DANE:**

- **CVE-2026-35190:** Servrar som sätter `SSL_CTX_set_cert_flags()` med `SSL_CERT_FLAG_SUITEB_128_LOS` och lämnar TLS 1.3 aktiverat läser förbi en statisk array vid bearbetning av Key Share. Data skickas inte till klienten; i härdade byggen kan processen krascha. Standardkonfigurationer når inte koden.
- **CVE-2026-84786:** TLS-klienter som kombinerar DANE med klassisk PKI kan krascha genom en NULL-dereferens. DANE-klienter för SMTP påverkas enligt rådgivningen inte.

## Sårbarheter som publicerades först med releasen

Fyra CVE:er anges i release notes på GitHub, utan att det per den 1 december 2026 finns en post på OpenSSL:s rådgivningssida eller en publicerad CVE-post för dem. Därför saknas ännu en klassificering per CVE; endast den högsta klassificeringen per release är känd.

- **CVE-2026-120665:** Kringgående av kontrollen av servernamnet vid ECH efter ett `HelloRetryRequest` (4.1.1, 4.0.4).
- **CVE-2026-123780:** Obegränsad tillväxt av ECH-transkriptbufferten genom upprepade `ClientHello`-meddelanden (4.1.1, 4.0.4).
- **CVE-2026-120667:** Heap-bufferöverskridning vid omkodning av cachelagrade ASN.1-element över `INT_MAX` (4.1.1, 4.0.4).
- **CVE-2026-120666:** AES-SIV ignorerar Additional Authenticated Data som överlämnas efter klartexten (4.1.1, 4.0.4, 3.5.10).

Eftersom 3.5.10 även innehåller CVE-2026-120666 och där som högst når ”Low”, kommer klassificeringen ”Moderate” i 4.1.1 och 4.0.4 från en av de tre sårbarheter som endast berör 4-grenarna. Vilken det är framgår ännu inte av källorna (per den 1 december 2026).

## DTLS-fixar i 4.1.1

4.1.1 korrigerar två fel i DTLS 1.3 som för 4.1.0 listades som Known Issues: hanteringen av inkommande `KeyUpdate`-meddelanden medan egna meddelanden som `KeyUpdate`, `NewSessionTicket` eller `CertificateRequest` fortfarande väntar (Issue #32878), samt fallet där en `ACK` anländer för den första skickade flighten före motpartens första flight (Issue #33242). 4.0.4 och 3.5.10 innehåller inte dessa ändringar.

## Supportstatus för grenarna

Enligt OpenSSL:s Release Strategy (per den 1 december 2026) stöds tre grenar: 3.5 som LTS till den 8 april 2030, 4.0 till den 14 maj 2027 och 4.1 till den 23 november 2027. 3.0, 1.1.1 och 1.0.2 får säkerhetsfixar endast genom den avgiftsbelagda Extended Support. 3.6 anges varken på sidan Release Strategy eller i nedladdningstabellen som en version som stöds, och rådgivningarna från november 2026 konstaterar att 3.6 inte analyserades. Den senaste versionen i denna gren var 3.6.5 från den 29 september 2026. De öppnade källorna anger inget uttryckligt end-of-life-datum för 3.6.

## Kända problem

De två Known Issues i 4.1.0 för DTLS 1.3 (#32878 och #33242) är åtgärdade med 4.1.1. Release notes för de tre versionerna nämner inga öppna Known Issues (per den 1 december 2026).

## Rekommenderat tillvägagångssätt

Uppdatera inom din gren: 3.5.x till 3.5.10, 4.0.x till 4.0.4 och 4.1.0 till 4.1.1. För system som drivs långsiktigt är 3.5 det självklara valet som enda LTS-gren. System med OpenSSL 3.6 bör flyttas till en gren som stöds, eftersom 3.6 inte får någon av dessa fixar. Prioritera tjänster som erbjuder QUIC som server, använder ECH eller verifierar CMS- och S/MIME-signaturer med CRL-kontroll. För appliances och distributionspaket kommer fixen via uppdateringen från respektive tillverkare eller distribution; kontrollera där vilken OpenSSL-version nästa firmware eller paket innehåller.

## Källor

1.  [GitHub: OpenSSL 4.1.1](https://github.com/openssl/openssl/releases/tag/openssl-4.1.1): Release notes med 16 CVE:er, högsta klassificering ”Moderate” och DTLS-1.3-fixarna.

2.  [GitHub: OpenSSL Releases](https://github.com/openssl/openssl/releases): Release notes och datum för 4.0.4 och 3.5.10.

3.  [OpenSSL: Vulnerabilities](https://openssl-library.org/news/vulnerabilities/): Rådgivningar från den 10, 17 och 24 november 2026 med påverkan, berörda versioner och FIPS-status.

4.  [OpenSSL Security Advisory från den 10 november 2026](https://openssl-library.org/news/secadv/20261110.txt): fem sårbarheter, tillkännagivande av releaserna den 1 december 2026, ej analyserade grenar.

5.  [CVE.org: CVE-2026-124709](https://www.cve.org/CVERecord?id=CVE-2026-124709): QUIC-minnestillväxt vid avvisade strömmar, CISA-ADP CVSS 3.1 7.5.

6.  [CVE.org: CVE-2026-84785](https://www.cve.org/CVERecord?id=CVE-2026-84785): QUIC-fragmentåtermontering, CISA-ADP CVSS 3.1 6.5.

7.  [OpenSSL: Release Strategy](https://openssl-library.org/policies/releasestrat/): Supportperioder för 3.5 (LTS), 4.0 och 4.1.

8.  [OpenSSL: Downloads](https://openssl-library.org/source/): Grenar som stöds och information om att versioner som inte listas inte längre får support.

9.  [SEPPmail 15.0.7, 15.1.0 och 15.1.0.1](/blog/seppmail-releases-15-1-0-1): Exempel på en appliance som levererar OpenSSL 3.5 med firmwareuppdateringen.

10.  [Testa SMTP på Linux](/blog/smtp-verbindung-testen-linux): TLS-tester mot e-postservrar med OpenSSL-verktyg.
