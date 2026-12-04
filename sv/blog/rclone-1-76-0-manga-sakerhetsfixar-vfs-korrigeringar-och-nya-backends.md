---
title: "Rclone 1.76.0: många säkerhetsfixar, VFS-fixar och nya backends"
navTitle: "Rclone 1.76.0"
description: "Rclone 1.76.0 från den 6 november 2026 täpper till säkerhetsbrister i serve, rc och flera backends, däribland en brist i autentiseringsproxyn i serve sftp med CVSS 8.1, rättar fem fel i VFS-lagret och blockerar HTTPS-till-HTTP-omdirigeringar som standard. Operatörer av monteringar, serve-tjänster och rc bör uppdatera och kontrollera de ändrade standardinställningarna."
date: "2026-11-11"
kategorie: "Rclone"
timeToRead: "7 min. lästid"
themen:
  - rclone
produkte:
  - "rclone"
protokolle:
  - "releases"
  - "storage"
slug: "rclone-1-76-0-manga-sakerhetsfixar-vfs-korrigeringar-och-nya-backends"
translationId: article-aa7be1fdff77b8cc
translationOf: rclone-1-76-0
translationSourceHash: 656ec69634638a0e21e69f2fbabe362ea68c2f0c24f793223bf6218d16ad132a
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:34:13.861Z
translationReview: automatic
url: https://rafaelpfister.ch/sv/blog/rclone-1-76-0-manga-sakerhetsfixar-vfs-korrigeringar-och-nya-backends
---

# Rclone 1.76.0: många säkerhetsfixar, VFS-fixar och nya backends

Rclone 1.76.0 släpptes den 6 november 2026, cirka fyra veckor efter 1.75.2 (9 oktober 2026). Ändringsloggen listar tjugo poster i avsnittet Security, däribland en brist i autentiseringsproxyn för `rclone serve sftp` med CVSS 8.1, läckor av autentiseringsuppgifter vid omdirigeringar i backendsen Swift, NetStorage, Seafile och Ulozto samt flera symlink-utbrytningar i backend `local`. Därtill kommer fem fixar i VFS-lagret, som används av `rclone mount` och serve-kommandona, utbyggnader av S3-backenden, två nya backends (Dosya och Infomaniak kDrive) och det nya kommandot `index`. Vissa standardinställningar ändras: HTTPS-till-HTTP-omdirigeringar avvisas, Multipath-TCP-lyssnare är inaktiverade och glob-mönster i filter tolkas striktare. Utgåvan riktar sig till alla som använder Rclone för monteringar, synkronisering, säkerhetskopiering eller som server med `rclone serve` och `rclone rcd`. Bakgrund om monteringar i containrar finns i artikeln [Driftsätt Rclone-monteringar i Docker på ett tillförlitligt sätt](/blog/rclone-mount-in-docker-container).

## Versionerna i översikt

| Version | Datum | Typ | Huvudpunkter |
|---|---|---|---|
| 1.76.0 | 06.11.2026 | Funktionsrelease | Säkerhetsfixar i serve sftp (CVSS 8.1), rc, lib/http, local och fyra backends; Go 1.27.3; fem VFS-fixar; omdirigeringsskydd `--allow-https-downgrade`; nya backends Dosya och Infomaniak kDrive; kommando `index` |

Den hittills högsta versionen var 1.75.2. Det fanns ingen patchrelease 1.76.x fram till den 11 november 2026.

## Säkerhetsfixar med advisory

Följande brister publicerade Rclone-projektet den 6 november 2026 som GitHub Security Advisories. Samtliga anger 1.76.0 som patchad version, och ingen har tilldelats något CVE-ID (status den 11 november 2026, markerade som ”CVE-PENDING” i ändringsloggen).

- **GHSA-66qv-66mg-9h74, CVSS 8.1 (High):** För `rclone serve sftp` med `--auth-proxy` innehöll cache-nyckeln för autentiseringsproxyn inte autentiseringsmetoden. En känd offentlig nyckel kunde därför återanvändas som lösenord om autentiseringsproxyn behandlar nyckel- och lösenordsautentisering olika, angriparen och offret använder samma användarnamn och samma klient-IP och cache-posten fortfarande är giltig (standard: 300 sekunders inaktivitet). Samma klient-IP kan exempelvis uppstå bakom NAT, en bastionvärd eller en lastbalanserare. Enligt advisoryt påverkas inte andra serve-protokoll. Fältet för berörda versioner anger ”>= 1.51.0, <= 1.76.0”, medan fältet för patchad version anger 1.76.0; avgörande är fixposten i ändringsloggen för 1.76.0.
- **GHSA-vmgx-g9c5-669p, CVSS 4.2:** För `serve sftp`, `serve ftp`, `serve http` och `serve webdav` med `--auth-proxy` fick en återkallelse i autentiseringsproxyn ingen effekt så länge ett cachat svar fanns. Från 1.76.0 träder en återkallelse i kraft inom fem minuter. `serve s3` påverkas inte.
- **GHSA-hwj7-wp9g-wrv9, CVSS 5.3:** Via svarstiden för bcrypt-kontrollen gick det att skilja giltiga från ogiltiga användarnamn vid `--htpasswd` och `--user`. Berörda är bland annat `serve http`, `serve webdav`, `serve restic`, `serve s3`, `rcd` med `--rc-htpasswd` och Metrics-slutpunkten med `--metrics-htpasswd`, versionerna 1.56.0 till 1.75.2. Lösenord avslöjas inte.
- **GHSA-f8p4-8g4j-q3m2, CVSS 5.5:** Om rc-servern körs utan HTTP-autentisering kunde en klient med åtkomst till porten tömma processens minne med en stor JSON-begäran till en obehörig metod (denial of service, versionerna 1.46.0 till 1.75.2). 1.76.0 begränsar begärans storlek och avvisar obehöriga anrop innan bodyn läses. Som lösning nämner advisoryt HTTP-autentisering för rc och en body-gräns i reverse proxyn; bindning till localhost skiljer enligt advisoryt inte lokala användarkonton från varandra.
- **GHSA-m97j-7x65-wh93, CVSS 4.8:** Backendsen Swift, NetStorage och Seafile skickade vidare autentiseringsuppgifter vid omdirigeringar till en annan värd eller från HTTPS till HTTP. Detta kan bara utnyttjas om den konfigurerade slutpunkten själv omdirigerar, exempelvis via en proxy. Som lösning nämner advisoryt endast `https://`-slutpunkter och ingen proxy som nedgraderar till HTTP.
- **GHSA-3xpx-hjg2-vrjh, CVSS 4.8:** Backenden Ulozto skickade med rubrikerna `X-Auth-Token` och `X-User-Token` vid omdirigeringar från nedladdningslänkar. För detta behöver en angripare en nätverksposition där CDN-trafiken kan omdirigeras.
- **GHSA-r5wv-vqqh-2r9c, CVSS 4.0:** Med `--links` och `--metadata` kunde backenden `local` skriva `user.*`-attribut utanför målkatalogen via en insmugglad symlink. Fram till uppdateringen rekommenderar advisoryt att inte använda båda alternativen tillsammans om tredje parter kan påverka målet.

Dessutom åtgärdar 1.76.0 ytterligare fall i backenden `local` utan eget advisory, där `MkdirMetadata`, `Remove`, `Rmdir` och `DirMove` kunde verka via symlänkar utanför rotkatalogen.

## Beroenden och ändrade standardinställningar

Rclone 1.76.0 är byggd med Go 1.27.3. Ändringsloggen nämner CVE-2026-111943: Go lägger till en spärrlista för komprometterade mellanliggande certifikat i `crypto/x509` (CVSS 6.8 enligt CISA-ADP-bedömningen, berör Go före 1.26.10 samt 1.27.0 till före 1.27.3). Dessutom uppdaterades `golang.org/x/net` till v0.62.0 och `github.com/andybalholm/brotli` till v1.2.7, det senare på grund av CVE-2026-111497; bakgrund om denna brist finns i artikeln om [CVE-2026-111497 i Brotli-avkodaren](/blog/brotli-cve-2026-111497).

Multipath-TCP-lyssnare är inaktiverade som standard från 1.76.0. Ändringsloggen motiverar detta med CVE-2026-98432; CVE-posten beskriver en use-after-free i Linux-kärnans TCP-stack (CVSS 9.8, korrigerad bland annat i 6.1.190, 6.6.159, 6.12.113 och 6.18.56). Själva fixen levereras av distributionens kärnuppdateringar; Rclone minskar endast sin egen angreppsyta. Ändringsloggen nämner ingen flagga för att återaktivera dem.

Ändringarna av standardbeteendet i översikt:

- **Omdirigeringar:** Rclone avvisar omdirigeringar från HTTPS till HTTP. Den nya flaggan `--allow-https-downgrade` tillåter dem igen.
- **Filter:** `[!...]` i glob-mönster är nu en negerad teckenklass, `[^...]` exkluderar `/`. Kontrollera filterfiler och `--include`/`--exclude`-regler som använder sådana klasser före produktionsanvändning med `--dry-run`.
- **local:** `--copy-links` följer inte längre symlink-loopar. Utan root-behörighet ändrar Rclone endast sådana ägarförhållanden som en vanlig användare får ändra. Brist på lagringsutrymme avbryter nu flertrådiga överföringar med ett fatalt fel.
- **Parametervalidering:** För stora storleksangivelser, NaN och överflödande tidslängder avvisas, liksom tidsangivelser för `--bwlimit` utan kolon eller med tecken.
- **bisync:** `--max-delete` tar hänsyn till `--track-renames`; värden över 100 avvisas.
- **operations:** `--immutable` gäller nu även för `copyto`, `moveto` och vid kopiering av enskilda filer.
- **Föråldrat:** `--rc-web-gui` samt alternativet `--no-cleanup` för `serve s3`, som nu är ett alias för det nya `--directory-markers`.

Skript och enheter som anropar Rclone med fasta parametrar bör köras en gång efter uppdateringen och kontrolleras för felmeddelanden om avvisade värden.

## Mount och VFS-cache

För `rclone mount` nämner ändringsloggen en fix: VFS-instanser frigjordes inte vid misslyckade monteringar och vid avmontering. I VFS-lagret, som Mount och serve-kommandona använder gemensamt, åtgärdar 1.76.0 fem fel:

- En förminskande truncate av en fil som inte var cachad gick förlorad.
- Att byta namn på en katalog medan katalogcachen löpte ut ledde till en krasch.
- Virtuella poster låg kvar i borttagna kataloger.
- Efter ett namnbyte som endast skilde sig i versaler/gemener eller Unicode-normalisering visades poster dubbelt.
- Uppladdningar av en ändrad fil startade inte så länge filen fortfarande lästes.

Den sista punkten berör monteringar med VFS-cache där en ändrad fil fortsätter att läsas medan den ska laddas upp. Observera uppladdningskön i sådana konfigurationer efter uppdateringen och genomför ett skriv- och lästest, som beskrivs i [Testplan för Rclone-monteringar](/blog/cloud-mount-testen-dummy-pdfs).

## S3-backend och Proton Drive

I S3-backenden mellanlagrar Rclone inte längre uppladdningar med Object Lock när källans MD5-värde är känt. Nytt är backend-kommandot `link` med signerade åsidosättningar för svarsheaders. Tillkommit har regionerna Fastly EU Central 1 och Scaleway IT-MIL, flera Huawei OBS-regioner samt leverantörerna Autonomys Auto Drive, Clever Cloud Cellar, Infomaniak Swiss Backup, Neon Object Storage och RelAix.Storage. Flertrådiga uppladdningar beräknar kontrollsummor i läsningar om 1 MiB, och efter en återställning visas den faktiska Storage Class. Rättat har `rmdir` på rotnivå med `--s3-directory-markers` samt presigned URLs för GCS, Linode och Ceph.

För `rclone serve s3` ger 1.76.0 flaggan `--directory-markers` samt ändringar av taggar, ETags, Multipart-ETags och Conditional Writes. Dessutom är felet åtgärdat som gjorde att buckets inte kunde tas bort efter en avbruten multipart-uppladdning.

Ändringsloggen för 1.76.0 innehåller ingen post om backenden Proton Drive. De senaste fixarna för den kommer från 1.75.0 (retry-logik, hängningar vid valideringsfel, felaktiga ändringstider) och 1.75.1 (filer som laddats upp med 1.75.0 gick inte att läsa i Proton-apparna). Artikeln [Proton Drive under Linux](/blog/proton-drive-linux-status) beskriver statusen för Linux-stödet för Proton Drive.

## Fler nyheter

De två nya backendsen är Dosya (Kaya) och Infomaniak kDrive. Det nya kommandot `index` skriver statiska kataloglistor till en remote och kan vid efterföljande körningar bara indexera ändrade kataloger på nytt. Rclone stöder CRC-32C som hash, `sync` kan styra ordningen på överföringar efter mönster, och katalogvyn för `serve http` och `serve webdav` är sorterad och omgjord. Enligt ändringsloggen betraktas GUI:t inte längre som beta. Statistiken räknar inte längre `totalBytes` dubbelt vid kopior på serversidan, och `serve sftp` rapporterar ett fel vid `rmdir` på en fil i stället för att ta bort filen.

## Rekommenderat tillvägagångssätt

Målversionen är 1.76.0. Uppdateringen är särskilt brådskande på system med `rclone serve sftp --auth-proxy`, med `rclone rcd` eller `--rc` utan HTTP-autentisering, med serve-tjänster skyddade av `--htpasswd` samt vid remotes av typen Swift, NetStorage, Seafile eller Ulozto. Vid installationer från de officiella binärfilerna uppdaterar `rclone selfupdate` den körbara filen och verifierar nedladdningen med hash och signatur; med `rclone selfupdate --check` visar Rclone i förväg vilken version som skulle installeras. För installationer från deb- eller rpm-paket nämner dokumentationen `--package deb` respektive `--package rpm`. Aktiva Mount- och serve-processer använder den nya versionen först efter en omstart. Kontrollera därefter filterregler med teckenklasser, scheman för `--bwlimit` och konfigurationer som är beroende av HTTP-omdirigeringar. Changeloggen och releasesidan nämner inga kända problem för 1.76.0 (status den 11 november 2026).

## Källor

1.  [Rclone: Changelog](https://rclone.org/changelog/): Poster om 1.76.0 (6 november 2026) samt 1.75.0 till 1.75.2 med säkerhetsfixar och ändringar för Mount, VFS, S3 och Proton Drive.

2.  [GitHub: rclone v1.76.0](https://github.com/rclone/rclone/releases/tag/v1.76.0): Releasesida med binärfiler och hänvisning till changeloggen.

3.  [GitHub: Security Advisories för rclone](https://github.com/rclone/rclone/security/advisories): Översikt över advisories som publicerades den 6 november 2026.

4.  [GHSA-66qv-66mg-9h74](https://github.com/rclone/rclone/security/advisories/GHSA-66qv-66mg-9h74): serve sftp, autentiseringsproxy-cache utan autentiseringsmetod, CVSS 8.1.

5.  [GHSA-vmgx-g9c5-669p](https://github.com/rclone/rclone/security/advisories/GHSA-vmgx-g9c5-669p): Återkallelse i autentiseringsproxyn fungerar inte med cachat svar, CVSS 4.2.

6.  [GHSA-hwj7-wp9g-wrv9](https://github.com/rclone/rclone/security/advisories/GHSA-hwj7-wp9g-wrv9): Identifiering av användarnamn via bcrypt-timing vid `--htpasswd`, CVSS 5.3.

7.  [GHSA-f8p4-8g4j-q3m2](https://github.com/rclone/rclone/security/advisories/GHSA-f8p4-8g4j-q3m2): Minnesutarmning i rc-servern genom alltför stora JSON-begäranden, CVSS 5.5.

8.  [GHSA-m97j-7x65-wh93](https://github.com/rclone/rclone/security/advisories/GHSA-m97j-7x65-wh93): Läckor av autentiseringsuppgifter vid omdirigeringar i Swift, NetStorage och Seafile, CVSS 4.8.

9.  [GHSA-3xpx-hjg2-vrjh](https://github.com/rclone/rclone/security/advisories/GHSA-3xpx-hjg2-vrjh): Tokenläcka vid omdirigeringar i backenden Ulozto, CVSS 4.8.

10.  [GHSA-r5wv-vqqh-2r9c](https://github.com/rclone/rclone/security/advisories/GHSA-r5wv-vqqh-2r9c): Symlink-utbrytning med `--links --metadata` i backenden local, CVSS 4.0.

11.  [CVE.org: CVE-2026-111943](https://www.cve.org/CVERecord?id=CVE-2026-111943): Spärrlista för komprometterade mellanliggande certifikat i Go `crypto/x509`, åtgärdad i Go 1.27.3.

12.  [CVE.org: CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432): Use-after-free i Linux-kärnans TCP-stack, CVSS 9.8, orsak till de inaktiverade Multipath-TCP-lyssnarna.

13.  [Rclone: rclone selfupdate](https://rclone.org/commands/rclone_selfupdate/): Dokumentation om självuppdatering, `--check` och `--package`.

14.  [CVE-2026-111497: Brist i Brotli-avkodaren](/blog/brotli-cve-2026-111497): Bakgrund om Brotli-bristen som 1.76.0 hanterar genom beroendeuppdateringen.
