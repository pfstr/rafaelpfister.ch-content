---
title: "RustDesk 1.5.5: protezione IPC per servizi Windows portatili e uinput nei cambi di sessione"
navTitle: "RustDesk 1.5.5"
description: "RustDesk 1.5.5 autentica in Windows il servizio IPC della variante portatile e revoca in Linux le connessioni uinput durante i cambi di sessione logind. La release aggiunge opzioni per Custom Clients e risolve problemi relativi agli appunti, al rifiuto delle connessioni e all'uso della tastiera. Aggiornate i client alla versione 1.5.5 e tenete conto delle limitazioni note."
date: "2026-12-09"
kategorie: "Assistenza remota e supporto"
timeToRead: "6 min di lettura"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-5-protezione-ipc-per-servizi-windows-portatili-e-uinput-nei-cambi-di-sessione"
translationId: article-ba8e0c85975108cf
translationOf: rustdesk-1-5-5
url: https://rafaelpfister.ch/it/blog/rustdesk-1-5-5-protezione-ipc-per-servizi-windows-portatili-e-uinput-nei-cambi-di-sessione
translationSourceHash: 7c2c8f91d6db3efa1f65730015b8f97fe0616972d5f2c092a2bca9c2bac4bb73
translationModel: gpt-5.6-terra
translatedAt: 2026-12-10T03:23:32.538Z
translationReview: automatic
---

# RustDesk 1.5.5: protezione IPC per servizi Windows portatili e uinput nei cambi di sessione

RustDesk ha pubblicato la versione 1.5.5 l'8 dicembre 2026. Il client autentica il servizio IPC della variante Windows portatile prima del passaggio del token e, in Linux, disconnette le connessioni uinput quando cambia la sessione logind attiva. Si aggiungono opzioni di controllo per Custom Clients e correzioni per gli appunti, le connessioni rifiutate e l'uso della tastiera. La release è rivolta agli operatori di client RustDesk gestiti e agli utenti della variante Windows portatile. Lo stato precedente è descritto nell'articolo [RustDesk 1.5.4: Unix-IPC con verifica del peer, Telegram-2FA senza fallback TLS e installer senza regole firewall](/blog/rustdesk-1-5-4).

## Panoramica delle versioni

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| 1.5.5 | 08.12.2026 | Release client | Autenticazione del servizio IPC della variante Windows portatile, revoca di uinput in caso di cambio della sessione logind, opzioni Custom Client, correzioni degli appunti e delle connessioni |

Il server open source `rustdesk-server` non ha ricevuto una nuova release per questa release client. Il suo elenco delle release indica ancora la versione 1.1.16 del 20 luglio 2026 come versione corrente.

## La variante Windows portatile verifica l'IPC prima del passaggio del token

Nella variante Windows portatile, il processo principale di RustDesk possiede il listener IPC, mentre un helper LocalSystem si riconnette. Secondo la PR #17455, il processo principale poteva avviare l'helper dopo che la creazione del listener era fallita. L'helper trasmetteva il proprio token monouso prima di verificare il proprietario della pipe connessa.

La versione 1.5.5 attende la creazione del listener prima di entrambi i percorsi di elevazione. L'helper verifica il processo avviato in base all'ora di creazione e al percorso nativo del file eseguibile. Verifica quindi PID e sessione del server della pipe ed esegue l'handshake del token sulla stessa connessione. I worker di schermo e cursore ricevono la memoria condivisa solo dopo un handshake riuscito. RustDesk rifiuta le connessioni provenienti da un launcher o da un file eseguibile inatteso.

Per gli operatori di client portatili, la verifica del percorso è rilevante: la PR descrive un'identità del percorso, ma non un'attestazione separata dei byte mappati nei processi. Per il logon, l'account deve disporre dell'autorizzazione `WRITE_DAC` per la directory del file eseguibile, altrimenti l'helper non si avvia. Nell'output Sciter pacchettizzato, questa directory si trova in `%LOCALAPPDATA%` dell'utente che avvia il programma.

## Linux: revoca di uinput al cambio della sessione attiva

Dopo aver perso il seat, il servizio Linux può mantenere una connessione uinput a una sessione desktop. La PR #17483 sottoscrive pertanto le modifiche della sessione `seat0` attiva di logind e revoca le connessioni di tastiera, mouse e controllo non appena il monitoraggio segnala un cambio. Il server Wayland gestito può quindi riavviarsi per la sessione attiva e aprire nuovi canali di input.

Questo riavvio disconnette i viewer attivi e le sessioni terminale. Un riavvio di logind o di System D-Bus sospende uinput finché il monitoraggio non torna disponibile; successivamente il Wayland-`--server` gestito si riavvia una volta. Per i server root greeter senza DRM o con `RUSTDESK_FORCED_DISPLAY_SERVER=x11`, continua ad applicarsi la verifica del seat. Se un cambio di sessione avviene tra l'aggiornamento del servizio e l'avvio, quest'ultimo attende fino al successivo ciclo del servizio.

## Funzioni per il controllo delle connessioni e Custom Clients

Con l'opzione locale `allow-close-other-connections-on-remote-desktop-window-close` e il valore `Y`, RustDesk può chiudere ulteriori connessioni allo stesso peer quando viene chiusa l'ultima scheda o finestra del desktop remoto. Ciò riguarda trasferimenti di file, tunnel TCP, RDP, fotocamera e terminale. L'opzione è disattivata per impostazione predefinita. Più viste desktop dello stesso peer restano aperte finché almeno una di esse è ancora aperta.

L'associazione avviene all'interno di un processo controller tramite l'ID peer. Un ID peer e un indirizzo IP della stessa macchina sono considerati destinazioni differenti. Una connessione in fase di instaurazione può non ricevere il comando di chiusura se il Rust command channel e il Flutter event stream non sono ancora inizializzati.

Custom Clients riceve tre nuove opzioni per le azioni di connessione in uscita sul dispositivo di controllo:

- `hide-view-camera-menu` nasconde «View camera».
- `hide-terminal-menu` nasconde «Terminal» e «Terminal (Run as administrator)».
- `hide-tcp-tunneling-menu` nasconde «TCP tunneling and RDP».

Le opzioni agiscono sulle schede peer, sui menu degli ID remoti, sui sottomenu di approvazione delle richieste e sulla barra degli strumenti della sessione, nella misura in cui la piattaforma interessata offra l'azione. Un valore mancante o `N` mantiene i menu consueti. Gli avvii dalla riga di comando, i link `rustdesk://`, la creazione di sessioni e le autorizzazioni sul dispositivo controllato non cambiano.

## Ulteriori correzioni

- **Appunti macOS:** RustDesk annulla la verifica del proprietario dell'URL di file introdotta nella versione 1.5.4, dopo che gli utenti hanno segnalato arresti anomali durante l'accesso agli appunti. Il codice torna così allo stato della versione 1.5.3. Un file copiato dal peer deve essere incollato nuovamente sul Mac entro 30 secondi.
- **Appunti Windows:** In modalità solo file, RustDesk rifiuta le richieste per formati non validi o non consentiti. I trasferimenti di file tramite gli appunti restano disponibili.
- **Connessioni rifiutate:** Dopo un rifiuto manuale, l'host attende fino a un secondo la chiusura da parte della controparte. In questo modo la controparte ha tempo di ricevere il motivo della chiusura. Con un relay bloccato, la consegna non è pertanto garantita.
- **Uso della tastiera:** Il tasto Tab consente nuovamente al focus di passare ai pulsanti della finestra di dialogo nel registratore di scorciatoie. Le combinazioni Tab modificate restano disponibili per la registrazione.
- **Nomi delle sessioni:** L'elenco a discesa nella scheda CM visualizza i nomi delle sessioni.

Le note di rilascio non indicano numeri CVE né valori CVSS. Al 9 dicembre 2026, la pagina Security Advisories del progetto non mostra advisory pubblicati.

## Problemi noti

- **Protezione dal rollback per aggiornamenti firmati:** aperta. Le fonti relative alla versione 1.5.5 non indicano modifiche.
- **Variante Windows portatile:** un nuovo avvio può fallire se un helper è bloccato. Secondo la PR #17455, il listener si ripristina entro 15 secondi. Per il logon è necessario `WRITE_DAC` nella directory del file eseguibile.
- **Trusted Devices V2:** le limitazioni note relative alla revoca asincrona e alla scadenza basata sull'orologio di sistema dell'host non sono trattate nelle fonti relative alla versione 1.5.5.
- **Fallback relay con `--mask`, nome pipe preoccupato e risposte di strategia non autenticate:** le fonti relative alla versione 1.5.5 non indicano modifiche.
- **Acquisizione del listener Unix-IPC, gesti Android e cattura DRM:** le fonti relative alla versione 1.5.5 non indicano modifiche.
- **Appunti file macOS:** i file dal peer devono essere incollati entro 30 secondi. La limitazione è nuovamente presente perché la correzione della versione 1.5.4 è stata annullata a causa di arresti anomali.
- **Linux-uinput:** in caso di riavvio di logind o System D-Bus, RustDesk sospende uinput fino al ripristino del monitoraggio e riavvia il Wayland-`--server` gestito. I viewer attivi e i terminali aperti vengono disconnessi.
- **Chiusura di ulteriori connessioni:** una connessione in fase di instaurazione può non ricevere il comando di chiusura se i canali necessari non sono ancora inizializzati.

## Procedura consigliata

Aggiornate i client alla versione 1.5.5. Per le installazioni Windows portatili, verificate l'autorizzazione `WRITE_DAC` per la directory del file eseguibile se RustDesk viene utilizzato al logon. Per i dispositivi Linux con server Wayland gestito, pianificate interruzioni delle sessioni in caso di riavvio di logind o di System D-Bus. Attivate la nuova opzione per chiudere ulteriori connessioni solo dopo un test, se desiderate terminare anche trasferimenti di file, sessioni terminale o tunnel alla chiusura dell'ultima finestra del desktop remoto. Le note di rilascio non indicano comandi di aggiornamento né periodi di supporto (stato al 9 dicembre 2026).

## Fonti

1.  [GitHub: RustDesk Release 1.5.5](https://github.com/rustdesk/rustdesk/releases/tag/1.5.5): note di rilascio con data, funzioni e correzioni.

2.  [GitHub: RustDesk Releases](https://github.com/rustdesk/rustdesk/releases): elenco delle versioni con 1.5.5 e 1.5.4.

3.  [GitHub: PR #17455, IPC del servizio portatile](https://github.com/rustdesk/rustdesk/pull/17455): autenticazione del servizio IPC, handshake del token e limitazioni note.

4.  [GitHub: PR #17483, uinput nei cambi di sessione logind](https://github.com/rustdesk/rustdesk/pull/17483): revoca delle connessioni uinput, riavvio di Wayland e limitazioni.

5.  [GitHub: PR #17447, chiusura di ulteriori connessioni](https://github.com/rustdesk/rustdesk/pull/17447): opzione, comportamento e limitazione temporale nota.

6.  [GitHub: PR #17442, nascondere menu in Custom Clients](https://github.com/rustdesk/rustdesk/pull/17442): opzioni e ambito di applicazione per fotocamera, terminale e TCP tunneling.

7.  [GitHub: PR #17476, appunti file macOS](https://github.com/rustdesk/rustdesk/pull/17476): annullamento della verifica del proprietario, segnalazioni di arresti anomali e limitazione di 30 secondi.

8.  [GitHub: PR #17463, modalità solo file in Windows](https://github.com/rustdesk/rustdesk/pull/17463): rifiuto dei formati di appunti non consentiti.

9.  [GitHub: PR #17445, connessioni rifiutate](https://github.com/rustdesk/rustdesk/pull/17445): tempo di attesa per la trasmissione del motivo della chiusura.

10.  [GitHub: PR #17421, Tab nel registratore di scorciatoie](https://github.com/rustdesk/rustdesk/pull/17421): focus della tastiera e registrazione delle scorciatoie.

11.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): nessun advisory pubblicato al 9 dicembre 2026.

12.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): ancora 1.1.16 del 20 luglio 2026.

13.  [RustDesk 1.5.4: Unix-IPC con verifica del peer, Telegram-2FA senza fallback TLS e installer senza regole firewall](/blog/rustdesk-1-5-4): stato della release precedente.
