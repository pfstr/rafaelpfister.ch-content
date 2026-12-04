---
title: "git.kernel.org förklarat: sidans struktur och praktisk användning"
navTitle: "git.kernel.org"
description: "git.kernel.org är Git-hosten för Linux-kärnans utveckling. Översikten förklarar repository-listan, sökvägsschemat, vyerna summary, log, tree och commit, sökparametrarna i URL:en och kort-URL:erna som kernel-CVE:er hänvisar till."
date: "2026-10-29"
kategorie: "Linux-kärnan"
timeToRead: "9 minuters läsning"
themen:
  - linux-kernel
produkte:
  - "linux-kernel"
protokolle:
  - "releases"
  - "troubleshooting"
slug: "git-kernel-org-forklarat-sidans-struktur-och-praktisk-anvandning"
translationId: "article-91dab903d58c6173"
translationOf: git-kernel-org-erklaert
translationSourceHash: 3a9cf373d0ed63e5b142b2be83939295ce0dbe62f6aeb0b5494d63af24d8224f
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:32:17.294Z
translationReview: automatic
url: https://rafaelpfister.ch/sv/blog/git-kernel-org-forklarat-sidans-struktur-och-praktisk-anvandning
---

[git.kernel.org](https://git.kernel.org/) är Git-servern för kernel.org. Här finns huvudutvecklingsgrenen från Linus Torvalds, Stable-kärnorna, linux-next, hundratals subsystem- och utvecklarträd samt verktyg som `git` självt, `e2fsprogs` eller Linux-man-sidorna. Webbgränssnittet är en anpassad version av [cgit](https://git.zx2c4.com/cgit/about/) (angivet i sidfoten som `cgit 1.3.1-korg`). Det är skrivskyddat: det finns inga konton, inga issues och inga pull requests. Kernel-utvecklingen sker via sändlistor, vars arkiv finns på [lore.kernel.org](https://lore.kernel.org/); git.kernel.org visar resultatet, alltså de commits som underhållarna har tagit in i sina träd.

Vanliga skäl att besöka sidan är en CVE-post som hänvisar till en kernel-commit, frågan om en viss fix ingår i en kernel-version eller att läsa en enskild källfil utan att klona hela repositoryt.

## Startsidan: repository-listan

Startsidan listar alla offentliga repositories i en tabell. Grupperingen följer filsökvägen på servern: varje mellanrubrik som `pub/scm/fs` eller `pub/scm/linux` är en katalog, och under den finns repositories med sin sökväg relativt denna katalog.

<details class="options-details">
<summary>Översikt över kolumnerna</summary>

| Kolumn | Innehåll |
|---|---|
| Namn | Repositoryts sökväg under gruppen, till exempel `xfs/xfs-linux.git` under `pub/scm/fs` |
| Description | Innehållet i filen `description` i repositoryt. ”Unnamed repository; edit this file …” är Git-standardtexten och betyder bara att operatören inte har angett någon beskrivning |
| Owner | Ansvarig person eller grupp (t.ex. ”XFS FS Group”, ”Infra Team”) |
| Idle | Tid sedan senaste commit på någon branch; ett lågt värde visar ett aktivt underhållet träd |
| Links | Direktlänkar till repositoryts vyer `summary`, `log` och `tree` |

</details>

De viktigaste grupperna:

| Grupp | Innehåll |
|---|---|
| `pub/scm/linux` | Kernel-träd: Mainline, Stable, linux-next samt underhållarnas personliga träd och subsystemträd |
| `pub/scm/fs` | Filsystem inklusive userspace-verktyg (ext2/3/4, XFS, fscrypt, fsverity) |
| `pub/scm/libs` | Bibliotek som `libcap`, `libgpiod`, `libtraceevent` |
| `pub/scm/git` | Själva Git-projektet (`git.git`) med HTML-dokumentation och man-sidor |
| `pub/scm/docs` | Dokumentationskällor, däribland `man-pages` och PGP-nycklarna för kernel-utvecklarna (`kernel/pgpkeys.git`) |
| `pub/scm/infra` | Infrastruktur för kernel.org, till exempel cgit-forken och transparensloggarna för Gitolite-servern |
| `pub/scm/bluetooth`, `devel`, `editors` | BlueZ, utvecklarverktyg som `sparse` och `pahole`, Linus Torvalds `uemacs` |

Listan är mycket lång eftersom varje underhållare med konto kan lägga upp egna träd enbart under `pub/scm/linux/kernel/git/`. Sökfältet uppe till höger filtrerar listan efter namn, beskrivning och ägare. Sökningen kan också öppnas direkt som URL, till exempel `https://git.kernel.org/?q=xfs`.

## Sökvägsschemat för kernel-träden

Kernel-repositories följer mönstret:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/<konto>/<repository>.git/
```

`<konto>` är underhållarens användarnamn på kernel.org, inte nödvändigtvis hens fullständiga namn (`akpm` är Andrew Morton, `acme` är Arnaldo Carvalho de Melo). För de flesta frågor räcker tre träd:

| Träd | Sökväg | Syfte |
|---|---|---|
| Mainline | `torvalds/linux.git` | Utvecklingsgrenen från Linus Torvalds; här skapas releaserna `v7.3`, `v7.4-rc1` osv. |
| Stable | `stable/linux.git` | Underhållna versioner med fixar (`v7.3.1`, `v7.3.2` …) och Longterm-kärnorna; en branch per versionsserie, till exempel `linux-7.3.y` |
| linux-next | `next/linux-next.git` | Dagligen sammanfört tillstånd för alla subsystemträd inför nästa merge window |

En fix går vanligtvis igenom dessa träd i denna ordning: den hamnar först i det ansvariga subsystemets träd, visas i linux-next, tas in i Mainline av Linus Torvalds under merge window via ett pull request-mejl och backporteras därefter till Stable-brancherna. Vilket subsystemträd som är ansvarigt anges i filen `MAINTAINERS` i kernel-källkoden (rader med `T: git …`).

## Vyerna i ett repository

Ett klick på ett repository-namn öppnar vyn `summary`. Flikraden ovanför leder till de övriga vyerna; till vänster om den väljer en rullista den branch som alla vyer avser.

<details class="options-details">
<summary>Översikt över vyerna</summary>

| Vy | Innehåll |
|---|---|
| about | Repositoryts README, om den finns |
| summary | Brancher med senaste commit, de senaste taggarna med nedladdningslänk, de senaste tio commitarna och klonings-URL:erna |
| refs | Fullständig lista över alla brancher och taggar |
| log | Commit-historik med sökfält; kolumner för ålder, commit-meddelande, författare, ändrade filer och rader |
| tree | Filträd för vald branch eller commit, med länkar till `plain` (råfil) och `log` (filens historik) |
| commit | Metadata och diff för en enskild commit |
| diff | Skillnad mellan två commitar eller mellan en commit och dess föregångare |
| stats | Commit-statistik per författare under en valbar period |

</details>

I vyn `summary` är taggblocket användbart för att se den aktuella versionen: Mainline visar release candidates (`v7.3-rc7`) och releaser (`v7.3`). Nedladdningslänkarna genererar ett arkiv på begäran och är därför inte alltid tillgängliga; för färdiga releaser är tarballs på [kernel.org](https://kernel.org/) respektive `cdn.kernel.org` den avsedda hämtningsvägen, där även PGP-signaturen finns.

I slutet av vyn `summary` finns klonings-URL:erna. Utöver `https://` och det okrypterade `git://` anges en spegel hos Google (`kernel.googlesource.com`) som tillhandahåller samma innehåll.

## Söka i historiken

Sökfältet i vyn `log` har en rullista med fyra lägen. Varje läge finns också som URL-parameter, så att sökningar kan sparas som bokmärken eller länkas i ärenden:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=grep&q=CVE
```

<details class="options-details">
<summary>Förklarade alternativ</summary>

| Parameter | Funktion |
|---|---|
| `qt=grep` | Söker i commit-meddelandena (valet ”log msg”) |
| `qt=author` | Söker i författarfältet (namn eller e-postadress) |
| `qt=committer` | Söker i committer-fältet, alltså personen som tog in committen |
| `qt=range` | Visar ett intervall i Git-notation, till exempel `q=v7.3-rc6..v7.3-rc7` för alla commitar mellan två taggar |
| `q=` | Sökterm respektive intervall |
| `h=` | Branch som sökningen avser, till exempel `h=linux-7.3.y` i Stable-trädet |
| `ofs=` | Förskjutning för sidindelning (git.kernel.org visar 200 commitar per sida) |

</details>

Intervallet `v7.3-rc6..v7.3-rc7` besvarar frågan ”Vad har ändrats mellan två versioner?” direkt i webbläsaren. I Stable-trädet visar `qt=range&q=v7.3.1..v7.3.2&h=linux-7.3.y` alla fixar som har lagts till med en Stable-uppdatering.

## Läsa en commit

En enskild commit kan adresseras via sin fullständiga SHA-1-hash:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=<sha>
```

Vyn visar författare, committer, datum, föregående commit (`parent`), det fullständiga commit-meddelandet och diffen. I slutet av ett kernel-commit-meddelande finns trailers som `Signed-off-by:`, `Reviewed-by:` och `Fixes: <sha> ("Titel")`. Raden `Fixes:` anger committen som introducerade felet; därmed går det att avgränsa från vilken version ett system påverkas. `Link:` hänvisar oftast till den tillhörande diskussionen i lore.kernel.org, `Cc: stable@vger.kernel.org` markerar fixen för backportering till Stable-kärnorna.

Om `commit` i URL:en ersätts med `patch` levererar servern committen som en patchfil i mejlformat (`text/plain`), som kan tillämpas med `git am` eller `patch`.

## Kort-URL:er i CVE-poster

Sedan kernel-projektet självt började tilldela CVE-nummer hänvisar posterna i CVE-listan och NVD till kort-URL:er av formen `https://git.kernel.org/stable/c/<sha>`. git.kernel.org omdirigerar dessa med HTTP 301 till commit-vyn i det relevanta trädet:

| Kort-URL | Mål |
|---|---|
| `https://git.kernel.org/stable/c/<sha>` | Commit i Stable-trädet `stable/linux.git` |
| `https://git.kernel.org/linus/<sha>` | Commit i Mainline `torvalds/linux.git` |

En CVE-post innehåller vanligtvis flera sådana länkar: en per Stable-branch som fixen har backporterats till, och en för Mainline. Hasharna skiljer sig åt eftersom varje backport är en egen commit. Commit-meddelandet för backporten anger hashen för originalet i Mainline, antingen som raden `commit <sha> upstream.` eller som `[ Upstream commit <sha> ]`.

## Kontrollera om en fix ingår i en version

Webbgränssnittet visar inte vilka taggar som innehåller en commit. För det krävs en lokal klon. För detta ändamål räcker en klon utan filinnehåll som endast laddar commit-historiken:

```bash
git clone --filter=blob:none --no-checkout https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
```

<details class="options-details">
<summary>Förklarade alternativ</summary>

| Alternativ | Funktion |
|---|---|
| `clone` | Skapar en lokal kopia av repositoryt |
| `--filter=blob:none` | Partiell klon: laddar commitar och katalogstrukturer, filinnehåll (blobbar) först vid behov |
| `--no-checkout` | Skapar ingen arbetskatalog; behövs inte för frågor om historiken |
| URL | HTTPS-klonings-URL från vyn `summary` i Stable-trädet |

</details>

Därefter besvarar ett kommando i den klonade katalogen frågan om den första versionen med fixen:

```bash
git describe --contains <sha>
```

<details class="options-details">
<summary>Förklarade alternativ</summary>

| Alternativ | Funktion |
|---|---|
| `describe` | Beskriver en commit relativt en tagg |
| `--contains` | Söker efter den äldsta taggen som innehåller committen, i stället för den senaste taggen före den |
| `<sha>` | Commit-hash, till exempel från kort-URL:en i CVE-posten |

</details>

Utdata har formen `v7.3.2~14`: fixen ingår från och med `v7.3.2`. Alla taggar med committen listas av `git tag --contains <sha>`. Den som bara behöver en enskild fil eller ett tillstånd för läsning kan använda vyerna `tree` och `plain` i webbläsaren i stället för en klon.

För den fullständiga källkoden för att bygga räcker en grund klon av en tagg:

```bash
git clone --depth 1 --branch v7.3 https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
```

<details class="options-details">
<summary>Förklarade alternativ</summary>

| Alternativ | Funktion |
|---|---|
| `--depth 1` | Laddar bara den senaste committen utan historik; nedladdningen minskar från flera GB till några hundra MB |
| `--branch v7.3` | Väljer taggen eller branchen som checkas ut |
| URL | Klonings-URL för Mainline |

</details>

## Följa ändringar

Varje repository erbjuder ett Atom-flöde för standardbranchen under `…/<repository>.git/atom/`, för Mainline alltså `https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/atom/`. En flödesläsare visar då nya commitar utan att sidan behöver besökas regelbundet. För Mainline genererar flödet många poster per dag under merge window; för releaser och Stable-uppdateringar är versionsöversikten på [kernel.org](https://kernel.org/) respektive dess flöde den lugnare källan.

## Källor

1.  [git.kernel.org](https://git.kernel.org/): Repository-lista med grupper, Owner- och Idle-kolumner; sökfältet på startsidan.

2.  [torvalds/linux.git](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/): Mainline med vyerna summary, log, tree, klonings-URL:er och Atom-flöde.

3.  [stable/linux.git](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/): Stable- och Longterm-kärnor, en branch per versionsserie.

4.  [cgit](https://git.zx2c4.com/cgit/about/): Upstream för webbgränssnittet, dokumentation av URL-parametrarna.

5.  [Kernel Docs: Everything you ever wanted to know about Linux -stable releases](https://docs.kernel.org/process/stable-kernel-rules.html): Regler för backportar, trailern `Cc: stable` och hänvisning till upstream-committen.

6.  [Kernel Docs: CVEs](https://docs.kernel.org/process/cve.html): CVE-tilldelning av kernel-projektet och posternas struktur.

7.  [Kernel Docs: Submitting patches](https://docs.kernel.org/process/submitting-patches.html): Betydelsen av trailerna `Fixes:`, `Link:`, `Signed-off-by:`.

8.  [git-describe](https://git-scm.com/docs/git-describe): Man-sida, alternativet `--contains`.

9.  [git-clone](https://git-scm.com/docs/git-clone): Man-sida, alternativen `--filter`, `--depth`, `--branch`, `--no-checkout`.

10.  [lore.kernel.org](https://lore.kernel.org/): Arkiv för kernel-sändlistorna, som trailerna `Link:` hänvisar till.
