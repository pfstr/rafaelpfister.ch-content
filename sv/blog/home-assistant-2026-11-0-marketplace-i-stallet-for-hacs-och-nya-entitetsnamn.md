---
title: "Home Assistant 2026.11.0: Marketplace i stället för HACS och nya entitetsnamn"
navTitle: "Home Assistant 2026.11.0"
description: "Home Assistant 2026.11.0 tar över HACS som en integrerad Marketplace, sätter ihop entitetsnamn på nytt av enhet och entitet och medför många bakåtinkompatibla ändringar. Kontrollera dashboards, mallar och närvarodetektering via FRITZ!Box före uppdateringen."
date: "2026-11-05"
kategorie: "Home Assistant och IoT"
timeToRead: "6 min läsning"
themen:
  - smart-home-iot
produkte:
  - "home-assistant"
protokolle:
  - "releases"
slug: "home-assistant-2026-11-0-marketplace-i-stallet-for-hacs-och-nya-entitetsnamn"
translationId: article-6fe587829541b0ff
translationOf: home-assistant-2026-11-0
translationSourceHash: d07c8ff4aef287cb9685483d8e49b9d03dc0e61cb6ccbf0ef655e3243ef8284a
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:20:38.228Z
translationReview: required
url: https://rafaelpfister.ch/sv/blog/home-assistant-2026-11-0-marketplace-i-stallet-for-hacs-och-nya-entitetsnamn
---

# Home Assistant 2026.11.0: Marketplace i stället för HACS och nya entitetsnamn

Home Assistant 2026.11.0 släpptes den 4 november 2026 och följer på 2026.10.4. Versionen integrerar den tidigare Home Assistant Community Store (HACS) som Marketplace direkt i Home Assistant, ändrar hur entitetsnamn skapas och innehåller en lång lista med bakåtinkompatibla ändringar, bland annat ändringar av Device Trackers från FRITZ!Box Tools och inloggning via icke-lokala adresser. Enligt releaseblogginlägget tillkommer 38 nya integrationer. Release Notes nämner ingen säkerhetsfix med CVE. Versionen riktar sig till alla som driver Home Assistant, särskilt installationer med Custom Integrations från HACS, såsom de som används i artiklarna om [Midea PortaSplit](/blog/midea-portasplit-home-assistant) och [digitalSTROM](/blog/digitalstrom-home-assistant).

## Versionerna i översikt

| Version | Datum | Typ | Huvudpunkter |
|---|---|---|---|
| 2026.11.0 | 04.11.2026 | Månadsversion | HACS blir Marketplace, nya entitetsnamn, Device Trackers från nätverksskannrar har alltid en enhet, autentiseringskontroll vid icke-lokala adresser, ingen `deps`-mapp längre, 38 nya integrationer |

## Marketplace: HACS blir en del av Home Assistant

Med 2026.11 blir HACS, enligt releaseblogginlägget, en del av Home Assistant och heter nu Marketplace. Administratörer hittar den under Inställningar > Marketplace och installerar där integrationer, dashboard-kort, teman och mallar; något GitHub-konto behövs inte. Efter installation av en integration krävs ingen omstart, men uppdateringar kräver fortfarande en omstart.

Home Assistant migrerar befintliga HACS-installationer vid första uppstarten efter uppdateringen. Installerade projekt förblir installerade och fortsätter att få uppdateringar, Custom Repositories och uppdateringsentiteter förs över. Enligt tillverkaren krävs ingen åtgärd. HACS-installationsprogrammet upphör med Home Assistant 2026.11, en separat HACS-installation är inte längre möjlig i denna version och den tidigare HACS får inga nya releaser. Rapportera hädanefter fel i Home Assistants issue tracker.

Vid första öppningen visar Marketplace ett meddelande om att communityprojekt varken testas, granskas eller stöds av Home Assistant-projektet. Du måste bekräfta meddelandet innan du installerar eller uppdaterar. Projekt utanför katalogen kan läggas till via ”Add from link”; detta kräver en GitHub-anslutning via Device Sign-in som endast läser offentlig information.

För Midea PortaSplit gäller detta Custom Integration `Midea AC LAN` och kortet `apexcharts-card`, om båda installerats via HACS. Enligt uppgifterna om migreringen förblir de installerade och fortsätter att få uppdateringar. Supply-chain-risken med Custom Integrations som artikeln om [att säkra PortaSplit](/blog/midea-portasplit-home-assistant-absichern) beskriver kvarstår med Marketplace, vilket tillverkarens riskmeddelande visar. Kontrollera efter uppdateringen under Inställningar > Marketplace att alla projekt och Custom Repositories som tidigare installerats via HACS finns kvar.

## Nya entitetsnamn

Från och med 2026.11 består entitetsnamn av entitetens namn och dess kontext, vanligen enhetsnamnet. Namn som du själv har angett migreras enligt samma regler, och det gamla namnet behålls som alias. Kort, badges och rader utan eget namn visar nu enhetsnamnet följt av entitetsnamnet i stället för Friendly Name. Entity IDs, automationer och skript påverkas enligt Release Notes inte.

För mallar rekommenderar tillverkaren funktionerna `entity_name()`, `device_name()` och `area_name()`; attributet `friendly_name` ska senare markeras som föråldrat. Kontrollera efter uppdateringen dina dashboards för ändrade etiketter och anpassa mallar som utvärderar `friendly_name`.

## FRITZ!Box Tools och Device Trackers

Trackers från nätverksskannrar, där bland annat FRITZ!Box Tools, UniFi Network, NETGEAR och Nmap Tracker uttryckligen nämns, har nu alltid en enhet. Tracker-entiteter som bytt namn får enhetsnamnet i början av sitt namn. Nya trackers från dessa integrationer skapas alltid inaktiverade; tidigare var de aktiva om en annan integration redan kände till enhetens MAC-adress. Befintliga trackers behåller sitt tillstånd, aktiverat eller inaktiverat.

För närvaroautomationer via FRITZ!Box, såsom det automatiska lämnandet som beskrivs i [digitalSTROM-artikeln](/blog/digitalstrom-home-assistant), innebär det: Befintliga trackers fortsätter att fungera. Trackern för en ny tillagd smartphone måste du däremot först aktivera innan den levererar ett tillstånd i automationer.

Changeloggen listar dessutom flera fixar för FRITZ!Box Tools, bland annat för skapandet av WLAN-brytarna, filtrering av FRITZ!Box-värdar utan IP-adress från Device Trackers, en omladdningsslinga för enheter utan trafikdata och ett tydligare felmeddelande vid ogiltig inloggning i konfigurationsdialogen. Integrationen FRITZ!Box Call Monitor rapporterar nu ett konfigurationsfel vid saknade behörigheter.

## Midea och digitalSTROM

Förbättringarna för Midea i releaseblogginlägget gäller den officiella integrationen `Midea`, som ingår i Core sedan Home Assistant 2026.8. Custom Integration `Midea AC LAN` (domän `midea_ac_lan`) är separat från denna. Nytt är kontroller och en förloppssensor för tvättmaskiner och torktumlare, dörrsensorer för kylskåp, entiteter för varmvattenberedare, en på/av-brytare för luftrenare och en brytare för ljudsignalen på avfuktare. För luftkonditioneringsenheter nämner changeloggen en knapp `reset_filter`, som kan användas för att markera filtret som rengjort. Integrationen har uppnått kvalitetsnivån Platinum. Enligt integrationssidan fungerar styrning och statusfrågor lokalt; molnet krävs endast för token och nyckel för V3-enheter.

Changeloggen för 2026.11.0 innehåller ingen post om digitalSTROM. Integrationen som beskrivs i [digitalSTROM-artikeln](/blog/digitalstrom-home-assistant) är en Custom Integration; om den har lagts till via HACS som Custom Repository gäller den beskrivna överföringen till Marketplace för den.

## Fler bakåtinkompatibla ändringar

Den fullständiga listan finns i releaseblogginlägget. För drift är särskilt följande punkter relevanta:

- **Auth:** Vid åtkomst via en icke-lokal IP-adress måste schema, värd och port i webbläsaren överensstämma med adressen som Home Assistant ser, annars misslyckas inloggningen med ”Invalid client id”. Den tidigare kontrollen accepterade sådana adresser på grund av ett fel så snart de innehöll en port. Ange i detta fall din Reverse Proxy under Trusted Proxies för HTTP-integrationen eller använd ett domännamn.
- **Python-beroenden:** Home Assistant installerar inte längre paket i mappen `deps` i konfigurationskatalogen. Endast Core-installationer utanför en virtuell miljö påverkas; OS-, Supervised- och Container-installationer påverkas inte. Efter uppdateringen kan mappen `deps` raderas.
- **SMTP:** En oläsbar bilaga leder nu till ett fel; tidigare skickades meddelandet utan bilaga.
- **Telegram:** Den gamla plattformen `notify` tas bort. Använd Telegram-bottens Notify-entiteter och åtgärden `notify.send_message`.
- **Z-Wave:** zwave-js-server 3.11.0 eller senare krävs (schema 51), liksom Z-Wave JS App från 1.9.0 eller Z-Wave JS UI från v11.24.2.
- **Uptime Kuma:** Versioner före 2.0.0 stöds inte längre.
- **Philips Hue:** Ljuseffekten `"None"` tas bort; använd i stället `"off"`.
- **Matter och Electra Smart:** `climate.turn_on` fortsätter med det senast aktiva läget. Använd `climate.set_hvac_mode` för ett specifikt läge.
- **Pollingintervall:** För Hayward Omnilogic, Hive, Keenetic NDMS2, Kraken, Plaato och Risco ignoreras ett eget intervall och standardintervallet används. Control4 frågar alltid av var femte sekund; för ett annat intervall inaktiverar du polling och anropar `homeassistant.update_entity` från en automation.

Integrationen Flipr har tagits bort eftersom företaget bakom den har likviderats.

## Nya funktioner

Utöver Marketplace nämner releaseblogginlägget bland annat möjligheten att exkludera enskilda entiteter, enheter, områden, våningar eller etiketter från ett mål, kopiering och inklistring av dashboard-avsnitt, ett datumkort och ett alert-kort med visuell redigerare. Energi-dashboarden kan härleda en energisensor från en effektsensor. För felsökning finns ett filter ”Triggered by” i aktivitet, live-loggar per integration och radering av statistik inom en tidsperiod. Säkerhetskopior och media kan lagras på lokala datalagringsenheter. Matter 1.5-kameror med WebRTC samt LoRaWAN (ChirpStack, The Things Network, SenseCAP) och Zigbee Green Power stöds nu.

För alert-kortet heter alternativet `color` nu `alert_color`; du behöver bara anpassa dashboards som du själv har skapat i YAML. Den nya integrationen Debug console kör Python-kod inom Home Assistant, har fullständig åtkomst och måste därför aktiveras i `configuration.yaml`; endast administratörer kan använda den.

## Rekommenderat tillvägagångssätt

Målversionen är 2026.11.0. Läs igenom de bakåtinkompatibla ändringarna i releaseblogginlägget för de integrationer du använder före uppdateringen. Kontrollera efter uppdateringen i Marketplace att alla tidigare HACS-projekt har överförts, granska dashboards och mallar med avseende på de nya entitetsnamnen och aktivera vid behov nyupplagda Device Trackers. Testa inloggningen vid åtkomst via en Reverse Proxy. Säkerhetsmeddelandena i GitHub-repositoriet för Home Assistant Core innehåller per den 5 november 2026 ingen post kopplad till 2026.11.0; releaseblogginlägget innehåller inga uppgifter om Known Issues.

## Källor

1.  [Home Assistant: 2026.11: A lot in store!](https://www.home-assistant.io/blog/2026/11/04/release-202611/): Releaseblogginlägg med Marketplace, entitetsnamn, nya integrationer och de bakåtinkompatibla ändringarna.

2.  [Home Assistant: Full changelog for Home Assistant 2026.11](https://www.home-assistant.io/changelogs/core-2026.11): Fullständig changelog, inklusive posterna om FRITZ!Box Tools, FRITZ!Box Call Monitor och Midea.

3.  [GitHub: home-assistant/core Release 2026.11.0](https://github.com/home-assistant/core/releases/tag/2026.11.0): Release-taggen med publicering den 4 november 2026.

4.  [Home Assistant: Midea](https://www.home-assistant.io/integrations/midea/): Dokumentation av den officiella Midea-integrationen, införd i 2026.8, lokal styrning.

5.  [GitHub: Security Advisories home-assistant/core](https://github.com/home-assistant/core/security): Publicerade säkerhetsmeddelanden, per den 5 november 2026 utan post om 2026.11.0.

6.  [Midea PortaSplit i Home Assistant: konfiguration och dashboard](/blog/midea-portasplit-home-assistant): Installation av Midea AC LAN och apexcharts-card via HACS.

7.  [Säkra Midea PortaSplit i Home Assistant](/blog/midea-portasplit-home-assistant-absichern): Supply-chain-risk med Custom Integrations.

8.  [Anslut digitalSTROM till Home Assistant](/blog/digitalstrom-home-assistant): Lokal digitalSTROM-integration och närvaro via FRITZ!Box.
