---
title: "git.kernel.org förklarat: Sidans struktur och praktisk användning"
navTitle: "git.kernel.org"
description: "git.kernel.org är Git-hosten för Linux-kärnans utveckling. Översikten förklarar repository-listan, sökvägsschemat, vyerna summary, log, tree och commit, sökparametrarna i URL:en och kort-URL:erna som kärn-CVE:er hänvisar till."
date: "2026-10-29"
kategorie: "Linux-kärnan"
timeToRead: "9 min. läsning"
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
translationSourceHash: 335115e986b578113dcf0702e214b70aa36514ca1a92ab2107de9e4ca3c59099
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T03:22:38.275Z
translationReview: automatic
aktualisiert: 2026-12-06
url: https://rafaelpfister.ch/sv/blog/git-kernel-org-forklarat-sidans-struktur-och-praktisk-anvandning
---

[git.kernel.org](https://git.kernel.org/) är Git-servern för kernel.org. Här finns Linus Torvalds huvudutvecklingsgren, stabila kärnor, linux-next, hundratals subsystem- och utvecklarträd samt verktyg som `git` självt, `e2fsprogs` och Linux-manualsidorna. Webbgränssnittet är en anpassad version av [cgit](https://git.zx2c4.com/cgit/about/) (anges i sidfoten som `cgit 1.3.1-korg`). Det är endast för läsning: det finns inga konton, inga issues och inga pull requests. Kärnutvecklingen sker via e-postlistor, vars arkiv finns på [lore.kernel.org](https://lore.kernel.org/); git.kernel.org visar resultatet, alltså de commits som underhållarna har tagit in i sina träd.

Vanliga skäl att besöka sidan är en CVE-post som hänvisar till en kärncommit, frågan om en viss fix ingår i en kärnversion eller att läsa en enskild källfil utan att klona hela repositoryt.

## Startsidan: repository-listan

Startsidan listar alla offentliga repositories i en tabell. Grupperingen följer filsökvägen på servern: varje mellanrubrik som `pub/scm/fs` eller `pub/scm/linux` är en katalog, och under den visas repositories med sin sökväg relativt denna katalog.

<details class="options-details">
<summary>Kolumner i översikt</summary>

| Kolumn | Innehåll |
|---|---|
| Namn | Repositoryts sökväg under gruppen, till exempel `xfs/xfs-linux.git` under `pub/scm/fs` |
| Description | Innehållet i filen `description` i repositoryt. ”Unnamed repository; edit this file …” är Git:s standardtext och betyder bara att operatören inte har angett någon beskrivning |
| Owner | Ansvarig person eller grupp, till exempel ”XFS FS Group”, ”Infra Team” |
| Idle | Tid sedan den senaste committen på någon branch; ett litet värde visar att trädet underhålls aktivt |
| Links | Direktlänkar till repositoryts vyer `summary`, `log` och `tree` |

</details>

De viktigaste grupperna:

| Grupp | Innehåll |
|---|---|
| `pub/scm/linux` | Kärnträd: mainline, stable, linux-next samt underhållarnas personliga träd och subsystemträd |
| `pub/scm/fs` | Filsystem med användarrymdsverktyg (ext2/3/4, XFS, fscrypt, fsverity) |
| `pub/scm/libs` | Bibliotek som `libcap`, `libgpiod`, `libtraceevent` |
| `pub/scm/git` | själva Git-projektet (`git.git`) med HTML-dokumentation och manualsidor |
| `pub/scm/docs` | Dokumentationskällor, däribland `man-pages` och kärnutvecklarnas PGP-nycklar (`kernel/pgpkeys.git`) |
| `pub/scm/infra` | Infrastruktur för kernel.org, till exempel cgit-forken och Gitolite-serverns transparensloggar |
| `pub/scm/bluetooth`, `devel`, `editors` | BlueZ, utvecklarverktyg som `sparse` och `pahole`, Linus Torvalds `uemacs` |

Listan är mycket lång eftersom varje underhållare med konto kan lägga egna träd enbart under `pub/scm/linux/kernel/git/`. Sökfältet uppe till höger filtrerar listan efter namn, beskrivning och owner. Sökningen kan också öppnas direkt som URL, till exempel `https://git.kernel.org/?q=xfs`.

## Sökvägsschemat för kärnträden

Kärnrepositories följer mönstret:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/<konto>/<repository>.git/
```

`<konto>` är underhållarens användarnamn på kernel.org, inte nödvändigtvis personens fullständiga namn (`akpm` är Andrew Morton, `acme` är Arnaldo Carvalho de Melo). För de flesta frågor räcker tre träd:

| Träd | Sökväg | Syfte |
|---|---|---|
| Mainline | `torvalds/linux.git` | Linus Torvalds utvecklingsgren; här skapas releaserna `v7.3`, `v7.4-rc1` osv. |
| Stable | `stable/linux.git` | Underhållna versioner med fixar (`v7.3.1`, `v7.3.2` …) och longterm-kärnor; en branch per versionsserie, till exempel `linux-7.3.y` |
| linux-next | `next/linux-next.git` | Dagligen sammanförd status för alla subsystemträd inför nästa merge window |

En fix passerar normalt dessa träd i denna ordning: den hamnar först i det ansvariga subsystemets träd, visas i linux-next, tas in i mainline av Linus Torvalds under merge window via ett pull request-mejl och bakporteras sedan till stable-brancherna. Vilket subsystemträd som ansvarar anges i filen `MAINTAINERS` i kärnans källkod (rader med `T: git …`).

## Vyerna i ett repository

Ett klick på ett repositorynamn öppnar vyn `summary`. Flikraden ovanför leder till de övriga vyerna; till vänster om den väljer en rullista den branch som alla vyer avser.

<details class="options-details">
<summary>Översikt över vyer</summary>

| Vy | Innehåll |
|---|---|
| about | Repositoryts README, om den finns |
| summary | Brancher med senaste commit, de nyaste taggarna med nedladdningslänk, de senaste tio commitarna och klonings-URL:erna |
| refs | Fullständig lista över alla brancher och taggar |
| log | Commit-historik med sökfält; kolumner för ålder, commit-meddelande, författare, ändrade filer och rader |
| tree | Filträd för vald branch eller commit, med länkar till `plain` (råfil) och `log` (filens historik) |
| commit | Metadata och diff för en enskild commit |
| diff | Skillnad mellan två commits eller mellan en commit och dess föregångare |
| stats | Commit-statistik per författare under en valbar period |

</details>

I vyn `summary` är taggblocket användbart för att se den aktuella versionen: mainline visar release candidates (`v7.4-rc5`) och releaser (`v7.3`). Nedladdningslänkarna skapar ett arkiv på begäran och är därför inte alltid tillgängliga; för färdiga releaser är tarbollarna på [kernel.org](https://kernel.org/) respektive `cdn.kernel.org` den avsedda nedladdningsvägen, där de också finns med PGP-signatur.

I slutet av vyn `summary` finns klonings-URL:erna. Utöver `https://` och det okrypterade `git://` anges en spegel hos Google (`kernel.googlesource.com`) som levererar samma innehåll.

## Söka i historiken

Sökfältet i vyn `log` har en rullista med fyra lägen. Varje läge är också tillgängligt som URL-parameter, så att sökningar kan sparas som bokmärken eller länkas i ärenden:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=grep&q=CVE
```

<details class="options-details">
<summary>Alternativen förklarade</summary>

| Parameter | Funktion |
|---|---|
| `qt=grep` | Söker i commit-meddelandena (valet ”log msg”) |
| `qt=author` | Söker i författarfältet (namn eller e-postadress) |
| `qt=committer` | Söker i committer-fältet, alltså efter personen som tog in committen |
| `qt=range` | Visar ett intervall i Git-notation, till exempel `q=v7.3-rc6..v7.3-rc7` för alla commits mellan två taggar |
| `q=` | Sökterm respektive intervall |
| `h=` | Branch som sökningen avser, till exempel `h=linux-7.3.y` i stable-trädet |
| `ofs=` | Förskjutning för sidindelningen (git.kernel.org visar 200 commits per sida) |

</details>

Intervallet `v7.3-rc6..v7.3-rc7` besvarar frågan ”Vad har ändrats mellan två versioner?” direkt i webbläsaren. I stable-trädet visar `qt=range&q=v7.3.1..v7.3.2&h=linux-7.3.y` alla fixar som har lagts till med en stable-uppdatering.

## Läsa en commit

En enskild commit kan adresseras med sin fullständiga SHA-1-hash:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=<sha>
```

Vyn visar författare, committer, datum, den överordnade committen (`parent`), det fullständiga commit-meddelandet och diffen. I slutet av ett kernel-commit-meddelande finns trailers som `Signed-off-by:`, `Reviewed-by:` och `Fixes: <sha> ("Titel")`. Raden `Fixes:` anger committen som introducerade felet; därmed går det att avgränsa från vilken version ett system påverkas. `Link:` hänvisar oftast till den tillhörande diskussionen på lore.kernel.org, `Cc: stable@vger.kernel.org` markerar fixen för bakportering till stable-kärnorna.

Om `commit` i URL:en ersätts med `patch`, levererar servern committen som en patchfil i e-postformat (`text/plain`), som kan tillämpas med `git am` eller `patch`.

## Kort-URL:er i CVE-poster

Sedan kernel-projektet självt tilldelar CVE-nummer hänvisar posterna i CVE-listan och NVD till kort-URL:er av formen `https://git.kernel.org/stable/c/<sha>`. git.kernel.org omdirigerar dessa med HTTP 301 till commit-vyn i rätt träd:

| Kort-URL | Mål |
|---|---|
| `https://git.kernel.org/stable/c/<sha>` | Commit i stable-trädet `stable/linux.git` |
| `https://git.kernel.org/linus/<sha>` | Commit i mainline `torvalds/linux.git` |

En CVE-post anger normalt flera sådana länkar: en per stable-branch som fixen har bakporterats till och en för mainline. Hasharna skiljer sig eftersom varje bakportering är en egen commit. Bakporteringens commit-meddelande anger originalets hash i mainline, antingen som raden `commit <sha> upstream.` eller som `[ Upstream commit <sha> ]`.

## Kontrollera om en fix ingår i en version

Webbgränssnittet visar inte i vilka taggar en commit ingår. För detta krävs en lokal klon. För ändamålet räcker en klon utan filinnehåll, som bara laddar commit-historiken:

```bash
git clone --filter=blob:none --no-checkout https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
```

<details class="options-details">
<summary>Alternativen förklarade</summary>

| Alternativ | Funktion |
|---|---|
| `clone` | Skapar en lokal kopia av repositoryt |
| `--filter=blob:none` | Partiell klon: laddar commits och katalogstrukturer, filinnehåll (blobbar) först vid behov |
| `--no-checkout` | Skapar ingen arbetskatalog; behövs inte för frågor om historiken |
| URL | HTTPS-klonings-URL från vyn `summary` i stable-trädet |

</details>

Därefter besvarar ett kommando i den klonade katalogen frågan om den första versionen med fixen:

```bash
git describe --contains <sha>
```

<details class="options-details">
<summary>Alternativen förklarade</summary>

| Alternativ | Funktion |
|---|---|
| `describe` | Beskriver en commit relativt till en tagg |
| `--contains` | Söker efter den äldsta taggen som innehåller committen, i stället för den senaste taggen före den |
| `<sha>` | Commit-hash, till exempel från kort-URL:en i CVE-posten |

</details>

Utdata har formen `v7.3.2~14`: fixen ingår från och med `v7.3.2`. Alla taggar med committen listas av `git tag --contains <sha>`. Den som bara behöver en enskild fil eller ett tillstånd för läsning kan i stället för en klon använda vyerna `tree` och `plain` i webbläsaren.

För den fullständiga källkoden för byggning räcker en grund klon av en tagg:

```bash
git clone --depth 1 --branch v7.3 https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
```

<details class="options-details">
<summary>Alternativen förklarade</summary>

| Alternativ | Funktion |
|---|---|
| `--depth 1` | Laddar bara den senaste committen utan historik; nedladdningen minskar från flera GB till några hundra MB |
| `--branch v7.3` | Väljer taggen eller branchen som checkas ut |
| URL | Klonings-URL för mainline |

</details>

## Följa ändringar

Varje repository erbjuder ett Atom-flöde för standardbranchen på `…/<repository>.git/atom/`, för mainline alltså `https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/atom/`. En flödesläsare visar därmed nya commits utan att sidan behöver besökas regelbundet. För mainline genererar flödet många poster per dag under merge window; för releaser och stable-uppdateringar är versionsöversikten på [kernel.org](https://kernel.org/) respektive dess flöde den lugnare källan.

## Ändringshistorik

- **6 december 2026:** Uppdaterat: Versionsangivelsen i vyn `summary` uppdaterad till mainline-releasen `v7.3` och release candidate `v7.4-rc5`.

## Källor

1.  [git.kernel.org](https://git.kernel.org/): Repository-lista med grupper, Owner- och Idle-kolumn; sökfält på startsidan.

2.  [torvalds/linux.git](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/): Mainline med vyerna summary, log, tree, klonings-URL:er och Atom-flöde.

3.  [stable/linux.git](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/): Stable- och longterm-kärnor, en branch per versionsserie.

4.  [cgit](https://git.zx2c4.com/cgit/about/): Webbgränssnittets upstream, dokumentation av URL-parametrarna.

5.  [Kernel Docs: Everything you ever wanted to know about Linux -stable releases](https://docs.kernel.org/process/stable-kernel-rules.html): Regler för bakporteringar, trailern `Cc: stable` och hänvisning till upstream-committen.

6.  [Kernel Docs: CVEs](https://docs.kernel.org/process/cve.html): CVE-tilldelning genom kernel-projektet och posternas struktur.

7.  [Kernel Docs: Submitting patches](https://docs.kernel.org/process/submitting-patches.html): Betydelsen av trailerna `Fixes:`, `Link:`, `Signed-off-by:`.

8.  [git-describe](https://git-scm.com/docs/git-describe): Manualsida, alternativet `--contains`.

9.  [git-clone](https://git-scm.com/docs/git-clone): Manualsida, alternativen `--filter`, `--depth`, `--branch`, `--no-checkout`.

10.  [lore.kernel.org](https://lore.kernel.org/): Arkiv för kärnans e-postlistor, som trailerna `Link:` hänvisar till.

11.  [kernel.org](https://www.kernel.org/): Översikt över aktuella mainline-, stable- och longterm-versioner.
