---
title: "Home Assistant 2026.11.1 a 2026.12.0: Home Assistant Link, nuovo controllo delle coperture e correzioni FRITZ!Box"
navTitle: "Home Assistant 2026.12.0"
description: "Home Assistant 2026.12.0 rinomina Home Assistant Cloud in Home Assistant Link, introduce una nuova finestra di dialogo per le coperture, trigger dei pulsanti estesi e numerose modifiche non retrocompatibili. Le patch dalla 2026.11.1 alla 2026.11.3 contengono correzioni per FRITZ!Box Tools, Midea e il Marketplace. Prima dell'aggiornamento, verificate le modifiche relative a coperture, Z-Wave, Matter e pulsanti FRITZ!Box."
date: "2026-12-02"
kategorie: "Home Assistant e IoT"
timeToRead: "7 min di lettura"
themen:
  - smart-home-iot
produkte:
  - "home-assistant"
protokolle:
  - "releases"
slug: "home-assistant-2026-11-1-a-2026-12-0-home-assistant-link-nuovo-controllo-delle-coperture-e"
translationId: article-8132b25b4b6da3f7
translationOf: home-assistant-2026-12-0
url: https://rafaelpfister.ch/it/blog/home-assistant-2026-11-1-a-2026-12-0-home-assistant-link-nuovo-controllo-delle-coperture-e
translationSourceHash: 575a14efe083d7d4bcf87c38145f13d5e6da5105d274d9b7bd959ef6082157a9
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:19:43.946Z
translationReview: required
---

# Home Assistant 2026.11.1 a 2026.12.0: Home Assistant Link, nuovo controllo delle coperture e correzioni FRITZ!Box

Dopo Home Assistant 2026.11.0 sono state pubblicate le patch 2026.11.1 (9 novembre 2026), 2026.11.2 (16 novembre 2026) e 2026.11.3 (23 novembre 2026), nonché la release mensile 2026.12.0 il 2 dicembre 2026. Le patch contengono correzioni per le integrazioni, tra cui FRITZ!Box Tools, Midea e il Marketplace introdotto con la versione 2026.11, oltre a diverse modifiche che impediscono la presenza di credenziali nei log e nei dati diagnostici. La versione 2026.12.0 rinomina Home Assistant Cloud in Home Assistant Link, introduce una nuova finestra di dialogo per le coperture, trigger aggiuntivi per i pulsanti e 15 nuove integrazioni, e rimuove le integrazioni Crownstone e Fitbit. Le note di rilascio non menzionano una correzione di sicurezza con CVE. L'aggiornamento è rivolto a tutti gli operatori di Home Assistant; chi utilizza coperture, Z-Wave, Matter, ZHA o i pulsanti di FRITZ!Box Tools nelle automazioni dovrebbe leggere in anticipo le modifiche non retrocompatibili. La situazione precedente è descritta nell'articolo su [Home Assistant 2026.11.0](/blog/home-assistant-2026-11-0).

## Panoramica delle versioni

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| 2026.11.1 | 09.11.2026 | Patch | Midea chiude le connessioni dei dispositivi all'arresto, correzioni Marketplace, ID webhook casuale per eventi ONVIF, convalida della codifica del payload MQTT |
| 2026.11.2 | 16.11.2026 | Patch | Rilevamento versione FRITZ!OS e diagnostica dei vecchi FRITZ!Repeater, midea-local 15.2.0, aioftp 0.28.3 (security), password e valori di configurazione non più nei log e nei dati diagnostici |
| 2026.11.3 | 23.11.2026 | Patch | Cinque correzioni FRITZ!Box Tools, Midea rimuove le entità AC non supportate, correzioni Marketplace, nessun valore di header di RESTful Command nei log |
| 2026.12.0 | 02.12.2026 | Release mensile | Home Assistant Link, nuova finestra di dialogo per le coperture, trigger dei pulsanti per pressioni multiple e pressione prolungata, dashboard Energia con flussi della batteria, 15 nuove integrazioni, Crownstone e Fitbit rimossi |

## Patch dalla 2026.11.1 alla 2026.11.3

Le tre patch non contengono nuove funzionalità, ma correzioni e aggiornamenti delle dipendenze per singole integrazioni. Per il funzionamento sono particolarmente rilevanti le modifiche che riguardano dati sensibili:

- **2026.11.1:** ONVIF utilizza un ID webhook casuale per gli eventi, MQTT convalida la codifica del payload e gestisce una codifica sconosciuta in ricezione.
- **2026.11.2:** La password di Solar-Log e gli identificativi dell'account di Alexa Devices vengono oscurati nei dati diagnostici, `empty_config_schema` non registra più valori di configurazione e la dipendenza aioftp dell'integrazione Yi viene aggiornata alla versione 0.28.3 con l'indicazione «(security)». `input_text.set_value` rifiuta i valori che non corrispondono al modello definito.
- **2026.11.3:** RESTful Command non scrive più i valori degli header nei log, go2rtc non aggiunge nuovamente stream con credenziali nell'URL e le credenziali di Switcher vengono oscurate nei dati diagnostici. Per l'autenticazione, Home Assistant accetta header di risposta di grandi dimensioni quando recupera il client IndieAuth-`client_id`.

Le note di rilascio non citano un numero CVE o advisory per nessuno di questi punti. Se avete condiviso dati diagnostici o log di versioni precedenti, verificate se contenevano password o header API.

Il Marketplace ha ricevuto correzioni nella versione 2026.11.1 e nella 2026.11.3: gli errori di connessione dovuti al rate limit vengono registrati senza traceback, il README viene ricaricato dopo l'installazione o la disinstallazione, il contenuto risolto viene mantenuto quando l'installazione dal catalogo passa a un altro percorso e il file gzip di una scheda dashboard riceve gli stessi permessi del file della scheda stessa.

## FRITZ!Box Tools

La versione 2026.11.2 corregge il rilevamento della versione FRITZ!OS e la diagnostica dei vecchi FRITZ!Repeater. La 2026.11.3 include altre cinque correzioni: la disponibilità degli interruttori dei profili viene visualizzata correttamente, l'integrazione richiama meno frequentemente l'API della FRITZ!Box, per le voci di configurazione più vecchie viene aggiunta l'opzione SSL mancante, durante la migrazione degli interruttori non si verifica più un doppio Unique ID e la finestra di dialogo per la nuova autenticazione rimanda alla documentazione sulle credenziali.

Secondo il changelog, la versione 2026.12.0 rimuove da FRITZ!Box Tools i pulsanti contrassegnati come obsoleti per Cleanup e aggiornamento del firmware. Secondo la documentazione dell'integrazione, lo stato del firmware viene mostrato da un'entità Update. Prima dell'aggiornamento, verificate se automazioni, script o dashboard utilizzano uno di questi due pulsanti. Inoltre, il changelog cita sensori Link per i dispositivi connessi, note di rilascio nell'entità Update, una correzione per la pulizia dei dispositivi obsoleti, il mantenimento dei sensori registrati durante il riavvio della FRITZ!Box e un workaround per le interrogazioni fallite della rete Wi-Fi ospiti. FRITZ!Box Call Monitor riceve un flusso Reconfigure, che permette di modificare la configurazione in seguito.

Per il rilevamento della presenza tramite FRITZ!Box, come descritto nell'[articolo su digitalSTROM](/blog/digitalstrom-home-assistant), le note di rilascio non menzionano ulteriori cambiamenti di comportamento per i Device Tracker. Resta valido quanto indicato nell'articolo precedente sui tracker appena creati: vengono creati disattivati e devono essere attivati prima dell'uso.

## Midea e digitalSTROM

L'integrazione ufficiale `Midea` chiude, dalla versione 2026.11.1, le connessioni dei dispositivi quando Home Assistant si arresta e, dopo la verifica della chiave, evita un doppio recupero dei dispositivi. La 2026.11.2 aggiorna la libreria midea-local alla versione 15.2.0 e aggiunge traduzioni per le modalità degli umidificatori. La 2026.11.3 aggiorna midea-local alla versione 15.2.1 e rimuove, per i condizionatori, le entità relative a funzioni non supportate dal dispositivo. Dopo l'aggiornamento, verificate se dashboard o automazioni fanno riferimento a una di tali entità ora rimosse. Nella 2026.12.0 vengono aggiunte entità per i forni a microonde e un interruttore Anion per i deumidificatori di tipo A1.

La Custom Integration `Midea AC LAN`, utilizzata negli articoli sulla [Midea PortaSplit](/blog/midea-portasplit-home-assistant), è separata da queste modifiche. Per essa sono rilevanti le correzioni del Marketplace, qualora sia installata tramite il Marketplace; la versione 2026.12.0 legge inoltre valori `hacs.json` meno recenti e tratta una versione HACS mancante come non impostata.

Né le patch né il changelog della versione 2026.12.0 contengono una voce relativa a digitalSTROM.

## Home Assistant Link e nuove funzionalità nella 2026.12.0

Da Home Assistant 2026.12, Home Assistant Cloud si chiama Home Assistant Link. Secondo il post del blog di rilascio, il servizio è lo stesso e non è necessario fare nulla; l'integrazione continua a utilizzare il dominio `cloud`, la configurazione YAML, le automazioni e gli script continuano a funzionare. I backup cloud si chiamano ora backup off-site. Per la connessione remota tramite Link, il changelog menziona inoltre l'opzione di richiedere certificati client e Home Assistant ora registra l'ultima volta che è stato utilizzato un Long-lived Access Token.

La nuova finestra di dialogo per le coperture mostra una rappresentazione della copertura dalla quale è possibile impostarne la posizione; le coperture con Tilt ricevono un selettore tra posizione e inclinazione, oltre a posizioni preferite. Il trigger «Button pressed» ora copre telecomandi fisici e interruttori a parete con doppia, tripla e quadrupla pressione; sono nuovi i trigger «Button held» e «Button hold ended», nonché la condizione «Button is being held». Secondo il post del blog di rilascio, sono pienamente supportati da ZHA e ISY/IoX.

Nella dashboard Energia, le batterie possono segnalare separatamente i flussi verso la rete, il solare, la casa e l'immissione in rete, la capacità della batteria può essere acquisita da un sensore e il grafico dell'elettricità mostra i costi netti. Per la risoluzione dei problemi sono disponibili una finestra di dialogo con dettagli sull'avvio, una voce di menu Health per integrazione e, nella pagina di archiviazione per tutti i tipi di installazione, una scheda dedicata al database. Il server MCP di Home Assistant mette a disposizione un set di strumenti «Home Assistant», disponibile solo agli amministratori e limitabile al solo accesso in lettura. La prossima generazione del controllo vocale è disponibile in anteprima in Labs.

## Modifiche non retrocompatibili nella 2026.12.0

L'elenco completo con 38 voci è disponibile nel post del blog di rilascio. Per il funzionamento, sono particolarmente rilevanti i seguenti punti:

- **Coperture con Tilt:** Con BleBox, Lutron Caséta e Qbus, il toggle Tilt apre le lamelle che risultano chiuse a 100. Per chiudere a 0, utilizzate l'azione Close tilt. Con Overkiz, l'apertura dell'inclinazione di una pergola bioclimatica Somfy imposta il valore a 60; per la posizione precedente, impostate la posizione Tilt a 100. Le tende Somfy RTS che supportano solo Tilt perdono Open, Close e Stop.
- **Z-Wave:** Le Device Classes delle tapparelle cambiano e i trigger delle finestre non le rilevano più. Utilizzate i trigger delle coperture. Sono richiesti zwave-js-server 3.12.0 o successivo, l'app Z-Wave JS dalla versione 1.11.0 oppure Z-Wave JS UI dalla v11.26.2.
- **Matter, ZHA e HomeKit Device:** I dispositivi con più uscite ricevono un Child Device per ogni uscita e i nomi visualizzati cambiano. In Matter cambiano inoltre le Device Classes delle coperture. Verificate raggruppamenti, template e automazioni.
- **UniFi Network:** Le entità Port e Outlet vengono assegnate a Child Devices, con effetti su `device_entities()` e `device_id()` nei template. Gli ID delle entità rimangono invariati.
- **Supervisor:** Il comando Websocket `supervisor/api` richiede diritti di amministratore. Le richieste Ingress contengono l'header `X-Forwarded-Prefix`; `X-Ingress-Path` è obsoleto e verrà rimosso nella versione 2027.12. Le app dovrebbero valutare solo uno dei due header, altrimenti il percorso viene applicato due volte.
- **Recorder e SQL:** I nomi dei database negli URL vengono decodificati come URL. Un `%` letterale si scrive come `%25`.
- **SmartThings:** Le nuove configurazioni non possono più utilizzare l'accesso tramite Home Assistant Cloud e richiedono un Personal Access Token con piano API attivo.
- **System Bridge:** Le azioni per Power, Open, Keypress e Text richiedono diritti di amministratore; gli errori causano il fallimento dell'azione.
- **AprilAire:** Gli indirizzi MAC vengono migrati al primo avvio. La migrazione non può essere annullata; dopo un downgrade, la configurazione fallisce con «Invalid MAC address».
- **Fitbit e Crownstone:** Entrambe le integrazioni sono state rimosse. Gli utenti Fitbit configurano Google Health e poi rimuovono le voci Fitbit; non esiste una migrazione automatica.
- **Custom Integrations:** I Data Entry Flow con stringhe semplici come tipo di step generano un `TypeError`. Le integrazioni interessate devono utilizzare `FlowResultType` o i Flow Helper.

## Problemi noti

L'articolo precedente non indicava Known Issues aperti. Anche le note di rilascio dalla 2026.11.1 alla 2026.12.0 non menzionano Known Issues. Al 2 dicembre 2026, i Security Advisories nel repository GitHub di Home Assistant Core non contengono voci pubblicate a novembre o dicembre 2026.

## Procedura consigliata

Aggiornate alla versione 2026.12.0. Prima dell'aggiornamento, leggete nel post del blog di rilascio le modifiche non retrocompatibili per le integrazioni in uso, in particolare per coperture, Z-Wave, Matter, ZHA e UniFi. Create prima un backup, poiché migrazioni come quella di AprilAire non possono essere annullate. Per Z-Wave, aggiornate prima zwave-js-server oppure l'app Z-Wave JS. Sostituite nelle automazioni e nelle dashboard i pulsanti rimossi per Cleanup e aggiornamento del firmware di FRITZ!Box Tools e, dopo l'aggiornamento, controllate i condizionatori Midea per eventuali entità rimosse e verificate nel Marketplace che tutte le Custom Integrations siano caricate. Chi vuole restare alla versione 2026.11.x dovrebbe installare almeno la 2026.11.3, che contiene le correzioni per FRITZ!Box Tools, Midea e il Marketplace.

## Fonti

1.  [Home Assistant: 2026.12: Under cover](https://www.home-assistant.io/blog/2026/12/02/release-202612/): Post del blog di rilascio con Home Assistant Link, finestra di dialogo per le coperture, trigger dei pulsanti, dashboard Energia, integrazioni rimosse e modifiche non retrocompatibili.

2.  [Home Assistant: Full changelog for Home Assistant 2026.12](https://www.home-assistant.io/changelogs/core-2026.12): Changelog completo, comprese le voci relative a FRITZ!Box Tools, FRITZ!Box Call Monitor, Midea, Marketplace e HTTP.

3.  [GitHub: home-assistant/core Releases](https://github.com/home-assistant/core/releases): Release 2026.12.0 del 2 dicembre 2026 e 2026.11.3 del 23 novembre 2026 con elenco completo delle modifiche.

4.  [GitHub: home-assistant/core Release 2026.11.1](https://github.com/home-assistant/core/releases/tag/2026.11.1): Patch del 9 novembre 2026 con correzioni per Midea, Marketplace, ONVIF e MQTT.

5.  [GitHub: home-assistant/core Release 2026.11.2](https://github.com/home-assistant/core/releases/tag/2026.11.2): Patch del 16 novembre 2026 con aggiornamenti per FRITZ!Box, Midea e aioftp, nonché credenziali oscurate nei dati diagnostici.

6.  [Home Assistant: AVM FRITZ!Box Tools](https://www.home-assistant.io/integrations/fritz/): Documentazione dell'integrazione con entità Button e Update.

7.  [GitHub: Security Advisories home-assistant/core](https://github.com/home-assistant/core/security): Avvisi di sicurezza pubblicati, al 2 dicembre 2026 senza voci di novembre o dicembre 2026.

8.  [Home Assistant 2026.11.0: Marketplace anziché HACS e nuovi nomi delle entità](/blog/home-assistant-2026-11-0): Situazione precedente con Marketplace e modifiche ai Device Tracker FRITZ!Box.

9.  [Midea PortaSplit in Home Assistant: configurazione e dashboard](/blog/midea-portasplit-home-assistant): Installazione della Custom Integration Midea AC LAN.

10.  [Collegare digitalSTROM a Home Assistant](/blog/digitalstrom-home-assistant): Integrazione locale digitalSTROM e presenza tramite FRITZ!Box.
