---
title: "Tailscale 1.104.4 til 1.106.3: SSH- og Serve-rettinger, post-kvante-handshake"
navTitle: "Tailscale 1.106.3"
description: "Tailscale 1.104.4 til 1.104.7 lukker fire sårbarheter i Tailscale SSH og Serve, en rettighetseskalering i Windows-installasjonsprogrammet og en sårbarhet i Kubernetes Operators API-server-proxy. 1.106.3 beskytter WireGuard-handshakes med ML-KEM-768 og introduserer Windowed UI som beta i Windows. Oppdater klientene til 1.106.3."
date: "2026-12-03"
kategorie: "Nettverk og VPN"
timeToRead: "6 min. lesetid"
themen:
  - tailscale
  - vpn-fernzugriff
produkte:
  - "tailscale"
protokolle:
  - "releases"
  - "ssh"
  - "verschluesselung"
slug: "tailscale-1-104-4-til-1-106-3-ssh-og-serve-rettinger-post-kvante-handshake"
translationId: article-bf403f0f4a474256
translationOf: tailscale-1-106-3
url: https://rafaelpfister.ch/no/blog/tailscale-1-104-4-til-1-106-3-ssh-og-serve-rettinger-post-kvante-handshake
translationSourceHash: 3c34d8848adfc79004104863ec1a15a507d10fc94f208b909c215973bf0fb515
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T00:35:12.824Z
translationReview: automatic
---

# Tailscale 1.104.4 til 1.106.3: SSH- og Serve-rettinger, post-kvante-handshake

Tailscale har lansert klientversjonene 1.104.4, 1.104.5, 1.104.6, 1.104.7 og 1.106.3 mellom 28. oktober og 2. desember 2026. De fire patch-utgivelsene i 1.104-grenen retter sikkerhetsbulletengene TS-2026-014 til TS-2026-017 i Tailscale SSH og Tailscale Serve, en rettighetseskalering i Windows-installasjonsprogrammet, flere tilkoblingsproblemer samt bulletin TS-2026-018 med Kubernetes Operator 1.104.7. 1.106.3 er den nye stabile utgivelsen: WireGuard-handshakes mellom støttede peers bruker ML-KEM-768, Windows får Windowed UI som beta og nye policyer, i tillegg kommer rettinger for alle plattformer. Utgivelsene er relevante for alle som drifter Tailscale-klienter, særlig administratorer som bruker Tailscale SSH, Tailscale Serve eller Kubernetes Operator. Artikkelen [Hva er egentlig Tailscale, og hvilke fordeler har det sammenlignet med tradisjonelle VPN-forbindelser?](/blog/tailscale-vorteile-vpn) beskriver grunnleggende informasjon om Tailscale.

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| 1.104.4 | 28.10.2026 | Sikkerhetsutgivelse | TS-2026-014 til TS-2026-017 (Tailscale SSH og Serve) |
| 1.104.5 | 02.11.2026 | Patch-utgivelse | Rettighetsekalering i Windows-.exe-installasjonsprogrammet rettet, SSH- og Serve-rettinger |
| 1.104.6 | 10.11.2026 | Patch-utgivelse | Tilkoblingsproblemer ved inaktive forbindelser, etter Modern Standby (Windows) og med DNS (macOS) |
| 1.104.7 | 12.11.2026 | Patch-utgivelse | Go 1.27.4 (TLS-ClientHello-problem med middleboxes), Kubernetes Operator med retting for TS-2026-018 |
| 1.106.3 | 02.12.2026 | Stabil utgivelse | ML-KEM-768 i WireGuard-handshake, Windowed UI (beta) i Windows, nye policyer, rettinger for alle plattformer |

Ifølge endringsloggen ble 1.104.3 bare utgitt internt; 1.106.0, 1.106.1 og 1.106.2 var Release Candidates utelukkende for testing.

## Sikkerhetsrettinger i 1.104.4

Alle de fire bulletinene er datert 26. oktober 2026 og er rettet i 1.104.4. Tailscale oppgir verken CVE-numre, CVSS-verdier eller alvorlighetsgrad på bulletinsiden (per 3. desember 2026).

- **TS-2026-014, Unix-socket-videresending i Tailscale SSH:** Stikontrollen ble bare utført leksikalsk, og operasjonene kjørte som root. Via `ssh -L` var privilegerte forbindelser mulig, via `ssh -R` kunne sockets erstattes, og en race condition omgikk sti-allowlisten. Dermed kunne root-only-sockets som Docker-socketen eller den lokale API-socketen til `tailscaled` nås. Tailscale SSH er berørt når tilgangspolicyene tillater lokal eller ekstern videresending. Fra 1.104.4 kjører videresendingen i navnet til den autentiserte brukeren. Som workaround angir bulletinen miljøvariabelen `TS_SSH_DISABLE_FORWARDING=1` for `tailscaled`-tjenesten med påfølgende omstart; Tailscale SSH forblir aktiv.
- **TS-2026-015, tjenestenekt i Tailscale SSH:** Gjentatte Window-Change-meldinger og vedlagte miljøvariabler kunne få minneforbruket til `tailscaled` til å vokse ubegrenset, også etter at forbindelsen var avsluttet. Følgen er en OOM-kill av `tailscaled`, som avbryter alle forbindelser på noden. Dette forutsetter en autentisert SSH-sesjon som er tillatt av policyen.
- **TS-2026-016, Tailscale Serve med Unix-backender:** TCP-videresendinger til Unix-sockets kjørte som root, og symlink-beskyttelsen gjaldt bare ved lasting av konfigurasjonen. Via den lokale API-socketen var en fullstendig overtakelse av noden mulig, ifølge bulletinen. Berørt er noder der en lokal operatør kan skrive Serve-konfigurasjoner, eller lokale brukere har skrivetilgang til konfigurerte backend-stier. 1.104.4 kontrollerer backend-stiene på nytt ved hver forbindelse.
- **TS-2026-017, capabilities i Tailscale Serve:** En race condition ved parallelle HTTP/2-strømmer kunne gjøre at `Tailscale-App-Capabilities` fra ett mount havnet i forespørsler til et annet mount. Berørt er Serve med TLS og minst to mount med ulike capability-krav på samme node.

Kontroller i tailnet-policyen hvilke noder som tillater Tailscale SSH med videresending, og hvilke noder som har Serve konfigurert med Unix-socket-backender eller flere mount. Disse nodene bør oppdateres først.

## Windows-installasjonsprogram og tilkoblingsrettinger i 1.104.5 og 1.104.6

Ifølge endringsloggen retter 1.104.5 et problem i Windows-.exe-installasjonsprogrammet som kunne føre til rettighetseskalering under installasjonen. Eksisterende installasjoner trenger ifølge produsenten ikke å installeres på nytt. Tailscale oppgir ikke noe bulletin-nummer for dette. For alle plattformer retter 1.104.5 tilkoblingsstopp i Tailscale SSH, Serve og tsnet i nettverk med pakketap. SSH-sesjoner kobles ikke lenger fra når en Check Mode-godkjenning utløper, og SSH-omstarter henger ikke lenger. På macOS, iOS og tvOS er forbindelser mer pålitelige når nettverket rapporterer at et mål ikke kan nås.

1.104.6 retter et sjeldent tilkoblingsproblem ved inaktive forbindelser. I Windows gjenoppretter enheter uten Always On- eller Unattended-modus forbindelsen riktig etter oppvåkning fra Modern Standby. I macOS er feilhåndteringen ved flere Network Extensions forbedret, en race condition i DNS-konfigurasjonen rettet, og MagicDNS velger ikke lenger en suffiksbundet resolver som global resolver ved nettverksbytte.

## Go 1.27.4 og Kubernetes Operator i 1.104.7

Klienten 1.104.7 er bygget med Go 1.27.4. Dermed er et TLS-ClientHello-problem rettet, der bestemte middleboxes forstyrret forbindelser til Control Plane. Container-imaget 1.104.7 inneholder ingen endringer utover bibliotekoppdateringer.

Kubernetes Operator 1.104.7 retter TS-2026-018 fra 12. november 2026: API-server-proxyen identifiserte anropere subsidiært via headeren `X-Forwarded-For`. En vert uten egen Tailscale-identitet som kunne nås via en subnet route, kunne dermed utgi seg for å være en vilkårlig node i tailnettet, også en node med cluster-admin-rettigheter. Berørt er ProxyGroups med `spec.type: kube-apiserver` eller `k8s-proxy` i standalone-drift, når `acceptRoutes` er aktiv og en ACL-grant tillater forbindelser fra verter i subnett. Operatorens in-process-proxy er ikke berørt. Fra 1.104.7 gjelder bare kildeadressen til forbindelsen. Dersom verter fra subnettene kunne nå proxyen, anbefaler bulletinen å kontrollere Kubernetes-audit-loggene for uventede identiteter.

## Nyheter i 1.106.3 for alle plattformer

- **Post-kvante-beskyttelse:** WireGuard-handshakes mellom støttede peers bruker ML-KEM-768 (Noise IKhfs) som vern mot angrep av typen «store now, decrypt later».
- **Workload Identity Federation:** Automatisk opprettelse av ID-tokener støttes nå også for Microsoft Azure. Det nye flagget `auth-exchange-attempts` for `tailscale up` fastsetter hvor ofte tokenutvekslingen for Workload Identity Federation eller OAuth-klienter forsøkes.
- **Rettinger:** Klientlogger lastes opp igjen etter et nettverksutfall uten omstart av Tailscale, og `tailscale status` viser ikke lenger irrelevante health-advarsler ved oppstart.

Endringsloggen oppgir ikke hvilke peers som støtter ML-KEM-handshaken (per 3. desember 2026). Ifølge opplysningene gjelder beskyttelsen mellom peers som begge bruker en støttet versjon; eldre klienter i tailnettet drar ikke nytte av dette.

## Plattformspesifikke endringer i 1.106.3

### Windows

Windowed UI er tilgjengelig som beta på 64-bits enheter med Windows 10 versjon 1903 eller nyere, forutsatt at Side Loading er aktivert, og installeres som standard på egnede enheter. Den kan blokkeres med den nye policyen `HideWindowedUI`. Også ny i Windows er policyen `HiddenNetworkDevices`. Device Posture-advarsler og -varsler vises i Windowed UI. Tray-menyen tar i bruk endringer i `AlwaysOn.Enabled` uten omstart av klienten.

Blant rettingene er: en feil ved omstart av GUI under en oppgradering som kunne rulle tilbake hele oppgraderingen; en mislykket DNS-konfigurasjon når en annen prosess, som Windows DNS Client, hadde hosts-filen åpen; systempolicyer endret direkte i registeret, som `tailscale syspolicy reload` riktignok rapporterte, men først håndhevet etter omstart av tjenesten; og en klient som med aktiv policy `AlwaysOn.OverrideWithReason` feilaktig virket frakoblet etter oppstart. Utgående forbindelser, inkludert DNS-over-HTTPS, starter raskere på enheter med mange ruter eller nettverksgrensesnitt.

De som distribuerer Tailscale via policy og foreløpig ikke ønsker å innføre Windowed UI, kan sette `HideWindowedUI` før utrulling av 1.106.3.

### macOS

Administrerte konfigurasjoner fra MDM har nå forrang over lokale standardverdier som brukeren kan skrive; tidligere var det omvendt. Kontroller etter oppdateringen om MDM-profilene inneholder de ønskede verdiene. I tillegg er et oppstartsproblem på grunn av innstillingen «Launch Tailscale at login», valget av en suffiksspesifikk lokal resolver som global resolver av MagicDNS, en feil som gjorde at MagicSock ikke mottok pakker, og en DNS-cache som ikke ble tømt ved peer-endringer, rettet. Store Taildrop-overføringer krever mindre minne.

### Linux

Gjennomstrømningen øker når Tailscale kommuniserer med flere peers samtidig. `tailscale status` varsler igjen når en nyere versjon er tilgjengelig; den samme rettingen finnes også i Windows.

### iOS og tvOS

I iOS kan Tailscale brukes til innlogging på en tvOS-enhet, mens dette er standardmetoden i tvOS; QR-kode og Auth Key er fortsatt tilgjengelige via Play/Pause-knappen. Policyen `ExitNodesPicker=hide` skjuler Exit Node-velgeren i iOS. tvOS viser hurtighandlinger på Top Shelf for å koble til, bruke eller kjøre som Exit Node. På begge plattformene er DNS-cachen ved peer-endringer og en bufferfeil som kunne blokkere forbindelser, rettet. Bakgrunnsinformasjon om Exit Nodes finner du i artikkelen [Tailscale: Sammenligning av Exit Node og subnet routes](/blog/tailscale-exit-node-subnet-routes).

### Android

Launcher-snarveier for tilkobling og frakobling er tilgjengelige ved langt trykk på appikonet og kan brukes av automatiseringsapper. DNS-oppløsningen ved bytte mellom Wi-Fi og mobilnett er mer pålitelig. Rettet er et krasj i bakgrunnen, manglende backend-oppdateringer i store eller mye brukte tailnett og en enhetsliste som etter utlogging eller kontobytte viste enheter fra det forrige tailnettet.

## Kjente problemer

Endringsloggen oppgir ingen Known Issues for 1.104.4 til 1.106.3 (per 3. desember 2026). Kravet fra 1.104.1 gjelder fortsatt: macOS 13 Ventura eller nyere og iOS 16 eller nyere kreves. Om 1.106.3 endrer disse kravene, fremgår ikke av endringsloggen.

## Anbefalt fremgangsmåte

Oppdater klientene til 1.106.3. Minst 1.104.4 bør kjøre overalt, siden TS-2026-014 til TS-2026-017 er rettet der; noder med Tailscale SSH og videresending eller med Serve har prioritet. Frem til oppdateringen kan videresending i Tailscale SSH deaktiveres med `TS_SSH_DISABLE_FORWARDING=1` i miljøet til `tailscaled`, slik TS-2026-014 angir. Oppdater Kubernetes Operator til 1.104.7 eller nyere dersom ProxyGroups av typen `kube-apiserver` eller `k8s-proxy` med `acceptRoutes` er i bruk, og kontroller audit-loggene. I Windows bør du før utrulling av 1.106.3 avgjøre om Windowed UI skal blokkeres via `HideWindowedUI`; i macOS bør du etter oppdateringen kontrollere at MDM-verdiene fungerer som forventet. Endringslogg og bulletiner inneholder ingen opplysninger om avsluttet støtte for eldre klientversjoner (per 3. desember 2026).

## Kilder

1.  [Tailscale: Changelog](https://tailscale.com/changelog): oppføringer for 1.104.4, 1.104.5, 1.104.6, 1.104.7 og 1.106.3 med dato og endringer per plattform, samt informasjon om 1.104.3 og Release Candidates 1.106.0 til 1.106.2.

2.  [Tailscale: Security Bulletins](https://tailscale.com/security-bulletins): TS-2026-014 til TS-2026-017 (rettet i 1.104.4) og TS-2026-018 (rettet i 1.104.7) med beskrivelse, forutsetninger og tiltak.

3.  [Hva er egentlig Tailscale, og hvilke fordeler har det sammenlignet med tradisjonelle VPN-forbindelser?](/blog/tailscale-vorteile-vpn): Grunnleggende informasjon om Tailscale.

4.  [Tailscale: Sammenligning av Exit Node og subnet routes](/blog/tailscale-exit-node-subnet-routes): Bakgrunnsinformasjon om Exit Nodes og Subnet Routes.
