---
title: "RustDesk 1.5.5: IPC-beskyttelse for portable Windows-tjenester og uinput ved øktbytte"
navTitle: "RustDesk 1.5.5"
description: "RustDesk 1.5.5 autentiserer IPC-tjenesten til den portable varianten i Windows og tilbakekaller uinput-tilkoblinger i Linux ved bytte av logind-økt. Utgivelsen legger til alternativer for Custom Clients og løser problemer med utklippstavlen, avviste tilkoblinger og tastaturnavigasjon. Oppdater klientene til 1.5.5 og ta hensyn til de kjente begrensningene."
date: "2026-12-09"
kategorie: "Fjernvedlikehold og brukerstøtte"
timeToRead: "6 min lesetid"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-5-ipc-beskyttelse-for-portable-windows-tjenester-og-uinput-ved-oktbytte"
translationId: article-ba8e0c85975108cf
translationOf: rustdesk-1-5-5
url: https://rafaelpfister.ch/no/blog/rustdesk-1-5-5-ipc-beskyttelse-for-portable-windows-tjenester-og-uinput-ved-oktbytte
translationSourceHash: 7c2c8f91d6db3efa1f65730015b8f97fe0616972d5f2c092a2bca9c2bac4bb73
translationModel: gpt-5.6-terra
translatedAt: 2026-12-10T03:24:44.271Z
translationReview: automatic
---

# RustDesk 1.5.5: IPC-beskyttelse for portable Windows-tjenester og uinput ved øktbytte

RustDesk publiserte versjon 1.5.5 8. desember 2026. Klienten autentiserer IPC-tjenesten til den portable Windows-varianten før tokenet overføres, og kobler fra uinput-tilkoblinger i Linux ved bytte av aktiv logind-økt. I tillegg kommer kontrollmuligheter for Custom Clients samt rettelser for utklippstavlen, avviste tilkoblinger og tastaturnavigasjon. Utgivelsen er rettet mot operatører av administrerte RustDesk-klienter og brukere av den portable Windows-varianten. Forrige status er beskrevet i artikkelen [RustDesk 1.5.4: Unix-IPC med peer-kontroll, Telegram-2FA uten TLS-reserve og installasjonsprogram uten brannmurregler](/blog/rustdesk-1-5-4).

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| 1.5.5 | 08.12.2026 | Klientutgivelse | Autentisering av IPC-tjenesten til den portable Windows-varianten, tilbakekalling av uinput ved logind-øktbytte, Custom Client-alternativer, rettelser for utklippstavlen og tilkoblinger |

Open-source-serveren `rustdesk-server` har ikke fått noen ny utgivelse for denne klientutgivelsen. Utgivelseslisten viser fortsatt 1.1.16 fra 20. juli 2026 som gjeldende versjon.

## Portable Windows-variant kontrollerer IPC før tokenoverføring

I den portable Windows-varianten eier RustDesk-hovedprosessen IPC-lytteren, mens en LocalSystem-hjelper kobler tilbake. Ifølge PR #17455 kunne hovedprosessen starte hjelperen etter at opprettelsen av lytteren hadde mislyktes. Hjelperen overførte engangstokenet sitt før den kontrollerte eieren av den tilkoblede pipen.

Versjon 1.5.5 venter på at lytteren opprettes før begge opphøyelsesbanene. Hjelperen kontrollerer den startede prosessen ut fra opprettelsestidspunktet og den opprinnelige banen til den kjørbare filen. Deretter kontrollerer den PID og økt for pipe-serveren, og utfører token-handshaken på samme tilkobling. Skjerm- og markørarbeidere får delt minne først etter en vellykket handshake. RustDesk avviser tilkoblinger fra en uventet starter eller en uventet kjørbar fil.

For operatører av portable klienter er banekontrollen relevant: PR-en beskriver en baneidentitet, men ingen separat attestering av bytene som er lastet inn i prosesser. For pålogging må kontoen ha tillatelsen `WRITE_DAC` til katalogen for den kjørbare filen, ellers starter ikke hjelperen. I den pakkede Sciter-utgaven ligger denne katalogen under `%LOCALAPPDATA%` til brukeren som starter programmet.

## Linux: tilbakekall uinput ved bytte av aktiv økt

Linux-tjenesten kan beholde en uinput-tilkobling til en skrivebordsøkt etter at den har mistet seatet. PR #17483 abonnerer derfor på endringer i den aktive `seat0`-økten fra logind og tilbakekaller tastatur-, muse- og kontrolltilkoblinger så snart overvåkingen melder om et bytte. Den administrerte Wayland-serveren kan deretter starte på nytt for den aktive økten og åpne nye inndatakanaler.

Denne omstarten kobler fra aktive seere og terminaløkter. En omstart av logind eller System D-Bus setter uinput på pause til overvåkingen er tilgjengelig igjen; deretter starter den administrerte Wayland-`--server` på nytt én gang. For root-greeter-servere uten DRM eller med `RUSTDESK_FORCED_DISPLAY_SERVER=x11` gjelder seat-kontrollen fortsatt. Hvis et øktbytte skjer mellom tjenesteoppdateringen og oppstarten, venter oppstarten til neste tjenestesyklus.

## Funksjoner for tilkoblingskontroll og Custom Clients

Med det lokale alternativet `allow-close-other-connections-on-remote-desktop-window-close` og verdien `Y` kan RustDesk lukke ytterligere tilkoblinger til samme peer når den siste eksterne skrivebordsfanen eller -vinduet lukkes. Dette gjelder filoverføring, TCP-tunnel, RDP, kamera og terminal. Alternativet er deaktivert som standard. Flere skrivebordsvisninger av samme peer beholdes så lenge minst én av dem fortsatt er åpen.

Tilordningen skjer innenfor en controller-prosess via peer-ID-en. En peer-ID og en IP-adresse for samme maskin regnes som ulike mål. En tilkobling under opprettelse kan gå glipp av lukkeordren dersom Rust-Command-Channel og Flutter-Event-Stream ennå ikke er initialisert.

Custom Clients får tre nye alternativer for utgående tilkoblingshandlinger på den styrende enheten:

- `hide-view-camera-menu` skjuler «View camera».
- `hide-terminal-menu` skjuler «Terminal» og «Terminal (Run as administrator)».
- `hide-tcp-tunneling-menu` skjuler «TCP tunneling and RDP».

Alternativene gjelder peer-kort, menyer for ekstern ID, undermenyer for forespørselsgodkjenning og øktverktøylinjen, så langt den aktuelle plattformen tilbyr handlingen. En manglende verdi eller `N` beholder de vanlige menyene. Oppstart fra kommandolinjen, `rustdesk://`-lenker, opprettelse av økter og tillatelser på den styrte enheten endres ikke av dette.

## Andre rettelser

- **macOS-utklippstavle:** RustDesk tilbakefører eierkontrollen for fil-URL-er fra 1.5.4 etter at brukere meldte om krasj ved tilgang til utklippstavlen. Koden tilsvarer dermed igjen statusen i 1.5.3. En fil kopiert fra peeren må limes inn på nytt på Mac-en innen 30 sekunder.
- **Windows-utklippstavle:** I File-only-modus avviser RustDesk forespørsler om ugyldige eller ikke tillatte formater. Filoverføringer via utklippstavlen beholdes.
- **Avviste tilkoblinger:** Etter en manuell avvisning venter verten opptil ett sekund på at motparten lukker. Dermed får motparten tid til å motta årsaken til lukkingen. Ved en blokkert relay er levering derfor ikke garantert.
- **Tastaturnavigasjon:** Med Tab-tasten kan fokuset i snarveisopptakeren igjen flyttes til dialogknappene. Modifiserte Tab-kombinasjoner er fortsatt tilgjengelige for opptak.
- **Øktnavn:** Nedtrekkslisten i CM-fanen viser øktnavn.

Release Notes oppgir ingen CVE-numre og ingen CVSS-verdier. Prosjektets side for sikkerhetsråd viser ingen publiserte råd 9. desember 2026.

## Kjente problemer

- **Rollback-beskyttelse ved signerte oppdateringer:** åpen. Kildene for 1.5.5 nevner ingen endring.
- **Portable Windows-variant:** En ny oppstart kan mislykkes når en hjelper er blokkert. Ifølge PR #17455 gjenoppretter lytteren seg innen 15 sekunder. For pålogging kreves `WRITE_DAC` i katalogen for den kjørbare filen.
- **Trusted Devices V2:** De kjente begrensningene knyttet til asynkron tilbakekalling og utløp basert på vertens systemklokke behandles ikke i kildene for 1.5.5.
- **Relay-reserve med `--mask`, forhåndsopptatt pipe-navn og uautentiserte strategisvar:** Kildene for 1.5.5 nevner ingen endring.
- **Overtakelse av Unix-IPC-lytteren, Android-bevegelser og DRM-capture:** Kildene for 1.5.5 nevner ingen endring.
- **macOS-filutklippstavle:** Filer fra peeren må limes inn innen 30 sekunder. Begrensningen gjelder igjen fordi rettelsen fra 1.5.4 ble tilbakeført på grunn av krasj.
- **Linux-uinput:** Ved omstart av logind eller System D-Bus setter RustDesk uinput på pause til overvåkingen er gjenopprettet og starter den administrerte Wayland-`--server` på nytt. Aktive seere og åpne terminaler kobles da fra.
- **Lukking av ytterligere tilkoblinger:** En tilkobling under opprettelse kan gå glipp av lukkeordren dersom de nødvendige kanalene ennå ikke er initialisert.

## Anbefalt fremgangsmåte

Oppdater klientene til 1.5.5. Kontroller tillatelsen `WRITE_DAC` for katalogen til den kjørbare filen ved portable Windows-installasjoner dersom RustDesk brukes ved pålogging. Planlegg øktavbrudd på Linux-enheter med administrert Wayland-server ved omstarter av logind eller System D-Bus. Bruk det nye alternativet for å lukke ytterligere tilkoblinger først etter testing dersom filoverføringer, terminal- eller tunneløkter også skal avsluttes når det siste eksterne skrivebordsvinduet lukkes. Release Notes oppgir ingen oppdateringskommandoer eller supportfrister (status 9. desember 2026).

## Kilder

1.  [GitHub: RustDesk Release 1.5.5](https://github.com/rustdesk/rustdesk/releases/tag/1.5.5): Release Notes med dato, funksjoner og rettelser.

2.  [GitHub: RustDesk Releases](https://github.com/rustdesk/rustdesk/releases): versjonsliste med 1.5.5 og 1.5.4.

3.  [GitHub: PR #17455, portable service IPC](https://github.com/rustdesk/rustdesk/pull/17455): autentisering av IPC-tjenesten, token-handshake og kjente begrensninger.

4.  [GitHub: PR #17483, uinput ved logind-øktbytte](https://github.com/rustdesk/rustdesk/pull/17483): tilbakekalling av uinput-tilkoblinger, Wayland-omstart og begrensninger.

5.  [GitHub: PR #17447, lukk ytterligere tilkoblinger](https://github.com/rustdesk/rustdesk/pull/17447): alternativ, atferd og kjent tidsbegrensning.

6.  [GitHub: PR #17442, skjul menyer i Custom Clients](https://github.com/rustdesk/rustdesk/pull/17442): alternativer og virkeområde for kamera, terminal og TCP-tunneling.

7.  [GitHub: PR #17476, macOS-filutklippstavle](https://github.com/rustdesk/rustdesk/pull/17476): tilbakeføring av eierkontrollen, krasjrapporter og 30-sekundersbegrensning.

8.  [GitHub: PR #17463, File-only-modus i Windows](https://github.com/rustdesk/rustdesk/pull/17463): avvisning av ikke tillatte utklippstavleformater.

9.  [GitHub: PR #17445, avviste tilkoblinger](https://github.com/rustdesk/rustdesk/pull/17445): ventetid for overføring av lukkeårsaken.

10.  [GitHub: PR #17421, Tab i snarveisopptakeren](https://github.com/rustdesk/rustdesk/pull/17421): tastaturfokus og opptak av snarveier.

11.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): ingen publiserte sikkerhetsråd 9. desember 2026.

12.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): fortsatt 1.1.16 fra 20. juli 2026.

13.  [RustDesk 1.5.4: Unix-IPC med peer-kontroll, Telegram-2FA uten TLS-reserve og installasjonsprogram uten brannmurregler](/blog/rustdesk-1-5-4): forrige utgivelsesstatus.
