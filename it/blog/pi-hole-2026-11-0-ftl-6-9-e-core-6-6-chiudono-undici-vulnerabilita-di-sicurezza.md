---
title: "Pi-hole 2026.11.0: FTL 6.9 e Core 6.6 chiudono undici vulnerabilità di sicurezza"
navTitle: "Pi-hole 2026.11.0"
description: "L'immagine Docker Pi-hole 2026.11.0 riunisce FTL v6.9 e Core v6.6 e corregge, tra l'altro, un'esecuzione di codice da amministratore tramite files.gravity (CVSS 7.2) e diverse vulnerabilità di symlink nell'installer. I filtri regex, webserver.acl e l'API delle sessioni si comportano in parte diversamente; verificare questi aspetti dopo l'aggiornamento."
date: "2026-11-12"
kategorie: "Rete e DNS"
timeToRead: "7 min di lettura"
themen:
  - smart-home-iot
produkte:
  - "pihole"
protokolle:
  - "releases"
  - "dns"
  - "container"
slug: "pi-hole-2026-11-0-ftl-6-9-e-core-6-6-chiudono-undici-vulnerabilita-di-sicurezza"
translationId: article-0eb045e8f65bedd0
translationOf: pihole-2026-11-0
translationSourceHash: 40fc4eb0e3e789a18e4ff99254170e9dec7bb7182e65d094113f0d509b32f3e8
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:29:38.913Z
translationReview: automatic
url: https://rafaelpfister.ch/it/blog/pi-hole-2026-11-0-ftl-6-9-e-core-6-6-chiudono-undici-vulnerabilita-di-sicurezza
---

# Pi-hole 2026.11.0: FTL 6.9 e Core 6.6 chiudono undici vulnerabilità di sicurezza

Pi-hole ha pubblicato l'11 novembre 2026 l'immagine Docker 2026.11.0. Include Pi-hole FTL v6.9 e Pi-hole Core v6.6, rilasciati lo stesso giorno; secondo il produttore, la Web Interface resta alla v6.6.1. Le due release dei componenti correggono undici security advisory, di cui quattro con gravità High (CVSS da 7.2 a 7.3). FTL v6.9 aggiorna inoltre dnsmasq, SQLite e il motore regex TRE e modifica il comportamento dei filtri regex, `webserver.acl` e di parti dell'API. La release è rivolta a tutti gli operatori di Pi-hole, sia nel container Docker sia come installazione bare metal. Il predecessore 2026.10.1 del 31 ottobre 2026 ha introdotto, secondo le note di rilascio, soprattutto un'immagine di base Alpine aggiornata (3.24.3).

## Le versioni in sintesi

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| Docker 2026.11.0 | 11.11.2026 | Release dell'immagine | riunisce FTL v6.9, Core v6.6 e Web v6.6.1; `setpriv` al posto di `sudo`, logrotate tramite la crontab del container |
| FTL v6.9 | 11.11.2026 | Release minore | sette advisory (uno High), dnsmasq v2.93+42, SQLite 3.54.1, aggiornamento TRE con comportamento regex modificato |
| Core v6.6 | 11.11.2026 | Release minore | cinque advisory (quattro High, uno Medium), l'installer scrive in `/etc/pihole` solo come utente `pihole` |
| Web v6.6.1 | 17.10.2026 | invariata | nessuna nuova versione in questa release |

## Correzioni di sicurezza con gravità High

Gli advisory sono pubblicati dall'11 novembre 2026. Al momento non era stato assegnato alcun ID CVE agli advisory esaminati; per l'advisory relativo a `files.gravity`, secondo il testo, è stata presentata richiesta (situazione al 12 novembre 2026).

- **GHSA-pj9m-9623-2g75 (FTL) e GHSA-cq9w-mv93-mxh7 (Core), CVSS 7.2:** Esecuzione di codice da parte di un amministratore autenticato (CWE-78, CWE-89). FTL 6.8 aveva allentato il controllo del percorso, consentendo a `files.gravity` di contenere un apostrofo. `gravity.sh` inseriva questo valore senza protezione in un'istruzione SQL `ATTACH`; tramite la shell sqlite3 di FTL era così possibile eseguire comandi del sistema operativo come utente `pihole`, secondo l'advisory sia nelle installazioni Docker sia in quelle bare metal. Sono interessati Core fino alla 6.5 e FTL 6.8. Core ora esegue l'escape del valore, mentre FTL associa il percorso come parametro nel Teleporter. Il produttore sottolinea che entrambi i pacchetti devono essere aggiornati insieme.
- **GHSA-wp3p-45h3-2v82 (Core), CVSS 7.3:** Correzione incompleta delle vulnerabilità di symlink di ottobre (CWE-59, CWE-61). `pihole -r` e `pihole -up` continuavano a seguire symlink durante la scrittura di `install.log`, `migration_backup_v6` e `hosts/custom.list` in `/etc/pihole`. Il prerequisito è l'esecuzione di codice come utente `pihole` e un amministratore che avvii successivamente la riparazione o l'aggiornamento come root. Sono interessate le versioni fino alla 6.5.
- **GHSA-5w4v-f65m-323f (Core), CVSS 7.3:** root seguiva symlink e percorsi dalla configurazione durante il download di `macvendor.db`, in `pihole checkout` e in `pihole uninstall`.
- **GHSA-jvg9-fm8x-2jqq (Core), CVSS 7.3:** `pihole -d` seguiva symlink in directory di proprietà dell'utente `pihole`. In questo modo root poteva copiare file arbitrari nel log di debug e sovrascrivere altri file o modificarne il proprietario.

Core v6.6 scrive quindi `install.log`, il backup della migrazione, `hosts/custom.list` e `macvendor.db` solo come utente `pihole`. Anche `pihole -d` non opera più come root in queste directory.

## Hash delle password nel log di debug

**GHSA-qfq3-88xg-765w (Core), CVSS 5.3:** Il log di debug di `pihole -d` e quindi anche i caricamenti al servizio Tricorder contenevano l'hash della password web, l'hash della password dell'app e il segreto TOTP. Core v6.6 rimuove questi valori dal log. Se in passato è stato caricato un log di debug, il produttore consiglia di modificare la password e le password delle app e di configurare nuovamente l'autenticazione a due fattori.

## Correzioni di sicurezza con gravità Low in FTL

- **GHSA-x6xh-vxcm-g8rm, CVSS 3.8:** Le sessioni dell'app senza `webserver.api.app_sudo` e le sessioni CLI potevano elencare tutte le sessioni API e terminare arbitrariamente una di esse.
- **GHSA-87wp-wm3p-8cxm, CVSS 3.7:** Le voci IPv4 in `webserver.acl` non si applicavano ai client IPv4 con un `webserver.port` dual stack come `+80`.
- **GHSA-cg4p-5r3r-m54p, CVSS 3.1:** Una modifica della password tramite `pihole-FTL --config` o `pihole setpassword` poteva essere annullata da una scrittura contemporanea della configurazione tramite l'API; la vecchia password e le relative sessioni rimanevano quindi valide.
- **GHSA-fj2f-pgf2-j888, CVSS 2.2:** Le query registrate con `misc.privacylevel` 3 potevano finire nel database a lungo termine dopo l'abbassamento del livello.
- **GHSA-9mh9-95wj-4w4q e GHSA-9hh4-j8jf-6c96, entrambi CVSS 2.2:** Un crash durante la lettura delle metriche mentre veniva ricaricato il file hosts e un use-after-free durante un'importazione Teleporter in formato v5. Entrambi richiedono una sessione valida.

## Comportamento modificato dopo l'aggiornamento

Secondo le note di rilascio, FTL v6.9 non è intenzionalmente una v6.8.1, poiché l'aggiornamento TRE modifica la valutazione di alcuni filtri regex memorizzati:

- **Regex:** Un limite inferiore mancante (`{,n}`, `{,}`) ora significa `{0,n}` o `{0,}`. Vengono rifiutati più di tre gruppi annidati con matching approssimativo e back-reference in ripetizioni illimitate.
- **DNS locale:** Le voci in `dns.cnameRecords` con un nome di dominio non valido o un TTL che non rientra in un integer vengono rifiutate.
- **webserver.acl:** Le voci IPv4 sono valide su tutte le porte, incluse quelle dual stack. Le voci IPv6, eccetto `::ffff:a.b.c.d`, corrispondono ormai solo ai client IPv6; `[::]/0` non consente quindi più client IPv4.
- **API delle sessioni:** Le sessioni dell'app senza `webserver.api.app_sudo` e le sessioni CLI ricevono lo stato 403 con `GET /api/auth/sessions` e `DELETE /api/auth/session/{id}`. Una sessione può comunque terminare se stessa con `DELETE /api/auth`.
- **Webserver:** Le richieste con più di 64 header vengono rifiutate. `/api/info/system` restituisce un errore anziché valori null se i load average non sono leggibili.
- **API DHCP:** `DELETE /api/dhcp/leases/{ip}` risponde con 503 anziché 400 se il resolver non ha elaborato la richiesta in tempo.
- **Password:** Una password impostata tramite `pihole setpassword` o `pihole-FTL --config` non viene più sovrascritta dalla successiva modifica della configurazione nella Web Interface.

Dopo l'aggiornamento, verificare i filtri regex con limiti inferiori o back-reference, le voci in `webserver.acl` (in particolare `[::]/0`) e gli script o le integrazioni che elencano o terminano sessioni con password delle app.

## DNS, DHCP e ulteriori correzioni in FTL v6.9

Il dnsmasq integrato è alla v2.93+42 e contiene inoltre una correzione in `blockdata_alloc()`, che upstream non ha ancora recepito. Secondo le note di rilascio, sono corretti tra l'altro un heap out-of-bounds read in `zone_status()` (DNSSEC), un heap out-of-bounds write in `blockdata_read()`, un overflow del buffer dei nomi DNS, un off-by-one nell'opzione DHCPv6-FQDN, nonché SERVFAIL per risposte wildcard più profonde e risposte perse con il TCP pipelining. Con DNSSEC attivo, dnsmasq riserva slot TCP aggiuntivi per le proprie query di validazione, affinché la validazione funzioni anche se i client esauriscono il limite di connessioni TCP. L'upstream non filtrato di Quad9 è ora contrassegnato come validante DNSSEC.

Per configurazione e API, FTL v6.9 corregge tra l'altro modifiche perse in caso di due modifiche simultanee della configurazione, un worker TCP che tratteneva `pihole.toml.lock` fino a 300 secondi e variabili `FTLCONF_` ignorate quando FTL veniva avviato senza `pihole.toml`. Il webserver poteva in precedenza rimanere bloccato al 100% di carico CPU e non accettare più connessioni. Nei container, `/api/info/system` riportava finora il carico dell'host. Rilevante per l'esercizio è inoltre che `gravity.db` viene riaperto solo se il file è cambiato; secondo il produttore, ciò costituiva la parte maggiore del carico CPU di FTL in inattività. SQLite è alla versione 3.54.1.

## Modifiche in Core v6.6 e nell'immagine Docker

Core v6.6 passa da `sudo` a `setpriv` per la riduzione dei privilegi da root all'utente `pihole`; `sudo` non è quindi più una dipendenza. Secondo il produttore, i comandi amministrativi come `pihole -up` continuano a richiedere privilegi root. La rotazione dei log viene ora gestita dal logrotate quotidiano del sistema; la rotazione forzata notturna di Pi-hole viene eliminata poiché entrava in conflitto con l'esecuzione del sistema e ruotava i log due volte. Ulteriori correzioni riguardano `pihole flush quiet`, `pihole updatechecker` e un avviso quando un repository locale per git non è contrassegnato come sicuro (finora `pihole -v` mostrava soltanto N/A). È stata rimossa la capability non necessaria `CAP_IPC_LOCK`.

L'immagine Docker adotta il passaggio a `setpriv` e pianifica la rotazione dei log tramite la crontab del container. L'immagine notturna viene ora compilata dal branch `development`.

## Procedura consigliata

La versione di destinazione è l'immagine Docker 2026.11.0 oppure, per installazioni bare metal, FTL v6.9 con Core v6.6. Poiché la vulnerabilità tramite `files.gravity` viene chiusa solo con entrambi i componenti, FTL e Core devono essere aggiornati insieme. Prima, creare un backup con Teleporter (Settings, Teleporter nella Web Interface oppure `pihole-FTL --teleporter`), come raccomandato dal produttore, e leggere i changelog a causa delle modifiche al comportamento. Le installazioni bare metal si aggiornano con `pihole -up`. Nel container, secondo la documentazione, `pihole -up` e `pihole -r` sono disabilitati; in questo caso sostituire l'immagine. Con Docker Compose, nella directory del `docker-compose.yml`, la documentazione indica di eseguire i seguenti comandi:

```bash
docker compose pull
docker compose down
docker compose up -d
```

Per le installazioni con `docker run`, la documentazione indica `docker pull pihole/pihole:latest`, quindi `docker stop pihole` e `docker rm pihole` e un nuovo `docker run` con gli argomenti precedenti. Se in passato è stato caricato un log di debug, modificare inoltre le password e configurare nuovamente la 2FA. Le note di rilascio non contengono indicazioni su problematiche note o termini di supporto (situazione al 12 novembre 2026).

## Fonti

1.  [GitHub: pi-hole/docker-pi-hole Release 2026.11.0](https://github.com/pi-hole/docker-pi-hole/releases/tag/2026.11.0): Note di rilascio dell'immagine Docker con versioni dei componenti, modifiche Docker ed elenco degli undici advisory.

2.  [GitHub: pi-hole/FTL Release v6.9](https://github.com/pi-hole/FTL/releases/tag/v6.9): Correzioni di sicurezza, aggiornamento di dnsmasq e SQLite, modifiche di comportamento per regex, ACL e API.

3.  [GitHub: pi-hole/pi-hole Release v6.6](https://github.com/pi-hole/pi-hole/releases/tag/v6.6): Correzioni di sicurezza Core, passaggio a setpriv, modifiche alla rotazione dei log.

4.  [GitHub: pi-hole/web Release v6.6.1](https://github.com/pi-hole/web/releases/tag/v6.6.1): Stato della Web Interface del 17 ottobre 2026, invariata nella 2026.11.0.

5.  [GitHub: pi-hole/docker-pi-hole Release 2026.10.1](https://github.com/pi-hole/docker-pi-hole/releases/tag/2026.10.1): Immagine precedente con Alpine 3.24.3.

6.  [GitHub Advisory GHSA-pj9m-9623-2g75](https://github.com/pi-hole/FTL/security/advisories/GHSA-pj9m-9623-2g75): Esecuzione di codice da amministratore tramite files.gravity, CVSS 7.2, versioni interessate e corrette, CVE richiesta.

7.  [GitHub Advisory GHSA-wp3p-45h3-2v82](https://github.com/pi-hole/pi-hole/security/advisories/GHSA-wp3p-45h3-2v82): Correzione incompleta dei symlink nell'installer, CVSS 7.3, prerequisiti.

8.  [Pi-hole Blog: Pi-hole FTL v6.9 and Core v6.6 released](https://pi-hole.net/blog/2026/11/11/pi-hole-ftl-v6-9-and-core-v6-6-released/): Annuncio con indicazioni di aggiornamento e raccomandazione dopo i caricamenti dei log di debug.

9.  [Pi-hole Docs: Upgrading Pi-hole in Docker](https://docs.pi-hole.net/docker/upgrading/): Comandi di aggiornamento per Docker Compose e docker run, pihole -up disabilitato nel container.
