---
title: "Home Assistant 2026.11.0: Marketplace al posto di HACS e nuovi nomi delle entità"
navTitle: "Home Assistant 2026.11.0"
description: "Home Assistant 2026.11.0 integra HACS come Marketplace, ricompone i nomi delle entità a partire dal dispositivo e dall’entità e introduce numerose modifiche non retrocompatibili. Prima dell’aggiornamento, verificate dashboard, template e rilevamento della presenza tramite FRITZ!Box."
date: "2026-11-05"
kategorie: "Home Assistant e IoT"
timeToRead: "6 min di lettura"
themen:
  - smart-home-iot
produkte:
  - "home-assistant"
protokolle:
  - "releases"
slug: "home-assistant-2026-11-0-marketplace-al-posto-di-hacs-e-nuovi-nomi-delle-entita"
translationId: article-6fe587829541b0ff
translationOf: home-assistant-2026-11-0
translationSourceHash: d07c8ff4aef287cb9685483d8e49b9d03dc0e61cb6ccbf0ef655e3243ef8284a
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:19:47.088Z
translationReview: automatic
url: https://rafaelpfister.ch/it/blog/home-assistant-2026-11-0-marketplace-al-posto-di-hacs-e-nuovi-nomi-delle-entita
---

# Home Assistant 2026.11.0: Marketplace al posto di HACS e nuovi nomi delle entità

Home Assistant 2026.11.0 è stato rilasciato il 4 novembre 2026 e segue la versione 2026.10.4. La release integra l’ex Home Assistant Community Store (HACS) come Marketplace direttamente in Home Assistant, modifica la formazione dei nomi delle entità e contiene una lunga lista di modifiche non retrocompatibili, tra cui cambiamenti ai Device Tracker di FRITZ!Box Tools e all’accesso tramite indirizzi non locali. Secondo il post del blog della release, vengono aggiunte 38 nuove integrazioni. Le note di rilascio non menzionano una correzione di sicurezza con CVE. La release è rivolta a tutti gli operatori di Home Assistant, in particolare alle installazioni con Custom Integrations da HACS, come quelle utilizzate negli articoli su [Midea PortaSplit](/blog/midea-portasplit-home-assistant) e [digitalSTROM](/blog/digitalstrom-home-assistant).

## Panoramica delle versioni

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| 2026.11.0 | 04.11.2026 | Release mensile | HACS diventa Marketplace, nuovi nomi delle entità, Device Tracker degli scanner di rete sempre associati a un dispositivo, controllo dell’autenticazione per indirizzi non locali, nessuna cartella `deps` , 38 nuove integrazioni |

## Marketplace: HACS entra a far parte di Home Assistant

Con la versione 2026.11, secondo il post del blog della release, HACS entra a far parte di Home Assistant e ora si chiama Marketplace. Gli amministratori lo trovano in Impostazioni > Marketplace e possono installarvi integrazioni, schede dashboard, temi e modelli; non è necessario un account GitHub. Dopo l’installazione di un’integrazione non è più necessario riavviare, mentre gli aggiornamenti continuano a richiedere un riavvio.

Home Assistant migra le installazioni HACS esistenti al primo avvio dopo l’aggiornamento. I progetti installati rimangono installati e continuano a ricevere aggiornamenti; vengono acquisiti anche i repository personalizzati e le entità di aggiornamento. Secondo il produttore, non è necessario alcun intervento. L’installer di HACS termina con Home Assistant 2026.11, un’installazione HACS separata non è più possibile con questa versione e il precedente HACS non riceverà nuove release. In futuro, segnalate gli errori nell’Issue Tracker di Home Assistant.

Al primo accesso, il Marketplace mostra un avviso secondo cui i progetti della community non sono testati, verificati né supportati dal progetto Home Assistant. È necessario confermare questo avviso prima di installare o aggiornare. I progetti esterni al catalogo possono essere aggiunti tramite “Add from link”; a questo scopo è necessario un collegamento a GitHub tramite Device Sign-in, che legge solo informazioni pubbliche.

Per Midea PortaSplit ciò riguarda la Custom Integration `Midea AC LAN` e la scheda `apexcharts-card`, se entrambe sono installate tramite HACS. In base alle informazioni sulla migrazione, rimangono installate e continuano a ricevere aggiornamenti. Il rischio della supply chain delle Custom Integrations, descritto dall’articolo sulla [messa in sicurezza di PortaSplit](/blog/midea-portasplit-home-assistant-absichern), resta presente anche con il Marketplace, come indica l’avviso sui rischi del produttore. Dopo l’aggiornamento, controllate in Impostazioni > Marketplace che siano presenti tutti i progetti e i repository personalizzati precedentemente installati tramite HACS.

## Nuovi nomi delle entità

A partire dalla versione 2026.11, i nomi delle entità sono composti dal nome dell’entità e dal suo contesto, di norma il nome del dispositivo. I nomi assegnati dall’utente vengono migrati secondo le stesse regole e il vecchio nome rimane come alias. Le schede, i badge e le righe senza un nome proprio mostrano ora il nome del dispositivo seguito dal nome dell’entità invece del Friendly Name. Secondo le note di rilascio, gli ID delle entità, le automazioni e gli script non sono interessati.

Per i template, il produttore raccomanda le funzioni `entity_name()`, `device_name()` e `area_name()`; l’attributo `friendly_name` sarà in seguito contrassegnato come obsoleto. Dopo l’aggiornamento, controllate le dashboard per eventuali etichette modificate e adattate i template che valutano `friendly_name`.

## FRITZ!Box Tools e Device Tracker

I tracker degli scanner di rete, tra cui sono espressamente citati FRITZ!Box Tools, UniFi Network, NETGEAR e Nmap Tracker, ora dispongono sempre di un dispositivo. Le entità tracker rinominate ricevono il nome del dispositivo all’inizio del proprio nome. I nuovi tracker di queste integrazioni vengono sempre creati disabilitati; finora erano attivi se un’altra integrazione conosceva già l’indirizzo MAC del dispositivo. I tracker esistenti mantengono il proprio stato, attivato o disattivato.

Per le automazioni di presenza tramite FRITZ!Box, come descritto nell’[articolo su digitalSTROM](/blog/digitalstrom-home-assistant) per l’uscita automatica, ciò significa che i tracker esistenti continuano a funzionare. Il tracker di uno smartphone aggiunto di recente deve invece essere prima attivato affinché fornisca uno stato nelle automazioni.

Il changelog elenca inoltre per FRITZ!Box Tools diverse correzioni, tra cui la creazione degli interruttori WLAN, l’esclusione dagli Device Tracker degli host FRITZ!Box senza indirizzo IP, un ciclo di ricaricamento per dispositivi senza dati sul traffico e un messaggio di errore più comprensibile in caso di credenziali non valide nella procedura di configurazione. L’integrazione FRITZ!Box Call Monitor segnala ora un errore di configurazione in caso di autorizzazioni mancanti.

## Midea e digitalSTROM

I miglioramenti a Midea nel post del blog della release riguardano l’integrazione ufficiale `Midea`, che fa parte di Core da Home Assistant 2026.8. La Custom Integration `Midea AC LAN` (dominio `midea_ac_lan`) è separata da essa. Sono nuove le funzioni di controllo e un sensore di avanzamento per lavatrici e asciugatrici, i sensori porta per frigoriferi, le entità per scaldacqua, un interruttore on/off per purificatori d’aria e un interruttore per il segnale acustico dei deumidificatori. Per i climatizzatori, il changelog cita un pulsante `reset_filter`, che consente di contrassegnare il filtro come pulito. L’integrazione ha raggiunto il livello di qualità Platinum. Secondo la pagina dell’integrazione, il controllo e le interrogazioni di stato avvengono localmente; il cloud è necessario solo per token e key dei dispositivi V3.

Il changelog di 2026.11.0 non contiene alcuna voce relativa a digitalSTROM. L’integrazione descritta nell’[articolo su digitalSTROM](/blog/digitalstrom-home-assistant) è una Custom Integration; se è integrata tramite HACS come repository personalizzato, si applica la migrazione descritta al Marketplace.

## Altre modifiche non retrocompatibili

L’elenco completo è disponibile nel post del blog della release. Per il funzionamento, sono particolarmente rilevanti questi punti:

- **Auth:** In caso di accesso tramite un indirizzo IP non locale, schema, host e porta nel browser devono corrispondere all’indirizzo visualizzato da Home Assistant, altrimenti l’accesso fallisce con “Invalid client id”. A causa di un errore, il controllo precedente accettava tali indirizzi non appena contenevano una porta. In questo caso, inserite il vostro Reverse Proxy tra i Trusted Proxies dell’integrazione HTTP oppure utilizzate un nome di dominio.
- **Dipendenze Python:** Home Assistant non installa più pacchetti nella cartella `deps` della directory di configurazione. Sono interessate solo le installazioni Core esterne a un ambiente virtuale; non le installazioni OS, Supervised e Container. Dopo l’aggiornamento è possibile eliminare la cartella `deps`.
- **SMTP:** Un allegato non leggibile ora causa un errore; in precedenza il messaggio veniva inviato senza allegato.
- **Telegram:** La vecchia piattaforma `notify` viene rimossa. Utilizzate le entità Notify del bot Telegram e l’azione `notify.send_message`.
- **Z-Wave:** Sono richiesti zwave-js-server 3.11.0 o successivo (schema 51), l’app Z-Wave JS dalla versione 1.9.0 oppure Z-Wave JS UI dalla versione v11.24.2.
- **Uptime Kuma:** Le versioni precedenti alla 2.0.0 non sono più supportate.
- **Philips Hue:** L’effetto luminoso `"None"` viene rimosso; al suo posto vale `"off"`.
- **Matter ed Electra Smart:** `climate.turn_on` riprende l’ultima modalità attiva. Per una modalità specifica, utilizzate `climate.set_hvac_mode`.
- **Intervallo di polling:** Per Hayward Omnilogic, Hive, Keenetic NDMS2, Kraken, Plaato e Risco, un intervallo personalizzato viene ignorato e viene usato quello predefinito. Control4 esegue sempre il polling ogni 5 secondi; per un intervallo diverso, disabilitate il polling e richiamate `homeassistant.update_entity` da un’automazione.

L’integrazione Flipr è stata rimossa perché l’azienda che la gestiva è stata liquidata.

## Nuove funzioni

Oltre al Marketplace, il post del blog della release cita, tra le altre cose, l’esclusione di singole entità, dispositivi, aree, piani o etichette da un target, la copia e l’incolla di sezioni della dashboard, una scheda data e una scheda Alert con editor visivo. La dashboard Energia può derivare un sensore di energia da un sensore di potenza. Per la risoluzione dei problemi sono disponibili un filtro “Triggered by” nell’attività, log in tempo reale per ogni integrazione e l’eliminazione delle statistiche in un intervallo di tempo. Backup e contenuti multimediali possono essere salvati su supporti di archiviazione locali. Sono ora supportate le telecamere Matter 1.5 con WebRTC, nonché LoRaWAN (ChirpStack, The Things Network, SenseCAP) e Zigbee Green Power.

Nella scheda Alert, l’opzione `color` ora si chiama `alert_color`; devono adattarsi solo le dashboard create manualmente in YAML. La nuova integrazione Debug console esegue codice Python all’interno di Home Assistant, dispone di accesso completo e deve pertanto essere attivata in `configuration.yaml`; può essere utilizzata solo dagli amministratori.

## Procedura consigliata

La versione di destinazione è la 2026.11.0. Prima dell’aggiornamento, leggete nel post del blog della release le modifiche non retrocompatibili relative alle integrazioni utilizzate. Dopo l’aggiornamento, verificate nel Marketplace che tutti i precedenti progetti HACS siano stati migrati, controllate dashboard e template per i nuovi nomi delle entità e, se necessario, attivate i Device Tracker appena creati. In caso di accesso tramite Reverse Proxy, testate l’accesso. Al 5 novembre 2026, gli avvisi di sicurezza nel repository GitHub di Home Assistant Core non contengono alcuna voce associata alla versione 2026.11.0; il post del blog della release non contiene informazioni su Known Issues.

## Fonti

1.  [Home Assistant: 2026.11: A lot in store!](https://www.home-assistant.io/blog/2026/11/04/release-202611/): Post del blog della release con Marketplace, nomi delle entità, nuove integrazioni e modifiche non retrocompatibili.

2.  [Home Assistant: Full changelog for Home Assistant 2026.11](https://www.home-assistant.io/changelogs/core-2026.11): Changelog completo, incluse le voci relative a FRITZ!Box Tools, FRITZ!Box Call Monitor e Midea.

3.  [GitHub: home-assistant/core Release 2026.11.0](https://github.com/home-assistant/core/releases/tag/2026.11.0): Tag della release pubblicato il 4 novembre 2026.

4.  [Home Assistant: Midea](https://www.home-assistant.io/integrations/midea/): Documentazione dell’integrazione ufficiale Midea, introdotta nella versione 2026.8, con controllo locale.

5.  [GitHub: Security Advisories home-assistant/core](https://github.com/home-assistant/core/security): Avvisi di sicurezza pubblicati, al 5 novembre 2026 senza una voce relativa alla versione 2026.11.0.

6.  [Midea PortaSplit in Home Assistant: Einrichtung und Dashboard](/blog/midea-portasplit-home-assistant): Installazione di Midea AC LAN e apexcharts-card tramite HACS.

7.  [Midea PortaSplit in Home Assistant absichern](/blog/midea-portasplit-home-assistant-absichern): Rischio della supply chain delle Custom Integrations.

8.  [digitalSTROM mit Home Assistant verbinden](/blog/digitalstrom-home-assistant): Integrazione digitalSTROM locale e presenza tramite FRITZ!Box.
