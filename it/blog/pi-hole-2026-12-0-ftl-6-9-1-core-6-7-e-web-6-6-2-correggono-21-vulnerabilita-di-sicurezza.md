---
title: "Pi-hole 2026.12.0: FTL 6.9.1, Core 6.7 e Web 6.6.2 correggono 21 vulnerabilità di sicurezza"
navTitle: "Pi-hole 2026.12.0"
description: "L’immagine Docker Pi-hole 2026.12.0 riunisce FTL v6.9.1, Core v6.7 e Web v6.6.2 e corregge 21 Security Advisory, tra cui un arresto anomalo di FTL senza autenticazione (CVSS 7.5). Aggiornate tempestivamente e verificate poi la disattivazione temporanea del blocking, le installazioni SysV e la directory della Web Interface."
date: "2026-12-20"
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
slug: "pi-hole-2026-12-0-ftl-6-9-1-core-6-7-e-web-6-6-2-correggono-21-vulnerabilita-di-sicurezza"
translationId: article-cd1f47c6ddb5325e
translationOf: pihole-2026-12-0
url: https://rafaelpfister.ch/it/blog/pi-hole-2026-12-0-ftl-6-9-1-core-6-7-e-web-6-6-2-correggono-21-vulnerabilita-di-sicurezza
translationSourceHash: 920fd94f9c6085945a6cdc115730f24d3aafcc0b25498ea8c7495460850f45a6
translationModel: gpt-5.6-terra
translatedAt: 2026-12-21T03:19:46.565Z
translationReview: automatic
---

# Pi-hole 2026.12.0: FTL 6.9.1, Core 6.7 e Web 6.6.2 correggono 21 vulnerabilità di sicurezza

Pi-hole ha pubblicato il 20 dicembre 2026 l’immagine Docker 2026.12.0. Include Pi-hole FTL v6.9.1, Pi-hole Core v6.7 e la Web Interface v6.6.2, pubblicati lo stesso giorno. Insieme, le release correggono 21 Security Advisory in FTL, Core, Web Interface e immagine Docker, sette dei quali con gravità High (CVSS da 7.1 a 7.5). Secondo il produttore, quattro vulnerabilità possono essere sfruttate senza autenticazione, tra cui un arresto anomalo di FTL tramite JSON annidato, che interrompe contemporaneamente DNS, DHCP e Web Interface. Un Advisory riguarda la correzione incompleta di `files.gravity` della release precedente. Inoltre, FTL e Core modificano il comportamento della disattivazione temporanea del blocking, nelle installazioni SysV e con `pihole -up`. La release è destinata a tutti gli operatori di Pi-hole, sia in un container Docker sia come installazione bare metal. Lo stato precedente è descritto nell’articolo su [Pi-hole 2026.11.0](/blog/pihole-2026-11-0).

## Le versioni in sintesi

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| Docker 2026.12.0 | 20.12.2026 | Release dell’immagine | riunisce FTL v6.9.1, Core v6.7 e Web v6.6.2; il job Gravity settimanale viene eseguito come `pihole`, Alpine 3.25.1, adlist predefinita sui nuovi volumi |
| FTL v6.9.1 | 20.12.2026 | Patch release | dodici Advisory (tre High), dnsmasq v2.93+73, disattivazione temporanea del blocking solo in memoria |
| Core v6.7 | 20.12.2026 | Minor release | sei Advisory (tre High), `pihole -up` richiede una directory della Web Interface di proprietà di root, avvio di FTL su SysV tramite `setpriv` |
| Web v6.6.2 | 20.12.2026 | Patch release | due Advisory (Low) relativi a HTML injection |

Secondo le note di rilascio, FTL v6.9.1 è un backport di correzioni dal branch `development` a v6.9, senza includere il lavoro su v7. FTL v6.9.1 e Core v6.7 sono coordinati tra loro: solo con Core v6.7 `pihole status` mostra correttamente lo stato del blocking durante una disattivazione limitata nel tempo.

## Correzioni di sicurezza con gravità High

Gli Advisory sono pubblicati dal 20 dicembre 2026. Per gli Advisory esaminati non era assegnato alcun ID CVE (stato: 20 dicembre 2026).

- **GHSA-x9cg-8x46-m9cp (FTL), CVSS 7.5:** FTL analizza il body di ogni richiesta API come JSON prima di verificare l’autenticazione. Parentesi profondamente annidate causavano un overflow dello stack dei thread del web server (CWE-674); l’intero processo `pihole-FTL` andava in crash e con esso DNS, DHCP e Web Interface. È richiesto soltanto l’accesso di rete alla porta web (per impostazione predefinita 80/443 su tutte le interfacce). Sono interessate le versioni FTL fino alla 6.9; la correzione è in 6.9.1 con uno stack worker di 1 MiB.
- **GHSA-6c3v-crx4-3m84 (FTL), CVSS 7.5:** Con `debug.api` attivato, FTL scriveva nei log ID di sessione e token CSRF, consentendo il takeover di una sessione amministrativa. Il logging di questi valori è stato rimosso.
- **GHSA-6pg7-pmq5-4h96 (FTL), CVSS 7.3:** `pihole-FTL --config` seguiva come root un symlink predisposto in `/etc/pihole` e poteva sovrascrivere file. I file vengono ora creati senza seguire i symlink.
- **GHSA-w7rx-qw93-3qff (Core), CVSS 7.3:** `pihole -up`, `pihole -r` e la disinstallazione eseguivano git come root nella directory indicata da `webserver.paths.webroot` in `pihole.toml` (CWE-73). Chi poteva eseguire codice come utente `pihole` poteva collocarvi un repository; se un amministratore avviava poi `sudo pihole -up`, un comando dell’attaccante veniva eseguito come root. Sono interessate le versioni Core fino alla 6.6.
- **GHSA-f93f-5q2v-8j5p (Core), CVSS 7.2:** Un tipo di lista non numerico in una `gravity.db` importata tramite Teleporter veniva valutato in `gravity.sh` come aritmetica Bash. Con una sessione amministrativa o tramite un backup ripristinato era quindi possibile eseguire comandi come utente `pihole`. `gravity.sh` ora ignora tali liste.
- **GHSA-vr2p-4hp8-g79m (Core), CVSS 7.2:** La correzione in Core v6.6 per `files.gravity` era incompleta. Un percorso derivato da esso veniva ancora utilizzato senza protezione in due script `sed` e consentiva l’esecuzione di comandi come `pihole`. I percorsi vengono ora sostituiti come semplice testo.
- **GHSA-hpcg-cr66-qwx8 (Docker), CVSS 7.1:** Il crontab root dell’immagine reindirizzava l’output dell’aggiornamento Gravity settimanale a `/var/log/pihole/pihole_updateGravity.log`, una directory dell’utente `pihole` (CWE-59). Un symlink collocato lì consentiva a root di troncare e sovrascrivere file arbitrari. È richiesta l’esecuzione di codice come `pihole` nel container. Sono interessate le immagini fino alla 2026.11.0; dalla 2026.12.0 il job viene eseguito come `pihole`. Secondo l’Advisory, il modello cron per installazioni bare metal non è interessato.

## Correzioni di sicurezza con gravità Medium

- **GHSA-98xj-5r5x-f23f (FTL), CVSS 5.9:** Overflow dell’heap durante la riscrittura di una risposta CNAME bloccata con EDNS0. Secondo il produttore, sfruttabile senza autenticazione.
- **GHSA-26pj-8pxh-x5rj (FTL), CVSS 5.9:** Crash in FTL v6.7 fino a v6.9 con una risposta regex `;reply=CNAME` a causa di un puntatore non valido. Sono interessati solo i filtri regex con questa destinazione.
- **GHSA-rq38-vgp4-7mff (FTL), CVSS 6.6:** Un percorso di log sotto `/proc/self/root` aggirava la verifica della web root e consentiva l’esecuzione Lua come root.
- **GHSA-6xgq-xmm6-w3c4 (FTL), CVSS 4.3:** Risposte senza autenticazione potevano riempire la memoria condivisa fino alla terminazione di FTL.
- **GHSA-v533-5hm8-mf45 (Core), CVSS 6.7:** `pihole -r` e `pihole -up` eseguivano `git reset --hard` e `chmod -R` come root sulla directory indicata in `pihole.toml`, senza verificare che fosse la Web Interface.
- **GHSA-x2mh-9q5v-9x64 (Core), CVSS 5.0:** `pihole -d` leggeva ancora come root percorsi di log configurati al di fuori di `/var/log/pihole`; la correzione di Core v6.6 copriva solo questa directory.
- **GHSA-83v3-2gr8-2982 (Core), CVSS 4.4:** Sui sistemi senza systemd o OpenRC, lo script SysV init impostava le capability di FTL come file capability su un binario eseguibile da tutti; ogni utente locale le otteneva così. FTL ora si avvia tramite `setpriv` con Ambient Capabilities.

## Correzioni di sicurezza con gravità Low

- **GHSA-gf3w-7wxc-j4qx (FTL), CVSS 2.5:** Nelle installazioni SysV, l’elenco DNS personalizzato era scrivibile da tutti perché FTL reimpostava la umask.
- **GHSA-vq9w-xj6w-rh9q (FTL), CVSS 3.8:** Un’importazione Teleporter in formato v5 ignorava `misc.readOnly`. Le importazioni vengono ora rifiutate in modalità di sola lettura.
- **GHSA-p3p4-4hfw-mmww (FTL), CVSS 3.3:** Non esisteva alcun blocco per i codici 2FA. Dopo dieci codici non validi, l’accesso viene ora bloccato.
- **GHSA-g8j4-29cw-fhvc (FTL), CVSS 3.1:** Un accesso durante una modifica della password poteva riuscire con la vecchia password.
- **GHSA-mr56-6wh4-727j (FTL), CVSS 3.1:** Con `debug.api` venivano registrati hash e salt delle password ed erano leggibili dalle sessioni dell’app in sola lettura.
- **GHSA-hvwr-4qf7-6223 e GHSA-g47g-4gqx-cmf6 (Web), ciascuno CVSS 2.8:** HTML injection nella visualizzazione della versione nel footer e nella tabella dei lease DHCP da parte di un utente locale `pihole`. Web v6.6.2 esegue l’escaping di entrambi gli output.

Se avete attivato `debug.api` e condiviso i log, GHSA-6c3v-crx4-3m84 e GHSA-mr56-6wh4-727j riguardano anche tali log. Le note di rilascio e il post del blog non contengono una raccomandazione di cambiare le password (stato: 20 dicembre 2026).

## Comportamento modificato dopo l’aggiornamento

- **Disattivazione temporanea del blocking:** FTL v6.9.1 conserva una disattivazione limitata nel tempo soltanto in memoria. Finora veniva scritta in `pihole.toml`; un riavvio prima della scadenza del timer lasciava il blocking disattivato in modo permanente. Un riavvio ora termina la disattivazione. Mentre il timer è in esecuzione, `dns.blocking.active` e `GET /api/config/dns/blocking/active` mostrano il valore configurato, `GET /api/dns/blocking` quello effettivo. L’impostazione di `active = true` ha effetto solo allo scadere del timer.
- **Cache DNS:** La disattivazione del blocking non svuota più la cache DNS; l’attivazione continua a svuotarla.
- **Installazioni SysV:** Senza systemd o OpenRC, FTL non si avvia se non è possibile concedere una capability necessaria. Il servizio indica quali mancano.
- **`pihole -up`, `pihole -r` e disinstallazione:** La directory della Web Interface deve essere un checkout di proprietà di root, altrimenti i comandi rifiutano l’esecuzione. Gli script di Pi-hole vengono inoltre installati con root come proprietario.
- **Docker:** Il job Gravity settimanale viene eseguito come `pihole` anziché come root. I nuovi volumi ricevono l’adlist predefinita nel database Gravity.

Dopo l’aggiornamento, controllate script o integrazioni che disattivano temporaneamente il blocking tramite API e valutano `dns.blocking.active`: per lo stato effettivo è determinante `GET /api/dns/blocking`. Nelle installazioni SysV, verificate dopo l’aggiornamento che FTL sia stato avviato.

## DNS e ulteriori correzioni in FTL v6.9.1

Il dnsmasq integrato è alla v2.93+73 e include correzioni dal branch upstream `master` per la convalida DNSSEC e per accessi alla memoria fuori dai limiti. FTL ora risponde alle corrispondenze regex con `;reply=CNAME` usando `NOERROR`. Le query da scartare vengono scartate anche via TCP e le query duplicate ricevono nuovamente la risposta. FTL ora verifica ogni dominio di una catena CNAME dalla cache. Le voci di elenco con un punto finale venivano finora conteggiate come valide, ma non applicate; ora hanno effetto. Ulteriori correzioni riguardano errori di conteggio nelle query duplicate e nelle pagine di blocco dell’upstream risposte dalla cache, nonché ID riutilizzati per domini e client con `database.DBimport = false`.

Nel web server, le porte in ascolto non arrivano più ai worker TCP forkati e un web server fermato senza porta non rimane più bloccato. Le risposte `GET /api/config` e `PATCH` potevano leggere un valore che una modifica simultanea aveva già liberato. Il ripristino WAL dopo un arresto non pulito non appare più come errore nel log. Riguardo a DHCP, le note di rilascio non menzionano altre modifiche oltre all’aggiornamento di dnsmasq.

## Modifiche in Core v6.7 e nell’immagine Docker

Core v6.7 impedisce esecuzioni parallele di `pihole -g`, corregge il ripristino del backup e recepisce le modifiche alle liste effettuate durante un’esecuzione Gravity. `pihole status` ora interroga FTL sullo stato del blocking, `pihole tail` gestisce percorsi di log con spazi. I job cron dell’utente `pihole` funzionano anche con cronie, perché il file cron imposta `HOME=/`. Il codice di migrazione per database Gravity precedenti a v5 è stato rimosso.

L’immagine Docker è basata su Alpine 3.25.1 e genera attestazioni SBOM con BuildKit durante la build.

## Procedura consigliata

Aggiornate all’immagine Docker 2026.12.0 oppure, per le installazioni bare metal, a FTL v6.9.1, Core v6.7 e Web v6.6.2. Il produttore indica l’aggiornamento come la misura più importante, poiché quattro vulnerabilità sono sfruttabili senza autenticazione. Se la Web Interface di Pi-hole è raggiungibile da Internet o da reti non attendibili, GHSA-x9cg-8x46-m9cp vi riguarda direttamente. Prima create un backup con Teleporter (Settings, Teleporter nella Web Interface oppure `pihole-FTL --teleporter`) e leggete i changelog, come raccomandato dal produttore. Aggiornate le installazioni bare metal con `pihole -up`; la directory della Web Interface deve essere per questo un checkout di proprietà di root. Nel container, secondo la documentazione, `pihole -up` e `pihole -r` sono disattivati; sostituite quindi l’immagine e mantenete i volumi. Con Docker Compose, secondo la documentazione, eseguite i seguenti comandi nella directory della `docker-compose.yml`:

```bash
docker compose pull
docker compose down
docker compose up -d
```

Per le installazioni con `docker run`, la documentazione indica `docker pull pihole/pihole:latest`, poi `docker stop pihole` e `docker rm pihole` e un nuovo `docker run` con gli argomenti precedenti. Né le note di rilascio né il post del blog indicano problemi noti o periodi di supporto; anche l’articolo sulla 2026.11.0 non conteneva punti aperti (stato: 20 dicembre 2026).

## Fonti

1.  [GitHub: pi-hole/docker-pi-hole Release 2026.12.0](https://github.com/pi-hole/docker-pi-hole/releases/tag/2026.12.0): note di rilascio dell’immagine Docker con versioni dei componenti, modifiche Docker e elenco dei 21 Advisory.

2.  [GitHub: pi-hole/FTL Release v6.9.1](https://github.com/pi-hole/FTL/releases/tag/v6.9.1): dodici Advisory, modifiche di comportamento nella disattivazione del blocking, dnsmasq v2.93+73, correzioni DNS e web server.

3.  [GitHub: pi-hole/pi-hole Release v6.7](https://github.com/pi-hole/pi-hole/releases/tag/v6.7): sei Advisory Core, requisito per pihole -up, modifiche per SysV e Gravity.

4.  [GitHub: pi-hole/web Release v6.6.2](https://github.com/pi-hole/web/releases/tag/v6.6.2): due Advisory relativi a HTML injection e correzioni minori.

5.  [GitHub Advisory GHSA-x9cg-8x46-m9cp](https://github.com/pi-hole/FTL/security/advisories/GHSA-x9cg-8x46-m9cp): arresto anomalo di FTL senza autenticazione tramite JSON annidato, CVSS 7.5, versioni interessate fino alla 6.9.

6.  [GitHub Advisory GHSA-w7rx-qw93-3qff](https://github.com/pi-hole/pi-hole/security/advisories/GHSA-w7rx-qw93-3qff): git come root in un percorso da pihole.toml, CVSS 7.3, requisiti.

7.  [GitHub Advisory GHSA-hpcg-cr66-qwx8](https://github.com/pi-hole/docker-pi-hole/security/advisories/GHSA-hpcg-cr66-qwx8): symlink nella directory di log del job Gravity nell’immagine Docker, CVSS 7.1, bare metal non interessato.

8.  [Pi-hole Blog: Pi-hole FTL v6.9.1, Core v6.7, Web v6.6.2 and Docker 2026.12.0 released](https://pi-hole.net/blog/2026/12/20/pi-hole-ftl-v6-9-1-core-v6-7-web-v6-6-2-and-docker-2026-12-0-released/): annuncio con indicazioni per l’aggiornamento, backup Teleporter e priorità delle vulnerabilità senza autenticazione.

9.  [Pi-hole Docs: Upgrading Pi-hole in Docker](https://docs.pi-hole.net/docker/upgrading/): comandi di aggiornamento per Docker Compose e docker run, pihole -up disattivato nel container.
