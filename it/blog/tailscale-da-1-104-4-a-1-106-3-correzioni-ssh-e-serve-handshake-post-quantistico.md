---
title: "Tailscale da 1.104.4 a 1.106.3: correzioni SSH e Serve, handshake post-quantistico"
navTitle: "Tailscale 1.106.3"
description: "Tailscale da 1.104.4 a 1.104.7 chiude quattro vulnerabilità in Tailscale SSH e Serve, un'escalation dei privilegi nel programma di installazione Windows e una vulnerabilità nel proxy del server API del Kubernetes Operator. La versione 1.106.3 protegge gli handshake WireGuard con ML-KEM-768 e introduce la Windowed UI in beta su Windows. Aggiornate i client alla versione 1.106.3."
date: "2026-12-03"
kategorie: "Rete e VPN"
timeToRead: "6 min di lettura"
themen:
  - tailscale
  - vpn-fernzugriff
produkte:
  - "tailscale"
protokolle:
  - "releases"
  - "ssh"
  - "verschluesselung"
slug: "tailscale-da-1-104-4-a-1-106-3-correzioni-ssh-e-serve-handshake-post-quantistico"
translationId: article-bf403f0f4a474256
translationOf: tailscale-1-106-3
url: https://rafaelpfister.ch/it/blog/tailscale-da-1-104-4-a-1-106-3-correzioni-ssh-e-serve-handshake-post-quantistico
translationSourceHash: 3c34d8848adfc79004104863ec1a15a507d10fc94f208b909c215973bf0fb515
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T00:33:23.314Z
translationReview: automatic
---

# Tailscale da 1.104.4 a 1.106.3: correzioni SSH e Serve, handshake post-quantistico

Tra il 28 ottobre e il 2 dicembre 2026, Tailscale ha rilasciato le versioni client 1.104.4, 1.104.5, 1.104.6, 1.104.7 e 1.106.3. Le quattro patch del ramo 1.104 risolvono i Security Bulletin da TS-2026-014 a TS-2026-017 in Tailscale SSH e Tailscale Serve, un'escalation dei privilegi nel programma di installazione Windows, diversi problemi di connessione e, con Kubernetes Operator 1.104.7, il bollettino TS-2026-018. La 1.106.3 è la nuova release stabile: gli handshake WireGuard tra peer supportati usano ML-KEM-768, Windows riceve la Windowed UI in beta e nuove policy, oltre a correzioni per tutte le piattaforme. Le release sono destinate a tutti gli operatori di client Tailscale, in particolare agli amministratori che utilizzano Tailscale SSH, Tailscale Serve o Kubernetes Operator. L'articolo [Che cos'è esattamente Tailscale e quali vantaggi offre rispetto alle connessioni VPN tradizionali?](/blog/tailscale-vorteile-vpn) descrive le basi di Tailscale.

## Panoramica delle versioni

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| 1.104.4 | 28.10.2026 | Release di sicurezza | TS-2026-014 a TS-2026-017 (Tailscale SSH e Serve) |
| 1.104.5 | 02.11.2026 | Patch release | Risolta escalation dei privilegi nel programma di installazione Windows .exe, correzioni SSH e Serve |
| 1.104.6 | 10.11.2026 | Patch release | Problemi di connessione con connessioni inattive, dopo Modern Standby (Windows) e con DNS (macOS) |
| 1.104.7 | 12.11.2026 | Patch release | Go 1.27.4 (problema TLS ClientHello con middlebox), Kubernetes Operator con correzione per TS-2026-018 |
| 1.106.3 | 02.12.2026 | Release stabile | ML-KEM-768 nell'handshake WireGuard, Windowed UI (beta) su Windows, nuove policy, correzioni per tutte le piattaforme |

Secondo il changelog, la versione 1.104.3 è stata pubblicata solo internamente; 1.106.0, 1.106.1 e 1.106.2 erano release candidate esclusivamente per i test.

## Correzioni di sicurezza nella 1.104.4

Tutti e quattro i bollettini sono datati 26 ottobre 2026 e sono risolti nella 1.104.4. Nella pagina dei bollettini, Tailscale non indica né numeri CVE né valori CVSS o una gravità (al 3 dicembre 2026).

- **TS-2026-014, forwarding di socket Unix in Tailscale SSH:** Il controllo del percorso veniva eseguito solo lessicalmente, mentre le operazioni venivano eseguite come root. Tramite `ssh -L` erano possibili connessioni privilegiate, tramite `ssh -R` si potevano sostituire socket e una race condition aggirava la allowlist dei percorsi. In questo modo era possibile raggiungere socket riservati a root, come il socket Docker o il socket API locale di `tailscaled`. È interessato Tailscale SSH quando le policy di accesso consentono il forwarding locale o remoto. Dalla versione 1.104.4, il forwarding viene eseguito a nome dell'utente autenticato. Come workaround, il bollettino indica la variabile d'ambiente `TS_SSH_DISABLE_FORWARDING=1` per il servizio `tailscaled`, seguita da un riavvio; Tailscale SSH rimane attivo.
- **TS-2026-015, denial of service in Tailscale SSH:** Messaggi ripetuti di modifica della finestra e variabili d'ambiente aggiunte potevano far crescere senza limiti l'utilizzo di memoria di `tailscaled`, anche oltre la fine della connessione. La conseguenza è un OOM kill di `tailscaled`, che interrompe tutte le connessioni del nodo. Il prerequisito è una sessione SSH autenticata e consentita dalla policy.
- **TS-2026-016, Tailscale Serve con backend Unix:** I forwarding TCP verso socket Unix venivano eseguiti come root; la protezione dai symlink interveniva solo al caricamento della configurazione. Secondo il bollettino, tramite il socket API locale era possibile compromettere completamente il nodo. Sono interessati i nodi sui quali un operatore locale può scrivere configurazioni Serve oppure utenti locali dispongono di accesso in scrittura ai percorsi backend configurati. La 1.104.4 ricontrolla i percorsi backend a ogni connessione.
- **TS-2026-017, capability in Tailscale Serve:** A causa di una race condition in stream HTTP/2 paralleli, `Tailscale-App-Capabilities` di un mount potevano finire in richieste verso un altro mount. È interessato Serve con TLS e almeno due mount con requisiti di capability differenti sullo stesso nodo.

Verificate nella Tailnet Policy quali nodi consentono Tailscale SSH con forwarding e su quali nodi è configurato Serve con backend socket Unix o più mount. Questi nodi dovrebbero essere aggiornati per primi.

## Programma di installazione Windows e correzioni di connessione in 1.104.5 e 1.104.6

Secondo il changelog, la 1.104.5 risolve un problema nel programma di installazione Windows .exe che durante l'installazione poteva consentire un'escalation dei privilegi. Secondo il produttore, le installazioni esistenti non devono essere reinstallate. Tailscale non indica un numero di bollettino. Per tutte le piattaforme, la 1.104.5 risolve blocchi di connessione in Tailscale SSH, Serve e tsnet in reti con perdita di pacchetti. Le sessioni SSH non vengono più interrotte quando scade un'autorizzazione Check Mode, e i riavvii SSH non rimangono più bloccati. Su macOS, iOS e tvOS le connessioni sono più affidabili quando la rete segnala una destinazione come irraggiungibile.

La 1.104.6 risolve un raro problema di connessione con connessioni inattive. Su Windows, i dispositivi senza modalità Always On o Unattended ristabiliscono correttamente la connessione dopo il risveglio da Modern Standby. Su macOS sono migliorate la gestione degli errori con più Network Extensions, è stata risolta una race condition nella configurazione DNS e MagicDNS non seleziona più un resolver legato a un suffisso come resolver globale nei cambi di rete.

## Go 1.27.4 e Kubernetes Operator nella 1.104.7

Il client 1.104.7 è compilato con Go 1.27.4. Questo risolve un problema TLS ClientHello per cui determinate middlebox interferivano con le connessioni al Control Plane. L'immagine container 1.104.7 non contiene modifiche oltre agli aggiornamenti delle librerie.

Kubernetes Operator 1.104.7 risolve TS-2026-018 del 12 novembre 2026: il proxy del server API identificava i chiamanti in alternativa tramite l'header `X-Forwarded-For`. Un host senza una propria identità Tailscale, raggiungibile tramite una Subnet Route, poteva quindi spacciarsi per un qualsiasi nodo nel Tailnet, anche per un nodo con diritti di amministratore del cluster. Sono interessati i ProxyGroups con `spec.type: kube-apiserver` o `k8s-proxy` in modalità standalone, se `acceptRoutes` è attivo e un grant ACL consente connessioni da host nelle subnet. Il proxy in-process dell'operatore non è interessato. Dalla 1.104.7 è valido soltanto l'indirizzo sorgente della connessione. Se gli host nelle subnet potevano raggiungere il proxy, il bollettino raccomanda di verificare nei log di audit Kubernetes la presenza di identità inattese.

## Novità nella 1.106.3 per tutte le piattaforme

- **Protezione post-quantistica:** Gli handshake WireGuard tra peer supportati usano ML-KEM-768 (Noise IKhfs) come protezione contro attacchi del tipo «store now, decrypt later».
- **Workload Identity Federation:** La generazione automatica di token ID è ora supportata anche su Microsoft Azure. Il nuovo flag `auth-exchange-attempts` per `tailscale up` definisce la frequenza dei tentativi di scambio token per Workload Identity Federation o client OAuth.
- **Correzioni:** Dopo un'interruzione di rete, i log del client vengono nuovamente caricati senza riavviare Tailscale e `tailscale status` non mostra più avvisi di integrità irrilevanti all'avvio.

Il changelog non indica quali peer supportano l'handshake ML-KEM (al 3 dicembre 2026). In base alle informazioni disponibili, la protezione si applica tra peer che usano entrambi una versione supportata; i client meno recenti nel Tailnet non ne beneficiano.

## Modifiche specifiche per piattaforma nella 1.106.3

### Windows

La Windowed UI è disponibile in beta su dispositivi a 64 bit con Windows 10 versione 1903 o successiva, a condizione che il Side Loading sia attivato, e viene installata per impostazione predefinita sui dispositivi idonei. La nuova policy `HideWindowedUI` consente di bloccarla. Sempre su Windows è nuova la policy `HiddenNetworkDevices`. Avvisi e notifiche di Device Posture vengono visualizzati nella Windowed UI. Il menu nella barra delle applicazioni applica le modifiche a `AlwaysOn.Enabled` senza riavviare il client.

Tra le correzioni figurano: un errore durante il riavvio della GUI nel corso di un upgrade, che poteva annullare l'intero aggiornamento; una configurazione DNS non riuscita quando un altro processo, come Windows DNS Client, aveva aperto il file hosts; policy di sistema modificate direttamente nel registro, che `tailscale syspolicy reload` segnalava ma applicava solo dopo il riavvio del servizio; e un client che, con la policy `AlwaysOn.OverrideWithReason` attiva, dopo l'avvio appariva erroneamente disconnesso. Le connessioni in uscita, incluso DNS-over-HTTPS, si avviano più rapidamente sui dispositivi con molte route o interfacce di rete.

Chi distribuisce Tailscale tramite policy e per il momento non desidera introdurre la Windowed UI può impostare `HideWindowedUI` prima del rollout della 1.106.3.

### macOS

Le configurazioni gestite tramite MDM hanno ora la precedenza sui valori predefiniti locali modificabili dagli utenti; in precedenza avveniva il contrario. Dopo l'aggiornamento, verificate che i profili MDM contengano i valori desiderati. Sono inoltre risolti un problema di avvio causato dall'impostazione «Launch Tailscale at login», la selezione da parte di MagicDNS di un resolver locale specifico del suffisso come resolver globale, un errore per cui MagicSock non riceveva pacchetti e una cache DNS che non veniva svuotata in caso di modifiche ai peer. I trasferimenti Taildrop di grandi dimensioni richiedono meno memoria.

### Linux

Il throughput aumenta quando Tailscale comunica contemporaneamente con più peer. `tailscale status` segnala nuovamente quando è disponibile una versione più recente; la stessa correzione è inclusa anche su Windows.

### iOS e tvOS

Su iOS è possibile usare Tailscale per accedere su un dispositivo tvOS; su tvOS questo è il metodo predefinito. QR code e Auth Key rimangono accessibili tramite il tasto Play/Pause. La policy `ExitNodesPicker=hide` nasconde il selettore Exit Node su iOS. Su Top Shelf, tvOS mostra azioni rapide per connettersi, usare o operare come Exit Node. Su entrambe le piattaforme sono risolti la cache DNS in caso di modifiche ai peer e un errore del buffer che poteva bloccare le connessioni. Maggiori informazioni sugli Exit Node sono disponibili nell'articolo [Tailscale: confronto tra Exit Node e route di subnet](/blog/tailscale-exit-node-subnet-routes).

### Android

Sono disponibili, con una pressione prolungata sull'icona dell'app, scorciatoie del launcher per connettersi e disconnettersi, utilizzabili anche dalle app di automazione. La risoluzione DNS durante il passaggio tra Wi-Fi e rete mobile è più affidabile. Sono stati risolti un arresto anomalo in background, aggiornamenti backend mancanti in Tailnet grandi o molto utilizzati e un elenco dei dispositivi che, dopo il logout o il cambio di account, mostrava dispositivi del Tailnet precedente.

## Problemi noti

Il changelog non indica problemi noti per le versioni da 1.104.4 a 1.106.3 (al 3 dicembre 2026). Resta valido quanto indicato per la 1.104.1: sono richiesti macOS 13 Ventura o successivo e iOS 16 o successivo. Il changelog non chiarisce se la 1.106.3 modifichi questi requisiti.

## Procedura consigliata

Aggiornate i client alla versione 1.106.3. Come minimo, la 1.104.4 dovrebbe essere in esecuzione ovunque, poiché risolve TS-2026-014 a TS-2026-017; hanno priorità i nodi con Tailscale SSH e forwarding o con Serve. Fino all'aggiornamento, il forwarding in Tailscale SSH può essere disattivato con `TS_SSH_DISABLE_FORWARDING=1` nell'ambiente di `tailscaled`, come indicato da TS-2026-014. Aggiornate Kubernetes Operator alla 1.104.7 o successiva se sono in uso ProxyGroups del tipo `kube-apiserver` o `k8s-proxy` con `acceptRoutes`, e verificate i log di audit. Su Windows, prima del rollout della 1.106.3 dovreste decidere se bloccare la Windowed UI tramite `HideWindowedUI`; su macOS, dopo l'aggiornamento dovreste controllare che i valori MDM vengano applicati come previsto. Il changelog e i bollettini non contengono informazioni sulla fine del supporto delle versioni client meno recenti (al 3 dicembre 2026).

## Fonti

1.  [Tailscale: Changelog](https://tailscale.com/changelog): voci relative a 1.104.4, 1.104.5, 1.104.6, 1.104.7 e 1.106.3 con data e modifiche per piattaforma, note su 1.104.3 e sulle release candidate da 1.106.0 a 1.106.2.

2.  [Tailscale: Security Bulletins](https://tailscale.com/security-bulletins): TS-2026-014 a TS-2026-017 (risolti nella 1.104.4) e TS-2026-018 (risolto nella 1.104.7) con descrizione, prerequisiti e misure.

3.  [Che cos'è esattamente Tailscale e quali vantaggi offre rispetto alle connessioni VPN tradizionali?](/blog/tailscale-vorteile-vpn): basi di Tailscale.

4.  [Tailscale: confronto tra Exit Node e route di subnet](/blog/tailscale-exit-node-subnet-routes): approfondimento su Exit Node e Subnet Route.
