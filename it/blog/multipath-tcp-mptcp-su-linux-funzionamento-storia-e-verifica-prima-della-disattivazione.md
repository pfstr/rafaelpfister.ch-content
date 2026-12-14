---
title: "Multipath TCP (MPTCP) su Linux: funzionamento, storia e verifica prima della disattivazione"
navTitle: "MPTCP su Linux"
description: "Multipath TCP distribuisce una connessione TCP su più percorsi di rete. Da Go 1.24, molti servizi Go su Linux sono in ascolto tramite MPTCP senza che nessuno lo abbia configurato. Con CVE-2026-98432 questo è diventato rilevante. L'articolo spiega il protocollo, la sua storia e come verificare se è possibile disattivare MPTCP."
date: "2026-11-02"
kategorie: "Kernel Linux"
timeToRead: "10 min di lettura"
themen:
  - linux-kernel
  - sicherheitsluecken
produkte:
  - "linux-kernel"
  - "sicherheitsluecken"
protokolle:
  - "tcp"
  - "haertung"
hauptthema: "linux-kernel"
slug: "multipath-tcp-mptcp-su-linux-funzionamento-storia-e-verifica-prima-della-disattivazione"
translationId: "article-1caab37cb0d7fce7"
translationOf: multipath-tcp-mptcp-erklaert
translationSourceHash: ed286b7e2e46aad3c6af5ec50235f2ec86e8c2479e47d26bc6bae91108b62236
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T03:19:56.736Z
translationReview: automatic
aktualisiert: 2026-12-13
url: https://rafaelpfister.ch/it/blog/multipath-tcp-mptcp-su-linux-funzionamento-storia-e-verifica-prima-della-disattivazione
---

Durante la verifica del mio server domestico per CVE-2026-98432, ho scoperto che diversi servizi erano in ascolto tramite Multipath TCP, tra cui Prometheus-node-exporter, Pi-hole-Exporter e `tailscaled`, tutti scritti in Go. Non l'avevo mai configurato. Il root exploit finora descritto pubblicamente per questa vulnerabilità richiede proprio un listener MPTCP di questo tipo.

In breve: MPTCP è presente nel kernel ufficiale Linux dal kernel 5.6 ed è consentito per impostazione predefinita. Da Go 1.24, i programmi Go aprono automaticamente i propri listener come socket MPTCP. Con due comandi e alcuni contatori del kernel è possibile stabilire se si può disattivare MPTCP. Sulla maggior parte dei server nessun client utilizza il protocollo e, dopo la disattivazione, Go torna automaticamente al normale TCP.

## Che cos'è Multipath TCP

Una normale connessione TCP è vincolata a una sola coppia di indirizzi: IP e porta di origine, IP e porta di destinazione. Se uno smartphone passa dal Wi-Fi alla rete mobile, l'IP di origine cambia e la connessione si interrompe. Multipath TCP estende TCP affinché una connessione possa utilizzare più percorsi contemporaneamente o in successione, ad esempio Wi-Fi e rete mobile.

Tecnicamente, una connessione MPTCP è composta da più `Subflows`. Ciascun subflow è, per la rete, una normale connessione TCP su un percorso. L'applicazione non ne vede nulla: lavora con un unico socket e il kernel distribuisce i dati tra i subflow. Affinché i dati arrivino nell'ordine corretto, MPTCP utilizza un proprio numero di sequenza a 64 bit a livello di connessione (Data Sequence Number), oltre ai numeri di sequenza dei singoli subflow.

MPTCP viene negoziato durante il normale handshake TCP. SYN, SYN/ACK e il primo ACK contengono l'opzione TCP `MP_CAPABLE` (Option Kind 30), con cui entrambe le parti dichiarano di parlare MPTCP e scambiano chiavi. Ulteriori subflow si aggiungono successivamente alla connessione tramite l'opzione `MP_JOIN`. Se `MP_CAPABLE` manca nella risposta, perché la controparte non conosce MPTCP oppure una middlebox rimuove l'opzione, la connessione prosegue come normale TCP. Questo fallback fa parte dello standard ed è il motivo per cui i server compatibili con MPTCP funzionano con tutti i client TCP.

Su Linux, MPTCP è opt-in per socket: un'applicazione deve creare esplicitamente il socket con il protocollo `IPPROTO_MPTCP` (valore 262). Un programma che non lo fa continua a usare il normale TCP, anche se MPTCP è attivo nel kernel.

## La storia

MPTCP è nato nelle università ed è entrato in servizio su larga scala grazie ad Apple. L'implementazione Linux è rimasta per oltre un decennio al di fuori del kernel ufficiale, prima di essere adottata in una nuova forma.

| Periodo | Evento |
|---|---|
| Dal 2009 circa | Ricercatori dell'Université catholique de Louvain (UCLouvain) sviluppano la prima implementazione Linux come branch del kernel separato (multipath-tcp.org). |
| Marzo 2011 | RFC 6182 descrive l'architettura di Multipath TCP (Informational). |
| Gennaio 2013 | RFC 6824 specifica MPTCP versione 0 come protocollo sperimentale. |
| Settembre 2013 | Viene rilasciato iOS 7 con MPTCP, il primo impiego commerciale su larga scala. Apple usa MPTCP, tra l'altro, per Siri. |
| Giugno 2015 | KT (Korea Telecom) avvia un servizio commerciale che aggrega Wi-Fi e LTE tramite MPTCP e consente agli smartphone velocità fino a 1 Gbit/s; presentato all'IETF 93. |
| 2017 | iOS 11 rende MPTCP disponibile agli sviluppatori di app tramite `URLSession` (`multipathServiceType`). |
| Marzo 2020 | RFC 8684 definisce MPTCP versione 1 come Proposed Standard e sostituisce RFC 6824. |
| 29 marzo 2020 | Viene rilasciato Linux 5.6 con un primo supporto MPTCP nel kernel ufficiale, riscritto e solo per la versione 1. I subflow aggiuntivi sono arrivati nelle versioni successive. |
| 2020 | 3GPP specifica ATSSS (Access Traffic Steering, Switching, Splitting) nella Release 16 per il 5G; MPTCP distribuisce il traffico tra rete mobile e Wi-Fi. |
| Agosto 2023 | Go 1.21 introduce `SetMultipathTCP` per dialer e listener, disabilitato per impostazione predefinita. |
| Febbraio 2025 | Go 1.24 abilita MPTCP per impostazione predefinita per i listener (`ListenConfig`), mentre i dialer rimangono su TCP. |
| Ottobre 2026 | CVE-2026-98432: use-after-free nel codice IPv4-TCP; il root exploit mostrato richiede un listener MPTCP. |

Il branch out-of-tree di UCLouvain supportava le versioni 0 e 1. Il kernel ufficiale conosce solo la versione 1; il progetto oggi raccomanda esclusivamente questa implementazione.

## Perché MPTCP è attivo su molti server

Due impostazioni predefinite coincidono. Il kernel consente i socket MPTCP per impostazione predefinita: l'impostazione sysctl `net.mptcp.enabled` è impostata su `1`. E i programmi Go dalla versione 1.24 creano ogni listener come socket MPTCP, se il kernel lo consente. Per questo, servizi Go come gli exporter Prometheus o Tailscale sono in ascolto tramite MPTCP non appena vengono compilati con Go 1.24 o successivo.

Per i client normali non cambia nulla: non inviano `MP_CAPABLE` e la connessione funziona come TCP. Tuttavia, la superficie d'attacco aggiuntiva nasce sul lato server, perché ogni client che invia anche `MP_CAPABLE` raggiunge il codice MPTCP nel kernel.

## CVE-2026-98432

CVE-2026-98432 è un use-after-free durante la creazione di connessioni IPv4-TCP con opzioni IP (CVSS 3.1: 9.8). Secondo la voce CVE, Linux è interessato dalla versione 4.4. L'errore stesso riguarda ogni listener TCP, non soltanto MPTCP. Tuttavia, finora è stata mostrata solo una catena di sfruttamento fino ai privilegi root tramite un listener MPTCP; secondo lilting.ch, Anthropic l'ha dimostrata il 27 ottobre 2026 in un ambiente di laboratorio. Non è chiaro se sia possibile ottenere privilegi root anche senza MPTCP.

A monte, l'errore è corretto nei kernel Stable 5.10.272, 5.15.223, 6.1.190, 6.6.159, 6.12.113, 6.18.56 e 7.2.10, nonché in Mainline 7.3 (commit «ipv4: free inet_opt and ireq_opt after an RCU grace period"). Ubuntu ora fornisce le correzioni per le versioni LTS 22.04, 24.04 e 26.04: in `linux` 5.15.0-203.213, 6.8.0-149.149 e 7.0.0-43.43 rispettivamente. Le distribuzioni effettuano il backport delle correzioni; è quindi determinante la versione del pacchetto indicata nell'advisory della distribuzione, non la versione principale del kernel.

Disattivare MPTCP rimuove il presupposto dell'exploit mostrato. La vulnerabilità nel codice IPv4-TCP rimane finché il kernel aggiornato non viene installato e avviato.

## Verificare se MPTCP è attivo e utilizzato

### 1. Il kernel consente MPTCP?

```bash
sysctl net.mptcp.enabled
```

`1` significa che le applicazioni possono creare socket MPTCP. Se `sysctl` segnala che la chiave è sconosciuta, MPTCP non è compilato nel kernel e non è disponibile su questo host.

### 2. Quali servizi sono in ascolto tramite MPTCP?

```bash
sudo ss -Mlnp
```

<details class="options-details">
<summary>Spiegazione delle opzioni</summary>

| Opzione | Effetto |
|---|---|
| `-M` | mostra solo socket MPTCP |
| `-l` | mostra solo socket in ascolto (listener) |
| `-n` | indirizzi e porte in formato numerico, senza risoluzione dei nomi |
| `-p` | mostra il processo associato al socket; richiede privilegi root per i processi di altri utenti |

</details>

Ogni riga è un listener MPTCP. La stessa porta appare inoltre con `ss -tln` come listener TCP; è normale, perché il kernel mantiene internamente un socket TCP per ogni listener MPTCP. I nomi dei processi indicano quali programmi sono interessati. Di regola si tratta di programmi Go.

### 3. Un client ha mai usato MPTCP?

Il kernel conta gli handshake MPTCP dall'ultimo avvio. I contatori rilevanti sono:

```bash
nstat -asz |
  grep -E 'MPTcpExt(MPCapable|MPCurrEstab)'
```

<details class="options-details">
<summary>Spiegazione delle opzioni</summary>

| Opzione | Effetto |
|---|---|
| `-a` | valori assoluti dall'avvio del sistema invece della differenza rispetto all'ultima chiamata |
| `-s` | non aggiorna il file cronologico di `nstat` |
| `-z` | mostra anche i contatori con valore 0 |

</details>

| Contatore | Significato |
|---|---|
| `MPTcpExtMPCapableSYNRX` | SYN in entrata con `MP_CAPABLE` su un listener MPTCP |
| `MPTcpExtMPCapableACKRX` | connessioni MPTCP in entrata il cui handshake è stato completato |
| `MPTcpExtMPCapableSYNTX` | SYN in uscita con `MP_CAPABLE`, ovvero connessioni che questo host voleva stabilire tramite MPTCP |
| `MPTcpExtMPCapableSYNACKRX` | connessioni in uscita per le quali la controparte ha confermato MPTCP |
| `MPTcpExtMPCapableFallbackACK` | connessioni sul lato server che durante l'handshake sono tornate a TCP |
| `MPTcpExtMPCapableFallbackSYNACK` | connessioni sul lato client tornate a TCP |
| `MPTcpExtMPCurrEstab` | connessioni MPTCP attualmente esistenti |

Se `MPCapableSYNRX` e `MPCapableACKRX` sono a 0 dopo un periodo di esecuzione rappresentativo, nessun client ha utilizzato MPTCP. Se `MPCapableSYNTX` è maggiore di 0, un'applicazione sull'host stesso stabilisce connessioni MPTCP in uscita; è opportuno identificare tale applicazione prima della disattivazione. Le connessioni MPTCP esistenti sono mostrate da `ss -Mani` con i dettagli sui subflow.

I contatori valgono dall'ultimo riavvio. Un server avviato solo un'ora fa non fornisce quindi un'indicazione affidabile. Inoltre, il kernel conta per ogni namespace di rete, come illustrato nella sezione successiva.

### 4. Verificare separatamente i container

`net.mptcp.enabled` vale per ogni namespace di rete. Ogni container con una propria rete (bridge Docker, Podman, pod Kubernetes) ha un proprio valore e un nuovo namespace inizia con il valore predefinito `1`, indipendentemente dall'impostazione sull'host. Sul mio server domestico, dopo la disattivazione sull'host, tutti i container bridge erano ancora su `1`; solo i container con `network_mode: host` hanno adottato `0`.

```bash
for c in $(docker ps -q); do
  pid=$(docker inspect -f '{{.State.Pid}}' "$c")
  name=$(docker inspect -f '{{.Name}}' "$c")
  echo "$name $(sudo nsenter -t "$pid" -n sysctl -n net.mptcp.enabled)"
done
```

<details class="options-details">
<summary>Spiegazione delle opzioni</summary>

| Opzione | Effetto |
|---|---|
| `docker ps -q` | ID di tutti i container in esecuzione |
| `docker inspect -f '{{.State.Pid}}'` | PID del processo principale nel container, tramite il quale `nsenter` trova il namespace |
| `nsenter -t <pid>` | entra nei namespace del processo specificato |
| `-n` | entra solo nel namespace di rete; filesystem e strumenti rimangono quelli dell'host |
| `sysctl -n` | mostra solo il valore, senza il nome della chiave |

</details>

`nsenter` ha il vantaggio che nel container non devono essere presenti né `sysctl` né `cat`; molte immagini (distroless, scratch) non contengono una shell. Allo stesso modo si possono interrogare `ss -Mln` e i contatori `nstat` nel namespace di un container.

## Quando è possibile disattivare MPTCP

La disattivazione non comporta problemi se i contatori del passaggio 3 sull'host e nei container non mostrano alcun utilizzo di MPTCP. I programmi Go in ascolto non perdono nulla: Go tenta il socket MPTCP, riceve un errore dal kernel e crea silenziosamente un socket TCP. Altri programmi che richiedono esplicitamente `IPPROTO_MPTCP` ricevono l'errore `ENOPROTOOPT`. Se poi tornano a TCP o si interrompono dipende dal software; testate tali servizi dopo la modifica.

È necessaria prudenza nei seguenti casi:

- **Accesso ibrido e aggregazione di collegamenti:** router o proxy che aggregano DSL, fibra e rete mobile tramite MPTCP (ad esempio OpenMPTCProuter o gateway Hybrid Access dei provider) dipendono da MPTCP.
- **Server per app mobili:** un'app iOS proprietaria con `multipathServiceType` beneficia del cambio di rete solo se il server parla MPTCP. I contatori `MPCapableACKRX` mostrano se sono presenti tali client.
- **MPTCP in uscita:** i programmi avviati con `mptcpize` oppure eseguiti in Go con `GODEBUG=multipathtcp=1` o `3` stabiliscono connessioni MPTCP in uscita. Lo indica `MPCapableSYNTX` maggiore di 0.

## Disattivare MPTCP

Esistono tre possibilità, a seconda dell'ambito desiderato.

### Per l'intero host

```bash
echo "net.mptcp.enabled = 0" |
  sudo tee /etc/sysctl.d/99-no-mptcp.conf
sudo sysctl --system
```

<details class="options-details">
<summary>Spiegazione delle opzioni</summary>

| Opzione | Effetto |
|---|---|
| `/etc/sysctl.d/99-no-mptcp.conf` | file di configurazione letto all'avvio; l'impostazione persiste dopo i riavvii |
| `sysctl --system` | ricarica e applica immediatamente tutti i file sotto `/etc/sysctl.d/` e negli altri percorsi standard |

</details>

L'impostazione impedisce soltanto la creazione di nuovi socket MPTCP. I listener già aperti rimangono socket MPTCP finché il servizio non viene riavviato. La soluzione più semplice è riavviare l'host; successivamente `ss -Mln` deve restituire un elenco vuoto.

### Per i container

Nei container con rete propria, impostate il valore per ciascun container. Docker consente sysctl nell'area `net.*`, purché il container non utilizzi la rete dell'host:

```yaml
services:
  app:
    sysctls:
      net.mptcp.enabled: 0
```

Nella chiamata diretta corrisponde a `docker run --sysctl net.mptcp.enabled=0 …`. La modifica ha effetto alla successiva ricreazione del container (`docker compose up -d`).

### Solo per singoli programmi Go

Invece di disattivare MPTCP nel kernel, è possibile reimpostare il comportamento standard di Go per singolo servizio. La variabile d'ambiente `GODEBUG=multipathtcp=0` disattiva MPTCP per listener e dialer. Per un servizio systemd, ciò avviene tramite un drop-in:

```bash
sudo systemctl edit node_exporter
```

```ini
[Service]
Environment=GODEBUG=multipathtcp=0
```

Se il servizio imposta già una variabile `GODEBUG`, le voci vengono combinate in una sola variabile, separate da virgole. Questa possibilità funziona solo con programmi Go e solo se il codice non chiama autonomamente `SetMultipathTCP`; una chiamata esplicita nel programma ha priorità su `GODEBUG`. Per progetti Go propri, la stessa impostazione è disponibile come `godebug multipathtcp=0` nel file `go.mod` oppure come `//go:debug multipathtcp=0` nel pacchetto principale.

## Verifica dopo la modifica

```bash
sysctl net.mptcp.enabled
ss -Mln
```

Sono previsti `0` e nessuna riga sotto l'intestazione della tabella di `ss`. I servizi restano in ascolto sulle stesse porte, visibili con `ss -tln`. È possibile annullare la modifica eliminando il file sotto `/etc/sysctl.d/` e riavviando l'host.

## Cronologia delle modifiche

- **13 dicembre 2026:** Aggiunto: Ubuntu fornisce pacchetti di correzione per CVE-2026-98432 per 22.04, 24.04 e 26.04. Corretto: la precedente indicazione di correzioni Ubuntu ancora in sospeso non è più aggiornata.

## Fonti

1.  [RFC 8684: TCP Extensions for Multipath Operation with Multiple Addresses](https://datatracker.ietf.org/doc/html/rfc8684): specifica di MPTCP versione 1 (marzo 2020) con subflow, `MP_CAPABLE`, Data Sequence Number e fallback.

2.  [RFC 6824](https://datatracker.ietf.org/doc/rfc6824/): MPTCP versione 0, sperimentale (gennaio 2013), sostituita da RFC 8684.

3.  [RFC 6182: Architectural Guidelines for Multipath TCP Development](https://datatracker.ietf.org/doc/rfc6182/): documento architetturale del marzo 2011.

4.  [Linux Kernel Documentation: Multipath TCP](https://docs.kernel.org/networking/mptcp.html): opt-in tramite `IPPROTO_MPTCP`, codici di errore durante la creazione dei socket, Path Manager.

5.  [Linux Kernel Documentation: MPTCP Sysfs variables](https://docs.kernel.org/networking/mptcp-sysctl.html): significato e valore predefinito di `net.mptcp.enabled` e delle altre sysctl MPTCP.

6.  [mptcp.dev](https://www.mptcp.dev/): sito web del progetto upstream con FAQ, guida al debugging (`ss -Mani`, `nstat`) e indicazioni su macOS e iOS.

7.  [KernelNewbies: Linux 5.6](https://kernelnewbies.org/Linux_5.6): panoramica della release con il primo supporto MPTCP nel kernel ufficiale.

8.  [Go 1.21 Release Notes](https://go.dev/doc/go1.21): introduzione del supporto MPTCP nel pacchetto `net`, disabilitato per impostazione predefinita, con fallback silenzioso a TCP.

9.  [Go 1.24 Release Notes](https://go.dev/doc/go1.24): MPTCP per impostazione predefinita per `ListenConfig` su Linux.

10.  [Go: impostazioni GODEBUG](https://go.dev/doc/godebug): valori da 0 a 3 di `multipathtcp`, nonché `godebug` in `go.mod` e `//go:debug`.

11.  [Wikipedia: Multipath TCP](https://en.wikipedia.org/wiki/Multipath_TCP): panoramica delle implementazioni e degli impieghi (UCLouvain, Apple, KT, 3GPP ATSSS).

12.  [Ubuntu Security: CVE-2026-98432](https://ubuntu.com/security/CVE-2026-98432): stato dei kernel Ubuntu per release e pacchetti di correzione.

13.  [Anthropic: Discovering and exploiting vulnerabilities in critical, real-world software with Claude](https://www.anthropic.com/research/discovering-vulnerabilities-with-claude): documentazione del root exploit mostrato contro un listener MPTCP.

14.  [lilting.ch: CVE-2026-98432 Linux TCP Use-After-Free](https://lilting.ch/en/articles/linux-ipv4-tcp-options-uaf-mptcp-rce): valutazione della sfruttabilità, ruolo di MPTCP e versioni corrette dei kernel Stable.
