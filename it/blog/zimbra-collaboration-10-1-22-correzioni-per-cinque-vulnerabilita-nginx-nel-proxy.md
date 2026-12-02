---
title: "Zimbra Collaboration 10.1.22: correzioni per cinque vulnerabilità NGINX nel proxy"
navTitle: "Zimbra Collaboration 10.1.22"
description: "Zimbra Collaboration 10.1.22 del 2 dicembre 2026 risolve cinque vulnerabilità nel componente NGINX incluso nel proxy Zimbra, tre delle quali con CVSS 4.0 pari a 9.2. Viene aggiornato solo il pacchetto proxy; gli operatori con ruolo proxy dovrebbero installarlo tempestivamente."
date: "2026-12-02"
kategorie: "Zimbra"
timeToRead: "5 min di lettura"
themen:
  - zimbra
produkte:
  - "zimbra"
protokolle:
  - "releases"
  - "tls"
slug: "zimbra-collaboration-10-1-22-correzioni-per-cinque-vulnerabilita-nginx-nel-proxy"
translationId: article-482f34aa133a431f
translationOf: zimbra-releases-10-1-22
url: https://rafaelpfister.ch/it/blog/zimbra-collaboration-10-1-22-correzioni-per-cinque-vulnerabilita-nginx-nel-proxy
translationSourceHash: 0d9025142eadd568636c8807d78b1ba5d5df9b948d30e5fe1a1e165cd91a01c2
translationModel: gpt-5.6-terra
translatedAt: 2026-12-02T09:26:46.835Z
translationReview: automatic
---

# Zimbra Collaboration 10.1.22: correzioni per cinque vulnerabilità NGINX nel proxy

Il 2 dicembre 2026 Zimbra ha pubblicato la patch release 10.1.22 di Zimbra Collaboration (Daffodil). Si tratta di una release esclusivamente di sicurezza: Zimbra ha effettuato il backport nel componente NGINX incluso nel proxy Zimbra delle correzioni upstream applicabili per cinque vulnerabilità NGINX, che il produttore raggruppa come «NGINX2Root vulnerabilities». F5, in qualità di CNA, assegna a tre delle vulnerabilità un CVSS 4.0 di 9.2, a una 8.7 e a una 8.3. Le note di rilascio non indicano nuove funzionalità, ulteriori correzioni di errori o problemi noti. La release è destinata a tutti gli operatori di Zimbra 10.1 sui cui server è installato il ruolo proxy. Di recente Zimbra è stato oggetto di attenzione per la vulnerabilità SNMP sfruttata attivamente, vedi [CVE-2026-73570: Zimbra Command Injection via SNMP](/blog/zimbra-snmp-cve-2026-73570).

## Panoramica delle versioni

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| 10.1.22 | 02.12.2026 | Patch release | Correzioni NGINX nel proxy: CVE-2026-123007, CVE-2026-123633, CVE-2026-113425, CVE-2026-118899, CVE-2026-97629 |

## Correzioni di sicurezza in 10.1.22

Le note di rilascio elencano i cinque identificativi CVE, ma lasciano vuota la colonna relativa al punteggio CVSS. Le informazioni seguenti provengono dalle voci CVE pubblicate da F5 come CNA per NGINX. Le versioni interessate ivi indicate si riferiscono a NGINX Open Source e NGINX Plus, non a Zimbra.

- **CVE-2026-123007, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Integer underflow e scrittura out-of-bounds (CWE-191, CWE-787) nel modulo `ngx_http_v2_module`. Nelle configurazioni con HTTP/2, la finestra di controllo del flusso può superare il valore consentito. Ne consegue un heap buffer overflow, solitamente con l'arresto anomalo del processo worker; l'esecuzione di codice è possibile se ASLR è disattivato o viene aggirato. Pubblicato il 18 novembre 2026.
- **CVE-2026-123633, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Use-after-free (CWE-416) nel modulo `ngx_http_v2_module`. Sono interessate le configurazioni che utilizzano HTTP/2 verso i client e inoltrano a un backend. Una richiesta appositamente predisposta può attivare l'errore in un worker che esaurisce le `worker_connections`. Le conseguenze sono denial of service e, con ASLR disattivato o aggirato, una possibile esecuzione di codice. Pubblicato il 18 novembre 2026.
- **CVE-2026-113425, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Use-after-free (CWE-416) nel modulo `ngx_mail_proxy_module`. Un attaccante remoto non autenticato può causare l'arresto anomalo di un worker o corromperne la memoria; l'esecuzione di codice è possibile con ASLR disattivato o aggirato. Come workaround, la voce CVE indica di limitare i listener alle reti attendibili. Pubblicato il 18 novembre 2026.
- **CVE-2026-118899, CVSS 4.0 8.7 (CVSS 3.1 7.5):** Ciclo infinito (CWE-835) nel modulo `ngx_http_core_module`. Se il parametro `ssl` è impostato in una direttiva `listen` nel blocco `http` e TLSv1.3 è attivato, una connessione TLS appositamente predisposta può provocare un ciclo infinito nel worker durante la lettura del corpo della richiesta. Il worker non accetta più connessioni in seguito. Si tratta di un denial of service senza autenticazione. Pubblicato il 18 novembre 2026.
- **CVE-2026-97629, CVSS 4.0 8.3 (CVSS 3.1 6.5):** Uso di una risorsa non inizializzata (CWE-908) nel modulo `ngx_http_ssl_module`. Se `ssl_session_cache shared:name:size` viene utilizzato senza un file `ssl_session_ticket_key` dedicato, un attaccante non autenticato può falsificare le sessioni SSL client e quindi, in determinate circostanze, aggirare la verifica dei certificati client. Secondo la voce CVE, i sistemi con `ssl_session_tickets off` non sono interessati. Pubblicato il 14 ottobre 2026.

La valutazione CISA-ADP in tutte e cinque le voci CVE è «Exploitation: none»; nessuna delle vulnerabilità è indicata nelle voci come presente nel catalogo CISA KEV (al 2 dicembre 2026). Le voci CVE relative a CVE-2026-123007 e CVE-2026-123633 rimandano tuttavia a ricerche pubblicate sulla Remote Code Execution, tra cui quelle di Wiz, Rapid7 e Xint.io. Le note di rilascio non specificano quali delle condizioni di configurazione indicate (HTTP/2, mail proxy, TLSv1.3, cache delle sessioni) si applichino a un proxy Zimbra nella sua configurazione predefinita.

## Pacchetti modificati

Secondo le note di rilascio, la versione 10.1.22 contiene esclusivamente pacchetti per il proxy:

| Pacchetto | Versione |
|---|---|
| `zimbra-proxy-patch` | 10.1.22.1795848496-1 |
| `zimbra-proxy-components` | 1.0.17-1zimbra8.8b1 |
| `zimbra-nginx` | 1.24.0-1zimbra8.8b9 |

La versione NGINX nel nome del pacchetto rimane 1.24.0; le correzioni sono state sottoposte a backport e la modifica è visibile solo nell'identificativo di build. I vulnerability scanner che valutano esclusivamente il numero di versione di NGINX possono quindi continuare a segnalare le vulnerabilità anche dopo l'aggiornamento. In tal caso, verificare la versione del pacchetto installato di `zimbra-nginx`.

## Installazione della patch

Le note di rilascio rimandano alla guida di installazione delle patch per la versione 10.1. Per i sistemi con più server, indica l'ordine LDAP, LDS, MTA, Proxy e infine Mailbox. Le patch sono cumulative, non è disponibile alcun rollback automatico e dopo l'aggiornamento non è possibile tornare alla release precedente. Il produttore raccomanda pertanto un backup completo prima di ogni patch nonché una copia delle configurazioni di terze parti come SAML, poiché la patch le sovrascrive.

Sul server proxy con RHEL, i passaggi secondo la guida sono i seguenti (come `root`):

```bash
yum clean metadata
yum check-update
yum install zimbra-proxy-patch
su - zimbra
zmproxyctl restart
zmmemcachedctl restart
```

Su Ubuntu, `apt-get update` sostituisce i due comandi `yum` per l'aggiornamento dei metadati, mentre il pacchetto viene installato con `apt-get install zimbra-proxy-patch`; i riavvii di proxy e Memcached sono identici. Se sul server proxy è installato SNMP, la guida indica inoltre il pacchetto `zimbra-snmp-components`. Per Ubuntu, la guida segnala che la chiave GPG dei pacchetti Zimbra è scaduta e che prima dell'aggiornamento deve essere ottenuta una nuova chiave; la guida contiene il comando necessario.

## Stato del supporto di altri rami

Nella pagina Zimbra Releases, per la versione 10.0 è indicata la fine del General Support al 30 giugno 2025 (ultima patch 10.0.18), mentre per la versione 9.0 è indicata la fine della Technical Guidance al 30 giugno 2025 (ultima patch 46). La pagina non indica una data di fine per il ramo 10.1 (al 2 dicembre 2026). Per i rami più vecchi, la pagina non elenca alcuna patch con le correzioni NGINX.

## Procedura consigliata

La versione di destinazione è la 10.1.22. Poiché la release modifica solo i pacchetti proxy, l'aggiornamento riguarda i server con ruolo proxy; per le installazioni che non sono ancora alla versione 10.1.21, la patch cumulativa include anche le correzioni delle versioni intermedie, che devono quindi essere installate su tutti i ruoli nell'ordine indicato. Prima di procedere, creare un backup completo, salvare le configurazioni SAML e le altre configurazioni esterne e riavviare proxy e Memcached dopo l'installazione. Fino all'installazione dell'aggiornamento, le voci CVE indicano come workaround di limitare i listener del mail proxy alle reti attendibili (CVE-2026-113425) e, per CVE-2026-97629, di impostare `ssl_session_tickets off` oppure di caricare le chiavi dei ticket da un file tramite `ssl_session_ticket_key`; le fonti non descrivono se e come queste impostazioni possano essere configurate in modo permanente nella configurazione proxy generata da Zimbra. Per le versioni 10.0 e 9.0 non è indicata alcuna patch con queste correzioni; secondo la pagina Releases, entrambi i rami hanno raggiunto la fine del supporto.

## Fonti

1.  [Zimbra Wiki: Zimbra Releases/10.1.22](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.22): Note di rilascio con data, i cinque identificativi CVE e l'elenco dei pacchetti.

2.  [Zimbra Wiki: Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases): Panoramica delle versioni con stato attuale delle patch e fine del supporto per 10.0 e 9.0.

3.  [Zimbra Wiki: Patch Installation 10.1](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.0/patch_installation): Passaggi di installazione, ordine in ambienti multi-server, indicazioni su backup e chiave GPG.

4.  [Zimbra Wiki: Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories): Panoramica delle correzioni di sicurezza; al 2 dicembre 2026 mancavano ancora le voci relative alla 10.1.22.

5.  [CVE.org: CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007): Integer underflow in ngx_http_v2_module, CVSS 4.0 9.2.

6.  [CVE.org: CVE-2026-123633](https://www.cve.org/CVERecord?id=CVE-2026-123633): Use-after-free in ngx_http_v2_module, CVSS 4.0 9.2.

7.  [CVE.org: CVE-2026-113425](https://www.cve.org/CVERecord?id=CVE-2026-113425): Use-after-free in ngx_mail_proxy_module, CVSS 4.0 9.2, workaround tramite reti attendibili.

8.  [CVE.org: CVE-2026-118899](https://www.cve.org/CVERecord?id=CVE-2026-118899): Ciclo infinito con TLSv1.3 in ngx_http_core_module, CVSS 4.0 8.7.

9.  [CVE.org: CVE-2026-97629](https://www.cve.org/CVERecord?id=CVE-2026-97629): Sessioni SSL falsificate in ngx_http_ssl_module, CVSS 4.0 8.3, con workaround.

10.  [CVE-2026-73570: Zimbra Command Injection via SNMP](/blog/zimbra-snmp-cve-2026-73570): Precedente articolo su Zimbra relativo alla vulnerabilità SNMP sfruttata attivamente, risolta nella versione 10.1.20.
