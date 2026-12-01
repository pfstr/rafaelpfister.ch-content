---
title: "OpenSSL 3.5.10, 4.0.4 und 4.1.1: 16 Sicherheitskorrekturen in drei Branches"
navTitle: "OpenSSL 4.1.1"
description: "OpenSSL 4.1.1, 4.0.4 und das LTS-Release 3.5.10 sind am 1. Dezember 2026 erschienen und beheben bis zu 16 CVEs, vor allem in QUIC, ECH, AES-GCM-SIV und der Zertifikatsprüfung. Betreiber und Paketverantwortliche sollten auf die neue Version ihres Branches aktualisieren; 3.6 ist nicht mehr unter den unterstützten Versionen aufgeführt."
date: "2026-12-01"
kategorie: "Sicherheit"
timeToRead: "6 Min. Lesezeit"
themen:
  - "e-mail-verschluesselung"
produkte:
  - "openssl"
protokolle:
  - "releases"
  - "tls"
slug: "openssl-4-1-1"
translationId: article-4025ee079d05a9ce
url: https://rafaelpfister.ch/blog/openssl-4-1-1
---

# OpenSSL 3.5.10, 4.0.4 und 4.1.1: 16 Sicherheitskorrekturen in drei Branches

Das OpenSSL-Projekt hat am 1. Dezember 2026 die Versionen 4.1.1, 4.0.4 und 3.5.10 veröffentlicht. Es sind reine Patch-Releases: 4.1.1 und 4.0.4 beheben je 16 CVEs, 3.5.10 behebt 13. Drei Lücken in 4.1.1 und 4.0.4 betreffen Encrypted Client Hello (ECH) und die ASN.1-Kodierung, die übrigen QUIC, AES-GCM-SIV, AES-SIV, DANE, CMS und die CRL-Prüfung. Die schwerste behobene Lücke stuft das Projekt bei 4.1.1 und 4.0.4 als „Moderate“ ein, bei 3.5.10 als „Low“. 4.1.1 behebt zusätzlich zwei bekannte DTLS-1.3-Probleme aus 4.1.0. Die Releases richten sich an alle, die OpenSSL selbst bauen oder mit Anwendungen ausliefern, und an Betreiber von Systemen und Appliances, deren Hersteller OpenSSL einbinden; bei Mail-Gateways wie SEPPmail erscheinen die neuen Versionen erst mit einem Firmware-Update des Herstellers (siehe etwa [SEPPmail 15.0.7, 15.1.0 und 15.1.0.1](/blog/seppmail-releases-15-1-0-1), wo OpenSSL 3.5.8 eingeführt wurde).

## Die Versionen im Überblick

| Version | Datum | Art | Kernpunkte |
|---|---|---|---|
| 3.5.10 | 01.12.2026 | Patch-Release (LTS) | 13 CVEs, schwerste Einstufung „Low“, Support bis 08.04.2030 |
| 4.0.4 | 01.12.2026 | Patch-Release | 16 CVEs inklusive ECH und ASN.1, schwerste Einstufung „Moderate“, Support bis 14.05.2027 |
| 4.1.1 | 01.12.2026 | Patch-Release | wie 4.0.4, dazu zwei DTLS-1.3-Korrekturen (Known Issues aus 4.1.0), Support bis 23.11.2027 |

## Vorab angekündigte Sicherheitskorrekturen

Zwölf der Lücken hat OpenSSL bereits vor dem Release in drei Advisories veröffentlicht (10., 17. und 24. November 2026) und dabei angekündigt, dass die Releases mit den Korrekturen am 1. Dezember 2026 folgen. Bis dahin standen die Fixes nur im Git-Repository. Alle zwölf sind als „Low“ eingestuft und betreffen jeweils die Branches 4.1, 4.0 und 3.5. Bei allen liegt der betroffene Code laut Advisory ausserhalb der FIPS-Modulgrenze; die FIPS-Module sind nicht betroffen.

**QUIC:**

- **CVE-2026-88822:** Die automatische Erkennung der Peer-Adresse nutzt nicht initialisierte Stack-Bytes. Folge sind eine ungültige Adresse, gestörte Verbindungen und mögliche Offenlegung von Stack-Daten gegenüber Beobachtern im Netz.
- **CVE-2026-95691:** Ein bösartiger Server kann über erneut gesendete `CRYPTO`-Frames im QUIC-Client einen Use-after-free-Lesezugriff auslösen (Denial of Service oder Abfluss weniger Bytes Heap-Daten).
- **CVE-2026-124709:** Ein QUIC-Server, der von der Gegenseite geöffnete Streams ablehnt, behält deren Zustand bis zum Ende der Verbindung, wenn der Peer sie zurücksetzt. Ein Client kann so den Speicher des Servers unbegrenzt wachsen lassen; die Standardkonfiguration erreicht diesen Pfad. CISA bewertet die Lücke im CVE-Eintrag mit CVSS 3.1 7.5, Exploitation „none“.
- **CVE-2026-84785:** Viele Stream-Fragmente ausser der Reihe können den Speicher eines Servers erschöpfen. Betroffen sind nur Anwendungen, die eingehende Streams annehmen; die Standardrichtlinie lehnt sie ab. CISA-Bewertung im CVE-Eintrag: CVSS 3.1 6.5, Exploitation „none“.
- **CVE-2026-107494:** Eine unbegrenzte Warteschlange für `RETIRE_CONNECTION_ID`-Frames erlaubt einem bösartigen Peer einen Out-of-Memory-Zustand.

**Kryptografie und Zertifikate:**

- **CVE-2026-88823:** AES-GCM-SIV behandelt ein AAD-Update der Länge null als Zurücksetzen aller bisher übergebenen Additional Authenticated Data. Diese Daten sind dann nicht mehr geschützt und lassen sich fälschen.
- **CVE-2026-95692:** AES-GCM-SIV liest bei einem zu kurzen IV ausserhalb des Puffers und kürzt einen zu langen IV, statt ihn abzulehnen. Das schwächt die Bindung zwischen IV und Tag.
- **CVE-2026-107496:** `CMS_encrypt()` gerät in eine Endlosschleife, wenn ein manipuliertes EC-Zertifikat die Gruppenordnung 1 angibt. Ab 4.0 sind nur Builds mit `enable-ec_explicit_curves` betroffen. Die Lücke betrifft auch 3.0, 1.1.1 und 1.0.2; Korrekturen dafür (3.0.24, 1.1.1zk, 1.0.2zt) erhalten nur Kunden mit Premium Support.
- **CVE-2026-121482:** Anwendungen, die CMS- oder PKCS#7-SignedData mit aktivierter CRL-Prüfung verifizieren, lassen sich mit einer präparierten Nachricht in hohe CPU-Last treiben. Für Gateways, die S/MIME-Signaturen mit CRL-Prüfung validieren, ist diese Lücke die relevanteste aus dem Paket.
- **CVE-2026-107493:** Use-after-free in `PEM_X509_INFO_read_bio_ex()`, wenn eine Anwendung einen bestehenden Stack übergibt und ihn nach einem fehlgeschlagenen Lesevorgang weiterverwendet. OpenSSLs eigene Aufrufer sind nicht betroffen.

**TLS und DANE:**

- **CVE-2026-35190:** Server, die `SSL_CTX_set_cert_flags()` mit `SSL_CERT_FLAG_SUITEB_128_LOS` setzen und TLS 1.3 aktiviert lassen, lesen bei der Key-Share-Verarbeitung über ein statisches Array hinaus. Daten gehen dabei nicht an den Client; in gehärteten Builds kann der Prozess abstürzen. Standardkonfigurationen erreichen den Code nicht.
- **CVE-2026-84786:** TLS-Clients, die DANE mit klassischer PKI kombinieren, können durch eine NULL-Dereferenzierung abstürzen. DANE-Clients für SMTP sind laut Advisory nicht betroffen.

## Neu mit dem Release veröffentlichte Lücken

Vier CVEs nennen die Release Notes auf GitHub, ohne dass dazu zum Stand 1. Dezember 2026 ein Eintrag auf der Advisory-Seite von OpenSSL oder ein veröffentlichter CVE-Eintrag vorliegt. Eine Einstufung pro CVE fehlt deshalb noch; bekannt ist nur die höchste Einstufung je Release.

- **CVE-2026-120665:** Umgehung der Prüfung des Servernamens bei ECH nach einem `HelloRetryRequest` (4.1.1, 4.0.4).
- **CVE-2026-123780:** Unbegrenztes Wachstum des ECH-Transkriptpuffers durch wiederholte `ClientHello`-Nachrichten (4.1.1, 4.0.4).
- **CVE-2026-120667:** Heap-Pufferüberlauf beim erneuten Kodieren zwischengespeicherter ASN.1-Elemente oberhalb von `INT_MAX` (4.1.1, 4.0.4).
- **CVE-2026-120666:** AES-SIV ignoriert Additional Authenticated Data, die nach dem Klartext übergeben werden (4.1.1, 4.0.4, 3.5.10).

Da 3.5.10 auch CVE-2026-120666 enthält und dort höchstens „Low“ erreicht wird, stammt die Einstufung „Moderate“ bei 4.1.1 und 4.0.4 aus einer der drei Lücken, die nur die 4er-Branches betreffen. Welche es ist, geht aus den Quellen noch nicht hervor (Stand 1. Dezember 2026).

## DTLS-Korrekturen in 4.1.1

4.1.1 korrigiert zwei Fehler in DTLS 1.3, die für 4.1.0 als Known Issues geführt waren: die Behandlung eingehender `KeyUpdate`-Nachrichten, solange noch eigene Nachrichten wie `KeyUpdate`, `NewSessionTicket` oder `CertificateRequest` ausstehen (Issue #32878), und den Fall, dass ein `ACK` auf den ersten gesendeten Flight vor dem ersten Flight der Gegenseite eintrifft (Issue #33242). 4.0.4 und 3.5.10 enthalten diese Änderungen nicht.

## Supportstatus der Branches

Laut Release Strategy von OpenSSL (Stand 1. Dezember 2026) werden drei Branches unterstützt: 3.5 als LTS bis 8. April 2030, 4.0 bis 14. Mai 2027 und 4.1 bis 23. November 2027. 3.0, 1.1.1 und 1.0.2 erhalten nur noch über den kostenpflichtigen Extended Support Sicherheitskorrekturen. 3.6 ist weder auf der Release-Strategy-Seite noch in der Download-Tabelle als unterstützte Version aufgeführt, und die Advisories vom November 2026 halten fest, dass 3.6 nicht analysiert wurde. Die letzte Version dieses Branches war 3.6.5 vom 29. September 2026. Ein ausdrückliches End-of-Life-Datum für 3.6 nennen die geöffneten Quellen nicht.

## Bekannte Probleme

Die beiden Known Issues aus 4.1.0 zu DTLS 1.3 (#32878 und #33242) sind mit 4.1.1 behoben. Offene Known Issues nennen die Release Notes der drei Versionen nicht (Stand 1. Dezember 2026).

## Empfohlenes Vorgehen

Aktualisieren Sie innerhalb Ihres Branches: 3.5.x auf 3.5.10, 4.0.x auf 4.0.4 und 4.1.0 auf 4.1.1. Für langfristig betriebene Systeme ist 3.5 als einziger LTS-Branch die naheliegende Wahl. Systeme mit OpenSSL 3.6 sollten Sie auf einen unterstützten Branch umstellen, da 3.6 keine dieser Korrekturen erhält. Priorisieren Sie Dienste, die QUIC als Server anbieten, ECH nutzen oder CMS- und S/MIME-Signaturen mit CRL-Prüfung verifizieren. Bei Appliances und Distributionspaketen kommt die Korrektur über das Update des jeweiligen Herstellers bzw. der Distribution; prüfen Sie dort, welche OpenSSL-Version die nächste Firmware oder das nächste Paket enthält.

## Quellen

1.  [GitHub: OpenSSL 4.1.1](https://github.com/openssl/openssl/releases/tag/openssl-4.1.1): Release Notes mit 16 CVEs, schwerster Einstufung „Moderate“ und den DTLS-1.3-Korrekturen.

2.  [GitHub: OpenSSL Releases](https://github.com/openssl/openssl/releases): Release Notes und Datum zu 4.0.4 und 3.5.10.

3.  [OpenSSL: Vulnerabilities](https://openssl-library.org/news/vulnerabilities/): Advisories vom 10., 17. und 24. November 2026 mit Auswirkung, betroffenen Versionen und FIPS-Status.

4.  [OpenSSL Security Advisory vom 10. November 2026](https://openssl-library.org/news/secadv/20261110.txt): fünf Lücken, Ankündigung der Releases für den 1. Dezember 2026, nicht analysierte Branches.

5.  [CVE.org: CVE-2026-124709](https://www.cve.org/CVERecord?id=CVE-2026-124709): QUIC-Speicherwachstum bei abgelehnten Streams, CISA-ADP CVSS 3.1 7.5.

6.  [CVE.org: CVE-2026-84785](https://www.cve.org/CVERecord?id=CVE-2026-84785): QUIC-Fragment-Reassembly, CISA-ADP CVSS 3.1 6.5.

7.  [OpenSSL: Release Strategy](https://openssl-library.org/policies/releasestrat/): Supportfristen für 3.5 (LTS), 4.0 und 4.1.

8.  [OpenSSL: Downloads](https://openssl-library.org/source/): unterstützte Branches und Hinweis, dass nicht aufgeführte Versionen keinen Support mehr erhalten.

9.  [SEPPmail 15.0.7, 15.1.0 und 15.1.0.1](/blog/seppmail-releases-15-1-0-1): Beispiel für eine Appliance, die OpenSSL 3.5 mit dem Firmware-Update ausliefert.

10.  [SMTP unter Linux testen](/blog/smtp-verbindung-testen-linux): TLS-Tests gegen Mailserver mit OpenSSL-Werkzeugen.
