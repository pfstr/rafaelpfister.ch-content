---
title: "OpenSSL 3.5.10, 4.0.4 e 4.1.1: 16 correzioni di sicurezza in tre rami"
navTitle: "OpenSSL 4.1.1"
description: "OpenSSL 4.1.1, 4.0.4 e la release LTS 3.5.10 sono state pubblicate il 1° dicembre 2026 e correggono fino a 16 CVE, soprattutto in QUIC, ECH, AES-GCM-SIV e nella verifica dei certificati. Gli operatori e i responsabili dei pacchetti dovrebbero aggiornare alla nuova versione del proprio ramo; 3.6 non è più elencato tra le versioni supportate."
date: "2026-12-01"
kategorie: "sicurezza"
timeToRead: "6 min di lettura"
themen:
  - e-mail-verschluesselung
produkte:
  - "openssl"
protokolle:
  - "releases"
  - "tls"
slug: "openssl-3-5-10-4-0-4-e-4-1-1-16-correzioni-di-sicurezza-in-tre-rami"
translationId: article-4025ee079d05a9ce
translationOf: openssl-4-1-1
url: https://rafaelpfister.ch/it/blog/openssl-3-5-10-4-0-4-e-4-1-1-16-correzioni-di-sicurezza-in-tre-rami
translationSourceHash: 6a3c566ac84d425b220c7f7503a3cb3053ccb2b53a5788ce5342be337043b3e4
translationModel: gpt-5.6-terra
translatedAt: 2026-12-01T15:24:43.372Z
translationReview: required
---

# OpenSSL 3.5.10, 4.0.4 e 4.1.1: 16 correzioni di sicurezza in tre rami

Il progetto OpenSSL ha pubblicato le versioni 4.1.1, 4.0.4 e 3.5.10 il 1° dicembre 2026. Si tratta esclusivamente di patch release: 4.1.1 e 4.0.4 correggono 16 CVE ciascuna, mentre 3.5.10 ne corregge 13. Tre vulnerabilità in 4.1.1 e 4.0.4 riguardano Encrypted Client Hello (ECH) e la codifica ASN.1, mentre le altre riguardano QUIC, AES-GCM-SIV, AES-SIV, DANE, CMS e la verifica delle CRL. Il progetto classifica la vulnerabilità più grave corretta come «Moderate» per 4.1.1 e 4.0.4, e come «Low» per 3.5.10. 4.1.1 corregge inoltre due problemi noti di DTLS 1.3 presenti in 4.1.0. Le release sono rivolte a chi compila OpenSSL autonomamente o lo distribuisce con le applicazioni, nonché agli operatori di sistemi e appliance i cui produttori integrano OpenSSL; per gateway di posta come SEPPmail, le nuove versioni arrivano solo con un aggiornamento firmware del produttore (si veda ad esempio [SEPPmail 15.0.7, 15.1.0 e 15.1.0.1](/blog/seppmail-releases-15-1-0-1), dove è stato introdotto OpenSSL 3.5.8).

## Le versioni in sintesi

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| 3.5.10 | 01.12.2026 | Patch release (LTS) | 13 CVE, classificazione più grave «Low», supporto fino all'08.04.2030 |
| 4.0.4 | 01.12.2026 | Patch release | 16 CVE inclusi ECH e ASN.1, classificazione più grave «Moderate», supporto fino al 14.05.2027 |
| 4.1.1 | 01.12.2026 | Patch release | come 4.0.4, più due correzioni DTLS 1.3 (Known Issues di 4.1.0), supporto fino al 23.11.2027 |

## Correzioni di sicurezza annunciate in anticipo

OpenSSL aveva già pubblicato dodici vulnerabilità prima della release in tre advisory (10, 17 e 24 novembre 2026), annunciando che le release con le correzioni sarebbero seguite il 1° dicembre 2026. Fino ad allora, le correzioni erano disponibili solo nel repository Git. Tutte e dodici sono classificate come «Low» e riguardano rispettivamente i rami 4.1, 4.0 e 3.5. Secondo gli advisory, in tutti i casi il codice interessato si trova al di fuori del confine del modulo FIPS; i moduli FIPS non sono interessati.

**QUIC:**

- **CVE-2026-88822:** Il rilevamento automatico dell'indirizzo del peer utilizza byte dello stack non inizializzati. Ne derivano un indirizzo non valido, connessioni interrotte e una possibile divulgazione di dati dello stack a osservatori in rete.
- **CVE-2026-95691:** Un server malevolo può provocare nel client QUIC un accesso in lettura use-after-free tramite frame `CRYPTO` ritrasmessi (denial of service o fuoriuscita di pochi byte di dati heap).
- **CVE-2026-124709:** Un server QUIC che rifiuta stream aperti dalla controparte ne conserva lo stato fino al termine della connessione se il peer li reimposta. Un client può così far crescere illimitatamente la memoria del server; la configurazione predefinita raggiunge questo percorso. CISA valuta la vulnerabilità nella voce CVE con CVSS 3.1 7.5, sfruttamento «none».
- **CVE-2026-84785:** Molti frammenti di stream fuori ordine possono esaurire la memoria di un server. Sono interessate solo le applicazioni che accettano stream in ingresso; il criterio predefinito li rifiuta. Valutazione CISA nella voce CVE: CVSS 3.1 6.5, sfruttamento «none».
- **CVE-2026-107494:** Una coda illimitata per frame `RETIRE_CONNECTION_ID` consente a un peer malevolo di causare una condizione di esaurimento memoria.

**Crittografia e certificati:**

- **CVE-2026-88823:** AES-GCM-SIV tratta un aggiornamento AAD di lunghezza zero come ripristino di tutti gli Additional Authenticated Data forniti in precedenza. Questi dati non sono quindi più protetti e possono essere contraffatti.
- **CVE-2026-95692:** In presenza di un IV troppo corto, AES-GCM-SIV legge oltre il buffer e tronca un IV troppo lungo invece di rifiutarlo. Ciò indebolisce il legame tra IV e tag.
- **CVE-2026-107496:** `CMS_encrypt()` entra in un ciclo infinito quando un certificato EC manipolato indica l'ordine del gruppo 1. Dalla versione 4.0 sono interessate solo le build con `enable-ec_explicit_curves`. La vulnerabilità interessa anche 3.0, 1.1.1 e 1.0.2; le correzioni per queste versioni (3.0.24, 1.1.1zk, 1.0.2zt) sono disponibili solo per i clienti con Premium Support.
- **CVE-2026-121482:** Le applicazioni che verificano CMS o PKCS#7 SignedData con la verifica CRL abilitata possono essere portate a un elevato carico CPU mediante un messaggio predisposto. Per i gateway che convalidano firme S/MIME con verifica CRL, questa è la vulnerabilità più rilevante del pacchetto.
- **CVE-2026-107493:** Use-after-free in `PEM_X509_INFO_read_bio_ex()` quando un'applicazione passa uno stack esistente e continua a usarlo dopo un'operazione di lettura non riuscita. I chiamanti interni di OpenSSL non sono interessati.

**TLS e DANE:**

- **CVE-2026-35190:** I server che impostano `SSL_CTX_set_cert_flags()` con `SSL_CERT_FLAG_SUITEB_128_LOS` e lasciano attivo TLS 1.3 leggono oltre un array statico durante l'elaborazione del key share. I dati non vengono inviati al client; nelle build hardened il processo può andare in crash. Le configurazioni predefinite non raggiungono il codice.
- **CVE-2026-84786:** I client TLS che combinano DANE con la PKI classica possono andare in crash a causa di una dereferenziazione NULL. Secondo l'advisory, i client DANE per SMTP non sono interessati.

## Vulnerabilità pubblicate con la release

Le note di rilascio su GitHub citano quattro CVE senza che, al 1° dicembre 2026, esista una voce nella pagina advisory di OpenSSL o una voce CVE pubblicata. Manca pertanto una classificazione per singolo CVE; è nota soltanto la classificazione più alta per release.

- **CVE-2026-120665:** Elusione della verifica del nome del server in ECH dopo un `HelloRetryRequest` (4.1.1, 4.0.4).
- **CVE-2026-123780:** Crescita illimitata del buffer di trascrizione ECH tramite messaggi `ClientHello` ripetuti (4.1.1, 4.0.4).
- **CVE-2026-120667:** Overflow del buffer heap durante la ricodifica di elementi ASN.1 memorizzati nella cache oltre `INT_MAX` (4.1.1, 4.0.4).
- **CVE-2026-120666:** AES-SIV ignora gli Additional Authenticated Data forniti dopo il testo in chiaro (4.1.1, 4.0.4, 3.5.10).

Poiché 3.5.10 contiene anch'essa CVE-2026-120666 e qui la classificazione massima è «Low», la classificazione «Moderate» per 4.1.1 e 4.0.4 deriva da una delle tre vulnerabilità che riguardano soltanto i rami 4.x. Le fonti non indicano ancora quale sia (al 1° dicembre 2026).

## Correzioni DTLS in 4.1.1

4.1.1 corregge due errori in DTLS 1.3 che erano elencati come Known Issues per 4.1.0: la gestione dei messaggi `KeyUpdate` in arrivo, finché sono ancora in sospeso messaggi propri quali `KeyUpdate`, `NewSessionTicket` o `CertificateRequest` (issue #32878), e il caso in cui un `ACK` arrivi sul primo flight inviato prima del primo flight della controparte (issue #33242). 4.0.4 e 3.5.10 non contengono queste modifiche.

## Stato del supporto dei rami

Secondo la Release Strategy di OpenSSL (al 1° dicembre 2026), sono supportati tre rami: 3.5 come LTS fino all'8 aprile 2030, 4.0 fino al 14 maggio 2027 e 4.1 fino al 23 novembre 2027. 3.0, 1.1.1 e 1.0.2 ricevono correzioni di sicurezza solo tramite Extended Support a pagamento. 3.6 non è elencata come versione supportata né nella pagina Release Strategy né nella tabella dei download, e gli advisory del novembre 2026 indicano che 3.6 non è stata analizzata. L'ultima versione di questo ramo è stata la 3.6.5 del 29 settembre 2026. Le Fonti consultate non indicano una data esplicita di fine vita per 3.6.

## Problemi noti

I due Known Issues di 4.1.0 relativi a DTLS 1.3 (#32878 e #33242) sono risolti con 4.1.1. Le note di rilascio delle tre versioni non indicano Known Issues aperti (al 1° dicembre 2026).

## Procedura consigliata

Aggiornate all'interno del vostro ramo: 3.5.x a 3.5.10, 4.0.x a 4.0.4 e 4.1.0 a 4.1.1. Per sistemi gestiti a lungo termine, 3.5 è la scelta naturale come unico ramo LTS. I sistemi con OpenSSL 3.6 dovrebbero essere migrati a un ramo supportato, poiché 3.6 non riceve nessuna di queste correzioni. Date priorità ai servizi che offrono QUIC come server, utilizzano ECH o verificano firme CMS e S/MIME con controllo CRL. Per appliance e pacchetti delle distribuzioni, la correzione arriva tramite l'aggiornamento del rispettivo produttore o della distribuzione; verificate quale versione di OpenSSL contiene il prossimo firmware o pacchetto.

## Fonti

1.  [GitHub: OpenSSL 4.1.1](https://github.com/openssl/openssl/releases/tag/openssl-4.1.1): note di rilascio con 16 CVE, classificazione più grave «Moderate» e correzioni DTLS 1.3.

2.  [GitHub: OpenSSL Releases](https://github.com/openssl/openssl/releases): note di rilascio e data per 4.0.4 e 3.5.10.

3.  [OpenSSL: Vulnerabilities](https://openssl-library.org/news/vulnerabilities/): advisory del 10, 17 e 24 novembre 2026 con impatto, versioni interessate e stato FIPS.

4.  [OpenSSL Security Advisory del 10 novembre 2026](https://openssl-library.org/news/secadv/20261110.txt): cinque vulnerabilità, annuncio delle release per il 1° dicembre 2026, rami non analizzati.

5.  [CVE.org: CVE-2026-124709](https://www.cve.org/CVERecord?id=CVE-2026-124709): crescita della memoria QUIC con stream rifiutati, CISA-ADP CVSS 3.1 7.5.

6.  [CVE.org: CVE-2026-84785](https://www.cve.org/CVERecord?id=CVE-2026-84785): riassemblaggio di frammenti QUIC, CISA-ADP CVSS 3.1 6.5.

7.  [OpenSSL: Release Strategy](https://openssl-library.org/policies/releasestrat/): termini di supporto per 3.5 (LTS), 4.0 e 4.1.

8.  [OpenSSL: Downloads](https://openssl-library.org/source/): rami supportati e indicazione che le versioni non elencate non ricevono più supporto.

9.  [SEPPmail 15.0.7, 15.1.0 e 15.1.0.1](/blog/seppmail-releases-15-1-0-1): esempio di appliance che distribuisce OpenSSL 3.5 con l'aggiornamento firmware.

10.  [Testare SMTP su Linux](/blog/smtp-verbindung-testen-linux): test TLS contro server di posta con gli strumenti OpenSSL.
