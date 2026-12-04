---
title: "Home Assistant 2026.11.1 til 2026.12.0: Home Assistant Link, ny Cover-styring og FRITZ!Box-rettinger"
navTitle: "Home Assistant 2026.12.0"
description: "Home Assistant 2026.12.0 gir Home Assistant Cloud navnet Home Assistant Link, kommer med en ny Cover-dialog, utvidede Button-triggere og en rekke Backward-incompatible changes. Patch-utgivelsene 2026.11.1 til 2026.11.3 inneholder rettinger for FRITZ!Box Tools, Midea og Marketplace. Kontroller endringene for Covers, Z-Wave, Matter og FRITZ!Box-Buttons før oppdateringen."
date: "2026-12-02"
kategorie: "Home Assistant og IoT"
timeToRead: "7 min. lesetid"
themen:
  - smart-home-iot
produkte:
  - "home-assistant"
protokolle:
  - "releases"
slug: "home-assistant-2026-11-1-til-2026-12-0-home-assistant-link-ny-cover-styring-og-fritz-box"
translationId: article-8132b25b4b6da3f7
translationOf: home-assistant-2026-12-0
url: https://rafaelpfister.ch/no/blog/home-assistant-2026-11-1-til-2026-12-0-home-assistant-link-ny-cover-styring-og-fritz-box
translationSourceHash: 575a14efe083d7d4bcf87c38145f13d5e6da5105d274d9b7bd959ef6082157a9
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:21:16.711Z
translationReview: automatic
---

# Home Assistant 2026.11.1 til 2026.12.0: Home Assistant Link, ny Cover-styring og FRITZ!Box-rettinger

Siden Home Assistant 2026.11.0 har patch-utgivelsene 2026.11.1 (9. november 2026), 2026.11.2 (16. november 2026) og 2026.11.3 (23. november 2026) blitt utgitt, samt månedsutgivelsen 2026.12.0 2. desember 2026. Patch-utgivelsene inneholder rettinger for integrasjoner, blant annet FRITZ!Box Tools, Midea og Marketplace, som ble introdusert med 2026.11, samt flere endringer som holder påloggingsopplysninger unna logger og diagnosedata. 2026.12.0 gir Home Assistant Cloud navnet Home Assistant Link, introduserer en ny dialog for Covers, ekstra Button-triggere og 15 nye integrasjoner, og fjerner integrasjonene Crownstone og Fitbit. Release Notes nevner ingen sikkerhetsretting med CVE. Oppdateringen er relevant for alle som drifter Home Assistant. De som bruker Covers, Z-Wave, Matter, ZHA eller Buttons fra FRITZ!Box Tools i automasjoner, bør lese Backward-incompatible changes på forhånd. Forrige status er beskrevet i artikkelen om [Home Assistant 2026.11.0](/blog/home-assistant-2026-11-0).

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| 2026.11.1 | 09.11.2026 | Patch-utgivelse | Midea lukker enhetstilkoblinger ved stopp, Marketplace-rettinger, tilfeldig Webhook-ID for ONVIF-hendelser, validering av MQTT-payload-koding |
| 2026.11.2 | 16.11.2026 | Patch-utgivelse | FRITZ!OS-versjonsgjenkjenning og diagnostikk for eldre FRITZ!Repeater, midea-local 15.2.0, aioftp 0.28.3 (security), passord og konfigurasjonsverdier ikke lenger i logger og diagnosedata |
| 2026.11.3 | 23.11.2026 | Patch-utgivelse | Fem FRITZ!Box Tools-rettinger, Midea fjerner AC-entiteter som ikke støttes, Marketplace-rettinger, ingen headerverdier fra RESTful Command i loggen lenger |
| 2026.12.0 | 02.12.2026 | Månedsutgivelse | Home Assistant Link, ny Cover-dialog, Button-triggere for flere trykk og holding, energi-dashbord med batteristrømmer, 15 nye integrasjoner, Crownstone og Fitbit fjernet |

## Patch-utgivelser 2026.11.1 til 2026.11.3

De tre patch-utgivelsene inneholder ingen nye funksjoner, men rettinger og avhengighetsoppdateringer for enkelte integrasjoner. For drift er særlig endringene som gjelder sensitive data relevante:

- **2026.11.1:** ONVIF bruker en tilfeldig Webhook-ID for hendelser, MQTT validerer payload-kodingen og håndterer en ukjent koding ved mottak.
- **2026.11.2:** Passordet til Solar-Log og kontokjennetegn fra Alexa Devices maskeres i diagnosedata, `empty_config_schema` logger ikke lenger konfigurasjonsverdier, og avhengigheten aioftp for Yi-integrasjonen oppdateres til 0.28.3 med merknaden «(security)». `input_text.set_value` avviser verdier som ikke samsvarer med det definerte mønsteret.
- **2026.11.3:** RESTful Command skriver ikke lenger headerverdier til loggen, go2rtc legger ikke til strømmer med påloggingsopplysninger i URL-en på nytt, og påloggingsopplysningene for Switcher maskeres i diagnosedata. For innlogging aksepterer Home Assistant store response-headere ved henting av IndieAuth-`client_id`.

Release Notes nevner ikke noe CVE- eller Advisory-nummer for noen av disse punktene. Hvis du har delt diagnosedata eller logger fra eldre versjoner, bør du kontrollere om de inneholdt passord eller API-headere.

Marketplace fikk rettinger i 2026.11.1 og 2026.11.3: Tilkoblingsfeil ved rate limiting logges uten traceback, README lastes inn på nytt etter installasjon eller avinstallasjon, oppløst innhold beholdes dersom installasjonen fra katalogen avviker til en annen vei, og gzip-filen for et dashboard-kort får de samme filrettighetene som selve kortet.

## FRITZ!Box Tools

2026.11.2 retter gjenkjenningen av FRITZ!OS-versjonen og diagnostikk for eldre FRITZ!Repeater. 2026.11.3 inneholder fem ytterligere rettinger: Tilgjengeligheten til profilbryterne vises korrekt, integrasjonen kaller FRITZ!Box-API-et sjeldnere, den manglende SSL-innstillingen legges til i eldre konfigurasjonsoppføringer, migrering av brytere gir ikke lenger en dobbel Unique ID, og dialogen for ny innlogging viser til dokumentasjonen om påloggingsopplysninger.

Ifølge changeloggen fjerner 2026.12.0 de som foreldet markerte Buttons for Cleanup og Firmware Update fra FRITZ!Box Tools. Ifølge integrasjonsdokumentasjonen vises firmwarestatusen av en Update-entitet. Kontroller før oppdateringen om automasjoner, skript eller dashbord bruker en av disse to Buttons. Changeloggen nevner i tillegg Link-sensorer for tilkoblede enheter, Release Notes i Update-entiteten, en retting for opprydding av foreldede enheter, bevaring av registrerte sensorer under omstart av FRITZ!Box og en workaround for mislykkede spørringer mot gjeste-Wi-Fi. FRITZ!Box Call Monitor får en Reconfigure-flow som gjør det mulig å endre oppsettet i etterkant.

For tilstedeværelsesdeteksjon via FRITZ!Box, slik det er beskrevet i [digitalSTROM-artikkelen](/blog/digitalstrom-home-assistant), nevner Release Notes ingen ytterligere atferdsendring for Device Trackers. Det som står i forrige artikkel om nylig opprettede Trackers, gjelder fortsatt: De opprettes deaktivert og må aktiveres før bruk.

## Midea og digitalSTROM

Den offisielle integrasjonen `Midea` lukker fra 2026.11.1 enhetstilkoblingene når Home Assistant stopper, og hopper over en dobbel enhetshenting etter kontroll av nøkkelen. 2026.11.2 oppdaterer biblioteket midea-local til 15.2.0 og legger til oversettelser for modusene til luftfuktere. 2026.11.3 oppdaterer midea-local til 15.2.1 og fjerner entiteter for funksjoner som enheten ikke støtter, fra klimaanlegg. Kontroller etter oppdateringen om dashbord eller automasjoner viser til en slik, nå fjernet entitet. I 2026.12.0 kommer entiteter for mikrobølgeovner og en anionbryter for luftavfuktere av type A1.

Custom Integration `Midea AC LAN`, som brukes i artiklene om [Midea PortaSplit](/blog/midea-portasplit-home-assistant), er adskilt fra disse endringene. Marketplace-rettingene er relevante for den dersom den er installert via Marketplace. 2026.12.0 leser blant annet eldre `hacs.json`-verdier og behandler en manglende HACS-versjon som ikke angitt.

Verken patch-utgivelsene eller changeloggen for 2026.12.0 inneholder en oppføring om digitalSTROM.

## Home Assistant Link og nye funksjoner i 2026.12.0

Home Assistant Cloud heter Home Assistant Link fra og med 2026.12. Ifølge release-blogginnlegget er tjenesten den samme og det er ingenting å gjøre. Integrasjonen bruker fortsatt domenet `cloud`, og YAML-konfigurasjon, automasjoner og skript fortsetter å fungere. Cloud Backups heter nå Off-site Backups. Changeloggen nevner også muligheten til å kreve klientsertifikater for fjernforbindelsen via Link, og Home Assistant registrerer nå når et Long-lived Access Token sist ble brukt.

Den nye Cover-dialogen viser en framstilling av Coveret der posisjonen kan settes. Covers med Tilt får en bryter mellom posisjon og Tilt samt favorittposisjoner. Triggeren «Button pressed» dekker nå fysiske fjernkontroller og veggbrytere med dobbelt-, trippel- og firedobbelttrykk. Nytt er triggerne «Button held» og «Button hold ended», samt betingelsen «Button is being held». Ifølge release-blogginnlegget støttes disse fullt ut av ZHA og ISY/IoX.

I energi-dashbordet kan batterier rapportere nett-, sol-, hus- og innmatingsstrømmer separat, batterikapasiteten kan hentes fra en sensor, og strømdiagrammet viser nettokostnadene. For feilsøking finnes det en dialog med detaljer om oppstart, et Health-menypunkt per integrasjon og et databasekort på lagringssiden for alle installasjonstyper. MCP-serveren til Home Assistant tilbyr et verktøysett kalt «Home Assistant», som bare er tilgjengelig for administratorer og kan begrenses til lesetilgang. Neste generasjon talestyring er tilgjengelig som forhåndsvisning under Labs.

## Backward-incompatible changes i 2026.12.0

Den fullstendige listen med 38 oppføringer finnes i release-blogginnlegget. Følgende punkter er særlig relevante for drift:

- **Covers med Tilt:** For BleBox, Lutron Caséta og Qbus åpner Tilt Toggle lameller som er lukket ved 100. Bruk handlingen Close tilt for å lukke ved 0. For Overkiz setter åpning av Tilt for en bioklimatisk pergola fra Somfy verdien til 60; for tidligere posisjon setter du Tilt-posisjonen til 100. Somfy RTS-persienner som bare støtter Tilt, mister Open, Close og Stop.
- **Z-Wave:** Device Classes for Shutters endres, og Window-triggere fanger dem ikke lenger opp. Bruk Cover-triggere. zwave-js-server 3.12.0 eller nyere, Z-Wave JS App fra 1.11.0 eller Z-Wave JS UI fra v11.26.2 kreves.
- **Matter, ZHA og HomeKit Device:** Enheter med flere utganger får ett Child Device per utgang, og de viste navnene endres. For Matter endres også Device Classes for Covers. Kontroller grupperinger, Templates og automasjoner.
- **UniFi Network:** Port- og Outlet-entiteter tilordnes Child Devices, noe som påvirker `device_entities()` og `device_id()` i Templates. Entity-ID-er beholdes.
- **Supervisor:** Websocket-kommandoen `supervisor/api` krever administratorrettigheter. Ingress-forespørsler inneholder headeren `X-Forwarded-Prefix`; `X-Ingress-Path` er foreldet og fjernes i 2027.12. Apper bør bare evaluere én av de to headerne, ellers blir banen anvendt to ganger.
- **Recorder og SQL:** Databasenavn i URL-er blir URL-dekodet. Skriv en bokstavelig `%` som `%25`.
- **SmartThings:** Nye oppsett kan ikke lenger bruke innlogging via Home Assistant Cloud og trenger et Personal Access Token med aktiv API-plan.
- **System Bridge:** Handlingene for Power, Open, Keypress og Text krever administratorrettigheter, og feil får handlingen til å mislykkes.
- **AprilAire:** MAC-adresser migreres ved første oppstart. Migreringen kan ikke angres; etter en nedgradering mislykkes oppsettet med «Invalid MAC address».
- **Fitbit og Crownstone:** Begge integrasjonene er fjernet. Fitbit-brukere setter opp Google Health og fjerner deretter Fitbit-oppføringene; det finnes ingen automatisk migrering.
- **Custom Integrations:** Data Entry Flows med enkle strenger som Step-type utløser en `TypeError`. Berørte integrasjoner må bruke `FlowResultType` eller Flow Helpers.

## Kjente problemer

Forrige artikkel oppførte ingen åpne Known Issues. Release Notes for 2026.11.1 til 2026.12.0 nevner heller ingen Known Issues. Security Advisories i GitHub-repositoriet til Home Assistant Core inneholder per 2. desember 2026 ingen oppføring publisert i november eller desember 2026.

## Anbefalt fremgangsmåte

Oppdater til 2026.12.0. Les Backward-incompatible changes i release-blogginnlegget for integrasjonene du bruker før oppdateringen, særlig for Covers, Z-Wave, Matter, ZHA og UniFi. Opprett en backup på forhånd, siden migreringer som den for AprilAire ikke kan angres. For Z-Wave oppdaterer du først zwave-js-server eller Z-Wave JS App. Erstatt de fjernede Buttons for Cleanup og Firmware Update fra FRITZ!Box Tools i automasjoner og dashbord, og kontroller etter oppdateringen Midea-klimaanlegg for fjernede entiteter samt i Marketplace at alle Custom Integrations er lastet. De som vil bli på 2026.11.x, bør minst installere 2026.11.3, som inneholder rettingene for FRITZ!Box Tools, Midea og Marketplace.

## Kilder

1.  [Home Assistant: 2026.12: Under cover](https://www.home-assistant.io/blog/2026/12/02/release-202612/): Release-blogginnlegg med Home Assistant Link, Cover-dialog, Button-triggere, energi-dashbord, fjernede integrasjoner og Backward-incompatible changes.

2.  [Home Assistant: Full changelog for Home Assistant 2026.12](https://www.home-assistant.io/changelogs/core-2026.12): Fullstendig changelog, blant annet med oppføringene for FRITZ!Box Tools, FRITZ!Box Call Monitor, Midea, Marketplace og HTTP.

3.  [GitHub: home-assistant/core Releases](https://github.com/home-assistant/core/releases): Utgivelse 2026.12.0 fra 2. desember 2026 og 2026.11.3 fra 23. november 2026 med fullstendig endringsliste.

4.  [GitHub: home-assistant/core Release 2026.11.1](https://github.com/home-assistant/core/releases/tag/2026.11.1): Patch-utgivelse fra 9. november 2026 med rettinger for Midea, Marketplace, ONVIF og MQTT.

5.  [GitHub: home-assistant/core Release 2026.11.2](https://github.com/home-assistant/core/releases/tag/2026.11.2): Patch-utgivelse fra 16. november 2026 med oppdateringer for FRITZ!Box, Midea og aioftp samt maskerte påloggingsopplysninger i diagnosedata.

6.  [Home Assistant: AVM FRITZ!Box Tools](https://www.home-assistant.io/integrations/fritz/): Integrasjonsdokumentasjon med Button- og Update-entiteter.

7.  [GitHub: Security Advisories home-assistant/core](https://github.com/home-assistant/core/security): Publiserte sikkerhetsadvarsler, status per 2. desember 2026 uten oppføring fra november eller desember 2026.

8.  [Home Assistant 2026.11.0: Marketplace statt HACS und neue Entitätsnamen](/blog/home-assistant-2026-11-0): Forrige status med Marketplace og endringer for FRITZ!Box Device Trackers.

9.  [Midea PortaSplit in Home Assistant: Einrichtung und Dashboard](/blog/midea-portasplit-home-assistant): Installasjon av Custom Integration Midea AC LAN.

10.  [digitalSTROM mit Home Assistant verbinden](/blog/digitalstrom-home-assistant): Lokal digitalSTROM-integrasjon og tilstedeværelse via FRITZ!Box.
