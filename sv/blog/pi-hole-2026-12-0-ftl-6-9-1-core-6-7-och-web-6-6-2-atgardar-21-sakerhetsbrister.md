---
title: "Pi-hole 2026.12.0: FTL 6.9.1, Core 6.7 och Web 6.6.2 åtgärdar 21 säkerhetsbrister"
navTitle: "Pi-hole 2026.12.0"
description: "Docker-avbildningen Pi-hole 2026.12.0 samlar FTL v6.9.1, Core v6.7 och Web v6.6.2 och åtgärdar 21 säkerhetsråd, däribland en krasch i FTL utan inloggning (CVSS 7.5). Uppdatera snarast och kontrollera sedan tillfällig avaktivering av blockering, SysV-installationer och katalogen för webbgränssnittet."
date: "2026-12-20"
kategorie: "Nätverk och DNS"
timeToRead: "7 min läsning"
themen:
  - smart-home-iot
produkte:
  - "pihole"
protokolle:
  - "releases"
  - "dns"
  - "container"
slug: "pi-hole-2026-12-0-ftl-6-9-1-core-6-7-och-web-6-6-2-atgardar-21-sakerhetsbrister"
translationId: article-cd1f47c6ddb5325e
translationOf: pihole-2026-12-0
url: https://rafaelpfister.ch/sv/blog/pi-hole-2026-12-0-ftl-6-9-1-core-6-7-och-web-6-6-2-atgardar-21-sakerhetsbrister
translationSourceHash: 920fd94f9c6085945a6cdc115730f24d3aafcc0b25498ea8c7495460850f45a6
translationModel: gpt-5.6-terra
translatedAt: 2026-12-21T03:21:16.537Z
translationReview: automatic
---

# Pi-hole 2026.12.0: FTL 6.9.1, Core 6.7 och Web 6.6.2 åtgärdar 21 säkerhetsbrister

Pi-hole publicerade Docker-avbildningen 2026.12.0 den 20 december 2026. Den innehåller Pi-hole FTL v6.9.1, Pi-hole Core v6.7 och Web Interface v6.6.2, som släpptes samma dag. Tillsammans åtgärdar releaserna 21 säkerhetsråd i FTL, Core, Web Interface och Docker-avbildningen, varav sju med allvarlighetsgraden High (CVSS 7.1 till 7.5). Enligt tillverkaren kan fyra sårbarheter utnyttjas utan inloggning, däribland en krasch i FTL via kapslad JSON som stoppar DNS, DHCP och Web Interface samtidigt. Ett säkerhetsråd gäller den ofullständiga fixen för `files.gravity` från föregående release. Dessutom ändrar FTL och Core beteendet vid tillfällig avaktivering av blockering, på SysV-installationer och vid `pihole -up`. Releasen riktar sig till alla Pi-hole-operatörer, både i Docker-containrar och som Bare-Metal-installationer. Föregående version beskrivs i artikeln om [Pi-hole 2026.11.0](/blog/pihole-2026-11-0).

## Versionerna i korthet

| Version | Datum | Typ | Huvudpunkter |
|---|---|---|---|
| Docker 2026.12.0 | 20.12.2026 | Image-release | samlar FTL v6.9.1, Core v6.7 och Web v6.6.2; veckovisa Gravity-jobbet körs som `pihole`, Alpine 3.25.1, standard-Adlist på nya volymer |
| FTL v6.9.1 | 20.12.2026 | Patch-release | tolv säkerhetsråd (tre High), dnsmasq v2.93+73, tillfällig avaktivering av blockering endast i arbetsminnet |
| Core v6.7 | 20.12.2026 | Minor-release | sex säkerhetsråd (tre High), `pihole -up` förutsätter en root-ägd katalog för webbgränssnittet, FTL-start under SysV via `setpriv` |
| Web v6.6.2 | 20.12.2026 | Patch-release | två säkerhetsråd (Low) om HTML-injektion |

Enligt release notes är FTL v6.9.1 en backport av fixar från grenen `development` till v6.9, utan arbetet med v7. FTL v6.9.1 och Core v6.7 är samordnade: först med Core v6.7 visar `pihole status` blockeringsstatusen korrekt under en tidsbegränsad avaktivering.

## Säkerhetsfixar med allvarlighetsgraden High

Säkerhetsråden har publicerats sedan den 20 december 2026. För de granskade säkerhetsråden hade ingen CVE-ID tilldelats (status 20 december 2026).

- **GHSA-x9cg-8x46-m9cp (FTL), CVSS 7.5:** FTL tolkar brödtexten i varje API-begäran som JSON innan inloggningen kontrolleras. Djupt kapslade parenteser överfyllde stacken hos webbservertrådarna (CWE-674); hela processen `pihole-FTL` kraschade, liksom DNS, DHCP och Web Interface. Enda förutsättningen är nätverksåtkomst till webbporten (som standard 80/443 på alla gränssnitt). FTL upp till 6.9 påverkas, åtgärdat i 6.9.1 med en worker-stack på 1 MiB.
- **GHSA-6c3v-crx4-3m84 (FTL), CVSS 7.5:** Med `debug.api` aktiverat skrev FTL sessions-ID:n och CSRF-token till loggen, vilket möjliggjorde övertagande av en administratörssession. Loggningen av dessa värden har tagits bort.
- **GHSA-6pg7-pmq5-4h96 (FTL), CVSS 7.3:** `pihole-FTL --config` följde som root en förberedd symbolisk länk i `/etc/pihole` och kunde skriva över filer. Filer skapas nu utan att följa symboliska länkar.
- **GHSA-w7rx-qw93-3qff (Core), CVSS 7.3:** `pihole -up`, `pihole -r` och avinstallationen körde git som root i katalogen som `webserver.paths.webroot` anger i `pihole.toml` (CWE-73). Den som kunde köra kod som användaren `pihole` kunde placera ett repository där; om en administratör sedan startade `sudo pihole -up`, kördes ett kommando från angriparen som root. Core upp till 6.6 påverkas.
- **GHSA-f93f-5q2v-8j5p (Core), CVSS 7.2:** En icke-numerisk listtyp i en `gravity.db` som importerats via Teleporter utvärderades som Bash-aritmetik i `gravity.sh`. Med en administratörssession eller via en återställd säkerhetskopia gick det därmed att köra kommandon som användaren `pihole`. `gravity.sh` hoppar nu över sådana listor.
- **GHSA-vr2p-4hp8-g79m (Core), CVSS 7.2:** Fixen från Core v6.6 för `files.gravity` var ofullständig. En sökväg härledd från den användes fortfarande oskyddat i två `sed`-skript och tillät körning av kommandon som `pihole`. Sökvägarna ersätts nu som ren text.
- **GHSA-hpcg-cr66-qwx8 (Docker), CVSS 7.1:** Image-avbildningens root-crontab omdirigerade utdata från den veckovisa Gravity-uppdateringen till `/var/log/pihole/pihole_updateGravity.log`, en katalog för användaren `pihole` (CWE-59). En symbolisk länk som placerades där kunde få root att trunkera och skriva över godtyckliga filer. Förutsättningen är kodkörning som `pihole` i containern. Images fram till 2026.11.0 påverkas; från 2026.12.0 körs jobbet som `pihole`. Cron-mallen för Bare-Metal-installationer påverkas enligt säkerhetsrådet inte.

## Säkerhetsfixar med allvarlighetsgraden Medium

- **GHSA-98xj-5r5x-f23f (FTL), CVSS 5.9:** Heap-överflöde vid omskrivning av ett blockerat CNAME-svar med EDNS0. Enligt tillverkaren kan det utnyttjas utan inloggning.
- **GHSA-26pj-8pxh-x5rj (FTL), CVSS 5.9:** Krasch i FTL v6.7 till v6.9 vid ett regex-svar `;reply=CNAME` på grund av en ogiltig pekare. Endast regex-filter med detta mål påverkas.
- **GHSA-rq38-vgp4-7mff (FTL), CVSS 6.6:** En logsökväg under `/proc/self/root` kringgick kontrollen av webbrooten och tillät Lua-körning som root.
- **GHSA-6xgq-xmm6-w3c4 (FTL), CVSS 4.3:** Svar utan inloggning kunde fylla det delade minnet tills FTL avslutades.
- **GHSA-v533-5hm8-mf45 (Core), CVSS 6.7:** `pihole -r` och `pihole -up` körde `git reset --hard` och `chmod -R` som root på katalogen som anges i `pihole.toml`, utan att kontrollera om det är Web Interface.
- **GHSA-x2mh-9q5v-9x64 (Core), CVSS 5.0:** `pihole -d` läste fortfarande konfigurerade logsökvägar utanför `/var/log/pihole` som root; fixen från Core v6.6 täckte endast denna katalog.
- **GHSA-83v3-2gr8-2982 (Core), CVSS 4.4:** På system utan systemd eller OpenRC satte SysV-init-skriptet FTL:s capabilities som file capabilities på en binär som alla kunde köra; därmed fick varje lokal användare dem. FTL startar nu via `setpriv` med Ambient Capabilities.

## Säkerhetsfixar med allvarlighetsgraden Low

- **GHSA-gf3w-7wxc-j4qx (FTL), CVSS 2.5:** På SysV-installationer var Custom-DNS-listan skrivbar för alla eftersom FTL återställde umask.
- **GHSA-vq9w-xj6w-rh9q (FTL), CVSS 3.8:** En Teleporter-import i v5-format ignorerade `misc.readOnly`. Importer avvisas nu i skrivskyddat läge.
- **GHSA-p3p4-4hfw-mmww (FTL), CVSS 3.3:** Det fanns ingen spärr för 2FA-koder. Efter tio ogiltiga koder spärras inloggningen nu.
- **GHSA-g8j4-29cw-fhvc (FTL), CVSS 3.1:** En inloggning under ett lösenordsbyte kunde lyckas med det gamla lösenordet.
- **GHSA-mr56-6wh4-727j (FTL), CVSS 3.1:** Med `debug.api` loggades lösenordshashar och salter och var läsbara för skrivskyddade app-sessioner.
- **GHSA-hvwr-4qf7-6223 och GHSA-g47g-4gqx-cmf6 (Web), vardera CVSS 2.8:** HTML-injektion i versionsvisningen i sidfoten och i tabellen över DHCP-leases genom en lokal användare `pihole`. Web v6.6.2 escaper båda utdata.

Om du har aktiverat `debug.api` och delat loggar, berör GHSA-6c3v-crx4-3m84 och GHSA-mr56-6wh4-727j även dessa loggar. Release notes och blogginlägget innehåller ingen rekommendation om lösenordsbyte (status 20 december 2026).

## Ändrat beteende efter uppdateringen

- **Tillfällig avaktivering av blockering:** FTL v6.9.1 behåller en tidsbegränsad avaktivering endast i arbetsminnet. Tidigare skrevs den till `pihole.toml`; en omstart innan timern löpte ut lämnade blockeringen permanent avaktiverad. En omstart avslutar nu avaktiveringen. Medan timern kör visar `dns.blocking.active` och `GET /api/config/dns/blocking/active` det konfigurerade värdet, medan `GET /api/dns/blocking` visar det faktiska värdet. Att sätta `active = true` får effekt först när timern har löpt ut.
- **DNS-cache:** Avaktivering av blockering tömmer inte längre DNS-cachen; aktivering tömmer den fortfarande.
- **SysV-installationer:** Utan systemd eller OpenRC startar FTL inte om en nödvändig capability inte kan beviljas. Tjänsten anger vilka som saknas.
- **`pihole -up`, `pihole -r` och avinstallation:** Katalogen för Web Interface måste vara en root-ägd checkout, annars vägrar kommandona att köras. Pi-hole-skripten installeras dessutom med root som ägare.
- **Docker:** Det veckovisa Gravity-jobbet körs som `pihole` i stället för som root. Nya volymer får standard-Adlist i Gravity-databasen.

Kontrollera efter uppdateringen skript eller integrationer som tillfälligt avaktiverar blockering via API:t och utvärderar `dns.blocking.active`: för det faktiska tillståndet är `GET /api/dns/blocking` avgörande. På SysV-installationer bör du kontrollera efter uppdateringen att FTL har startat.

## DNS och ytterligare fixar i FTL v6.9.1

Den inbäddade dnsmasq använder v2.93+73 och innehåller fixar från upstream-grenen `master` för DNSSEC-validering och för minnesåtkomst utanför gränserna. Regex-träffar med `;reply=CNAME` besvarar FTL nu med `NOERROR`. Frågor som ska kasseras kasseras även via TCP och dubblettfrågor får svaret på nytt. FTL kontrollerar nu varje domän i en CNAME-kedja från cachen. Listposter med avslutande punkt räknades tidigare som giltiga men tillämpades aldrig; de fungerar nu. Ytterligare fixar gäller räkningsfel vid dubblettfrågor och vid blockeringssidor från upstream som besvaras ur cachen, samt återanvända ID:n för domäner och klienter med `database.DBimport = false`.

Hos webbservern skickas lyssningsportarna inte längre till forkade TCP-workers, och en stoppad webbserver utan port hänger inte längre. `GET /api/config`- och `PATCH`-svar kunde läsa ett värde som en samtidig ändring redan hade frigjort. WAL-återställning efter ett orent stopp visas inte längre som ett fel i loggen. Utöver dnsmasq-uppdateringen nämner release notes inga ändringar för DHCP.

## Ändringar i Core v6.7 och Docker-avbildningen

Core v6.7 förhindrar parallella körningar av `pihole -g`, åtgärdar återställning av säkerhetskopior och tar över liständringar som görs under en Gravity-körning. `pihole status` hämtar nu blockeringsstatus från FTL, och `pihole tail` hanterar logsökvägar med mellanslag. Cron-jobb för användaren `pihole` fungerar även med cronie eftersom cron-filen sätter `HOME=/`. Migreringskoden för Gravity-databaser före v5 har tagits bort.

Docker-avbildningen baseras på Alpine 3.25.1 och skapar SBOM-attesteringar med BuildKit vid bygget.

## Rekommenderat tillvägagångssätt

Uppdatera till Docker-avbildningen 2026.12.0 respektive FTL v6.9.1, Core v6.7 och Web v6.6.2 för Bare-Metal-installationer. Tillverkaren anger uppdateringen som den viktigaste åtgärden eftersom fyra sårbarheter kan utnyttjas utan inloggning. Om Pi-holes Web Interface är åtkomligt från internet eller från opålitliga nätverk berör GHSA-x9cg-8x46-m9cp dig direkt. Skapa först en säkerhetskopia med Teleporter (Settings, Teleporter i Web Interface eller `pihole-FTL --teleporter`) och läs changeloggarna, som tillverkaren rekommenderar. Uppdatera Bare-Metal-installationer med `pihole -up`; katalogen för Web Interface måste för detta vara en root-ägd checkout. I containern är `pihole -up` och `pihole -r` enligt dokumentationen avaktiverade; där byter du ut avbildningen och behåller volymerna. Med Docker Compose kör du enligt dokumentationen följande kommandon i katalogen för `docker-compose.yml`:

```bash
docker compose pull
docker compose down
docker compose up -d
```

För installationer med `docker run` anger dokumentationen `docker pull pihole/pihole:latest`, därefter `docker stop pihole` och `docker rm pihole` samt en ny `docker run` med de tidigare argumenten. Varken release notes eller blogginlägget nämner Known Issues eller supportperioder; artikeln om 2026.11.0 innehöll heller inga öppna punkter (status 20 december 2026).

## Källor

1.  [GitHub: pi-hole/docker-pi-hole Release 2026.12.0](https://github.com/pi-hole/docker-pi-hole/releases/tag/2026.12.0): Release notes för Docker-avbildningen med komponentversioner, Docker-ändringar och listan över de 21 säkerhetsråden.

2.  [GitHub: pi-hole/FTL Release v6.9.1](https://github.com/pi-hole/FTL/releases/tag/v6.9.1): tolv säkerhetsråd, beteendeförändringar vid avaktivering av blockering, dnsmasq v2.93+73, DNS- och webbserverfixar.

3.  [GitHub: pi-hole/pi-hole Release v6.7](https://github.com/pi-hole/pi-hole/releases/tag/v6.7): sex Core-säkerhetsråd, förutsättning för pihole -up, ändringar för SysV och Gravity.

4.  [GitHub: pi-hole/web Release v6.6.2](https://github.com/pi-hole/web/releases/tag/v6.6.2): två säkerhetsråd om HTML-injektion och mindre fixar.

5.  [GitHub Advisory GHSA-x9cg-8x46-m9cp](https://github.com/pi-hole/FTL/security/advisories/GHSA-x9cg-8x46-m9cp): krasch i FTL utan inloggning via kapslad JSON, CVSS 7.5, berörda versioner upp till 6.9.

6.  [GitHub Advisory GHSA-w7rx-qw93-3qff](https://github.com/pi-hole/pi-hole/security/advisories/GHSA-w7rx-qw93-3qff): git som root i en sökväg från pihole.toml, CVSS 7.3, förutsättningar.

7.  [GitHub Advisory GHSA-hpcg-cr66-qwx8](https://github.com/pi-hole/docker-pi-hole/security/advisories/GHSA-hpcg-cr66-qwx8): symbolisk länk i loggkatalogen för Gravity-jobbet i Docker-avbildningen, CVSS 7.1, Bare-Metal påverkas inte.

8.  [Pi-hole Blog: Pi-hole FTL v6.9.1, Core v6.7, Web v6.6.2 and Docker 2026.12.0 released](https://pi-hole.net/blog/2026/12/20/pi-hole-ftl-v6-9-1-core-v6-7-web-v6-6-2-and-docker-2026-12-0-released/): tillkännagivande med uppdateringsanvisningar, Teleporter-säkerhetskopia och prioritering av sårbarheterna utan inloggning.

9.  [Pi-hole Docs: Upgrading Pi-hole in Docker](https://docs.pi-hole.net/docker/upgrading/): uppdateringskommandon för Docker Compose och docker run, pihole -up är avaktiverat i containern.
