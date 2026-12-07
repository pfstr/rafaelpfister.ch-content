---
title: "git.kernel.org forklart: sidens oppbygning og praktisk bruk"
navTitle: "git.kernel.org"
description: "git.kernel.org er Git-hostingen for Linux-kjerneutviklingen. Oversikten forklarer repository-listen, stiskjemaet, visningene summary, log, tree og commit, søkeparametrene i URL-en og kort-URL-ene som kjerne-CVE-er viser til."
date: "2026-10-29"
kategorie: "Linux-kjernen"
timeToRead: "9 min lesetid"
themen:
  - linux-kernel
produkte:
  - "linux-kernel"
protokolle:
  - "releases"
  - "troubleshooting"
slug: "git-kernel-org-forklart-sidens-oppbygning-og-praktisk-bruk"
translationId: "article-91dab903d58c6173"
translationOf: git-kernel-org-erklaert
translationSourceHash: 335115e986b578113dcf0702e214b70aa36514ca1a92ab2107de9e4ca3c59099
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T03:23:14.481Z
translationReview: automatic
aktualisiert: 2026-12-06
url: https://rafaelpfister.ch/no/blog/git-kernel-org-forklart-sidens-oppbygning-og-praktisk-bruk
---

[git.kernel.org](https://git.kernel.org/) er Git-serveren til kernel.org. Her finnes hovedutviklingsgrenen til Linus Torvalds, stabile kjerner, linux-next, hundrevis av subsystem- og utviklertrær samt verktøy som `git` selv, `e2fsprogs` eller Linux-man-sidene. Nettgrensesnittet er en tilpasset versjon av [cgit](https://git.zx2c4.com/cgit/about/) (oppgitt som `cgit 1.3.1-korg` i bunnteksten). Det er kun for lesing: Det finnes ingen kontoer, issues eller pull requests. Kjerneutviklingen foregår via e-postlister, med arkiv på [lore.kernel.org](https://lore.kernel.org/); git.kernel.org viser resultatet, altså commitene som vedlikeholdere har tatt inn i trærne sine.

Typiske grunner til å besøke siden er en CVE-oppføring som viser til en kjerne-commit, spørsmålet om en bestemt rettelse er inkludert i en kjerneversjon, eller å lese en enkelt kildefil uten å klone hele repositoryet.

## Startsiden: Repository-liste

Startsiden viser alle offentlige repositories i en tabell. Grupperingen følger filstien på serveren: Hver mellomoverskrift som `pub/scm/fs` eller `pub/scm/linux` er en katalog, og under den står repositoryene med stien relativt til denne katalogen.

<details class="options-details">
<summary>Oversikt over kolonnene</summary>

| Kolonne | Innhold |
|---|---|
| Name | Sti til repositoryet under gruppen, f.eks. `xfs/xfs-linux.git` under `pub/scm/fs` |
| Description | Innholdet i filen `description` i repositoryet. «Unnamed repository; edit this file …» er Git-standardteksten og betyr bare at operatøren ikke har angitt en beskrivelse |
| Owner | ansvarlig person eller gruppe (f.eks. «XFS FS Group», «Infra Team») |
| Idle | Tid siden siste commit på en hvilken som helst branch; en lav verdi viser et tre som vedlikeholdes aktivt |
| Links | Direkte lenker til repositoryets visninger `summary`, `log` og `tree` |

</details>

De viktigste gruppene:

| Gruppe | Innhold |
|---|---|
| `pub/scm/linux` | Kjernetrær: Mainline, Stable, linux-next samt vedlikeholdernes personlige trær og subsystemtrær |
| `pub/scm/fs` | Filsystemer med userspace-verktøy (ext2/3/4, XFS, fscrypt, fsverity) |
| `pub/scm/libs` | Biblioteker som `libcap`, `libgpiod`, `libtraceevent` |
| `pub/scm/git` | Selve Git-prosjektet (`git.git`) med HTML-dokumentasjon og man-sider |
| `pub/scm/docs` | Dokumentasjonskilder, inkludert `man-pages` og PGP-nøklene til kjerneutviklerne (`kernel/pgpkeys.git`) |
| `pub/scm/infra` | Infrastrukturen til kernel.org, f.eks. cgit-forken og transparensloggene til Gitolite-serveren |
| `pub/scm/bluetooth`, `devel`, `editors` | BlueZ, utviklerverktøy som `sparse` og `pahole`, Linus Torvalds’ `uemacs` |

Listen er svært lang fordi hver vedlikeholder med konto kan legge egne trær under `pub/scm/linux/kernel/git/`. Søke feltet øverst til høyre filtrerer listen etter navn, beskrivelse og Owner. Søket kan også åpnes direkte som URL, f.eks. `https://git.kernel.org/?q=xfs`.

## Stiskjemaet for kjernetrær

Kjernerepositories følger mønsteret:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/<konto>/<repository>.git/
```

`<konto>` er brukernavnet til vedlikeholderen på kernel.org, ikke nødvendigvis fullt navn (`akpm` er Andrew Morton, `acme` er Arnaldo Carvalho de Melo). For de fleste spørsmål holder det med tre trær:

| Tre | Sti | Formål |
|---|---|---|
| Mainline | `torvalds/linux.git` | Utviklingsgrenen til Linus Torvalds; her oppstår utgivelsene `v7.3`, `v7.4-rc1` osv. |
| Stable | `stable/linux.git` | Vedlikeholdte versjoner med rettelser (`v7.3.1`, `v7.3.2` …) og langtidskjerner; én branch per versjonsserie, f.eks. `linux-7.3.y` |
| linux-next | `next/linux-next.git` | Daglig sammenslått status for alle subsystemtrær til neste merge-vindu |

En rettelse går som regel gjennom disse trærne i denne rekkefølgen: Den havner først i treet til det ansvarlige subsystemet, vises i linux-next, tas inn i Mainline av Linus Torvalds i merge-vinduet via en pull request-e-post, og tilbakeporteres deretter til Stable-branchene. Hvilket subsystemtre som er ansvarlig, står i filen `MAINTAINERS` i kjernekildekoden (linjer med `T: git …`).

## Visningene i et repository

Et klikk på et repository-navn åpner visningen `summary`. Fanelinjen over leder til de andre visningene; til venstre velger et nedtrekksfelt branchen som alle visningene gjelder.

<details class="options-details">
<summary>Oversikt over visningene</summary>

| Visning | Innhold |
|---|---|
| about | Repositoryets README, dersom den er lagt inn |
| summary | Brancher med siste commit, de nyeste taggene med nedlastingslenke, de siste ti commitene og klone-URL-ene |
| refs | Fullstendig liste over alle brancher og tagger |
| log | Commit-historikk med søkefelt; kolonnene alder, commit-melding, forfatter, endrede filer og linjer |
| tree | Filtre for valgt branch eller commit, med lenker til `plain` (råfil) og `log` (filhistorikk) |
| commit | Metadata og diff for en enkelt commit |
| diff | Forskjell mellom to commiter eller mellom en commit og forgjengeren |
| stats | Commit-statistikk per forfatter over et valgbart tidsrom |

</details>

I `summary`-visningen er taggblokken nyttig for å se gjeldende versjon: Mainline viser release candidates (`v7.4-rc5`) og utgivelser (`v7.3`). Nedlastingslenkene oppretter et arkiv på forespørsel og er derfor ikke alltid tilgjengelige; for ferdige utgivelser er tarballene på [kernel.org](https://kernel.org/) eller `cdn.kernel.org` den tiltenkte nedlastingsmåten, også med PGP-signatur.

Nederst i `summary`-visningen finnes klone-URL-ene. Ved siden av `https://` og den ukrypterte `git://` er det oppgitt et speil hos Google (`kernel.googlesource.com`) som leverer samme innhold.

## Søke i historikken

Søkefeltet i `log`-visningen har et nedtrekksfelt med fire moduser. Hver modus er også tilgjengelig som URL-parameter, slik at søk kan lagres som bokmerker eller lenkes til i saker:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=grep&q=CVE
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Parameter | Virkning |
|---|---|
| `qt=grep` | Søker i commit-meldingene (valget «log msg») |
| `qt=author` | Søker i forfatterfeltet (navn eller e-postadresse) |
| `qt=committer` | Søker i committer-feltet, altså personen som tok inn commiten |
| `qt=range` | Viser et område i Git-notasjon, f.eks. `q=v7.3-rc6..v7.3-rc7` for alle commiter mellom to tagger |
| `q=` | Søkeord eller område |
| `h=` | Branch som søket gjelder, f.eks. `h=linux-7.3.y` i Stable-treet |
| `ofs=` | Forskyvning for sideinndeling (git.kernel.org viser 200 commiter per side) |

</details>

Området `v7.3-rc6..v7.3-rc7` besvarer spørsmålet «Hva har endret seg mellom to versjoner?» direkte i nettleseren. I Stable-treet viser `qt=range&q=v7.3.1..v7.3.2&h=linux-7.3.y` alle rettelsene som er lagt til med en Stable-oppdatering.

## Lese en commit

En enkelt commit kan adresseres via den fullstendige SHA-1-hashen:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=<sha>
```

Visningen viser forfatter, committer, dato, overordnet commit (`parent`), den fullstendige commit-meldingen og diffen. På slutten av en kjerne-commit-melding finnes trailere som `Signed-off-by:`, `Reviewed-by:` og `Fixes: <sha> ("Titel")`. Linjen `Fixes:` angir commiten som introduserte feilen; dermed kan det avgrenses fra hvilken versjon et system er berørt. `Link:` viser som regel til den tilhørende diskusjonen i lore.kernel.org, `Cc: stable@vger.kernel.org` markerer rettelsen for tilbakeportering til Stable-kjernene.

Hvis `commit` i URL-en erstattes med `patch`, leverer serveren commiten som en patchfil i e-postformat (`text/plain`), som kan brukes med `git am` eller `patch`.

## Kort-URL-er i CVE-oppføringer

Siden kjerneprosjektet selv tildeler CVE-numre, viser oppføringene i CVE-listen og NVD til kort-URL-er på formen `https://git.kernel.org/stable/c/<sha>`. git.kernel.org videresender disse med HTTP 301 til commit-visningen i riktig tre:

| Kort-URL | Mål |
|---|---|
| `https://git.kernel.org/stable/c/<sha>` | Commit i Stable-treet `stable/linux.git` |
| `https://git.kernel.org/linus/<sha>` | Commit i Mainline `torvalds/linux.git` |

En CVE-oppføring nevner som regel flere slike lenker: én per Stable-branch som rettelsen er tilbakeportert til, og én for Mainline. Hashene er ulike fordi hver tilbakeportering er en egen commit. Commit-meldingen for tilbakeporteringen nevner hashen til originalen i Mainline, enten som linjen `commit <sha> upstream.` eller som `[ Upstream commit <sha> ]`.

## Kontrollere om en rettelse er inkludert i en versjon

Nettgrensesnittet viser ikke hvilke tagger en commit er inkludert i. Til det trengs en lokal klone. Til dette formålet holder det med en klone uten filinnhold, som bare laster commit-historikken:

```bash
git clone --filter=blob:none --no-checkout https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `clone` | Oppretter en lokal kopi av repositoryet |
| `--filter=blob:none` | Partial clone: laster commiter og katalogstrukturer, filinnhold (blober) først ved behov |
| `--no-checkout` | Oppretter ingen arbeidskatalog; ikke nødvendig for spørringer i historikken |
| URL | HTTPS-klone-URL fra `summary`-visningen av Stable-treet |

</details>

Deretter besvarer en kommando i den klonede katalogen spørsmålet om den første versjonen med rettelsen:

```bash
git describe --contains <sha>
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `describe` | Beskriver en commit relativt til en tagg |
| `--contains` | Finner den eldste taggen som inneholder commiten, i stedet for den nyeste taggen før den |
| `<sha>` | Hash for commiten, f.eks. fra kort-URL-en i CVE-oppføringen |

</details>

Utdataene har formen `v7.3.2~14`: Rettelsen er inkludert fra `v7.3.2`. Alle tagger med commiten listes av `git tag --contains <sha>`. Den som bare trenger en enkelt fil eller en status for lesing, kan bruke visningene `tree` og `plain` i nettleseren i stedet for en klone.

For fullstendig kildekode til bygging holder det med en grunn klone av en tagg:

```bash
git clone --depth 1 --branch v7.3 https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `--depth 1` | Laster bare siste commit uten historikk; nedlastingen reduseres fra flere GB til noen hundre MB |
| `--branch v7.3` | Velger taggen eller branchen som sjekkes ut |
| URL | Klone-URL for Mainline |

</details>

## Følge endringer

Hvert repository tilbyr en Atom-feed for standardbranchen under `…/<repository>.git/atom/`, for Mainline altså `https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/atom/`. En feed-leser viser dermed nye commiter uten at siden må åpnes regelmessig. For Mainline produserer feeden mange oppføringer per dag under merge-vinduet; for utgivelser og Stable-oppdateringer er versjonsoversikten på [kernel.org](https://kernel.org/) eller dens feed den roligere kilden.

## Endringslogg

- **6. desember 2026:** Oppdatert: Versjonsangivelsen i `summary`-visningen oppdatert til Mainline-utgivelsen `v7.3` og release candidate `v7.4-rc5`.

## Kilder

1.  [git.kernel.org](https://git.kernel.org/): Repository-liste med grupper, Owner- og Idle-kolonne; søkefeltet på startsiden.

2.  [torvalds/linux.git](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/): Mainline med visningene summary, log, tree, klone-URL-er og Atom-feed.

3.  [stable/linux.git](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/): Stable- og langtidskjerner, én branch per versjonsserie.

4.  [cgit](https://git.zx2c4.com/cgit/about/): Oppstrømsprosjektet for nettgrensesnittet, dokumentasjon av URL-parametrene.

5.  [Kernel Docs: Everything you ever wanted to know about Linux -stable releases](https://docs.kernel.org/process/stable-kernel-rules.html): Regler for tilbakeporteringer, trailer `Cc: stable` og henvisning til oppstrømscommiten.

6.  [Kernel Docs: CVEs](https://docs.kernel.org/process/cve.html): CVE-tildeling ved kjerneprosjektet og oppbygningen av oppføringene.

7.  [Kernel Docs: Submitting patches](https://docs.kernel.org/process/submitting-patches.html): Betydningen av trailerne `Fixes:`, `Link:`, `Signed-off-by:`.

8.  [git-describe](https://git-scm.com/docs/git-describe): Man-side, alternativet `--contains`.

9.  [git-clone](https://git-scm.com/docs/git-clone): Man-side, alternativene `--filter`, `--depth`, `--branch`, `--no-checkout`.

10.  [lore.kernel.org](https://lore.kernel.org/): Arkiv over kjerne-e-postlistene som `Link:`-trailerne viser til.

11.  [kernel.org](https://www.kernel.org/): Oversikt over gjeldende Mainline-, Stable- og langtidsversjoner.
