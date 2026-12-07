---
title: "RustDesk 1.5.4: IPC Unix con verifica dei peer, 2FA Telegram senza fallback TLS e installer senza regole firewall"
navTitle: "RustDesk 1.5.4"
description: "RustDesk 1.5.4 verifica su Linux e macOS i mittenti dei messaggi IPC, evita che il token del bot Telegram finisca nei log e nelle connessioni senza certificato valido e impone l'autorizzazione della tastiera su Android. Tra le novità figurano un parametro dell'installer per evitare regole firewall e la cattura DRM in tutti i pacchetti Linux. Si raccomanda di aggiornare tutti i client."
date: "2026-12-07"
kategorie: "Assistenza remota e supporto"
timeToRead: "6 min di lettura"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-4-ipc-unix-con-verifica-dei-peer-2fa-telegram-senza-fallback-tls-e-installer-senza"
translationId: article-7749e048aece8765
translationOf: rustdesk-1-5-4
url: https://rafaelpfister.ch/it/blog/rustdesk-1-5-4-ipc-unix-con-verifica-dei-peer-2fa-telegram-senza-fallback-tls-e-installer-senza
translationSourceHash: 7cdeb674e741531d9d4a541605cf6c2aeb9e07e7c34e567a0d9ea63012af02ca
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T04:24:16.157Z
translationReview: automatic
---

# RustDesk 1.5.4: IPC Unix con verifica dei peer, 2FA Telegram senza fallback TLS e installer senza regole firewall

RustDesk ha pubblicato il 5 dicembre 2026 la versione 1.5.4 del client, quasi quattro settimane dopo la 1.5.3. La release introduce dieci nuove funzionalità, due modifiche e 54 correzioni di errori. Sono rilevanti per la sicurezza la verifica delle credenziali peer per l'IPC Unix su Linux e macOS, la gestione del token del bot Telegram durante l'autenticazione a due fattori, l'applicazione dell'autorizzazione della tastiera su Android e l'omissione della password predefinita della rubrica nel caricamento delle informazioni di sistema. Il produttore non cita una CVE né un Security Advisory al riguardo (situazione al 7 dicembre 2026). Per gli amministratori sono inoltre rilevanti il nuovo parametro dell'installer `FIREWALLRULES` su Windows, la cattura DRM in tutti i pacchetti Linux e l'intervallo Heartbeat configurabile per il server API. Lo stato precedente è descritto nell'articolo [RustDesk 1.5.3: connessione con consenso, destinazioni relay verificate e IPC Windows rafforzato](/blog/rustdesk-1-5-3).

## Panoramica delle versioni

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| 1.5.4 | 05.12.2026 | Release del client | Autenticazione IPC Unix, token Telegram senza log e fallback TLS, autorizzazione della tastiera Android, nessuna password della rubrica nel caricamento Sysinfo, `FIREWALLRULES` per l'installer Windows, cattura DRM in tutti i pacchetti Linux, intervallo Heartbeat, rustls 0.23.46, 54 correzioni di errori |

Tra la 1.5.3 e la 1.5.4, nella pagina delle release è indicata solo la build Nightly. Il server open source (`rustdesk-server`) non ha ricevuto una nuova release; l'ultima versione rimane la 1.1.16 del 20 luglio 2026.

## Correzioni rilevanti per la sicurezza

### IPC Unix con verifica delle credenziali peer (PR #17235)

Su Linux e macOS, il listener principale verifica le credenziali peer del kernel prima di elaborare i messaggi IPC. Secondo la PR, ciò riguarda tra l'altro la sincronizzazione della configurazione nonché le modifiche a password e credenziali, che finora non venivano verificate rispetto all'identità del mittente. Il listener ora accetta soltanto root o il proprio UID e, nelle versioni installate, inoltre soltanto l'eseguibile previsto. I comandi di amministrazione root verificano UID ed eseguibile del server prima di inviare configurazione o credenziali; i messaggi di sincronizzazione del servizio provenienti da client non root devono corrispondere a UID e PID del processo che detiene il socket dell'utente. La PR è stata integrata il 30 novembre 2026.

La PR indica le seguenti limitazioni:

- Se un listener ancora in esecuzione non riesce a risolvere il proprio percorso eseguibile dopo un aggiornamento del pacchetto, rifiuta il subentro. Rimedio secondo la PR: riavviare il processo che detiene il socket.
- Se una copia installata e una portabile condividono UID e socket, il risultato dipende da quale copia detiene il socket. Gestite un listener installato con la GUI della stessa installazione.
- Su Nix il listener rifiuta peer il cui eseguibile punta a un diverso percorso `/nix/store`. Secondo l'autore, un aggiornamento con generazioni miste non è stato testato.

### Token del bot Telegram nell'autenticazione a due fattori (PR #17375)

L'API del bot Telegram prevede il token nel percorso dell'URL. Secondo la PR, RustDesk in precedenza scriveva il token nel file di log a ogni accesso 2FA se `api.telegram.org` non era raggiungibile. In caso di errore TLS, il client ripeteva inoltre la richiesta accettando certificati non validi, cosicché una parte nel percorso di rete poteva ottenere token e codice 2FA. Ora RustDesk invia le richieste Telegram una sola volta tramite rustls con verifica dei certificati (sul desktop rispetto ai certificati root del sistema operativo), senza fallback e senza URL nei messaggi di errore. L'output di debug maschera i campi del token.

Le reti con TLS interception la cui CA non è considerata attendibile dal sistema operativo non possono più raggiungere Telegram; l'autore lo definisce intenzionale. Se utilizzate Telegram per la 2FA dietro un proxy di questo tipo, la CA di interception deve essere presente nell'archivio certificati del sistema oppure Telegram deve essere escluso dall'interception. La PR non indica misure per i file di log delle versioni precedenti.

### Ulteriori correzioni

- **Autorizzazione della tastiera Android (PR #17061):** secondo la PR, gli input di mouse, touch e tastiera da una controparte venivano inoltrati anche quando l'autorizzazione della tastiera era disattivata. Ora tutti e tre gli handler verificano prima l'autorizzazione. Come modifica del comportamento, un clic della controparte non riattiva più lo schermo se l'input non è consentito; nelle sessioni di sola visualizzazione l'utente deve accendere lo schermo sul dispositivo.
- **Caricamento Sysinfo (PR #17130):** la password predefinita della rubrica non viene più inviata al server API insieme alle informazioni di sistema. Le restanti informazioni di sistema continuano a essere trasmesse.
- **Privacy Mode (PR #17090, #17333):** correzioni nell'inizializzazione e nel ripristino dopo un arresto anomalo del display.
- **Terminali root su Linux (PR #17395):** limitati al desktop root attivo.
- **Appunti (PR #17065, #17113):** i servizi degli appunti vengono avviati solo dopo l'autorizzazione; su Windows è stata corretta una perdita nelle risposte degli appunti.
- **rustls (PR #17371):** aggiornato alla versione 0.23.46.

## Nuove funzionalità per esercizio e deployment

### Installer Windows senza regole firewall (PR #17107)

L'installer supporta il parametro `FIREWALLRULES`. La PR indica i seguenti comandi:

```powershell
msiexec /i RustDesk.msi /qn FIREWALLRULES=N
RustDesk.exe --silent-install FIREWALLRULES=N
```

<details class="options-details">
<summary>Spiegazione delle opzioni</summary>

| Opzione | Effetto |
|---|---|
| `/i RustDesk.msi` | installa il pacchetto MSI |
| `/qn` | installazione senza interfaccia utente |
| `--silent-install` | installazione silenziosa con l'installer EXE |
| `FIREWALLRULES=N` | non crea regole firewall; `Y`, `y` o `1` le creano, `N`, `n` o `0` le omettono |

</details>

Senza parametro, l'installer utilizza la selezione salvata; altrimenti crea le regole. Entrambi gli installer salvano la selezione nel Registro, in modo che gli aggiornamenti MSI e le reinstallazioni EXE la ereditino. Una disinstallazione rimuove sempre le regole firewall e cancella anche la selezione salvata; dopo una disinstallazione completa, una nuova installazione richiede nuovamente il parametro. L'opzione è disponibile solo dalla riga di comando. Secondo la PR, la disinstallazione durante l'aggiornamento di un pacchetto precedente può ricreare temporaneamente le regole prima che il nuovo pacchetto le rimuova.

### Cattura DRM in tutti i pacchetti Linux (PR #17089)

La cattura DRM/KMS non è più nel pacchetto separato `rustdesk-unattended-wayland`, ma è inclusa in tutti i pacchetti Linux (deb, rpm, SUSE-rpm, Arch). Il pacchetto deb sostituisce `rustdesk-unattended-wayland`. La funzione è disattivata per impostazione predefinita e viene attivata tramite l'opzione `allow-drm-capture`: nella GUI (casella di controllo “Use DRM screen capture" nella sezione Wayland delle impostazioni generali), con `sudo rustdesk --option allow-drm-capture Y` oppure tramite una policy o un Custom Client.

Secondo la PR:

- Chi passa da `rustdesk-unattended-wayland` trova la cattura DRM disattivata e deve attivarla.
- Una modifica dell'opzione riavvia tutti i processi `--server`, interrompe le sessioni in corso e chiude le sessioni terminali aperte.
- Ogni utente locale che può aprire la GUI può attivare l'opzione per l'intero sistema. Se ciò non deve essere possibile, impostate il valore tramite una policy o un Custom Client.
- Se libdrmtap non può essere caricata, ad esempio con una versione vecchia di glibc, opzione e avviso vengono nascosti e la cattura continua tramite PipeWire.

### Ulteriori novità

- **Intervallo Heartbeat (PR #17256):** l'opzione `api-idle-heartbeat-interval-seconds` stabilisce quanto spesso un dispositivo inattivo invia un heartbeat al server API. Il valore predefinito è 15 secondi; sono consentiti da 15 a 300 secondi. Secondo la PR, è pensato per dispositivi con connessione a consumo. Quando si cambia server API, viene inviato immediatamente un heartbeat.
- **Custom Clients (PR #16968, #17092, #17318):** testo personalizzato per il pulsante Quit nei client solo in entrata, nascondere il login con nome utente e password, nascondere azioni e menu della barra degli strumenti della sessione.
- **macOS (PR #17135):** visualizzazione di una fotocamera remota.
- **Ulteriori:** modalità tastiera nelle impostazioni del display (PR #17236), build Linux per riscv64 nella CI (PR #16374), barre laterali ridimensionabili per rubrica e dispositivi raggiungibili (PR #17153). La scheda informativa SELinux obsoleta è stata rimossa (PR #17197).

## Correzioni di errori per piattaforma

- **macOS:** panic all'avvio, registrazione audio interrotta in caso di interruzione dello stream ScreenCaptureKit, espulsione del DMG durante l'aggiornamento, URL di file negli appunti.
- **Windows:** visualizzazione delle unità durante l'ordinamento, dimensioni dei file negli elenchi, Unicode in Auto-Type, tasti di navigazione con flag Extended, controllo degli aggiornamenti nel Registro, avviso in assenza del servizio, helper terminale a 32 bit (ConPTY), dimensioni delle icone.
- **Linux:** layout della finestra dopo la minimizzazione, scorrimento orizzontale tramite uinput, movimento relativo del mouse, cursori X11 vuoti, sfondo trasparente da Flutter 3.27, mancato avvio di `--server` in sospensione, AppImage su aarch64.
- **Wayland:** stream non assegnati, portali solo con DMA-BUF (ad es. niri), nessun avviso di selezione con token di ripristino esistente, passi di scorrimento discreti.
- **Android:** interruttore dei log, sincronizzazione del servizio di input, orientamento del mouse virtuale, gestore file sopra la barra di navigazione.
- **Ulteriori:** selezione della lingua per il norvegese, ordine di inizializzazione di libsodium, propagazione degli errori con TCP e WebSocket, consegna del motivo di chiusura durante l'arresto, confronto dei file con ora di modifica in secondi interi.

## Problemi noti

- **Protezione dal rollback negli aggiornamenti firmati (dalla 1.5.1):** ancora aperta. Le note di rilascio della 1.5.4 non indicano modifiche al riguardo.
- **Variante portabile su Windows (dalla 1.5.1):** le note di rilascio della 1.5.4 non indicano modifiche al riguardo.
- **Trusted Devices V2 (dalla 1.5.1):** i limiti noti (revoca asincrona, scadenza secondo l'orologio di sistema dell'host) non sono trattati nelle note di rilascio della 1.5.4.
- **Fallback relay con `--mask` (dalla 1.5.3):** le note di rilascio della 1.5.4 non indicano modifiche al riguardo.
- **Nome della pipe già occupato (dalla 1.5.3):** le note di rilascio della 1.5.4 non indicano modifiche al riguardo.
- **Risposte delle policy (dalla 1.5.3):** ancora non autenticate. Le note di rilascio della 1.5.4 non indicano modifiche al riguardo.
- **Subentro del listener IPC Unix (nuovo):** dopo un aggiornamento del pacchetto, il subentro può fallire se il vecchio listener non risolve il proprio percorso eseguibile (PR #17235). Su macOS, secondo la review, il vecchio listener registra un rifiuto nonostante il subentro riesca.
- **Gesti Android (nuovo):** se l'autorizzazione viene revocata durante un gesto di scorrimento o trascinamento, secondo la PR #17061 il servizio di input può rimanere a metà del gesto.
- **Cattura DRM (nuovo):** secondo la PR #17089, al momento dell'integrazione non erano stati verificati i pacchetti aarch64 e Arch, il greeter GDM e SELinux su Fedora/RHEL.

## Procedura consigliata

Aggiornate tutti i client alla versione 1.5.4. Su Linux e macOS, dopo l'aggiornamento del pacchetto, presumete che il processo RustDesk in esecuzione debba essere riavviato se la GUI non stabilisce una connessione al listener (PR #17235). Prima del rollout, verificate se utilizzate la 2FA Telegram dietro un proxy di TLS interception, se su Windows le regole firewall debbano essere soppresse tramite `FIREWALLRULES=N` e se i dispositivi Linux usano finora `rustdesk-unattended-wayland`; in tal caso, dopo l'aggiornamento occorre attivare la cattura DRM. Per questa release non è necessario aggiornare il server open source. Le note di rilascio non contengono indicazioni sui periodi di supporto (situazione al 7 dicembre 2026).

## Fonti

1.  [GitHub: RustDesk Release 1.5.4](https://github.com/rustdesk/rustdesk/releases/tag/1.5.4): note di rilascio con data, nuove funzioni, modifiche e correzioni di errori.

2.  [GitHub: RustDesk Releases](https://github.com/rustdesk/rustdesk/releases): elenco delle versioni, tra la 1.5.3 e la 1.5.4 solo build Nightly.

3.  [GitHub: PR #17235, autenticazione IPC Unix](https://github.com/rustdesk/rustdesk/pull/17235): verifica delle credenziali peer, compatibilità e limitazioni.

4.  [GitHub: PR #17375, token del bot Telegram](https://github.com/rustdesk/rustdesk/pull/17375): token nei log, fallback TLS e comportamento dietro TLS interception.

5.  [GitHub: PR #17061, autorizzazione della tastiera Android](https://github.com/rustdesk/rustdesk/pull/17061): applicazione dell'autorizzazione e modifica del comportamento.

6.  [GitHub: PR #17130, Sysinfo senza password della rubrica](https://github.com/rustdesk/rustdesk/pull/17130): rimozione della password dal caricamento.

7.  [GitHub: PR #17107, installer senza regole firewall](https://github.com/rustdesk/rustdesk/pull/17107): parametro `FIREWALLRULES`, comandi e comportamento durante aggiornamento e disinstallazione.

8.  [GitHub: PR #17089, cattura DRM in tutti i pacchetti Linux](https://github.com/rustdesk/rustdesk/pull/17089): opzione `allow-drm-capture`, cambio di pacchetto e verifiche aperte.

9.  [GitHub: PR #17256, intervallo Heartbeat](https://github.com/rustdesk/rustdesk/pull/17256): opzione `api-idle-heartbeat-interval-seconds`, valore predefinito e intervallo.

10.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): nessun advisory pubblicato (situazione al 7 dicembre 2026).

11.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): ultima versione del server 1.1.16 del 20 luglio 2026.

12.  [RustDesk 1.5.3: connessione con consenso, destinazioni relay verificate e IPC Windows rafforzato](/blog/rustdesk-1-5-3): stato della release precedente.
