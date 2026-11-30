---
title: "NatJack: spiegazione degli attacchi alle tabelle NAT, chi è coinvolto e quali misure sono necessarie"
navTitle: "NatJack spiegato"
description: "NatJack è una nuova classe di attacchi contro i dispositivi NAT: un attaccante dietro lo stesso router, firewall o bridge Docker può dirottare connessioni TCP altrui, intercettare risposte DNS o paralizzare il NAT. Come funziona l'attacco, quali prodotti sono coinvolti, quando sono necessarie misure e quali sono efficaci."
date: "2026-10-28"
kategorie: "Vulnerabilità di sicurezza"
timeToRead: "10 min di lettura"
themen:
  - sicherheitsluecken
produkte:
  - "sicherheitsluecken"
protokolle:
  - "tcp"
  - "dns"
  - "container"
  - "haertung"
hauptthema: "sicherheitsluecken"
slug: "natjack-spiegazione-degli-attacchi-alle-tabelle-nat-chi-e-interessato-e-quali-misure-sono"
translationId: "article-223ba44d60e8cbc8"
translationOf: natjack-nat-tabellen-angriff
translationSourceHash: 442b087cb1a3d4a997d34be5509df356b0990b07821608a4440f4c5a532125a1
translationModel: gpt-5.6-terra
translatedAt: 2026-11-30T03:20:19.424Z
translationReview: automatic
aktualisiert: 2026-11-29
url: https://rafaelpfister.ch/it/blog/natjack-spiegazione-degli-attacchi-alle-tabelle-nat-chi-e-interessato-e-quali-misure-sono
---

# NatJack: spiegazione degli attacchi alle tabelle NAT, chi è coinvolto e quali misure sono necessarie

NatJack è una classe di attacchi contro i dispositivi che eseguono Network Address Translation (NAT): router, firewall, reti di hypervisor, bridge di container e gateway NAT cloud. Un attaccante che si trova dietro lo stesso dispositivo NAT della vittima manipola la relativa tabella NAT affinché le risposte da Internet non arrivino più alla vittima, bensì a lui. In questo modo è possibile dirottare connessioni TCP esistenti, intercettare e falsificare risposte DNS oppure bloccare il dispositivo NAT per tutti gli altri utenti. La ricerca è stata pubblicata da Malcolm Stagg (SODIUM-24, LLC) il 6 agosto 2026 alla Black Hat USA, coordinata tramite CERT/CC (VU#268870) con 13 produttori. In 23 prodotti testati sono stati segnalati 95 singoli riscontri; secondo il white paper, ogni dispositivo testato con NAT era vulnerabile ad almeno una parte degli attacchi.

In breve: per una rete domestica con dispositivi propri non è necessario intervenire. Le misure sono necessarie laddove utenti e workload esterni o non affidabili utilizzano lo stesso dispositivo NAT dei sistemi produttivi: Wi-Fi per ospiti sul firewall aziendale, host Docker e Kubernetes con immagini di terze parti, VM di test nella rete NAT di un host Hyper-V, ambienti di hosting e co-working. La misura più efficace è la crittografia (TLS anche internamente, DNS protetto), seguita dalla separazione delle zone di fiducia su dispositivi NAT distinti.

<div class="notfall-hinweis">
<p class="notfall-hinweis__titel">Supporto nella valutazione</p>
<p>Se desiderate verificare se il vostro ambiente firewall, container o hypervisor è coinvolto, utilizzate il <a href="https://adeptio.ch/en">modulo di contatto su adeptio.ch</a>.</p>
</div>

## Cosa fa una tabella NAT

Dietro un dispositivo NAT, i dispositivi hanno indirizzi privati secondo RFC 1918, ad esempio `10.0.10.21`. Quando un dispositivo stabilisce una connessione verso l'esterno, il dispositivo NAT sostituisce indirizzo e porta sorgente con il proprio indirizzo esterno e una porta esterna, memorizzando l'associazione nella tabella NAT. Quando torna la risposta del server, il dispositivo consulta la tabella per sapere a quale dispositivo interno appartiene. In Linux questo è gestito da Netfilter con il suo tracciamento delle connessioni `conntrack`; la maggior parte dei router commerciali, OpenWRT, Docker e Kubernetes utilizza questo codice.

In origine il NAT era una soluzione transitoria per la scarsità di indirizzi IPv4, non un confine di sicurezza. Nella pratica, tuttavia, lo è diventato: al Layer 2, VLAN, isolamento delle porte, Dynamic ARP Inspection e isolamento vSwitch separano correttamente i dispositivi, e l'ARP spoofing è ormai raramente possibile nelle reti ben gestite. Al Layer 3/4, però, le reti separate spesso confluiscono nuovamente nello stesso dispositivo NAT. È esattamente qui che interviene NatJack.

![Dispositivo NAT condiviso con due VLAN separate: la voce NAT della vittima viene sostituita da una voce dell'attaccante, dopo di che le risposte del server di destinazione vengono inviate all'attaccante](../images/natjack-nat-tabellen-angriff/geteiltes-nat.svg)

## Come funziona l'attacco

Tutte le varianti di NatJack seguono lo stesso schema: l'attaccante induce il dispositivo NAT a rimuovere la voce della vittima dalla tabella e crea immediatamente una propria voce con gli stessi parametri esterni. Il dispositivo NAT inoltra quindi all'attaccante la successiva risposta del server. Né il server né la vittima ricevono un messaggio di errore.

Ciò è reso possibile da comportamenti progettati per una rete cooperativa e che in tale contesto sono sensati:

- **Loose mode:** per impostazione predefinita, Netfilter inserisce nella tabella anche connessioni TCP di cui non ha visto l'handshake. Questo serve a mantenere le connessioni dopo il riavvio del router o un cambio di percorso, ma consente anche di creare voci senza un valido stabilimento della connessione.
- **Controllo permissivo dei pacchetti reset:** il dispositivo NAT verifica i numeri di sequenza in modo meno rigoroso degli endpoint stessi, per non scartare pacchetti validi. Pacchetti che un endpoint ignorerebbe possono ancora essere considerati dal dispositivo NAT come fine della connessione.
- **Port Preservation e Endpoint-Independent Mapping:** quando possibile, Netfilter adotta la porta interna come porta esterna e riutilizza un'associazione già assegnata per tutte le destinazioni. Dal comportamento in caso di conflitti di porta si può dedurre quali porte altri dispositivi stiano utilizzando.
- **Tabella finita:** quando la tabella è piena, Netfilter scarta casualmente voci non ancora confermate, ad esempio richieste DNS aperte. Le connessioni confermate rimangono fino a cinque giorni.

Per la maggior parte delle varianti, l'attaccante deve poter inviare pacchetti con indirizzo sorgente falsificato. Se attaccante e vittima si trovano nella stessa subnet, gli basta un dispositivo o un container con permessi di raw socket (`NET_RAW`). La variante upstream funziona anche oltre i confini di subnet e VLAN; a questo scopo l'attaccante necessita inoltre di un proprio server su Internet in grado di inviare pacchetti con indirizzo sorgente falsificato. Il white paper descrive le sequenze di pacchetti e il codice proof of concept; il Technical Report annunciato con framework di test non è ancora stato pubblicato.

## Panoramica delle cinque vulnerabilità

Il white paper descrive cinque vulnerabilità. Le valutazioni sono valori tipici; possono variare a seconda del prodotto.

| Vulnerabilità | Impatto | CVSS 3.1 (tipico) |
|---|---|---|
| Denial of Service | L'attaccante riempie la tabella NAT con voci confermate. Nessun altro dispositivo può stabilire nuove connessioni, con Netfilter fino a cinque giorni o fino al riavvio. | 7.4 (High) |
| Divulgazione di porta e IP | L'attaccante rileva che un altro dispositivo è connesso a un determinato server e ne determina porta e indirizzo interno. Serve soprattutto come fase preliminare per gli altri attacchi. | 4.7 (Medium) |
| DNS hijacking tramite UDP | Con una certa probabilità, l'attaccante intercetta la risposta DNS destinata a un altro dispositivo e invia una risposta falsificata, ad esempio con l'indirizzo di un proprio server. | 10.0 (Critical) |
| TCP hijacking (downstream) | L'attaccante dirotta una connessione TCP esistente di un dispositivo nella stessa subnet, legge le risposte del server e invia dati a nome della vittima. | 9.6 (Critical) |
| TCP hijacking (upstream) | Come sopra, ma oltre i confini di subnet e VLAN con l'aiuto di un server esterno dell'attaccante. | 10.0 (Critical) |

Sono coinvolti tutti i protocolli senza una crittografia robusta: HTTP, DNS su UDP, protocolli di amministrazione basati su Telnet e protocolli di posta quali SMTP e IMAP, se eseguiti senza TLS. Con una connessione TLS, l'attaccante può sì interrompere la connessione, ma non ottiene dati leggibili e non può iniettare nulla. Il white paper rileva inoltre che i pacchetti d'attacco possono essere inviati con TTL ridotto in modo da raggiungere il dispositivo NAT senza proseguire nella rete. Ciò rende più difficile il rilevamento.

Rispetto all'ARP spoofing, NatJack ha un effetto simile, ma aggira i meccanismi di protezione consolidati al Layer 2. Lavori precedenti di Yang et al. (CVE-2023-30305 fino a CVE-2023-30314) hanno mostrato TCP hijacking tramite tabelle NAT su router Wi-Fi con opzioni non standard non sicure; NatJack funziona nella configurazione predefinita.

## Chi è coinvolto

Secondo il white paper, sono vulnerabili praticamente tutti i router basati su Linux, oltre a sistemi con basi di codice completamente diverse. La panoramica seguente riassume lo stato della matrice delle patch su natjack.io (ultimo aggiornamento: 19 agosto 2026).

| Area | Prodotti | Stato |
|---|---|---|
| Linux / Netfilter | Kernel Linux, OpenWRT, DD-WRT, quasi tutti i router basati su Linux | Correzione parziale con CVE-2026-63913 da Linux 7.1 e nella versione stabile 6.6.142.1; aumenta lo sforzo, non è una protezione completa. OpenWRT e DD-WRT necessitano delle modifiche a Netfilter. |
| BSD | FreeBSD pf, OpenBSD pf | FreeBSD dalla versione 15.0.0 fortemente mitigato da una modifica proveniente da OpenBSD, le versioni precedenti sono coinvolte. OpenBSD è notevolmente meglio protetto dal 2016. |
| Windows | Windows NAT (vSwitch Hyper-V con NAT) | CVE-2026-56181 (luglio 2026) e CVE-2026-56179 (agosto 2026), entrambi classificati come moderati. La mitigazione per CVE-2026-56179 è disattivata per impostazione predefinita e si attiva tramite Registry. Windows Internet Connection Sharing è in fase di verifica. |
| Dispositivi di rete | Cisco Firepower e Meraki, NETGEAR Nighthawk, Google Nest WiFi Pro, SpaceX Starlink, Amazon eero | A seconda del produttore, protezione parziale, raccomandazioni di configurazione o nessun aggiornamento. eeroOS 7.16.1 impone un controllo più rigoroso dello stato della connessione; l'assegnazione casuale delle porte NAT può inoltre essere attivata e per impostazione predefinita è su «Direct». |
| Hotspot | Hotspot personale iOS, condivisione Internet macOS, hotspot Android | coinvolti |
| Virtualizzazione e container | Hyper-V, KVM/QEMU, Apple Virtualization Framework, Docker (Bridge), FreeBSD Jails, GKE, MicroK8s con Calico o Flannel, Azure AKS | coinvolti; protezione soprattutto tramite configurazione (vedi sotto) |
| Cloud | AWS NAT Gateway e NLB, Google Cloud NAT, Cloud Run, Azure Firewall, Azure NAT Gateway, Azure Functions | AWS ha rafforzato il lato server, i clienti non devono fare nulla. AWS Lambda è protetto per mancanza di `NET_RAW`. Per gli altri servizi, verificare lo stato su natjack.io. |

## Sono necessarie misure?

Il fattore decisivo è chi si trova dietro lo stesso dispositivo NAT; se il modello del router è nell'elenco è secondario. Ogni variante richiede che l'attaccante controlli già un dispositivo, una VM o un container dietro il NAT. Quando si tratta solo di dispositivi propri e affidabili, un attaccante con tale accesso disporrebbe comunque di metodi più semplici. Il white paper afferma pertanto che la maggior parte degli utenti domestici non è seriamente coinvolta, mentre le conseguenze per aziende e fornitori di servizi sono nettamente più gravi.

![Tre livelli: nessuna urgenza di intervenire con soli dispositivi propri, verifica e rafforzamento per reti ospiti separate sullo stesso firewall, misure necessarie per utenti o workload esterni sullo stesso NAT](../images/natjack-nat-tabellen-angriff/massnahmen-noetig.svg)

Nelle PMI svizzere, il livello intermedio è il caso più frequente: il Wi-Fi per ospiti è separato tramite VLAN, ma passa attraverso lo stesso firewall verso Internet della rete aziendale. La separazione VLAN impedisce ARP spoofing e accesso diretto, ma entrambe le reti condividono comunque la tabella NAT. Per la variante downstream, l'attaccante dovrebbe trovarsi nella stessa subnet della vittima; la variante upstream funziona oltre il confine VLAN, ma è più complessa e richiede un server esterno. Le misure sono chiaramente necessarie dove estranei si trovano nella stessa subnet (Wi-Fi di hotel, studi medici o scuole senza isolamento dei client) e su host container e Kubernetes in cui sono eseguiti workload con livelli di fiducia differenti. In tali casi, un pacchetto npm o PyPI compromesso in un container è sufficiente come punto di partenza.

Per i servizi di posta vale la pena esaminare miratamente le connessioni interne senza TLS: scanner, applicazioni specialistiche e sistemi di monitoraggio che consegnano senza crittografia a un relay interno tramite porta 25, nonché IMAP senza TLS. L'articolo [Invio di e-mail tramite un relay: verificare TLS e autenticazione](/blog/mail-relay-tls-authentisierung-pruefen) descrive come verificare TLS e autenticazione sul relay.

## Misure

Le raccomandazioni del white paper possono essere organizzate in cinque livelli. Si distinguono in base alle vulnerabilità contro cui sono efficaci.

![Cinque livelli di protezione: crittografia, separazione delle zone di fiducia, anti-spoofing, rafforzamento NAT e monitoraggio, ciascuno con il proprio effetto su hijacking, divulgazione delle porte e Denial of Service](../images/natjack-nat-tabellen-angriff/schutzschichten.svg)

### Crittografia

TLS su tutte le connessioni, anche fra sistemi interni, rende inutili le connessioni TCP dirottate: l'attaccante può interromperle, ma non può né leggerle né iniettare dati. Per il DNS, il white paper raccomanda DNSSEC contro risposte falsificate, nonché DNS over HTTPS o DNS over TLS contro l'intercettazione. La crittografia non aiuta contro la divulgazione delle porte e il Denial of Service.

### Separazione delle zone di fiducia

Eseguite dispositivi e workload non affidabili in subnet e VLAN proprie, con ACL L3/L4 che impediscano qualsiasi accesso agli host affidabili. Un dispositivo NAT proprio o un indirizzo esterno proprio per ogni zona di fiducia è più efficace, perché senza una tabella NAT condivisa manca la base per tutte le varianti. Nel cloud questo significa: non eseguire workload affidabili ed esterni dietro lo stesso NAT Gateway e utilizzare indirizzi IP dedicati anziché condivisi per i servizi serverless. In Kubernetes, i pod non affidabili vengono eseguiti su nodi dedicati.

### Anti-spoofing

Attivate IP Source Guard o una funzione equivalente sullo switch o sull'access point e uRPF (Reverse Path Filtering) sul router, affinché i client possano inviare solo con il proprio indirizzo. Nei container, la rimozione della capability `NET_RAW` impedisce a un processo compromesso di generare pacchetti falsificati. Docker assegna questa capability per impostazione predefinita.

```bash
docker run --cap-drop=NET_RAW --user 1000:1000 example/app:1.4
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `run` | Avvia un nuovo container da un'immagine |
| `--cap-drop=NET_RAW` | Rimuove dal container il diritto ai raw socket; non è quindi più possibile generare pacchetti IP falsificati |
| `--user 1000:1000` | Esegue il processo con ID utente e gruppo 1000 anziché come root |
| `example/app:1.4` | Immagine e tag del container (esempio) |

</details>

`ping` richiede in alcune immagini `NET_RAW`; sui kernel attuali funziona solitamente anche senza, tramite socket ICMP non privilegiati. In Kubernetes questo è gestito dal `securityContext` del container:

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  capabilities:
    drop:
      - NET_RAW
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `runAsNonRoot: true` | Kubernetes non avvia il container se verrebbe eseguito come root |
| `allowPrivilegeEscalation: false` | Impedisce al processo di acquisire diritti aggiuntivi, ad esempio tramite programmi setuid |
| `capabilities.drop: [NET_RAW]` | Rimuove la capability raw socket, come `--cap-drop=NET_RAW` con Docker |

</details>

Il Pod Security Standard `restricted` richiede che i container rilascino tutte le capability (`drop: [ALL]`), coprendo così `NET_RAW`.

### Rafforzamento del NAT

Installate gli aggiornamenti disponibili: kernel o firmware con la correzione Netfilter, gli aggiornamenti Windows di luglio e agosto 2026 sugli host Hyper-V con rete NAT e FreeBSD dalla versione 15.0.0. Il changelog del pacchetto kernel indica se il kernel della vostra distribuzione include la correzione per CVE-2026-63913.

Su router Linux e host container è inoltre possibile disattivare il loose mode. In seguito Netfilter inserisce nella tabella soltanto connessioni TCP con handshake completo.

```bash
sysctl net.netfilter.nf_conntrack_tcp_loose
sudo sysctl -w net.netfilter.nf_conntrack_tcp_loose=0
echo "net.netfilter.nf_conntrack_tcp_loose = 0" | sudo tee /etc/sysctl.d/90-natjack.conf
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `sysctl <schlüssel>` | Mostra il valore attuale; `1` significa loose mode attivo (predefinito) |
| `-w` | Scrive immediatamente il valore nel kernel in esecuzione, senza riavvio |
| `nf_conntrack_tcp_loose=0` | Disattiva l'accettazione di connessioni senza handshake osservato |
| `tee /etc/sysctl.d/90-natjack.conf` | Memorizza in modo permanente l'impostazione affinché persista dopo un riavvio |

</details>

Il loose mode esiste per una ragione: dopo il riavvio del router o un failover in un cluster con `conntrackd`, senza di esso le connessioni esistenti si interrompono. Verificatelo prima della modifica, soprattutto con firewall ad alta disponibilità. Il white paper sottolinea esplicitamente che diverse misure richiedono un equilibrio tra sicurezza, disponibilità e compatibilità dei protocolli.

Altre impostazioni, se offerte dal prodotto:

- **Limite di connessioni per client:** il white paper raccomanda un limite massimo di circa 10 000 connessioni simultanee per client. Nei firewall basati su pf come OPNsense e pfSense, l'impostazione si trova nelle opzioni avanzate della regola firewall (pf: `max-src-states`).
- **Disattivare Port Preservation e Endpoint-Independent Mapping:** rende più difficile determinare le porte. Con pf, una regola NAT senza `static-port` sostituisce casualmente la porta sorgente. Tenete presente che alcune applicazioni VoIP e peer-to-peer dipendono da associazioni fisse.
- **Randomizzazione ISN:** in pf tramite `modulate state` anziché `keep state`. Dovreste evitare regole con `flags any`, perché consentono connessioni senza handshake valido.

### Monitoraggio

Il white paper indica diversi segnali di tentativi d'attacco: una tabella NAT piena o quasi piena, flussi di pacchetti da un client su un ampio intervallo di porte sorgente, lo stesso indirizzo IP su due indirizzi MAC o un indirizzo MAC con più indirizzi IP, flussi di pacchetti RST con numeri di sequenza variabili, numeri di sequenza molto al di fuori della finestra TCP e pacchetti con TTL insolitamente basso. In Linux, il livello di riempimento della tabella si ottiene confrontando due valori:

```bash
cat /proc/sys/net/netfilter/nf_conntrack_count /proc/sys/net/netfilter/nf_conntrack_max
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `nf_conntrack_count` | Numero di voci attualmente occupate nella tabella |
| `nf_conntrack_max` | Dimensione massima della tabella; dipende dalla memoria RAM (con 4 GB o più, 262 144 voci) |

</details>

Se il primo valore rimane costantemente vicino al secondo, è motivo di indagine indipendentemente da NatJack. Molti firewall mostrano la stessa metrica come "State Table" o "Sessions" nella dashboard e possono generare un allarme a una soglia definita.

## Inquadramento

NatJack sfrutta presupposti presenti da decenni nelle implementazioni NAT, non un singolo errore di programmazione. Per questo non esiste una patch che elimini completamente questa classe di attacchi: Linux e Windows hanno aumentato lo sforzo richiesto, AWS ha apportato miglioramenti lato server, molti dispositivi rimangono senza aggiornamento. Le misure sostenibili risiedono nella propria architettura: protocolli crittografati anche nella rete interna e nessun dispositivo NAT condiviso per sistemi a cui si attribuisce un diverso livello di fiducia. Chi ha implementato entrambe le misure può affrontare NatJack con il normale ciclo di patch.

## Cronologia delle modifiche

- **29 novembre 2026:** Aggiunto: CVE-2026-63913 è incluso non solo in Linux 7.1, ma anche nella versione stabile 6.6.142.1. Precisato: eeroOS 7.16.1 impone un controllo più rigoroso dello stato della connessione; l'assegnazione casuale delle porte NAT è opzionale.

## Fonti

1.  [NatJack (natjack.io)](https://natjack.io/): pagina del progetto del ricercatore con matrice delle patch per prodotto, elenco CVE e raccomandazioni; stato della matrice al 19 agosto 2026.

2.  [NatJack White Paper 1.0 (PDF)](https://natjack.io/natjack_white_paper_1.0.pdf): Malcolm Stagg, SODIUM-24, LLC, agosto 2026; descrizione tecnica delle cinque vulnerabilità, valutazioni CVSS, mitigazioni e indicatori.

3.  [Black Hat USA 2026: Breaking Trust Boundaries](https://blackhat.com/us-26/briefings/schedule/#breaking-trust-boundaries-exploiting-design-assumptions-in-network-infrastructure-53311): presentazione del 6 agosto 2026, con cui la classe di attacchi è diventata pubblica.

4.  [Microsoft: CVE-2026-56181](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-56181): Windows NAT, variante downstream su Hyper-V; aggiornamento di luglio 2026.

5.  [Microsoft: CVE-2026-56179](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-56179): Windows NAT, variante upstream su Hyper-V; aggiornamento di agosto 2026, mitigazione da attivare tramite Registry.

6.  [Kernel Linux: commit Netfilter relativo a CVE-2026-63913](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/net/netfilter/nf_conntrack_proto_tcp.c?id=2bb6d82b586ea5a4cb73bbdd6b7432e96096bc77): mitigazione parziale nel tracking TCP di Netfilter.

7.  [FreeBSD: commit pf](https://github.com/freebsd/freebsd-src/commit/9485d22286603ef2ac2e2009dd7dfcc6a59e2283): modifica adottata da OpenBSD, che in FreeBSD 15.0.0 rende molto più difficili la maggior parte delle varianti.

8.  [eero: Protecting eero customers from NatJack](https://eero.com/blog/articles/protecting-eero-customers-from-natjack): eeroOS 7.16.1 impone un controllo più rigoroso dello stato della connessione ed è distribuito automaticamente.

9.  [eero: NAT port mode](https://eero.com/support/articles/what-is-nat-port-mode): «Randomized» utilizza porte esterne casuali; «Direct» è l'impostazione predefinita.

10.  [AWS: Troubleshoot NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-troubleshooting.html): indicazioni sull'utilizzo delle porte dopo il rafforzamento lato server a cui AWS rimanda nella propria dichiarazione.

11.  [Documentazione del kernel Linux: Netfilter Conntrack Sysctl](https://docs.kernel.org/networking/nf_conntrack-sysctl.html): descrizione di `nf_conntrack_tcp_loose`, `nf_conntrack_max` e degli altri parametri Conntrack.
