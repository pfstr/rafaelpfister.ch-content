---
title: "RustDesk 1.5.1: signerte oppdateringer, Trusted Devices V2 og herding av filoverføring"
navTitle: "RustDesk 1.5.1"
description: "RustDesk 1.5.1 kontrollerer skrivebordsoppdateringer ved hjelp av signerte metadata, introduserer Trusted Devices V2 og herder filoverføring, Windows-installasjonsprogrammet og automatisk innlogging. I tillegg kommer rundt 35 feilrettinger, særlig for DRM- og Wayland-opptak. Det anbefales å oppdatere klientene, mens serveren forblir uendret."
date: "2026-11-02"
kategorie: "Fjernvedlikehold og støtte"
timeToRead: "5 min lesetid"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
slug: "rustdesk-1-5-1-signerte-oppdateringer-trusted-devices-v2-og-styrket-filoverforing"
translationId: article-c95ef39dfcc09875
translationOf: rustdesk-1-5-1
translationSourceHash: 2a40d4646da646c6bcc98a518232b166b9cb1a965d2bb3beed2dd9afc9651710
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:27:56.897Z
translationReview: automatic
url: https://rafaelpfister.ch/no/blog/rustdesk-1-5-1-signerte-oppdateringer-trusted-devices-v2-og-styrket-filoverforing
---

# RustDesk 1.5.1: signerte oppdateringer, Trusted Devices V2 og herding av filoverføring

RustDesk lanserte versjon 1.5.1 av klienten 1. november 2026, litt over én måned etter 1.5.0 (30. september 2026). Utgivelsen inneholder fem nye funksjoner, inkludert kontroll av signerte oppdateringsmetadata og en ny versjon av Trusted Devices for tofaktorinnlogging, tre endringer og rundt 35 feilrettinger. Flere av disse herder sikkerhetsrelevante prosesser: validering av nedlastingsbaner, beskyttet overlevering til installasjonsprogrammet i Windows, advarsel ved ukrypterte API-servere og strengere automatisk innlogging. Produsenten nevner ingen CVE eller Security Advisory i denne sammenhengen (per 2. november 2026). Utgivelsen retter seg mot alle som kjører RustDesk-klienter på Windows, macOS, Linux, Android eller iOS, særlig med egen server. Oppsett og drift av en egen RustDesk-server beskrives i artikkelen [RustDesk: sett opp det åpne TeamViewer-alternativet](/blog/rustdesk-teamviewer-alternative).

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| 1.5.1 | 01.11.2026 | Klientutgivelse | signerte oppdateringsmetadata, Trusted Devices V2, tastatursnarveier, validering av nedlastingsbane, herding av installasjonsprogrammet i Windows, advarsel ved HTTP-API-server, rettinger for DRM, Wayland, X11 og QSV |

Open-source-serveren (`rustdesk-server`) påvirkes ikke av denne utgivelsen. Den siste versjonen er 1.1.16 fra 20. juli 2026.

## Signerte oppdateringsmetadata

Med PR #15914 henter skrivebordsoppdatereren i Windows og macOS informasjonen sin fra signerte utgivelsesmetadata. Hver utgivelse inneholder ressursene `rustdesk-update.json` (versjon, URL, filnavn, størrelse og SHA-256 per artefakt) og `rustdesk-update.json.sig` (Ed25519-signatur). Klienten kontrollerer signaturen før den evaluerer metadataene, og godtar bare nedlastings-URL-er under utgivelsen fra `rustdesk/rustdesk`. Hvis kontrollen feiler, avbrytes oppdateringen; det finnes ingen reserve til usignerte data. Nedlastede installasjonsprogrammer oppbevares i en beskyttet katalog frem til oppstart og hashes på nytt før de kjøres med forhøyede rettigheter.

Ifølge PR-en dokumenterer signaturen ekthet og integritet, men ikke aktualitet: Beskyttelse mot å legge inn eldre, korrekt signerte utgivelser på nytt (rollback) er ikke inkludert. Den portable varianten i Windows pakker fortsatt ut og starter fra en katalog brukeren kan skrive til; herdingen for dette er ifølge PR-en flyttet til en separat branch.

## Trusted Devices V2

PR #16548 erstatter den tidligere tillitsmekanismen via maskinvare-ID med tokener som verten utsteder. En ny registrering krever fortsatt det permanente passordet og TOTP; et Trusted-Device-token sparer deretter bare TOTP-inntastingen. Verten lagrer kun SHA-256-hashen av tokenet i kryptert form, og kontrolløren knytter tokenet sitt til vertens verifiserte offentlige nøkkel. Ved direkte IP-forbindelser tilbys ingen tillitsmekanisme, siden vertens identitet ikke verifiseres der.

Følgende punkter fra PR-en er relevante for driften:

- **Gyldighet:** kan stilles inn på 1, 7, 30 eller 90 dager eller ubegrenset, standard er 90 dager. Tillitsforhold kan fornyes, fjernes enkeltvis eller slettes samlet i innstillingene.
- **Tilbakekalling:** Endring av passord, 2FA eller Trusted-Device-innstillingen tilbakekaller de berørte tokenene. Verten har maksimalt 128 oppføringer.
- **Blandede versjoner:** Eksisterende tillitsforhold som ikke er utløpt, forblir gyldige etter oppdatering av verten. Nye registreringer krever 1.5.1 på begge sider; i blandede økter ber RustDesk om TOTP og tilbyr ikke «Trust this device».
- **Nedgradering:** Ifølge PR-en er dette ikke sikkert, siden eldre versjoner ikke kan lese de importerte tillitsforholdene.
- **Kjente begrensninger:** En tilbakekalling lagres først lokalt og overføres asynkront til rotkonfigurasjonen; en omstart før synkroniseringen kan gjenopprette et eldre tillitsforhold. Utløpsdatoen følger vertens systemklokke.

Planlegg derfor oppdateringen slik at verter og kontrollører går over til 1.5.1 raskt, og unngå å gå tilbake til 1.5.0.

## Andre sikkerhetsrelevante rettinger

- **Nedlastingsbaner (PR #16601):** Nedlastinger avviser usikre filnavn og baner som fører ut av den valgte målkatalogen eller går via symbolske lenker. Eksterne fillister kontrolleres før nedlasting, og overskriving av eksisterende filer samt gjenopptakelse av avbrutte nedlastinger krever bekreftelse.
- **Windows-installasjonsprogram (PR #16554, #16562):** Skriptene for overlevering til installasjonsprogrammet med forhøyede rettigheter ligger ikke lenger i `System32`, men i en katalog under Windows Temp med begrenset DACL (Administrators og SYSTEM). Tjenesten styres via den innebygde Service Control. Bakgrunnen var blant annet at Bitdefender blokkerte det midlertidige batch-skriptet (Issue #16557).
- **Ukryptert API-server (PR #16616):** Serverinnstillingene viser en advarsel når API-serveren er tom eller bruker en ekstern HTTP-adresse. HTTPS og lokale adresser utløser ingen advarsel. Forbindelsen blokkeres ikke.
- **Automatisk innlogging (PR #16520):** Den automatiske innloggingen skriver nå bare inn operativsystempassordet på innloggings- eller låseskjermen.
- **Privacy Mode (PR #16507):** En avslått Privacy-Mode-forespørsel slår ikke lenger av Privacy Mode for en annen forbindelse.

Hvis du driver en egen server med en `http://`-adresse som API-server, vises den nye advarselen for brukerne dine. Bytt API-serveren til HTTPS før du distribuerer 1.5.1, for å unngå spørsmål.

## Nye funksjoner og endringer

I tillegg til punktene som allerede er nevnt, inneholder 1.5.1 tastatursnarveier (PR #14933), en knapp i adresseboken for å åpne webkonsollen og direkte filoverføring til SAF-mapper på Android. Kodingen av statisk bildeinnhold etter rulling er endret (skarpere visning), i tillegg til oppdateringsbudsjettene for MediaCodec. Behandlingen av `ConfigUpdate` er fjernet.

## Feilrettinger etter plattform

- **Linux, DRM-opptak:** korrekt størrelse på roterte skjermer, ingen oppvekking av sovende skjermer ved oppstart, forkasting av doble bilder og bildefrekvens tilpasset koderen.
- **Linux, Wayland:** PipeWire-opptak uten ventetid, korrekt tilordning av portalstrømmen til utgangen, tastaturoppsett ved inntasting, og en åpen portalforespørsel blokkerer ikke lenger serveren.
- **Linux, generelt:** korrekt aktiv bruker under Flatpak, krasj ved lukking av GTK-vinduet, sudo-forespørsel uten feilaktig «Sorry, try again.» og med støtte for sudo-rs, xrandr-utgangsnavn, RandR-skjermforespørsel under X11.
- **Windows:** lesing av `host=` fra programbaner med ikke-ASCII-tegn, eksplisitt navngitt kjørbar fil for Privacy-vinduet, QSV-encoder-heng.
- **macOS:** lenke til innstillingene for Screen Recording, slipp av museknappen.
- **Mobil:** ikke lenger forsinket Mouse-Down etter at den flytende knappen er sluppet.
- **Nettverk:** HTTP-API-feil 407 via HTTPS-proxyer, IPv6-ID-server uten klammer ved avledning av API-serveren, én feilmelding i stedet for to når begge WebRTC-forbindelsesforsøkene mislykkes.
- **Andre:** slettede skrivere beholdes, replay-buffer i terminalen, tastaturnavigasjon i fillisten, lasting av peers uten angitt app-katalog, klikk på peer-kort i webklienten.

## Anbefalt fremgangsmåte

Målversjonen for alle klienter er 1.5.1. Oppdater verter og kontrollører så langt som mulig i samme tidsrom, slik at nye Trusted-Device-registreringer fungerer; en nedgradering til 1.5.0 er ifølge PR #16548 ikke sikker. Kontroller før utrullingen om din egen API-server er tilgjengelig via HTTPS. Open-source-serveren trenger ikke oppdateres for denne utgivelsen. Release Notes inneholder ingen opplysninger om Known Issues eller støttefrister (per 2. november 2026).

## Kilder

1.  [GitHub: RustDesk Release 1.5.1](https://github.com/rustdesk/rustdesk/releases/tag/1.5.1): Release Notes med dato, nye funksjoner, endringer og feilrettinger.

2.  [GitHub: RustDesk Release 1.5.0](https://github.com/rustdesk/rustdesk/releases/tag/1.5.0): Forrige versjon fra 30. september 2026.

3.  [GitHub: PR #15914, verify signed update metadata](https://github.com/rustdesk/rustdesk/pull/15914): Forløp for signaturkontrollen, manglende rollback-beskyttelse, portabel variant.

4.  [GitHub: PR #16548, Trusted Devices V2](https://github.com/rustdesk/rustdesk/pull/16548): Token-modell, kompatibilitet med eldre versjoner, nedgradering og kjente begrensninger.

5.  [GitHub: PR #16601, Download path validation](https://github.com/rustdesk/rustdesk/pull/16601): Kontroll av filnavn, baner og symbolske lenker ved nedlastinger.

6.  [GitHub: PR #16554, Installer-skript i beskyttede Temp-kataloger](https://github.com/rustdesk/rustdesk/pull/16554): Flytting fra System32, DACL og forbindelse til Bitdefender.

7.  [GitHub: PR #16616, advarsel ved usikker API-server](https://github.com/rustdesk/rustdesk/pull/16616): Betingelser og tekst for den nye advarselen.

8.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): ingen publiserte Advisories (per 2. november 2026).

9.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): siste serverversjon 1.1.16 fra 20. juli 2026.

10.  [RustDesk: sett opp det åpne TeamViewer-alternativet](/blog/rustdesk-teamviewer-alternative): Oppsett av klient og egen server.
