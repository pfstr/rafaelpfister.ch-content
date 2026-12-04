---
title: "Home Assistant 2026.11.1 till 2026.12.0: Home Assistant Link, ny styrning av överdrag och FRITZ!Box-korrigeringar"
navTitle: "Home Assistant 2026.12.0"
description: "Home Assistant 2026.12.0 byter namn på Home Assistant Cloud till Home Assistant Link, ger en ny dialog för överdrag, utökade knapptriggers och många bakåtinkompatibla ändringar. Patchversionerna 2026.11.1 till 2026.11.3 innehåller korrigeringar för FRITZ!Box Tools, Midea och Marketplace. Kontrollera ändringarna för Covers, Z-Wave, Matter och FRITZ!Box-knapparna före uppdateringen."
date: "2026-12-02"
kategorie: "Home Assistant och IoT"
timeToRead: "7 min. lästid"
themen:
  - smart-home-iot
produkte:
  - "home-assistant"
protokolle:
  - "releases"
slug: "home-assistant-2026-11-1-till-2026-12-0-home-assistant-link-ny-styrning-av-overdrag-och-fritz"
translationId: article-8132b25b4b6da3f7
translationOf: home-assistant-2026-12-0
url: https://rafaelpfister.ch/sv/blog/home-assistant-2026-11-1-till-2026-12-0-home-assistant-link-ny-styrning-av-overdrag-och-fritz
translationSourceHash: 575a14efe083d7d4bcf87c38145f13d5e6da5105d274d9b7bd959ef6082157a9
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:20:43.232Z
translationReview: automatic
---

# Home Assistant 2026.11.1 till 2026.12.0: Home Assistant Link, ny styrning av överdrag och FRITZ!Box-korrigeringar

Sedan Home Assistant 2026.11.0 har patchversionerna 2026.11.1 (9 november 2026), 2026.11.2 (16 november 2026) och 2026.11.3 (23 november 2026) samt månadsutgåvan 2026.12.0 den 2 december 2026 släppts. Patchversionerna innehåller korrigeringar för integrationer, däribland FRITZ!Box Tools, Midea och Marketplace som introducerades med 2026.11, samt flera ändringar som håller autentiseringsuppgifter borta från loggar och diagnostikdata. 2026.12.0 byter namn på Home Assistant Cloud till Home Assistant Link, introducerar en ny dialog för Covers, ytterligare knapptriggers och 15 nya integrationer samt tar bort integrationerna Crownstone och Fitbit. Release Notes nämner ingen säkerhetskorrigering med CVE. Uppdateringen riktar sig till alla som driver Home Assistant; den som använder Covers, Z-Wave, Matter, ZHA eller knapparna i FRITZ!Box Tools i automationer bör läsa de bakåtinkompatibla ändringarna i förväg. Föregående status beskrivs i artikeln om [Home Assistant 2026.11.0](/blog/home-assistant-2026-11-0).

## Versionerna i översikt

| Version | Datum | Typ | Huvudpunkter |
|---|---|---|---|
| 2026.11.1 | 09.11.2026 | Patchversion | Midea stänger enhetsanslutningar vid stopp, Marketplace-korrigeringar, slumpmässigt webhook-ID för ONVIF-händelser, validering av MQTT-payload-kodning |
| 2026.11.2 | 16.11.2026 | Patchversion | Identifiering av FRITZ!OS-version och diagnostik för äldre FRITZ!Repeater, midea-local 15.2.0, aioftp 0.28.3 (säkerhet), lösenord och konfigurationsvärden visas inte längre i loggar och diagnostikdata |
| 2026.11.3 | 23.11.2026 | Patchversion | Fem korrigeringar för FRITZ!Box Tools, Midea tar bort AC-entiteter som inte stöds, Marketplace-korrigeringar, inga huvudvärden från RESTful Command i loggen längre |
| 2026.12.0 | 02.12.2026 | Månadsutgåva | Home Assistant Link, ny Cover-dialog, knapptriggers för flera tryckningar och hållning, energiöversikt med batteriflöden, 15 nya integrationer, Crownstone och Fitbit borttagna |

## Patchversioner 2026.11.1 till 2026.11.3

De tre patchversionerna innehåller inga nya funktioner, utan korrigeringar och beroendeuppdateringar för enskilda integrationer. För driften är framför allt ändringarna som rör känsliga data relevanta:

- **2026.11.1:** ONVIF använder ett slumpmässigt webhook-ID för händelser, MQTT validerar payload-kodningen och hanterar en okänd kodning vid mottagning.
- **2026.11.2:** Lösenordet för Solar-Log och kontoidentifieringar från Alexa Devices maskeras i diagnostikdata, `empty_config_schema` loggar inte längre konfigurationsvärden, och beroendet aioftp för integrationen Yi uppgraderas till 0.28.3 med noteringen ”(security)”. `input_text.set_value` avvisar värden som inte matchar det definierade mönstret.
- **2026.11.3:** RESTful Command skriver inte längre huvudvärden till loggen, go2rtc lägger inte till strömmar med autentiseringsuppgifter i URL:en igen, och autentiseringsuppgifterna för Switcher maskeras i diagnostikdata. Vid inloggning accepterar Home Assistant stora response headers vid hämtning av IndieAuth-`client_id`.

Release Notes anger inget CVE- eller advisory-nummer för någon av dessa punkter. Om du har delat diagnostikdata eller loggar från äldre versioner bör du kontrollera om de innehöll lösenord eller API-huvuden.

Marketplace fick korrigeringar i 2026.11.1 och 2026.11.3: anslutningsfel vid rate limiting loggas utan traceback, README laddas om efter installation eller avinstallation, det upplösta innehållet bevaras när installationen från katalogen använder en annan väg, och gzip-filen för ett dashboard-kort får samma filbehörigheter som själva kortet.

## FRITZ!Box Tools

2026.11.2 korrigerar identifieringen av FRITZ!OS-versionen och diagnostiken för äldre FRITZ!Repeater. 2026.11.3 innehåller fem ytterligare korrigeringar: tillgängligheten för profilbrytarna visas korrekt, integrationen anropar FRITZ!Box API mer sällan, den saknade SSL-inställningen läggs till i äldre konfigurationsposter, migreringen av brytarna ger inte längre dubbla Unique ID:n, och dialogen för ny inloggning hänvisar till dokumentationen om autentiseringsuppgifter.

Enligt changelogen tar 2026.12.0 bort de som föråldrade markerade knapparna för Cleanup och firmwareuppdatering från FRITZ!Box Tools. Enligt integrationsdokumentationen visas firmwarestatusen av en update-entitet. Kontrollera före uppdateringen om automationer, skript eller dashboards använder någon av dessa båda knappar. Changelogen nämner dessutom Link-sensorer för anslutna enheter, Release Notes i update-entiteten, en korrigering för rensning av föråldrade enheter, bevarande av registrerade sensorer under omstart av FRITZ!Box samt en workaround för misslyckade förfrågningar till gäst-Wi-Fi. FRITZ!Box Call Monitor får ett Reconfigure-flöde som gör att konfigurationen kan ändras i efterhand.

För närvarodetektering via FRITZ!Box, såsom den beskrivs i [digitalSTROM-artikeln](/blog/digitalstrom-home-assistant), nämner Release Notes ingen ytterligare beteendeförändring för Device Trackers. Det som står i föregående artikel om nyligen skapade trackers gäller fortfarande: de skapas inaktiverade och måste aktiveras före användning.

## Midea och digitalSTROM

Den officiella integrationen `Midea` stänger från och med 2026.11.1 enhetsanslutningarna när Home Assistant stoppas och hoppar över en dubbel enhetshämtning efter kontroll av nyckeln. 2026.11.2 uppgraderar biblioteket midea-local till 15.2.0 och lägger till översättningar för lägena för luftfuktare. 2026.11.3 uppdaterar midea-local till 15.2.1 och tar bort entiteter för funktioner som enheten inte stöder från luftkonditioneringsenheter. Kontrollera efter uppdateringen om dashboards eller automationer hänvisar till en sådan nu borttagen entitet. I 2026.12.0 tillkommer entiteter för mikrovågsugnar och en Anion-brytare för luftavfuktare av typen A1.

Custom Integration `Midea AC LAN`, som används i artiklarna om [Midea PortaSplit](/blog/midea-portasplit-home-assistant), är skild från dessa ändringar. Marketplace-korrigeringarna är relevanta för den om den installeras via Marketplace; 2026.12.0 läser bland annat äldre `hacs.json`-värden för detta och behandlar en saknad HACS-version som ej angiven.

Varken patchversionerna eller changelogen för 2026.12.0 innehåller någon post om digitalSTROM.

## Home Assistant Link och nya funktioner i 2026.12.0

Home Assistant Cloud heter från och med 2026.12 Home Assistant Link. Enligt Release-blogginlägget är tjänsten densamma och inget behöver göras; integrationen använder fortsatt domänen `cloud`, YAML-konfiguration, automationer och skript fortsätter att fungera. Cloud Backups heter nu Off-site Backups. Changelogen anger dessutom möjligheten att kräva klientcertifikat för fjärranslutningen via Link, och Home Assistant registrerar nu när en Long-lived Access Token senast användes.

Den nya Cover-dialogen visar en visualisering av Cover som gör det möjligt att ställa in positionen; Covers med Tilt får en växlare mellan position och Tilt samt favoritpositioner. Triggern ”Button pressed” omfattar nu fysiska fjärrkontroller och väggbrytare med dubbla, tredubbla och fyrdubbla tryckningar. Nya är triggerarna ”Button held” och ”Button hold ended” samt villkoret ”Button is being held”. Enligt Release-blogginlägget stöds dessa fullt ut av ZHA och ISY/IoX.

I energiöversikten kan batterier separat rapportera flöden för nät, sol, hus och inmatning, batterikapaciteten kan hämtas från en sensor och eldiagrammet visar nettokostnaderna. För felsökning finns en dialog med startdetaljer, menyalternativet Health per integration och ett kort för databasen på lagringssidan för alla installationstyper. MCP-servern i Home Assistant tillhandahåller en verktygsuppsättning med namnet ”Home Assistant”, som endast är tillgänglig för administratörer och kan begränsas till läsåtkomst. Nästa generation av röststyrning finns som förhandsversion under Labs.

## Bakåtinkompatibla ändringar i 2026.12.0

Den fullständiga listan med 38 poster finns i Release-blogginlägget. För driften är framför allt följande punkter relevanta:

- **Covers med Tilt:** För BleBox, Lutron Caséta och Qbus öppnar Tilt-växlaren lameller som är stängda vid 100. Använd åtgärden Close tilt för att stänga vid 0. I Overkiz sätter öppning av Tilt för en bioklimatisk pergola från Somfy värdet till 60; för den tidigare positionen ska Tilt-positionen sättas till 100. Somfy-RTS-persienner som endast stöder Tilt förlorar Open, Close och Stop.
- **Z-Wave:** Device Classes för Shutters ändras, och fönstertriggers omfattar dem inte längre. Använd Cover-triggers. zwave-js-server 3.12.0 eller senare krävs, liksom Z-Wave JS App från 1.11.0 respektive Z-Wave JS UI från v11.26.2.
- **Matter, ZHA och HomeKit Device:** Enheter med flera utgångar får en Child Device per utgång, och de visade namnen ändras. I Matter ändras dessutom Device Classes för Covers. Kontrollera grupperingar, templates och automationer.
- **UniFi Network:** Port- och Outlet-entiteter tilldelas Child Devices, vilket påverkar `device_entities()` och `device_id()` i templates. Entity-ID:n behålls.
- **Supervisor:** Websocket-kommandot `supervisor/api` kräver administratörsrättigheter. Ingress-förfrågningar innehåller headern `X-Forwarded-Prefix`; `X-Ingress-Path` är föråldrad och tas bort i 2027.12. Appar bör endast utvärdera en av de båda headerna, annars tillämpas sökvägen dubbelt.
- **Recorder och SQL:** Databasnamn i URL:er URL-avkodas. Ett bokstavligt `%` skriver du som `%25`.
- **SmartThings:** Nya konfigurationer kan inte längre använda inloggning via Home Assistant Cloud och behöver en Personal Access Token med aktiv API-plan.
- **System Bridge:** Åtgärderna för Power, Open, Keypress och Text kräver administratörsrättigheter, och fel gör att åtgärden misslyckas.
- **AprilAire:** MAC-adresser migreras vid första starten. Migreringen kan inte återställas; efter en nedgradering misslyckas konfigurationen med ”Invalid MAC address”.
- **Fitbit och Crownstone:** Båda integrationerna har tagits bort. Fitbit-användare konfigurerar Google Health och tar sedan bort Fitbit-posterna; någon automatisk migrering finns inte.
- **Custom Integrations:** Data Entry Flows med enkla strängar som Step-typ utlöser ett `TypeError`. Berörda integrationer måste använda `FlowResultType` eller Flow Helpers.

## Kända problem

Den föregående artikeln angav inga öppna Known Issues. Inte heller Release Notes för 2026.11.1 till 2026.12.0 nämner några Known Issues. Security Advisories i GitHub-repositoryt för Home Assistant Core innehåller den 2 december 2026 ingen post som publicerades i november eller december 2026.

## Rekommenderat tillvägagångssätt

Uppdatera till 2026.12.0. Läs de bakåtinkompatibla ändringarna i Release-blogginlägget för de integrationer du använder före uppdateringen, särskilt för Covers, Z-Wave, Matter, ZHA och UniFi. Skapa först en backup, eftersom migreringar som den för AprilAire inte kan återställas. För Z-Wave uppdaterar du först zwave-js-server respektive Z-Wave JS App. Ersätt de borttagna knapparna för Cleanup och firmwareuppdatering i FRITZ!Box Tools i automationer och dashboards, och kontrollera efter uppdateringen Midea-luftkonditioneringsenheterna för borttagna entiteter samt i Marketplace om alla Custom Integrations har laddats. Den som vill stanna på 2026.11.x bör minst installera 2026.11.3, som innehåller korrigeringarna för FRITZ!Box Tools, Midea och Marketplace.

## Källor

1.  [Home Assistant: 2026.12: Under cover](https://www.home-assistant.io/blog/2026/12/02/release-202612/): Release-blogginlägg med Home Assistant Link, Cover-dialog, knapptriggers, energiöversikt, borttagna integrationer och de bakåtinkompatibla ändringarna.

2.  [Home Assistant: Full changelog for Home Assistant 2026.12](https://www.home-assistant.io/changelogs/core-2026.12): Fullständig changelog, inklusive posterna om FRITZ!Box Tools, FRITZ!Box Call Monitor, Midea, Marketplace och HTTP.

3.  [GitHub: home-assistant/core Releases](https://github.com/home-assistant/core/releases): Release 2026.12.0 från 2 december 2026 och 2026.11.3 från 23 november 2026 med fullständig ändringslista.

4.  [GitHub: home-assistant/core Release 2026.11.1](https://github.com/home-assistant/core/releases/tag/2026.11.1): Patchversion från 9 november 2026 med korrigeringar för Midea, Marketplace, ONVIF och MQTT.

5.  [GitHub: home-assistant/core Release 2026.11.2](https://github.com/home-assistant/core/releases/tag/2026.11.2): Patchversion från 16 november 2026 med uppdateringar för FRITZ!Box, Midea och aioftp samt maskerade autentiseringsuppgifter i diagnostikdata.

6.  [Home Assistant: AVM FRITZ!Box Tools](https://www.home-assistant.io/integrations/fritz/): Integrationsdokumentation med knapp- och update-entiteter.

7.  [GitHub: Security Advisories home-assistant/core](https://github.com/home-assistant/core/security): Publicerade säkerhetsmeddelanden, status 2 december 2026 utan post från november eller december 2026.

8.  [Home Assistant 2026.11.0: Marketplace i stället för HACS och nya entitetsnamn](/blog/home-assistant-2026-11-0): Föregående status med Marketplace och ändringar för FRITZ!Box Device Trackers.

9.  [Midea PortaSplit i Home Assistant: Konfiguration och dashboard](/blog/midea-portasplit-home-assistant): Installation av Custom Integration Midea AC LAN.

10.  [Anslut digitalSTROM till Home Assistant](/blog/digitalstrom-home-assistant): Lokal digitalSTROM-integration och närvaro via FRITZ!Box.
