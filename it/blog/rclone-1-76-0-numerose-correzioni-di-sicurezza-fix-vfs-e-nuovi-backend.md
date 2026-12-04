---
title: "Rclone 1.76.0: numerose correzioni di sicurezza, del VFS e nuovi backend"
navTitle: "Rclone 1.76.0"
description: "Rclone 1.76.0 del 6 novembre 2026 chiude vulnerabilità in serve, rc e diversi backend, tra cui una falla nell'Auth Proxy di serve sftp con CVSS 8.1, corregge cinque errori nel layer VFS e blocca per impostazione predefinita i redirect da HTTPS a HTTP. Chi gestisce mount, servizi serve e rc dovrebbe aggiornare e verificare le impostazioni predefinite modificate."
date: "2026-11-11"
kategorie: "Rclone"
timeToRead: "7 min di lettura"
themen:
  - rclone
produkte:
  - "rclone"
protokolle:
  - "releases"
  - "storage"
slug: "rclone-1-76-0-numerose-correzioni-di-sicurezza-fix-vfs-e-nuovi-backend"
translationId: article-aa7be1fdff77b8cc
translationOf: rclone-1-76-0
translationSourceHash: 656ec69634638a0e21e69f2fbabe362ea68c2f0c24f793223bf6218d16ad132a
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:32:59.781Z
translationReview: automatic
url: https://rafaelpfister.ch/it/blog/rclone-1-76-0-numerose-correzioni-di-sicurezza-fix-vfs-e-nuovi-backend
---

# Rclone 1.76.0: numerose correzioni di sicurezza, del VFS e nuovi backend

Rclone 1.76.0 è stato pubblicato il 6 novembre 2026, circa quattro settimane dopo la versione 1.75.2 (9 ottobre 2026). Il changelog elenca venti voci nella sezione Security, tra cui una vulnerabilità nell'Auth Proxy di `rclone serve sftp` con CVSS 8.1, fughe di credenziali nei redirect dei backend Swift, NetStorage, Seafile e Ulozto, nonché diversi escape tramite symlink nel backend `local`. Si aggiungono cinque correzioni nel layer VFS, su cui si basano `rclone mount` e i comandi serve, estensioni del backend S3, due nuovi backend (Dosya e Infomaniak kDrive) e il nuovo comando `index`. Alcune impostazioni predefinite cambiano: i redirect da HTTPS a HTTP vengono rifiutati, i listener TCP Multipath sono disattivati e i pattern glob nei filtri vengono valutati in modo più rigoroso. La release si rivolge a tutti coloro che utilizzano Rclone per mount, sincronizzazioni, backup o come server con `rclone serve` e `rclone rcd`. Per informazioni sui mount nei container, vedere l'articolo [Gestire in modo affidabile i mount Rclone in Docker](/blog/rclone-mount-in-docker-container).

## Panoramica delle versioni

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| 1.76.0 | 06.11.2026 | Release di funzionalità | Correzioni di sicurezza in serve sftp (CVSS 8.1), rc, lib/http, local e quattro backend; Go 1.27.3; cinque correzioni VFS; protezione dai redirect `--allow-https-downgrade`; nuovi backend Dosya e Infomaniak kDrive; comando `index` |

La versione più recente finora era la 1.75.2. Fino all'11 novembre 2026 non è stata pubblicata alcuna patch release 1.76.x.

## Correzioni di sicurezza con advisory

Il progetto Rclone ha pubblicato le seguenti vulnerabilità come GitHub Security Advisory il 6 novembre 2026. Tutte indicano la versione 1.76.0 come versione corretta; a nessuna è stato assegnato un ID CVE (situazione all'11 novembre 2026, contrassegnate nel changelog come «CVE-PENDING»).

- **GHSA-66qv-66mg-9h74, CVSS 8.1 (High):** In `rclone serve sftp` con `--auth-proxy`, la chiave della cache dell'Auth Proxy non includeva il tipo di autenticazione. Di conseguenza, una chiave pubblica nota poteva essere riutilizzata come password se l'Auth Proxy tratta diversamente l'autenticazione con chiave e con password, aggressore e vittima usano lo stesso nome utente e lo stesso IP client e la voce nella cache è ancora valida (predefinito: 300 secondi di inattività). Gli stessi IP client possono verificarsi, ad esempio, dietro NAT, un bastion host o un load balancer. Secondo l'advisory, gli altri protocolli serve non sono interessati. Il campo delle versioni interessate indica «>= 1.51.0, <= 1.76.0», quello della versione corretta indica 1.76.0; fa fede la voce relativa alla correzione nel changelog della 1.76.0.
- **GHSA-vmgx-g9c5-669p, CVSS 4.2:** In `serve sftp`, `serve ftp`, `serve http` e `serve webdav` con `--auth-proxy`, una revoca nell'Auth Proxy non aveva effetto finché esisteva una risposta in cache. Dalla versione 1.76.0, una revoca ha effetto entro cinque minuti. `serve s3` non è interessato.
- **GHSA-hwj7-wp9g-wrv9, CVSS 5.3:** Tramite il tempo di risposta della verifica bcrypt era possibile distinguere nomi utente validi da quelli non validi con `--htpasswd` e `--user`. Sono interessati, tra gli altri, `serve http`, `serve webdav`, `serve restic`, `serve s3`, `rcd` con `--rc-htpasswd` e l'endpoint Metrics con `--metrics-htpasswd`, nelle versioni da 1.56.0 a 1.75.2. Le password non vengono tuttavia divulgate.
- **GHSA-f8p4-8g4j-q3m2, CVSS 5.5:** Se il server rc viene eseguito senza autenticazione HTTP, un client con accesso alla porta poteva esaurire la memoria del processo con una grande richiesta JSON a un metodo non autorizzato (denial of service, versioni da 1.46.0 a 1.75.2). La versione 1.76.0 limita la dimensione della richiesta e rifiuta le chiamate non autorizzate prima di leggere il body. L'advisory indica come workaround l'autenticazione HTTP per rc e un limite al body sul reverse proxy; secondo l'advisory, il binding a localhost non isola tra loro gli account utente locali.
- **GHSA-m97j-7x65-wh93, CVSS 4.8:** I backend Swift, NetStorage e Seafile trasmettevano credenziali durante i redirect verso un altro host o da HTTPS a HTTP. Lo sfruttamento è possibile solo se l'endpoint configurato reindirizza a sua volta, ad esempio tramite un proxy. L'advisory indica come workaround esclusivamente endpoint `https://` e nessun proxy che effettui il downgrade a HTTP.
- **GHSA-3xpx-hjg2-vrjh, CVSS 4.8:** Il backend Ulozto inviava gli header `X-Auth-Token` e `X-User-Token` durante i redirect dai link di download. Per sfruttarlo, un aggressore necessita di una posizione di rete dalla quale possa reindirizzare il traffico CDN.
- **GHSA-r5wv-vqqh-2r9c, CVSS 4.0:** Con `--links` e `--metadata`, il backend `local` poteva scrivere attributi `user.*` al di fuori della directory di destinazione tramite un symlink inserito. Fino all'aggiornamento, l'advisory raccomanda di non utilizzare insieme le due opzioni se terzi possono influenzare la destinazione.

Inoltre, la versione 1.76.0 corregge nel backend `local` altri casi senza advisory dedicato in cui `MkdirMetadata`, `Remove`, `Rmdir` e `DirMove` potevano agire tramite symlink al di fuori della directory radice.

## Dipendenze e impostazioni predefinite modificate

Rclone 1.76.0 è compilato con Go 1.27.3. Il changelog cita CVE-2026-111943: Go aggiunge in `crypto/x509` una blocklist per certificati intermedi compromessi (CVSS 6.8 secondo la valutazione CISA-ADP, interessate le versioni Go precedenti alla 1.26.10 e dalla 1.27.0 fino alla 1.27.3 esclusa). Inoltre, `golang.org/x/net` è stato aggiornato alla v0.62.0 e `github.com/andybalholm/brotli` alla v1.2.7, quest'ultimo a causa di CVE-2026-111497; maggiori informazioni su questa vulnerabilità sono disponibili nell'articolo su [CVE-2026-111497 nel decoder Brotli](/blog/brotli-cve-2026-111497).

Dalla versione 1.76.0, i listener TCP Multipath sono disattivati per impostazione predefinita. Il changelog motiva la scelta con CVE-2026-98432; la voce CVE descrive un use-after-free nello stack TCP del kernel Linux (CVSS 9.8, corretto tra l'altro nelle versioni 6.1.190, 6.6.159, 6.12.113 e 6.18.56). La correzione stessa è fornita dagli aggiornamenti del kernel della distribuzione; Rclone riduce soltanto la propria superficie di attacco. Il changelog non indica un flag per riattivarli.

Panoramica delle modifiche al comportamento predefinito:

- **Redirect:** Rclone rifiuta i redirect da HTTPS a HTTP. Il nuovo flag `--allow-https-downgrade` consente nuovamente di accettarli.
- **Filtri:** `[!...]` nei pattern glob è ora una classe di caratteri negata, `[^...]` esclude `/`. Verificate i file di filtro e le regole `--include`/`--exclude` che usano tali classi prima dell'uso in produzione con `--dry-run`.
- **local:** `--copy-links` non segue più i cicli di symlink. Senza privilegi root, Rclone imposta ora solo le proprietà che un utente normale è autorizzato a impostare. La mancanza di spazio interrompe ora i trasferimenti multi-thread con un errore fatale.
- **Convalida dei parametri:** Vengono rifiutati valori di dimensione troppo grandi, NaN e durate che causano overflow, così come indicazioni temporali `--bwlimit` senza due punti o con segno.
- **bisync:** `--max-delete` tiene conto di `--track-renames`; i valori superiori a 100 vengono rifiutati.
- **operations:** `--immutable` si applica ora anche a `copyto`, `moveto` e alla copia di singoli file.
- **Deprecato:** `--rc-web-gui` e, per `serve s3`, l'opzione `--no-cleanup`, che ora è un alias del nuovo `--directory-markers`.

Gli script e le unità che richiamano Rclone con parametri fissi dovrebbero essere eseguiti una volta dopo l'aggiornamento, verificando eventuali messaggi di errore relativi a valori rifiutati.

## Mount e cache VFS

Per `rclone mount`, il changelog indica una correzione: le istanze VFS non venivano rilasciate in caso di mount non riusciti e durante l'unmount. Nel layer VFS, utilizzato in comune dai comandi Mount e serve, la versione 1.76.0 corregge cinque errori:

- Un truncate che riduceva una dimensione su un file non in cache andava perso.
- Rinominare una directory durante la scadenza della cache delle directory causava un arresto anomalo.
- Le voci virtuali rimanevano nelle directory eliminate.
- Dopo una rinomina differente soltanto per maiuscole/minuscole o normalizzazione Unicode, le voci apparivano due volte.
- L'upload di un file modificato non si avviava finché il file continuava a essere letto.

L'ultimo punto riguarda i mount con cache VFS sui quali un file modificato continua a essere letto mentre dovrebbe essere caricato. In queste configurazioni, dopo l'aggiornamento osservate la coda di upload ed eseguite un test di scrittura e lettura, come descritto nel [piano di test per i mount Rclone](/blog/cloud-mount-testen-dummy-pdfs).

## Backend S3 e Proton Drive

Nel backend S3, Rclone non mette più in buffer gli upload con Object Lock se il valore MD5 della sorgente è noto. È nuovo il comando backend `link` con override firmati per gli header di risposta. Si aggiungono le regioni Fastly EU Central 1 e Scaleway IT-MIL, varie regioni Huawei OBS nonché i provider Autonomys Auto Drive, Clever Cloud Cellar, Infomaniak Swiss Backup, Neon Object Storage e RelAix.Storage. Gli upload multi-thread calcolano i checksum in operazioni di lettura da 1 MiB; dopo un restore viene mostrata l'effettiva Storage Class. Sono stati corretti `rmdir` al livello root con `--s3-directory-markers` e gli URL prefirmati per GCS, Linode e Ceph.

Per `rclone serve s3`, la versione 1.76.0 introduce il flag `--directory-markers` e modifiche a tag, ETag, ETag multipart e scritture condizionali. È stato inoltre corretto il problema per cui i bucket non potevano essere eliminati dopo un upload multipart interrotto.

Il changelog della versione 1.76.0 non contiene voci relative al backend Proton Drive. Le ultime correzioni in merito risalgono alla 1.75.0 (logica di retry, blocchi in caso di errori di convalida, timestamp delle modifiche errati) e alla 1.75.1 (i file caricati con la 1.75.0 non potevano essere letti nelle app Proton). Lo stato del supporto Linux per Proton Drive è descritto nell'articolo [Proton Drive su Linux](/blog/proton-drive-linux-status).

## Altre novità

I due nuovi backend sono Dosya (Kaya) e Infomaniak kDrive. Il nuovo comando `index` scrive elenchi di directory statici in un remoto e, nelle esecuzioni successive, può reindicizzare solo le directory modificate. Rclone supporta CRC-32C come hash, `sync` può controllare l'ordine dei trasferimenti in base ai pattern e la visualizzazione delle directory di `serve http` e `serve webdav` è ordinata e riprogettata. Secondo il changelog, la GUI non è più considerata beta. Le statistiche non contano più due volte `totalBytes` nelle copie lato server e `serve sftp` segnala un errore quando `rmdir` viene applicato a un file, invece di eliminare il file.

## Procedura consigliata

La versione di destinazione è la 1.76.0. L'aggiornamento è particolarmente urgente sui sistemi con `rclone serve sftp --auth-proxy`, con `rclone rcd` o `--rc` senza autenticazione HTTP, con servizi serve protetti da `--htpasswd` e con remoti di tipo Swift, NetStorage, Seafile o Ulozto. Nelle installazioni dai binari ufficiali, `rclone selfupdate` aggiorna il file eseguibile e verifica il download tramite hash e firma; con `rclone selfupdate --check`, Rclone mostra prima quale versione verrebbe installata. Per le installazioni da pacchetti deb o rpm, la documentazione indica `--package deb` oppure `--package rpm`. I mount e i processi serve in esecuzione usano la nuova versione solo dopo un riavvio. Verificate quindi le regole di filtro con classi di caratteri, le pianificazioni temporali `--bwlimit` e le configurazioni che dipendono dai redirect HTTP. Il changelog e la pagina della release non indicano Known Issues per la 1.76.0 (situazione all'11 novembre 2026).

## Fonti

1.  [Rclone: Changelog](https://rclone.org/changelog/): voci relative alla 1.76.0 (6 novembre 2026) e alle versioni dalla 1.75.0 alla 1.75.2 con correzioni di sicurezza e modifiche a Mount, VFS, S3 e Proton Drive.

2.  [GitHub: rclone v1.76.0](https://github.com/rclone/rclone/releases/tag/v1.76.0): pagina della release con binari e rimando al changelog.

3.  [GitHub: Security Advisory di rclone](https://github.com/rclone/rclone/security/advisories): panoramica degli advisory pubblicati il 6 novembre 2026.

4.  [GHSA-66qv-66mg-9h74](https://github.com/rclone/rclone/security/advisories/GHSA-66qv-66mg-9h74): serve sftp, cache dell'Auth Proxy senza tipo di autenticazione, CVSS 8.1.

5.  [GHSA-vmgx-g9c5-669p](https://github.com/rclone/rclone/security/advisories/GHSA-vmgx-g9c5-669p): la revoca nell'Auth Proxy non ha effetto in caso di risposta in cache, CVSS 4.2.

6.  [GHSA-hwj7-wp9g-wrv9](https://github.com/rclone/rclone/security/advisories/GHSA-hwj7-wp9g-wrv9): riconoscimento dei nomi utente tramite timing bcrypt con `--htpasswd`, CVSS 5.3.

7.  [GHSA-f8p4-8g4j-q3m2](https://github.com/rclone/rclone/security/advisories/GHSA-f8p4-8g4j-q3m2): esaurimento della memoria nel server rc tramite richieste JSON troppo grandi, CVSS 5.5.

8.  [GHSA-m97j-7x65-wh93](https://github.com/rclone/rclone/security/advisories/GHSA-m97j-7x65-wh93): fughe di credenziali nei redirect in Swift, NetStorage e Seafile, CVSS 4.8.

9.  [GHSA-3xpx-hjg2-vrjh](https://github.com/rclone/rclone/security/advisories/GHSA-3xpx-hjg2-vrjh): fuga di token nei redirect nel backend Ulozto, CVSS 4.8.

10.  [GHSA-r5wv-vqqh-2r9c](https://github.com/rclone/rclone/security/advisories/GHSA-r5wv-vqqh-2r9c): escape tramite symlink con `--links --metadata` nel backend local, CVSS 4.0.

11.  [CVE.org: CVE-2026-111943](https://www.cve.org/CVERecord?id=CVE-2026-111943): blocklist per certificati intermedi compromessi in Go `crypto/x509`, corretto in Go 1.27.3.

12.  [CVE.org: CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432): use-after-free nello stack TCP del kernel Linux, CVSS 9.8, motivo della disattivazione dei listener TCP Multipath.

13.  [Rclone: rclone selfupdate](https://rclone.org/commands/rclone_selfupdate/): documentazione sull'autoaggiornamento, `--check` e `--package`.

14.  [CVE-2026-111497: vulnerabilità nel decoder Brotli](/blog/brotli-cve-2026-111497): contesto sulla vulnerabilità Brotli affrontata dalla versione 1.76.0 tramite l'aggiornamento delle dipendenze.
