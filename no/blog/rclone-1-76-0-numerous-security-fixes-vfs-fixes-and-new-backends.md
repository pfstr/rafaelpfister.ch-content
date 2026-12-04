---
title: "Rclone 1.76.0: en rekke sikkerhetsfikser, VFS-fikser og nye backender"
navTitle: "Rclone 1.76.0"
description: "Rclone 1.76.0 fra 6. november 2026 lukker sikkerhetshull i serve, rc og flere backender, inkludert et Auth-Proxy-hull i serve sftp med CVSS 8.1, retter fem feil i VFS-laget og blokkerer HTTPS-til-HTTP-omdirigeringer som standard. Operatører av monteringer, serve-tjenester og rc bør oppdatere og kontrollere de endrede standardinnstillingene."
date: "2026-11-11"
kategorie: "Rclone"
timeToRead: "7 min. lesetid"
themen:
  - rclone
produkte:
  - "rclone"
protokolle:
  - "releases"
  - "storage"
slug: "rclone-1-76-0-numerous-security-fixes-vfs-fixes-and-new-backends"
translationId: article-aa7be1fdff77b8cc
translationOf: rclone-1-76-0
translationSourceHash: 656ec69634638a0e21e69f2fbabe362ea68c2f0c24f793223bf6218d16ad132a
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:34:52.437Z
translationReview: automatic
url: https://rafaelpfister.ch/no/blog/rclone-1-76-0-numerous-security-fixes-vfs-fixes-and-new-backends
---

# Rclone 1.76.0: en rekke sikkerhetsfikser, VFS-fikser og nye backender

Rclone 1.76.0 ble lansert 6. november 2026, omtrent fire uker etter 1.75.2 (9. oktober 2026). Changeloggen har tjue oppføringer i seksjonen Security, inkludert et hull i Auth-Proxyen til `rclone serve sftp` med CVSS 8.1, lekkasjer av påloggingsopplysninger ved omdirigeringer i backendene Swift, NetStorage, Seafile og Ulozto samt flere symlink-utbrudd i backenden `local`. I tillegg kommer fem fikser i VFS-laget, som brukes av `rclone mount` og serve-kommandoene, utvidelser av S3-backenden, to nye backender (Dosya og Infomaniak kDrive) og den nye kommandoen `index`. Enkelte standardinnstillinger endres: HTTPS-til-HTTP-omdirigeringer avvises, Multipath-TCP-lyttere er deaktivert, og glob-mønstre i filtre evalueres strengere. Utgivelsen er relevant for alle som bruker Rclone til monteringer, synkronisering, sikkerhetskopiering eller som server med `rclone serve` og `rclone rcd`. Bakgrunn om monteringer i containere finnes i artikkelen [Drift av Rclone-monteringer i Docker på en pålitelig måte](/blog/rclone-mount-in-docker-container).

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| 1.76.0 | 06.11.2026 | Feature-utgivelse | Sikkerhetsfikser i serve sftp (CVSS 8.1), rc, lib/http, local og fire backender; Go 1.27.3; fem VFS-fikser; omdirigeringsbeskyttelse `--allow-https-downgrade`; nye backender Dosya og Infomaniak kDrive; kommandoen `index` |

Den hittil høyeste versjonen var 1.75.2. Det fantes ingen patch-utgivelse 1.76.x frem til 11. november 2026.

## Sikkerhetsfikser med advisory

Følgende sårbarheter publiserte Rclone-prosjektet 6. november 2026 som GitHub Security Advisory. Alle oppgir 1.76.0 som patchet versjon, og ingen har fått CVE-ID (per 11. november 2026, markert som «CVE-PENDING» i changeloggen).

- **GHSA-66qv-66mg-9h74, CVSS 8.1 (High):** Ved `rclone serve sftp` med `--auth-proxy` inneholdt cache-nøkkelen til Auth-Proxyen ikke typen autentisering. En kjent Public Key kunne dermed gjenbrukes som passord dersom Auth-Proxyen behandler nøkkel- og passordautentisering forskjellig, angriper og offer bruker samme brukernavn og samme klient-IP, og cache-oppføringen fortsatt er gyldig (standard er 300 sekunders inaktivitet). Samme klient-IP-er forekommer for eksempel bak NAT, en bastion-host eller en load balancer. Andre serve-protokoller er ifølge advisoryet ikke berørt. Feltet for berørte versjoner oppgir «>= 1.51.0, <= 1.76.0», mens feltet for patchet versjon oppgir 1.76.0; avgjørende er fiksoppføringen i changeloggen for 1.76.0.
- **GHSA-vmgx-g9c5-669p, CVSS 4.2:** Ved `serve sftp`, `serve ftp`, `serve http` og `serve webdav` med `--auth-proxy` virket ikke en tilbakekalling i Auth-Proxyen så lenge et bufret svar eksisterte. Fra 1.76.0 trer en tilbakekalling i kraft innen fem minutter. `serve s3` er ikke berørt.
- **GHSA-hwj7-wp9g-wrv9, CVSS 5.3:** Responstiden for bcrypt-kontrollen kunne brukes til å skille gyldige fra ugyldige brukernavn ved `--htpasswd` og `--user`. Blant annet berøres `serve http`, `serve webdav`, `serve restic`, `serve s3`, `rcd` med `--rc-htpasswd` og Metrics-endepunktet med `--metrics-htpasswd`, versjoner 1.56.0 til 1.75.2. Passord blir ikke avslørt.
- **GHSA-f8p4-8g4j-q3m2, CVSS 5.5:** Dersom rc-serveren kjører uten HTTP-autentisering, kunne en klient med tilgang til porten tømme prosessens minne med en stor JSON-forespørsel til en ikke-autorisert metode (Denial of Service, versjoner 1.46.0 til 1.75.2). 1.76.0 begrenser forespørselsstørrelsen og avviser ikke-autoriserte kall før bodyen leses. Som midlertidig løsning nevner advisoryet HTTP-autentisering for rc og en body-grense i reverse proxyen; binding til localhost skiller ifølge advisoryet ikke lokale brukerkontoer fra hverandre.
- **GHSA-m97j-7x65-wh93, CVSS 4.8:** Backendene Swift, NetStorage og Seafile sendte videre påloggingsopplysninger ved omdirigeringer til en annen host eller fra HTTPS til HTTP. Dette kan bare utnyttes dersom det konfigurerte endepunktet selv omdirigerer, for eksempel via en proxy. Som midlertidig løsning nevner advisoryet utelukkende `https://`-endepunkter og ingen proxy som nedgraderer til HTTP.
- **GHSA-3xpx-hjg2-vrjh, CVSS 4.8:** Backenden Ulozto sendte headerne `X-Auth-Token` og `X-User-Token` ved omdirigeringer fra nedlastingslenker. En angriper trenger da en nettverksposisjon der vedkommende kan omdirigere CDN-trafikken.
- **GHSA-r5wv-vqqh-2r9c, CVSS 4.0:** Med `--links` og `--metadata` kunne backenden `local` skrive `user.*`-attributter utenfor målkatalogen via en innsatt symlink. Frem til oppdateringen anbefaler advisoryet å ikke bruke begge alternativene sammen dersom tredjeparter kan påvirke målet.

I tillegg retter 1.76.0 ytterligere tilfeller i backenden `local` uten eget advisory, der `MkdirMetadata`, `Remove`, `Rmdir` og `DirMove` kunne virke via symlinker utenfor rotkatalogen.

## Avhengigheter og endrede standardinnstillinger

Rclone 1.76.0 er bygget med Go 1.27.3. Changeloggen nevner CVE-2026-111943: Go legger til en blokkeringsliste for kompromitterte mellomsertifikater i `crypto/x509` (CVSS 6.8 ifølge CISA-ADP-vurderingen, berørt er Go før 1.26.10 og 1.27.0 til før 1.27.3). I tillegg ble `golang.org/x/net` oppdatert til v0.62.0 og `github.com/andybalholm/brotli` til v1.2.7, sistnevnte på grunn av CVE-2026-111497; bakgrunn om denne sårbarheten finnes i artikkelen om [CVE-2026-111497 i Brotli-dekoderen](/blog/brotli-cve-2026-111497).

Multipath-TCP-lyttere er deaktivert som standard fra 1.76.0. Changeloggen begrunner dette med CVE-2026-98432; CVE-oppføringen beskriver en use-after-free i TCP-stacken i Linux-kjernen (CVSS 9.8, blant annet rettet i 6.1.190, 6.6.159, 6.12.113 og 6.18.56). Selve fiksen leveres av distribusjonens kjerneoppdateringer; Rclone reduserer bare sin egen angrepsflate. Changeloggen nevner ikke noe flagg for å aktivere dette igjen.

Endringene i standardatferd i oversikt:

- **Omdirigeringer:** Rclone avviser omdirigeringer fra HTTPS til HTTP. Det nye flagget `--allow-https-downgrade` tillater dem igjen.
- **Filtre:** `[!...]` i glob-mønstre er nå en negert tegnklasse, `[^...]` utelukker `/`. Kontroller filterfiler og `--include`/`--exclude`-regler som bruker slike klasser, før produksjonsbruk med `--dry-run`.
- **local:** `--copy-links` følger ikke lenger symlink-løkker. Uten root-rettigheter setter Rclone nå bare eierforhold som en vanlig bruker har lov til å sette. Manglende diskplass avbryter nå flertrådede overføringer med en fatal feil.
- **Parameterkontroll:** For store størrelsesangivelser, NaN og overflytende varigheter avvises, det samme gjelder tidsangivelser for `--bwlimit` uten kolon eller med fortegn.
- **bisync:** `--max-delete` tar hensyn til `--track-renames`; verdier over 100 avvises.
- **operations:** `--immutable` virker nå også ved `copyto`, `moveto` og ved kopiering av enkeltfiler.
- **Utdatert:** `--rc-web-gui` samt alternativet `serve s3` `--no-cleanup`, som nå er et alias for det nye `--directory-markers`.

Skript og units som kaller Rclone med faste parametere, bør kjøres én gang etter oppdateringen for å kontrollere feilmeldinger om avviste verdier.

## Mount og VFS-cache

For `rclone mount` nevner changeloggen en fiks: VFS-instanser ble ikke frigitt ved mislykkede monteringer og ved avmontering. I VFS-laget, som deles av Mount og serve-kommandoene, retter 1.76.0 fem feil:

- En reduserende truncate på en fil som ikke var bufret, gikk tapt.
- Omdøping av en katalog mens katalogcachen utløp, førte til krasj.
- Virtuelle oppføringer ble værende i slettede kataloger.
- Etter en omdøping som bare skilte seg i store/små bokstaver eller Unicode-normalisering, dukket oppføringer opp to ganger.
- Opplastinger av en endret fil startet ikke så lenge filen fortsatt ble lest.

Det siste punktet berører monteringer med VFS-cache der en endret fil fortsatt leses mens den skal lastes opp. Følg med på opplastingskøen i slike oppsett etter oppdateringen, og gjennomfør en skrive- og lesetest som beskrevet i [Testplan for Rclone-monteringer](/blog/cloud-mount-testen-dummy-pdfs).

## S3-backend og Proton Drive

I S3-backenden mellomlagrer Rclone ikke lenger opplastinger med Object Lock når MD5-verdien til kilden er kjent. Nytt er backend-kommandoen `link` med signerte overstyringer for response-headere. I tillegg kommer regionene Fastly EU Central 1 og Scaleway IT-MIL, flere Huawei-OBS-regioner samt leverandørene Autonomys Auto Drive, Clever Cloud Cellar, Infomaniak Swiss Backup, Neon Object Storage og RelAix.Storage. Flertrådede opplastinger beregner sjekksummer i leseoperasjoner på 1 MiB, og etter en restore vises den faktiske Storage Class. Rettet er `rmdir` på rotnivå med `--s3-directory-markers` og presigned URLs for GCS, Linode og Ceph.

For `rclone serve s3` gir 1.76.0 flagget `--directory-markers` samt endringer i tags, ETags, Multipart-ETags og Conditional Writes. Det er også rettet at buckets ikke kunne slettes etter en avbrutt Multipart-upload.

Changeloggen for 1.76.0 inneholder ingen oppføring om backenden Proton Drive. De siste fiksene der stammer fra 1.75.0 (retry-logikk, heng ved valideringsfeil, feil endringstidspunkter) og 1.75.1 (filer lastet opp med 1.75.0 kunne ikke leses i Proton-appene). Statusen for Linux-støtte for Proton Drive beskrives i artikkelen [Proton Drive under Linux](/blog/proton-drive-linux-status).

## Flere nyheter

De to nye backendene er Dosya (Kaya) og Infomaniak kDrive. Den nye kommandoen `index` skriver statiske kataloglister til en remote og kan ved senere kjøringer reindeksere bare endrede kataloger. Rclone støtter CRC-32C som hash, `sync` kan styre rekkefølgen på overføringer etter mønstre, og katalogvisningen i `serve http` og `serve webdav` er sortert og redesignet. GUI-en regnes ifølge changeloggen ikke lenger som beta. Statistikken teller ikke lenger `totalBytes` dobbelt ved kopier på serversiden, og `serve sftp` rapporterer feil ved `rmdir` mot en fil i stedet for å slette filen.

## Anbefalt fremgangsmåte

Målversjonen er 1.76.0. Oppdateringen er særlig presserende på systemer med `rclone serve sftp --auth-proxy`, med `rclone rcd` eller `--rc` uten HTTP-autentisering, med serve-tjenester beskyttet av `--htpasswd` samt med remotes av typen Swift, NetStorage, Seafile eller Ulozto. For installasjoner fra de offisielle binærfilene oppdaterer `rclone selfupdate` den kjørbare filen og kontrollerer nedlastingen med hash og signatur; med `rclone selfupdate --check` viser Rclone på forhånd hvilken versjon som ville blitt installert. For installasjoner fra deb- eller rpm-pakker nevner dokumentasjonen `--package deb` og `--package rpm`. Aktive monteringer og serve-prosesser bruker den nye versjonen først etter en omstart. Kontroller deretter filterregler med tegnklasser, tidsplaner for `--bwlimit` og oppsett som er avhengige av HTTP-omdirigeringer. Changeloggen og releasesiden nevner ingen kjente problemer for 1.76.0 (per 11. november 2026).

## Kilder

1.  [Rclone: Changelog](https://rclone.org/changelog/): Oppføringer om 1.76.0 (6. november 2026) samt 1.75.0 til 1.75.2 med sikkerhetsfikser og endringer i Mount, VFS, S3 og Proton Drive.

2.  [GitHub: rclone v1.76.0](https://github.com/rclone/rclone/releases/tag/v1.76.0): Releaseside med binærfiler og henvisning til changeloggen.

3.  [GitHub: Security Advisories fra rclone](https://github.com/rclone/rclone/security/advisories): Oversikt over advisoryene publisert 6. november 2026.

4.  [GHSA-66qv-66mg-9h74](https://github.com/rclone/rclone/security/advisories/GHSA-66qv-66mg-9h74): serve sftp, Auth-Proxy-cache uten type autentisering, CVSS 8.1.

5.  [GHSA-vmgx-g9c5-669p](https://github.com/rclone/rclone/security/advisories/GHSA-vmgx-g9c5-669p): Tilbakekalling i Auth-Proxyen virker ikke ved bufret svar, CVSS 4.2.

6.  [GHSA-hwj7-wp9g-wrv9](https://github.com/rclone/rclone/security/advisories/GHSA-hwj7-wp9g-wrv9): Gjenkjenning av brukernavn via bcrypt-timing ved `--htpasswd`, CVSS 5.3.

7.  [GHSA-f8p4-8g4j-q3m2](https://github.com/rclone/rclone/security/advisories/GHSA-f8p4-8g4j-q3m2): Minnetømming i rc-serveren gjennom for store JSON-forespørsler, CVSS 5.5.

8.  [GHSA-m97j-7x65-wh93](https://github.com/rclone/rclone/security/advisories/GHSA-m97j-7x65-wh93): Lekkasjer av påloggingsopplysninger ved omdirigeringer i Swift, NetStorage og Seafile, CVSS 4.8.

9.  [GHSA-3xpx-hjg2-vrjh](https://github.com/rclone/rclone/security/advisories/GHSA-3xpx-hjg2-vrjh): Token-lekkasje ved omdirigeringer i backenden Ulozto, CVSS 4.8.

10.  [GHSA-r5wv-vqqh-2r9c](https://github.com/rclone/rclone/security/advisories/GHSA-r5wv-vqqh-2r9c): Symlink-utbrudd ved `--links --metadata` i backenden local, CVSS 4.0.

11.  [CVE.org: CVE-2026-111943](https://www.cve.org/CVERecord?id=CVE-2026-111943): Blokkeringsliste for kompromitterte mellomsertifikater i Go `crypto/x509`, rettet i Go 1.27.3.

12.  [CVE.org: CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432): Use-after-free i TCP-stacken i Linux-kjernen, CVSS 9.8, bakgrunnen for de deaktiverte Multipath-TCP-lytterne.

13.  [Rclone: rclone selfupdate](https://rclone.org/commands/rclone_selfupdate/): Dokumentasjon om selvoppdatering, `--check` og `--package`.

14.  [CVE-2026-111497: Sårbarhet i Brotli-dekoderen](/blog/brotli-cve-2026-111497): Bakgrunn om Brotli-sårbarheten som 1.76.0 adresserer gjennom avhengighetsoppdateringen.
