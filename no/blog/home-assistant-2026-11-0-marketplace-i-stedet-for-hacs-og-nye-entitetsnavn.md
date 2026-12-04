---
title: "Home Assistant 2026.11.0: Marketplace i stedet for HACS og nye entitetsnavn"
navTitle: "Home Assistant 2026.11.0"
description: "Home Assistant 2026.11.0 overtar HACS som en integrert Marketplace, setter sammen entitetsnavn på nytt fra enhet og entitet og bringer med seg en rekke bakoverinkompatible endringer. Kontroller før oppdateringen dashbord, maler og tilstedeværelsesregistrering via FRITZ!Box."
date: "2026-11-05"
kategorie: "Home Assistant og IoT"
timeToRead: "6 min. lesetid"
themen:
  - smart-home-iot
produkte:
  - "home-assistant"
protokolle:
  - "releases"
slug: "home-assistant-2026-11-0-marketplace-i-stedet-for-hacs-og-nye-entitetsnavn"
translationId: article-6fe587829541b0ff
translationOf: home-assistant-2026-11-0
translationSourceHash: d07c8ff4aef287cb9685483d8e49b9d03dc0e61cb6ccbf0ef655e3243ef8284a
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:21:07.922Z
translationReview: automatic
url: https://rafaelpfister.ch/no/blog/home-assistant-2026-11-0-marketplace-i-stedet-for-hacs-og-nye-entitetsnavn
---

# Home Assistant 2026.11.0: Marketplace i stedet for HACS og nye entitetsnavn

Home Assistant 2026.11.0 ble utgitt 4. november 2026 og følger etter 2026.10.4. Utgivelsen integrerer den tidligere Home Assistant Community Store (HACS) som Marketplace direkte i Home Assistant, endrer hvordan entitetsnavn dannes og inneholder en lang liste med bakoverinkompatible endringer, blant annet endringer i enhetssporerne fra FRITZ!Box Tools og ved innlogging via ikke-lokale adresser. Ifølge utgivelsesblogginnlegget kommer det 38 nye integrasjoner. Utgivelsesnotatene nevner ingen sikkerhetsfiks med CVE. Utgivelsen retter seg mot alle som drifter Home Assistant, særlig installasjoner med Custom Integrations fra HACS, slik de brukes i artiklene om [Midea PortaSplit](/blog/midea-portasplit-home-assistant) og [digitalSTROM](/blog/digitalstrom-home-assistant).

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| 2026.11.0 | 04.11.2026 | Månedlig utgivelse | HACS blir Marketplace, nye entitetsnavn, enhetssporere fra nettverksskannere alltid med enhet, autentiseringskontroll ved ikke-lokale adresser, ingen `deps`-mappe lenger, 38 nye integrasjoner |

## Marketplace: HACS blir en del av Home Assistant

Med 2026.11 blir HACS ifølge utgivelsesblogginnlegget en del av Home Assistant og heter nå Marketplace. Administratorer finner den under Innstillinger > Marketplace og installerer integrasjoner, dashbordkort, temaer og maler der; en GitHub-konto er ikke nødvendig. Etter installasjon av en integrasjon er omstart ikke lenger nødvendig, men oppdateringer krever fortsatt omstart.

Home Assistant migrerer eksisterende HACS-installasjoner ved første oppstart etter oppdateringen. Installerte prosjekter forblir installert og mottar fortsatt oppdateringer, Custom Repositories og oppdateringsentiteter overtas. Ifølge produsenten kreves ingen handling. HACS-installasjonsprogrammet avsluttes med Home Assistant 2026.11, en separat HACS-installasjon er ikke lenger mulig på denne versjonen, og den tidligere HACS får ingen nye utgivelser. Rapporter fremtidige feil i Home Assistant sin issue-tracker.

Ved første åpning viser Marketplace en melding om at fellesskapsprosjekter verken testes, kontrolleres eller støttes av Home Assistant-prosjektet. Du må bekrefte denne meldingen før installasjon eller oppdatering. Prosjekter utenfor katalogen kan legges til via «Add from link»; dette krever en GitHub-tilkobling via Device Sign-in som bare leser offentlig informasjon.

For Midea PortaSplit gjelder dette Custom Integration `Midea AC LAN` og kortet `apexcharts-card`, dersom begge er installert via HACS. Ifølge migrasjonsopplysningene forblir de installert og mottar fortsatt oppdateringer. Supply-chain-risikoen ved Custom Integrations, som artikkelen om [sikring av PortaSplit](/blog/midea-portasplit-home-assistant-absichern) beskriver, består også med Marketplace, slik produsentens risikomerknad viser. Kontroller etter oppdateringen under Innstillinger > Marketplace at alle prosjekter og Custom Repositories som tidligere var installert via HACS, er til stede.

## Nye entitetsnavn

Fra og med 2026.11 settes entitetsnavn sammen av navnet på entiteten og konteksten den befinner seg i, vanligvis enhetsnavnet. Navn du har gitt selv migreres etter de samme reglene, og det gamle navnet beholdes som alias. Kort, merker og rader uten eget navn viser nå enhetsnavnet etterfulgt av entitetsnavnet i stedet for Friendly Name. Entity-ID-er, automasjoner og skript påvirkes ikke, ifølge utgivelsesnotatene.

For maler anbefaler produsenten funksjonene `entity_name()`, `device_name()` og `area_name()`; attributtet `friendly_name` skal senere markeres som foreldet. Kontroller dashbordene dine etter oppdateringen for endrede etiketter, og tilpass maler som evaluerer `friendly_name`.

## FRITZ!Box Tools og enhetssporere

Sporere fra nettverksskannere, der blant annet FRITZ!Box Tools, UniFi Network, NETGEAR og Nmap Tracker uttrykkelig nevnes, har nå alltid en enhet. Omdøpte sporingsentiteter får enhetsnavnet først i navnet sitt. Nye sporere fra disse integrasjonene opprettes alltid deaktivert; tidligere var de aktive dersom en annen integrasjon allerede kjente MAC-adressen til enheten. Eksisterende sporere beholder statusen sin, enten den er aktivert eller deaktivert.

For tilstedeværelsesautomasjoner via FRITZ!Box, slik det beskrives for automatisk bortgang i [digitalSTROM-artikkelen](/blog/digitalstrom-home-assistant), betyr dette: Eksisterende sporere fortsetter å fungere. En sporer for en nylig lagt til smarttelefon må derimot først aktiveres før den leverer en status i automasjoner.

Changeloggen lister også opp flere feilrettinger for FRITZ!Box Tools, blant annet for oppretting av WLAN-brytere, filtrering av FRITZ!Box-verter uten IP-adresse fra enhetssporerne, en omlastingssløyfe på enheter uten trafikkdata og en mer forståelig feilmelding ved ugyldig innlogging i oppsettdialogen. Integrasjonen FRITZ!Box Call Monitor rapporterer nå en konfigurasjonsfeil når nødvendige tillatelser mangler.

## Midea og digitalSTROM

Forbedringene for Midea i utgivelsesblogginnlegget gjelder den offisielle integrasjonen `Midea`, som har vært en del av Core siden Home Assistant 2026.8. Custom Integration `Midea AC LAN` (domene `midea_ac_lan`) er separat fra denne. Nytt er kontroller og en fremdriftssensor for vaskemaskiner og tørketromler, dørsensorer for kjøleskap, entiteter for varmtvannsberedere, en av/på-bryter for luftrensere og en bryter for lydsignal på avfuktere. For klimaanlegg nevner changeloggen en knapp `reset_filter`, som kan brukes til å markere filteret som rengjort. Integrasjonen har nådd kvalitetsnivået Platinum. Ifølge integrasjonssiden fungerer styring og statusspørringer lokalt; skyen trengs bare for token og nøkkel for V3-enheter.

Changeloggen for 2026.11.0 inneholder ingen oppføring om digitalSTROM. Integrasjonen som beskrives i [digitalSTROM-artikkelen](/blog/digitalstrom-home-assistant) er en Custom Integration; dersom den er lagt til via HACS som Custom Repository, gjelder den beskrevne overføringen til Marketplace også for den.

## Flere bakoverinkompatible endringer

Den komplette listen finnes i utgivelsesblogginnlegget. Disse punktene er særlig relevante for drift:

- **Auth:** Ved tilgang via en ikke-lokal IP-adresse må skjema, vert og port i nettleseren samsvare med adressen Home Assistant ser, ellers mislykkes innloggingen med «Invalid client id». Den tidligere kontrollen godtok slike adresser på grunn av en feil så snart de inneholdt en port. Legg i så fall reverse proxyen din inn under Trusted Proxies i HTTP-integrasjonen, eller bruk et domenenavn.
- **Python-avhengigheter:** Home Assistant installerer ikke lenger pakker i mappen `deps` i konfigurasjonskatalogen. Bare Core-installasjoner utenfor et virtuelt miljø påvirkes; OS-, Supervised- og Container-installasjoner gjør ikke det. Etter oppdateringen kan mappen `deps` slettes.
- **SMTP:** Et vedlegg som ikke kan leses, fører nå til en feil; tidligere ble meldingen sendt uten vedlegg.
- **Telegram:** Den gamle `notify`-plattformen faller bort. Bruk Telegram-botens Notify-entiteter og handlingen `notify.send_message`.
- **Z-Wave:** zwave-js-server 3.11.0 eller nyere kreves (skjema 51), samt Z-Wave JS App fra 1.9.0 eller Z-Wave JS UI fra v11.24.2.
- **Uptime Kuma:** Versjoner før 2.0.0 støttes ikke lenger.
- **Philips Hue:** Lyseffekten `"None"` faller bort; bruk `"off"` i stedet.
- **Matter og Electra Smart:** `climate.turn_on` fortsetter den sist aktive modusen. For en bestemt modus bruker du `climate.set_hvac_mode`.
- **Polling-intervall:** For Hayward Omnilogic, Hive, Keenetic NDMS2, Kraken, Plaato og Risco ignoreres et eget intervall, og standarden brukes. Control4 spør alltid hvert 5. sekund; for et annet intervall deaktiverer du polling og kaller `homeassistant.update_entity` fra en automasjon.

Integrasjonen Flipr er fjernet fordi selskapet bak den ble likvidert.

## Nye funksjoner

I tillegg til Marketplace nevner utgivelsesblogginnlegget blant annet muligheten til å utelate enkelte entiteter, enheter, områder, etasjer eller etiketter fra et mål, kopiering og innliming av dashbordseksjoner, et datokort og et varslingskort med visuell redigerer. Energidashbordet kan utlede en energisensor fra en effektsensor. For feilsøking finnes et «Triggered by»-filter i aktivitet, live-logger per integrasjon og sletting av statistikk innenfor et tidsrom. Sikkerhetskopier og medier kan lagres på lokale datalagringsenheter. Matter 1.5-kameraer med WebRTC samt LoRaWAN (ChirpStack, The Things Network, SenseCAP) og Zigbee Green Power støttes nå.

I varslingskortet heter alternativet `color` nå `alert_color`; du må bare tilpasse dashbord som du selv har opprettet i YAML. Den nye integrasjonen Debug console kjører Python-kode i Home Assistant, har full tilgang og må derfor aktiveres i `configuration.yaml`; bare administratorer kan bruke den.

## Anbefalt fremgangsmåte

Målversjonen er 2026.11.0. Les de bakoverinkompatible endringene i utgivelsesblogginnlegget for integrasjonene du bruker før oppdateringen. Etter oppdateringen kontrollerer du i Marketplace at alle tidligere HACS-prosjekter er overtatt, gjennomgår dashbord og maler for de nye entitetsnavnene og aktiverer nyopprettede enhetssporere ved behov. Ved tilgang via en reverse proxy bør du teste innloggingen. Sikkerhetsmerknadene i GitHub-repositoriet til Home Assistant Core inneholder per 5. november 2026 ingen oppføring som er knyttet til 2026.11.0; utgivelsesblogginnlegget inneholder ingen opplysninger om Known Issues.

## Kilder

1.  [Home Assistant: 2026.11: A lot in store!](https://www.home-assistant.io/blog/2026/11/04/release-202611/): Utgivelsesblogginnlegg med Marketplace, entitetsnavn, nye integrasjoner og bakoverinkompatible endringer.

2.  [Home Assistant: Full changelog for Home Assistant 2026.11](https://www.home-assistant.io/changelogs/core-2026.11): Fullstendig changelog, inkludert oppføringene om FRITZ!Box Tools, FRITZ!Box Call Monitor og Midea.

3.  [GitHub: home-assistant/core Release 2026.11.0](https://github.com/home-assistant/core/releases/tag/2026.11.0): Release-tag med publisering 4. november 2026.

4.  [Home Assistant: Midea](https://www.home-assistant.io/integrations/midea/): Dokumentasjon for den offisielle Midea-integrasjonen, introdusert i 2026.8, lokal styring.

5.  [GitHub: Security Advisories home-assistant/core](https://github.com/home-assistant/core/security): Publiserte sikkerhetsmerknader, per 5. november 2026 uten oppføring om 2026.11.0.

6.  [Midea PortaSplit i Home Assistant: Oppsett og dashbord](/blog/midea-portasplit-home-assistant): Installasjon av Midea AC LAN og apexcharts-card via HACS.

7.  [Sikre Midea PortaSplit i Home Assistant](/blog/midea-portasplit-home-assistant-absichern): Supply-chain-risiko ved Custom Integrations.

8.  [Koble digitalSTROM til Home Assistant](/blog/digitalstrom-home-assistant): Lokal digitalSTROM-integrasjon og tilstedeværelse via FRITZ!Box.
