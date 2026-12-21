---
title: "Pi-hole 2026.12.0: FTL 6.9.1, Core 6.7 og Web 6.6.2 retter 21 sikkerhetssårbarheter"
navTitle: "Pi-hole 2026.12.0"
description: "Docker-imaget Pi-hole 2026.12.0 samler FTL v6.9.1, Core v6.7 og Web v6.6.2 og retter 21 sikkerhetsadvarsler, blant annet et krasj i FTL uten innlogging (CVSS 7.5). Oppdater raskt, og kontroller deretter midlertidig deaktivering av blokkering, SysV-installasjoner og katalogen til Web Interface."
date: "2026-12-20"
kategorie: "Nettverk og DNS"
timeToRead: "7 min lesetid"
themen:
  - smart-home-iot
produkte:
  - "pihole"
protokolle:
  - "releases"
  - "dns"
  - "container"
slug: "pi-hole-2026-12-0-ftl-6-9-1-core-6-7-og-web-6-6-2-retter-21-sikkerhetssarbarheter"
translationId: article-cd1f47c6ddb5325e
translationOf: pihole-2026-12-0
url: https://rafaelpfister.ch/no/blog/pi-hole-2026-12-0-ftl-6-9-1-core-6-7-og-web-6-6-2-retter-21-sikkerhetssarbarheter
translationSourceHash: 920fd94f9c6085945a6cdc115730f24d3aafcc0b25498ea8c7495460850f45a6
translationModel: gpt-5.6-terra
translatedAt: 2026-12-21T03:22:06.682Z
translationReview: automatic
---

# Pi-hole 2026.12.0: FTL 6.9.1, Core 6.7 og Web 6.6.2 retter 21 sikkerhetssårbarheter

Pi-hole publiserte Docker-imaget 2026.12.0 20. desember 2026. Det inneholder Pi-hole FTL v6.9.1, Pi-hole Core v6.7 og Web Interface v6.6.2, som ble publisert samme dag. Til sammen retter utgivelsene 21 sikkerhetsadvarsler i FTL, Core, Web Interface og Docker-imaget, hvorav sju med alvorlighetsgrad High (CVSS 7.1 til 7.5). Ifølge produsenten kan fire sårbarheter utnyttes uten innlogging, blant annet et krasj i FTL via nestet JSON, som stopper DNS, DHCP og Web Interface samtidig. Én sikkerhetsadvarsel gjelder den ufullstendige rettelsen av `files.gravity` fra forrige utgivelse. I tillegg endrer FTL og Core atferden ved midlertidig deaktivering av blokkering, på SysV-installasjoner og ved `pihole -up`. Utgivelsen er rettet mot alle som drifter Pi-hole, både i Docker-containere og som Bare Metal-installasjon. Forrige versjon er beskrevet i artikkelen om [Pi-hole 2026.11.0](/blog/pihole-2026-11-0).

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| Docker 2026.12.0 | 20.12.2026 | Image-utgivelse | samler FTL v6.9.1, Core v6.7 og Web v6.6.2; ukentlig Gravity-jobb kjører som `pihole`, Alpine 3.25.1, standard annonseblokkeringsliste på nye volumer |
| FTL v6.9.1 | 20.12.2026 | Patch-utgivelse | tolv sikkerhetsadvarsler (tre High), dnsmasq v2.93+73, midlertidig deaktivering av blokkering kun i minnet |
| Core v6.7 | 20.12.2026 | Minor-utgivelse | seks sikkerhetsadvarsler (tre High), `pihole -up` forutsetter en root-eid Web Interface-katalog, FTL-start under SysV via `setpriv` |
| Web v6.6.2 | 20.12.2026 | Patch-utgivelse | to sikkerhetsadvarsler (Low) om HTML-injeksjon |

Ifølge utgivelsesnotatene er FTL v6.9.1 en backport av rettelser fra grenen `development` til v6.9, uten arbeidet med v7. FTL v6.9.1 og Core v6.7 er samordnet: Først med Core v6.7 viser `pihole status` blokkeringsstatusen korrekt under en tidsbegrenset deaktivering.

## Sikkerhetsrettelser med alvorlighetsgrad High

Sikkerhetsadvarslene har vært publisert siden 20. desember 2026. De gjennomgåtte sikkerhetsadvarslene hadde ingen CVE-ID (per 20. desember 2026).

- **GHSA-x9cg-8x46-m9cp (FTL), CVSS 7.5:** FTL parser kroppen til hver API-forespørsel som JSON før innloggingen kontrolleres. Dypt nestede klammer fikk stakken til webservertrådene til å flyte over (CWE-674); hele prosessen `pihole-FTL` krasjet, og dermed også DNS, DHCP og Web Interface. Det kreves bare nettverkstilgang til webporten (som standard 80/443 på alle grensesnitt). FTL til og med 6.9 er berørt; dette er rettet i 6.9.1 med en worker-stakk på 1 MiB.
- **GHSA-6c3v-crx4-3m84 (FTL), CVSS 7.5:** Med `debug.api` aktivert skrev FTL sesjons-ID-er og CSRF-tokener til loggen, noe som muliggjorde overtakelse av en admin-sesjon. Loggingen av disse verdiene er fjernet.
- **GHSA-6pg7-pmq5-4h96 (FTL), CVSS 7.3:** `pihole-FTL --config` fulgte som root en manipulert symbolsk lenke i `/etc/pihole` og kunne overskrive filer. Filer opprettes nå uten å følge symbolske lenker.
- **GHSA-w7rx-qw93-3qff (Core), CVSS 7.3:** `pihole -up`, `pihole -r` og avinstalleringen kjørte git som root i katalogen som `webserver.paths.webroot` angir i `pihole.toml` (CWE-73). Den som kunne kjøre kode som brukeren `pihole`, kunne legge et repository der; hvis en administrator deretter startet `sudo pihole -up`, ble en angriperkommando kjørt som root. Core til og med 6.6 er berørt.
- **GHSA-f93f-5q2v-8j5p (Core), CVSS 7.2:** En ikke-numerisk listetype i en `gravity.db` importert via Teleporter ble evaluert som Bash-aritmetikk i `gravity.sh`. Med en admin-sesjon eller via en gjenopprettet sikkerhetskopi kunne kommandoer dermed kjøres som brukeren `pihole`. `gravity.sh` hopper nå over slike lister.
- **GHSA-vr2p-4hp8-g79m (Core), CVSS 7.2:** Rettelsen fra Core v6.6 for `files.gravity` var ufullstendig. En avledet sti ble fortsatt brukt ubeskyttet i to `sed`-skript og tillot kjøring av kommandoer som `pihole`. Stiene erstattes nå som ren tekst.
- **GHSA-hpcg-cr66-qwx8 (Docker), CVSS 7.1:** Root-crontaben i imaget videresendte utdata fra den ukentlige Gravity-oppdateringen til `/var/log/pihole/pihole_updateGravity.log`, en katalog til brukeren `pihole` (CWE-59). En symbolsk lenke plassert der lot root avkorte og overskrive vilkårlige filer. Det kreves at kode kan kjøres som `pihole` i containeren. Images til og med 2026.11.0 er berørt; fra 2026.12.0 kjører jobben som `pihole`. Cron-malen for Bare Metal-installasjoner er ifølge sikkerhetsadvarselen ikke berørt.

## Sikkerhetsrettelser med alvorlighetsgrad Medium

- **GHSA-98xj-5r5x-f23f (FTL), CVSS 5.9:** Heap-overløp ved omskriving av et blokkert CNAME-svar med EDNS0. Ifølge produsenten kan dette utnyttes uten innlogging.
- **GHSA-26pj-8pxh-x5rj (FTL), CVSS 5.9:** Krasj i FTL v6.7 til v6.9 ved et regex-svar `;reply=CNAME` på grunn av en ugyldig peker. Kun regex-filtre med dette målet er berørt.
- **GHSA-rq38-vgp4-7mff (FTL), CVSS 6.6:** En loggsti under `/proc/self/root` omgåtte kontrollen av webroten og tillot Lua-kjøring som root.
- **GHSA-6xgq-xmm6-w3c4 (FTL), CVSS 4.3:** Svar uten innlogging kunne fylle delt minne til FTL avsluttet seg.
- **GHSA-v533-5hm8-mf45 (Core), CVSS 6.7:** `pihole -r` og `pihole -up` kjørte `git reset --hard` og `chmod -R` som root på katalogen angitt i `pihole.toml`, uten å kontrollere om det var Web Interface.
- **GHSA-x2mh-9q5v-9x64 (Core), CVSS 5.0:** `pihole -d` leste fortsatt konfigurerte loggstier utenfor `/var/log/pihole` som root; rettelsen fra Core v6.6 dekket kun denne katalogen.
- **GHSA-83v3-2gr8-2982 (Core), CVSS 4.4:** På systemer uten systemd eller OpenRC satte SysV-init-skriptet capability-ene til FTL som fil-capability-er på en binærfil som alle kunne kjøre; dermed fikk enhver lokal bruker dem. FTL starter nå via `setpriv` med Ambient Capabilities.

## Sikkerhetsrettelser med alvorlighetsgrad Low

- **GHSA-gf3w-7wxc-j4qx (FTL), CVSS 2.5:** På SysV-installasjoner kunne alle skrive til den egendefinerte DNS-listen fordi FTL tilbakestilte umask.
- **GHSA-vq9w-xj6w-rh9q (FTL), CVSS 3.8:** En Teleporter-import i v5-format ignorerte `misc.readOnly`. Importer avvises nå i skrivebeskyttet modus.
- **GHSA-p3p4-4hfw-mmww (FTL), CVSS 3.3:** Det fantes ingen sperre for 2FA-koder. Etter ti ugyldige koder sperres innloggingen nå.
- **GHSA-g8j4-29cw-fhvc (FTL), CVSS 3.1:** En innlogging under en passordendring kunne lykkes med det gamle passordet.
- **GHSA-mr56-6wh4-727j (FTL), CVSS 3.1:** Med `debug.api` ble passord-hasher og salt logget og var lesbare for skrivebeskyttede app-sesjoner.
- **GHSA-hvwr-4qf7-6223 og GHSA-g47g-4gqx-cmf6 (Web), hver CVSS 2.8:** HTML-injeksjon i versjonsvisningen i footeren og i tabellen over DHCP-leaser av en lokal bruker `pihole`. Web v6.6.2 maskerer begge utdataene.

Hvis du har aktivert `debug.api` og delt logger, gjelder GHSA-6c3v-crx4-3m84 og GHSA-mr56-6wh4-727j også disse loggene. Utgivelsesnotatene og blogginnlegget inneholder ingen anbefaling om å endre passord (per 20. desember 2026).

## Endret atferd etter oppdateringen

- **Midlertidig deaktivering av blokkering:** FTL v6.9.1 holder nå en tidsbegrenset deaktivering kun i minnet. Tidligere ble den skrevet til `pihole.toml`; en omstart før timeren utløp lot blokkeringen være permanent deaktivert. En omstart avslutter nå deaktiveringen. Mens timeren går, viser `dns.blocking.active` og `GET /api/config/dns/blocking/active` den konfigurerte verdien, mens `GET /api/dns/blocking` viser den faktiske. Innstilling av `active = true` får først virkning når timeren er utløpt.
- **DNS-cache:** Deaktivering av blokkering tømmer ikke lenger DNS-cachen; aktivering tømmer den fortsatt.
- **SysV-installasjoner:** Uten systemd eller OpenRC starter ikke FTL hvis en nødvendig capability ikke kan gis. Tjenesten oppgir hvilke som mangler.
- **`pihole -up`, `pihole -r` og avinstallering:** Katalogen til Web Interface må være en root-eid checkout, ellers nekter kommandoene å kjøre. Pi-hole-skriptene installeres dessuten med root som eier.
- **Docker:** Den ukentlige Gravity-jobben kjører som `pihole` i stedet for som root. Nye volumer får standard annonseblokkeringsliste i Gravity-databasen.

Etter oppdateringen bør du kontrollere skript eller integrasjoner som midlertidig deaktiverer blokkering via API-et og evaluerer `dns.blocking.active`: For den faktiske tilstanden er `GET /api/dns/blocking` avgjørende. På SysV-installasjoner bør du kontrollere etter oppdateringen at FTL har startet.

## DNS og andre rettelser i FTL v6.9.1

Den innebygde dnsmasq er på v2.93+73 og inneholder rettelser fra upstream-grenen `master` for DNSSEC-validering og minnetilganger utenfor grensene. FTL besvarer nå regex-treff med `;reply=CNAME` med `NOERROR`. Forespørsler som skal forkastes, forkastes også over TCP, og doble forespørsler mottar svaret på nytt. FTL kontrollerer nå hvert domene i en CNAME-kjede fra cachen. Listeoppføringer med avsluttende punkt ble tidligere regnet som gyldige, men aldri brukt; de gjelder nå. Andre rettelser gjelder tellefeil ved doble forespørsler og ved blokksider fra upstream besvart fra cache samt gjenbrukte ID-er for domener og klienter med `database.DBimport = false`.

For webserveren overføres ikke lenger lytteportene til forkede TCP-workers, og en stoppet webserver uten port henger ikke lenger. `GET /api/config`- og `PATCH`-svar kunne lese en verdi som en samtidig endring allerede hadde frigitt. WAL-gjenopprettingen etter en uryddig stopp vises ikke lenger som en feil i loggen. Utgivelsesnotatene nevner ingen DHCP-endringer utover dnsmasq-oppdateringen.

## Endringer i Core v6.7 og Docker-imaget

Core v6.7 forhindrer parallelle kjøringer av `pihole -g`, retter gjenoppretting av sikkerhetskopi og tar med listeendringer som gjøres mens en Gravity-kjøring pågår. `pihole status` henter nå blokkeringsstatusen fra FTL, og `pihole tail` behandler loggstier med mellomrom. Cron-jobber for brukeren `pihole` kjører også med cronie fordi cron-filen setter `HOME=/`. Migreringskoden for Gravity-databaser før v5 er fjernet.

Docker-imaget er basert på Alpine 3.25.1 og oppretter SBOM-attestasjoner med BuildKit under byggingen.

## Anbefalt fremgangsmåte

Oppdater til Docker-imaget 2026.12.0 eller, for Bare Metal-installasjoner, til FTL v6.9.1, Core v6.7 og Web v6.6.2. Produsenten oppgir oppdateringen som det viktigste tiltaket fordi fire sårbarheter kan utnyttes uten innlogging. Hvis Web Interface i Pi-hole er tilgjengelig fra internett eller fra ikke-klarerte nettverk, berører GHSA-x9cg-8x46-m9cp deg direkte. Opprett først en sikkerhetskopi med Teleporter (Settings, Teleporter i Web Interface eller `pihole-FTL --teleporter`) og les endringsloggene, slik produsenten anbefaler. Oppdater Bare Metal-installasjoner med `pihole -up`; katalogen til Web Interface må være en root-eid checkout for dette. I containeren er `pihole -up` og `pihole -r` deaktivert ifølge dokumentasjonen; der erstatter du imaget og beholder volumene. Med Docker Compose kjører du følgende kommandoer i katalogen til `docker-compose.yml` ifølge dokumentasjonen:

```bash
docker compose pull
docker compose down
docker compose up -d
```

For installasjoner med `docker run` angir dokumentasjonen `docker pull pihole/pihole:latest`, deretter `docker stop pihole` og `docker rm pihole` og en ny `docker run` med de tidligere argumentene. Verken utgivelsesnotatene eller blogginnlegget nevner kjente problemer eller supportfrister; artikkelen om 2026.11.0 inneholdt heller ingen åpne punkter (per 20. desember 2026).

## Kilder

1.  [GitHub: pi-hole/docker-pi-hole Release 2026.12.0](https://github.com/pi-hole/docker-pi-hole/releases/tag/2026.12.0): Utgivelsesnotater for Docker-imaget med komponentversjoner, Docker-endringer og liste over de 21 sikkerhetsadvarslene.

2.  [GitHub: pi-hole/FTL Release v6.9.1](https://github.com/pi-hole/FTL/releases/tag/v6.9.1): tolv sikkerhetsadvarsler, atferdsendringer ved deaktivering av blokkering, dnsmasq v2.93+73, DNS- og webserver-rettelser.

3.  [GitHub: pi-hole/pi-hole Release v6.7](https://github.com/pi-hole/pi-hole/releases/tag/v6.7): seks Core-sikkerhetsadvarsler, forutsetning for pihole -up, endringer for SysV og Gravity.

4.  [GitHub: pi-hole/web Release v6.6.2](https://github.com/pi-hole/web/releases/tag/v6.6.2): to sikkerhetsadvarsler om HTML-injeksjon og mindre rettelser.

5.  [GitHub Advisory GHSA-x9cg-8x46-m9cp](https://github.com/pi-hole/FTL/security/advisories/GHSA-x9cg-8x46-m9cp): Krasj i FTL uten innlogging via nestet JSON, CVSS 7.5, berørte versjoner til og med 6.9.

6.  [GitHub Advisory GHSA-w7rx-qw93-3qff](https://github.com/pi-hole/pi-hole/security/advisories/GHSA-w7rx-qw93-3qff): git som root i en sti fra pihole.toml, CVSS 7.3, forutsetninger.

7.  [GitHub Advisory GHSA-hpcg-cr66-qwx8](https://github.com/pi-hole/docker-pi-hole/security/advisories/GHSA-hpcg-cr66-qwx8): Symbolsk lenke i loggkatalogen til Gravity-jobben i Docker-imaget, CVSS 7.1, Bare Metal ikke berørt.

8.  [Pi-hole Blog: Pi-hole FTL v6.9.1, Core v6.7, Web v6.6.2 and Docker 2026.12.0 released](https://pi-hole.net/blog/2026/12/20/pi-hole-ftl-v6-9-1-core-v6-7-web-v6-6-2-and-docker-2026-12-0-released/): Kunngjøring med oppdateringsanvisninger, Teleporter-sikkerhetskopi og prioritering av sårbarheter uten innlogging.

9.  [Pi-hole Docs: Upgrading Pi-hole in Docker](https://docs.pi-hole.net/docker/upgrading/): Oppdateringskommandoer for Docker Compose og docker run, pihole -up deaktivert i containeren.
