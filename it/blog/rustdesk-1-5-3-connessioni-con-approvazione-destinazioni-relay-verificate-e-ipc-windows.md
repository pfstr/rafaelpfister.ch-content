---
title: "RustDesk 1.5.3: connessioni con approvazione, destinazioni relay verificate e IPC Windows rafforzato"
navTitle: "RustDesk 1.5.3"
description: "RustDesk 1.5.3 introduce connessioni senza password con approvazione dalla controparte, accetta richieste relay solo per indirizzi offerti e autentica le pipe IPC in Windows. Le strategie del server non possono più modificare impostazioni sensibili. Si raccomanda di aggiornare tutti i client."
date: "2026-11-11"
kategorie: "Assistenza remota e supporto"
timeToRead: "5 min di lettura"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-3-connessioni-con-approvazione-destinazioni-relay-verificate-e-ipc-windows"
translationId: article-557eece28ec889f1
translationOf: rustdesk-1-5-3
translationSourceHash: 514f53bd3d54bedf2f91dd04006d448eed435ae9f456d14aab12ed2aa032295d
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:35:47.158Z
translationReview: automatic
url: https://rafaelpfister.ch/it/blog/rustdesk-1-5-3-connessioni-con-approvazione-destinazioni-relay-verificate-e-ipc-windows
---

# RustDesk 1.5.3: connessioni con approvazione, destinazioni relay verificate e IPC Windows rafforzato

RustDesk ha pubblicato la versione 1.5.3 del client il 9 novembre 2026, otto giorni dopo la 1.5.1. La versione 1.5.2 non è elencata nella pagina delle release. La release introduce una nuova funzione (connessione con approvazione dalla controparte), una modifica alla logica relay e 22 correzioni di bug. Diverse riguardano processi rilevanti per la sicurezza: verifica degli indirizzi relay e degli UUID relay, autenticazione delle Named Pipe in Windows, chiavi di configurazione bloccate nelle strategie del server e nuovamente il passaggio di controllo dell'installer in Windows. Il produttore non menziona una CVE né un Security Advisory (situazione all'11 novembre 2026). La release è rivolta a tutti coloro che gestiscono client RustDesk, in particolare su Windows e con un proprio server. La situazione precedente, con aggiornamenti firmati e Trusted Devices V2, è descritta nell'articolo [RustDesk 1.5.1: aggiornamenti firmati, Trusted Devices V2 e rafforzamento del trasferimento file](/blog/rustdesk-1-5-1).

## Panoramica delle versioni

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| 1.5.3 | 09.11.2026 | Release del client | Request approval, relay solo verso indirizzi offerti, autenticazione IPC su Windows, chiavi bloccate nelle strategie, correzioni dell'installer (F-Secure, Junction), correzioni per macOS, DRM, Wayland, Android e iOS |

Il server open source (`rustdesk-server`) non ha ricevuto una nuova release; l'ultima versione resta la 1.1.16 del 20 luglio 2026.

## Nuova funzione: Request approval

Con la PR #16784 è possibile stabilire una connessione senza password RustDesk. La controparte deve accettarla in una finestra di dialogo. Secondo la PR, in questa modalità il client non invia una password da alcuna fonte, neppure dall'archiviazione locale o dalla rubrica. Una password passata esplicitamente viene ignorata. La selezione compare come sottomenu «Request approval» nel menu a discesa dell'ID e nei menu delle schede peer, in entrambi i casi con i tipi di connessione supportati dalla piattaforma e dalla controparte (connessione, trasferimento file e altri).

Per script e collegamenti, la PR indica il parametro della riga di comando `--request-approval` e il parametro URI `request-approval=true`. La modalità viene mantenuta durante la riconnessione, lo spostamento di una sessione in un'altra finestra e ulteriori connessioni dalla toolbar remota. Le connessioni normali mantengono il comportamento precedente per le password.

Secondo la PR, si applicano i seguenti limiti:

- I metodi di autenticazione disponibili non vengono negoziati con la controparte. Se sono consentiti solo l'accesso tramite password o se si applicano restrizioni nella schermata di accesso, queste restano in vigore come prima.
- Se esiste già una finestra per lo stesso peer e lo stesso tipo di connessione, RustDesk la attiva senza modificare il tipo di accesso. Per una nuova connessione con approvazione, chiudere prima la sessione esistente.
- Con il multiplexing dei tunnel, un tunnel già approvato può essere riutilizzato senza richiedere nuovamente l'approvazione.

La PR non contiene informazioni sulla compatibilità con versioni precedenti della controparte.

## Relay solo verso indirizzi offerti

La PR #16858 chiude una lacuna nella negoziazione relay. Finora il lato controllato adottava senza verificarli l'indirizzo relay e l'UUID da un messaggio `RequestRelay` inoltrato e si connetteva all'indirizzo indicato. Ora il lato controllato memorizza gli indirizzi relay che gli sono stati offerti, nonché il relay che sceglierebbe autonomamente (massimo 32 voci, validità di dieci minuti dall'ultimo messaggio). Le richieste con un relay diverso vengono scartate prima della risoluzione dei nomi. Entrambi i lati rifiutano inoltre UUID vuoti o più lunghi di 128 byte, oppure contenenti caratteri diversi da lettere ASCII, cifre, `-` e `_`. Secondo la PR, questo corrisponde al controllo già eseguito da hbbs.

Una richiesta rifiutata non riceve risposta; il tentativo relay del controller va quindi in timeout invece di produrre un messaggio di errore. Un relay rimosso dalla configurazione non viene più accettato al più tardi dieci minuti dopo il suo ultimo messaggio.

Per gli operatori di un server proprio è rilevante una limitazione: se hbbs viene eseguito con l'opzione contrassegnata come obsoleta `--mask`, il fallback a un relay dopo un tentativo WebRTC fallito viene rifiutato quando hbbs ha riscritto l'indirizzo relay per la LAN. Questo punto era ancora aperto al momento del merge. Verificate se l'istanza hbbs utilizza `--mask` e testate le connessioni relay dopo l'aggiornamento.

## Ulteriori correzioni rilevanti per la sicurezza

- **IPC Windows (PR #16755):** secondo la PR, altri utenti potevano finora creare ulteriori istanze server delle Named Pipe per l'IPC principale e del servizio, intercettando così connessioni a RustDesk, leggendo dati IPC o falsificando risposte di configurazione. I client ora aprono le pipe senza questo diritto e autenticano il server prima dello scambio di dati. Le pipe del servizio devono appartenere a SYSTEM. Secondo la PR, resta possibile un Denial of Service se un aggressore occupa per primo il nome della pipe, e le versioni precedenti con regole di accesso più permissive non possono stabilire connessioni fino all'aggiornamento.
- **Strategie (PR #16696):** le strategie distribuite dal server tramite heartbeat non possono più modificare impostazioni sensibili. Sono bloccate, tra le altre, `api-server`, `custom-rendezvous-server`, `relay-server`, `key`, `2fa`, `bot`, `enable-trusted-devices`, `trusted-device-expiration-days` e `websocket-port`. Restano invece impostabili, ad esempio, `approve-mode`, `verification-method`, `access-mode`, `whitelist`, `id-whitelist` e `allow-auto-update`. Le chiavi rifiutate vengono registrate senza il relativo valore. L'autore definisce esplicitamente la modifica un rafforzamento limitato: le risposte delle strategie continuano a non essere autenticate.
- **Installer Windows (PR #16889, #16908, #16871):** il passaggio tramite Named Pipe introdotto con la 1.5.1 è stato nuovamente rimosso poiché, secondo la PR, impediva l'installazione su sistemi con F-Secure DeepGuard e «Stop service» (errore `0x800700E8`). La protezione dei file preparati si basa ora sulle DACL restrittive della 1.5.1 e su directory di staging dedicate, i cui handle rimangono aperti durante il passaggio. Se `C:\Windows\Temp` è reindirizzata tramite una Junction, l'installer usa invece la cartella ProgramData del sistema, anziché interrompersi con un errore.
- **macOS (PR #16729, #16879):** la Privacy Mode viene disattivata al termine della sessione prima del blocco, e il demone del servizio si avvia direttamente anziché tramite `sh`.
- **Whitelist IP (PR #16692):** gli spazi attorno alle voci della whitelist IP vengono ignorati.

Se l'installazione su Windows si interrompe con F-Secure, testate la 1.5.3 su un dispositivo interessato prima di un rollout esteso. Secondo la PR #16889, al momento del merge era ancora in attesa la conferma della correzione per F-Secure da parte del segnalante. Se finora distribuite valori di configurazione quali server API, ID o relay tramite strategie, in futuro dovrete configurarli in un altro modo.

## Correzioni di bug per piattaforma

- **Windows:** la disinstallazione prosegue dopo errori nella sincronizzazione della configurazione, viene ritentato l'IPC del servizio prima della chiusura della GUI, il marker del proprietario degli appunti viene scritto per primo.
- **Linux:** la schermata di accesso con greetd e Wayland viene fornita tramite DRM, i contenuti dello schermo invariati non vengono nuovamente codificati con DRM, gli errori di cattura Wayland non associati vengono visualizzati con il loro messaggio effettivo anziché «x11 expected».
- **Android:** nessun ulteriore arresto anomalo per contenuti degli appunti oltre 1 MB, i frame vengono copiati prima del rilascio dell'immagine, l'ebraico e l'indonesiano vengono correttamente associati dai vecchi codici locale.
- **iOS:** la schermata iniziale segue la Dark Mode del sistema.
- **Altri:** il port forwarding mantiene aperto l'handle KCP e invia un motivo di chiusura, le barre laterali della finestra di accettazione restano sul monitor corrente in Windows, i dispositivi di input audio vengono cercati solo tra i dispositivi di input, la dimensione minima della finestra principale Sciter non viene più scalata due volte.

## Problemi noti

- **Protezione dal rollback per gli aggiornamenti firmati (dalla 1.5.1):** aperto. Le note di rilascio della 1.5.3 non indicano modifiche al riguardo.
- **Variante portatile su Windows (dalla 1.5.1):** secondo la PR #15914, il rafforzamento era stato spostato in un branch separato. Le note di rilascio della 1.5.3 non indicano modifiche al riguardo.
- **Trusted Devices V2 (dalla 1.5.1):** i limiti noti (revoca asincrona, scadenza in base all'orologio di sistema dell'host) non sono trattati nelle note di rilascio della 1.5.3.
- **Fallback relay con `--mask` (nuovo):** aperto secondo la PR #16858.
- **Nome della pipe occupato in anticipo (nuovo):** secondo la PR #16755 rimane possibile un Denial of Service.
- **Richiesta UAC annullata (nuovo):** secondo la PR #16889, i file preparati restano nella directory protetta e possono essere rimossi da un amministratore.
- **Risposte delle strategie (nuovo):** continuano a non essere autenticate. Nei deployment con HTTP anziché HTTPS, le opzioni ancora consentite sono manipolabili secondo la PR #16696.

## Procedura consigliata

La versione di destinazione per tutti i client è la 1.5.3. Poiché, secondo la PR #16755, le versioni precedenti non possono stabilire connessioni alle pipe IPC rafforzate fino all'aggiornamento, su Windows aggiornate insieme tutti i componenti RustDesk di un dispositivo. Prima del rollout, verificate se distribuite indirizzi server o chiavi tramite strategie, se hbbs viene eseguito con `--mask` e se F-Secure è in uso sui sistemi di destinazione. Il server API dovrebbe essere raggiungibile tramite HTTPS, come già raccomandato per la 1.5.1. Il server open source non deve essere aggiornato per questa release. Le note di rilascio non contengono informazioni sui periodi di supporto (situazione all'11 novembre 2026).

## Fonti

1.  [GitHub: RustDesk Release 1.5.3](https://github.com/rustdesk/rustdesk/releases/tag/1.5.3): note di rilascio con data, nuova funzione, modifica e correzioni di bug.

2.  [GitHub: RustDesk Releases](https://github.com/rustdesk/rustdesk/releases): elenco delle versioni senza la release 1.5.2.

3.  [GitHub: PR #16784, request approval](https://github.com/rustdesk/rustdesk/pull/16784): procedura, parametri e limiti della connessione con approvazione.

4.  [GitHub: PR #16858, relay solo verso indirizzi offerti](https://github.com/rustdesk/rustdesk/pull/16858): allowlist per indirizzi relay, verifica UUID e limitazione con `--mask`.

5.  [GitHub: PR #16755, Windows IPC server auth](https://github.com/rustdesk/rustdesk/pull/16755): protezione delle Named Pipe, compatibilità e rischio residuo.

6.  [GitHub: PR #16696, chiavi bloccate nelle strategie](https://github.com/rustdesk/rustdesk/pull/16696): opzioni bloccate e ancora consentite, autenticazione delle risposte assente.

7.  [GitHub: PR #16889, rimozione del passaggio tramite pipe nell'installer](https://github.com/rustdesk/rustdesk/pull/16889): relazione con F-Secure DeepGuard e comportamento in caso di richiesta UAC annullata.

8.  [GitHub: PR #16908, protezione della directory dell'installer](https://github.com/rustdesk/rustdesk/pull/16908): directory di staging dedicate con handle aperti.

9.  [GitHub: PR #16871, staging dell'installer con Junction](https://github.com/rustdesk/rustdesk/pull/16871): ricorso a ProgramData con Windows Temp reindirizzata.

10.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): nessun advisory pubblicato (situazione all'11 novembre 2026).

11.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): ultima versione del server 1.1.16 del 20 luglio 2026.

12.  [RustDesk 1.5.1: aggiornamenti firmati, Trusted Devices V2 e rafforzamento del trasferimento file](/blog/rustdesk-1-5-1): situazione della release precedente.
