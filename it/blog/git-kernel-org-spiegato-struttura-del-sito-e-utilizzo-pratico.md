---
title: "git.kernel.org spiegato: struttura del sito e utilizzo pratico"
navTitle: "git.kernel.org"
description: "git.kernel.org è l'hosting Git dello sviluppo del kernel Linux. Questa panoramica spiega l'elenco dei repository, lo schema dei percorsi, le viste summary, log, tree e commit, i parametri di ricerca nell'URL e gli URL brevi a cui fanno riferimento le CVE del kernel."
date: "2026-10-29"
kategorie: "Kernel Linux"
timeToRead: "9 min di lettura"
themen:
  - linux-kernel
produkte:
  - "linux-kernel"
protokolle:
  - "releases"
  - "troubleshooting"
slug: "git-kernel-org-spiegato-struttura-del-sito-e-utilizzo-pratico"
translationId: "article-91dab903d58c6173"
translationOf: git-kernel-org-erklaert
translationSourceHash: 335115e986b578113dcf0702e214b70aa36514ca1a92ab2107de9e4ca3c59099
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T03:21:37.568Z
translationReview: automatic
aktualisiert: 2026-12-06
url: https://rafaelpfister.ch/it/blog/git-kernel-org-spiegato-struttura-del-sito-e-utilizzo-pratico
---

[git.kernel.org](https://git.kernel.org/) è il server Git di kernel.org. Qui si trovano il branch di sviluppo principale di Linus Torvalds, i kernel Stable, linux-next, centinaia di alberi di sottosistemi e sviluppatori, nonché strumenti come `git` stesso, `e2fsprogs` o le pagine man Linux. L'interfaccia web è una versione adattata di [cgit](https://git.zx2c4.com/cgit/about/) (indicata nel piè di pagina come `cgit 1.3.1-korg`). È in sola lettura: non ci sono account, issue né pull request. Lo sviluppo del kernel avviene tramite mailing list, il cui archivio si trova su [lore.kernel.org](https://lore.kernel.org/); git.kernel.org mostra il risultato, ossia i commit che i maintainer hanno integrato nei propri alberi.

I motivi tipici per visitarlo sono una voce CVE che rimanda a un commit del kernel, la domanda se una determinata correzione sia inclusa in una versione del kernel, oppure la lettura di un singolo file sorgente senza clonare l'intero repository.

## La pagina iniziale: elenco dei repository

La pagina iniziale elenca tutti i repository pubblici in una tabella. Il raggruppamento segue il percorso dei file sul server: ogni intestazione intermedia come `pub/scm/fs` o `pub/scm/linux` è una directory; sotto di essa sono elencati i repository con il relativo percorso rispetto a tale directory.

<details class="options-details">
<summary>Panoramica delle colonne</summary>

| Colonna | Contenuto |
|---|---|
| Nome | Percorso del repository sotto il gruppo, ad es. `xfs/xfs-linux.git` sotto `pub/scm/fs` |
| Descrizione | Contenuto del file `description` nel repository. «Unnamed repository; edit this file …» è il testo predefinito di Git e significa soltanto che il gestore non ha impostato una descrizione |
| Proprietario | Persona o gruppo responsabile (ad es. «XFS FS Group», «Infra Team») |
| Inattività | Tempo trascorso dall'ultimo commit su un qualsiasi branch; un valore basso indica un albero mantenuto attivamente |
| Collegamenti | Accessi diretti alle viste `summary`, `log` e `tree` del repository |

</details>

I gruppi principali:

| Gruppo | Contenuto |
|---|---|
| `pub/scm/linux` | Alberi del kernel: Mainline, Stable, linux-next e gli alberi personali e dei sottosistemi dei maintainer |
| `pub/scm/fs` | File system con strumenti userspace (ext2/3/4, XFS, fscrypt, fsverity) |
| `pub/scm/libs` | Librerie come `libcap`, `libgpiod`, `libtraceevent` |
| `pub/scm/git` | Il progetto Git stesso (`git.git`) con documentazione HTML e pagine man |
| `pub/scm/docs` | Fonti della documentazione, tra cui `man-pages` e le chiavi PGP degli sviluppatori del kernel (`kernel/pgpkeys.git`) |
| `pub/scm/infra` | Infrastruttura di kernel.org, ad es. il fork di cgit e i log di trasparenza del server Gitolite |
| `pub/scm/bluetooth`, `devel`, `editors` | BlueZ, strumenti per sviluppatori come `sparse` e `pahole`, `uemacs` di Linus Torvalds |

L'elenco è molto lungo perché solo sotto `pub/scm/linux/kernel/git/` ogni maintainer con un account può archiviare i propri alberi. Il campo di ricerca in alto a destra filtra l'elenco per nome, descrizione e proprietario. La ricerca può anche essere richiamata direttamente come URL, ad es. `https://git.kernel.org/?q=xfs`.

## Lo schema dei percorsi degli alberi del kernel

I repository del kernel seguono il modello:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/<konto>/<repository>.git/
```

`<konto>` è il nome utente del maintainer su kernel.org, non necessariamente il suo nome completo (`akpm` è Andrew Morton, `acme` è Arnaldo Carvalho de Melo). Per la maggior parte delle domande bastano tre alberi:

| Albero | Percorso | Scopo |
|---|---|---|
| Mainline | `torvalds/linux.git` | Branch di sviluppo di Linus Torvalds; qui nascono le release `v7.3`, `v7.4-rc1` ecc. |
| Stable | `stable/linux.git` | Versioni mantenute con correzioni (`v7.3.1`, `v7.3.2` …) e kernel Longterm; un branch per ogni serie di versioni, ad es. `linux-7.3.y` |
| linux-next | `next/linux-next.git` | Stato giornaliero integrato di tutti gli alberi dei sottosistemi per la prossima merge window |

Una correzione attraversa questi alberi generalmente in questo ordine: arriva prima nell'albero del sottosistema responsabile, compare in linux-next, viene integrata nella Mainline da Linus Torvalds durante la merge window tramite e-mail di pull request e poi sottoposta a backport nei branch Stable. L'albero del sottosistema responsabile è indicato nel file `MAINTAINERS` nel codice sorgente del kernel (righe con `T: git …`).

## Le viste di un repository

Facendo clic sul nome di un repository si apre la vista `summary`. La barra delle schede soprastante conduce alle altre viste; a sinistra, un menu a tendina seleziona il branch a cui si riferiscono tutte le viste.

<details class="options-details">
<summary>Panoramica delle viste</summary>

| Vista | Contenuto |
|---|---|
| about | README del repository, se disponibile |
| summary | Branch con l'ultimo commit, i tag più recenti con link di download, gli ultimi dieci commit e gli URL di clone |
| refs | Elenco completo di tutti i branch e tag |
| log | Cronologia dei commit con campo di ricerca; colonne età, messaggio di commit, autore, file e righe modificati |
| tree | Albero dei file del branch o commit selezionato, con link a `plain` (file grezzo) e `log` (cronologia del file) |
| commit | Metadati e diff di un singolo commit |
| diff | Differenza tra due commit oppure tra un commit e il suo predecessore |
| stats | Statistiche dei commit per autore in un intervallo selezionabile |

</details>

Nella vista `summary`, il blocco dei tag è utile per leggere la versione attuale: la Mainline mostra release candidate (`v7.4-rc5`) e release (`v7.3`). I link di download generano un archivio su richiesta e per questo non sono sempre disponibili; per le release definitive, i tarball su [kernel.org](https://kernel.org/) o `cdn.kernel.org` sono il canale di distribuzione previsto, anche con firma PGP.

Alla fine della vista `summary` si trovano gli URL di clone. Oltre a `https://` e all'`git://` non cifrato, è indicato un mirror presso Google (`kernel.googlesource.com`) che fornisce lo stesso contenuto.

## Cercare nella cronologia

Il campo di ricerca nella vista `log` dispone di un menu a tendina con quattro modalità. Ogni modalità è disponibile anche come parametro URL, per cui le ricerche possono essere salvate come segnalibri o collegate nei ticket:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=grep&q=CVE
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Parametro | Effetto |
|---|---|
| `qt=grep` | Cerca nei messaggi di commit (selezione «log msg») |
| `qt=author` | Cerca nel campo dell'autore (nome o indirizzo e-mail) |
| `qt=committer` | Cerca nel campo del committer, ossia nella persona che ha integrato il commit |
| `qt=range` | Mostra un intervallo nella notazione Git, ad es. `q=v7.3-rc6..v7.3-rc7` per tutti i commit tra due tag |
| `q=` | Termine di ricerca o intervallo |
| `h=` | Branch a cui si riferisce la ricerca, ad es. `h=linux-7.3.y` nell'albero Stable |
| `ofs=` | Offset per la paginazione (git.kernel.org mostra 200 commit per pagina) |

</details>

L'intervallo `v7.3-rc6..v7.3-rc7` risponde direttamente nel browser alla domanda «Che cosa è cambiato tra due versioni?». Nell'albero Stable, `qt=range&q=v7.3.1..v7.3.2&h=linux-7.3.y` mostra tutte le correzioni aggiunte con un aggiornamento Stable.

## Leggere un commit

Un singolo commit è indirizzabile tramite il suo hash SHA-1 completo:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=<sha>
```

La vista mostra autore, committer, data, il commit padre (`parent`), il messaggio di commit completo e il diff. Alla fine di un messaggio di commit del kernel si trovano trailer come `Signed-off-by:`, `Reviewed-by:` e `Fixes: <sha> ("Titel")`. La riga `Fixes:` indica il commit che ha introdotto l'errore; ciò permette di delimitare da quale versione un sistema è interessato. `Link:` rimanda solitamente alla discussione corrispondente su lore.kernel.org, `Cc: stable@vger.kernel.org` contrassegna la correzione da sottoporre a backport nei kernel Stable.

Sostituendo `commit` nell'URL con `patch`, il server fornisce il commit come file patch in formato e-mail (`text/plain`), applicabile con `git am` o `patch`.

## URL brevi nelle voci CVE

Da quando il progetto kernel assegna direttamente i numeri CVE, le voci nell'elenco CVE e nella NVD rimandano a URL brevi della forma `https://git.kernel.org/stable/c/<sha>`. git.kernel.org li reindirizza tramite HTTP 301 alla vista del commit nell'albero appropriato:

| URL breve | Destinazione |
|---|---|
| `https://git.kernel.org/stable/c/<sha>` | Commit nell'albero Stable `stable/linux.git` |
| `https://git.kernel.org/linus/<sha>` | Commit nella Mainline `torvalds/linux.git` |

Una voce CVE indica generalmente diversi link di questo tipo: uno per ogni branch Stable in cui la correzione è stata sottoposta a backport e uno per la Mainline. Gli hash differiscono perché ogni backport è un commit separato. Il messaggio di commit del backport indica l'hash dell'originale nella Mainline, come riga `commit <sha> upstream.` oppure come `[ Upstream commit <sha> ]`.

## Verificare se una correzione è inclusa in una versione

L'interfaccia web non mostra in quali tag sia incluso un commit. A questo scopo è necessario un clone locale. Per questo utilizzo è sufficiente un clone senza contenuti dei file, che scarica solo la cronologia dei commit:

```bash
git clone --filter=blob:none --no-checkout https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `clone` | Crea una copia locale del repository |
| `--filter=blob:none` | Clone parziale: scarica commit e strutture delle directory, i contenuti dei file (blob) solo quando necessari |
| `--no-checkout` | Non crea una directory di lavoro; non è necessario per interrogare la cronologia |
| URL | URL di clone HTTPS dalla vista `summary` dell'albero Stable |

</details>

Successivamente, un comando nella directory clonata risponde alla domanda sulla prima versione contenente la correzione:

```bash
git describe --contains <sha>
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `describe` | Descrive un commit rispetto a un tag |
| `--contains` | Cerca il tag più vecchio che contiene il commit, anziché il tag più recente precedente |
| `<sha>` | Hash del commit, ad es. dall'URL breve nella voce CVE |

</details>

L'output ha la forma `v7.3.2~14`: la correzione è inclusa a partire da `v7.3.2`. Tutti i tag con il commit sono elencati da `git tag --contains <sha>`. Chi necessita solo di un singolo file o di uno stato da leggere può usare nel browser le viste `tree` e `plain` anziché un clone.

Per il codice sorgente completo da compilare è sufficiente un clone superficiale di un tag:

```bash
git clone --depth 1 --branch v7.3 https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `--depth 1` | Scarica solo l'ultimo commit senza cronologia; il download si riduce da diversi GB ad alcune centinaia di MB |
| `--branch v7.3` | Seleziona il tag o il branch che viene estratto |
| URL | URL di clone della Mainline |

</details>

## Monitorare le modifiche

Ogni repository offre un feed Atom del branch predefinito sotto `…/<repository>.git/atom/`, per la Mainline quindi `https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/atom/`. Un lettore di feed mostra così i nuovi commit senza dover visitare regolarmente la pagina. Per la Mainline, il feed genera molte voci al giorno durante la merge window; per le release e gli aggiornamenti Stable, la panoramica delle versioni su [kernel.org](https://kernel.org/) o il relativo feed è la fonte più tranquilla.

## Cronologia delle modifiche

- **6 dicembre 2026:** Aggiornato: l'indicazione della versione nella vista `summary` è stata aggiornata alla release Mainline `v7.3` e alla release candidate `v7.4-rc5`.

## Fonti

1.  [git.kernel.org](https://git.kernel.org/): elenco dei repository con gruppi, colonne Proprietario e Inattività; campo di ricerca della pagina iniziale.

2.  [torvalds/linux.git](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/): Mainline con viste summary, log, tree, URL di clone e feed Atom.

3.  [stable/linux.git](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/): kernel Stable e Longterm, un branch per ogni serie di versioni.

4.  [cgit](https://git.zx2c4.com/cgit/about/): upstream dell'interfaccia web, documentazione dei parametri URL.

5.  [Kernel Docs: Everything you ever wanted to know about Linux -stable releases](https://docs.kernel.org/process/stable-kernel-rules.html): regole per i backport, trailer `Cc: stable` e riferimento al commit upstream.

6.  [Kernel Docs: CVEs](https://docs.kernel.org/process/cve.html): assegnazione delle CVE da parte del progetto kernel e struttura delle voci.

7.  [Kernel Docs: Submitting patches](https://docs.kernel.org/process/submitting-patches.html): significato dei trailer `Fixes:`, `Link:`, `Signed-off-by:`.

8.  [git-describe](https://git-scm.com/docs/git-describe): pagina man, opzione `--contains`.

9.  [git-clone](https://git-scm.com/docs/git-clone): pagina man, opzioni `--filter`, `--depth`, `--branch`, `--no-checkout`.

10.  [lore.kernel.org](https://lore.kernel.org/): archivio delle mailing list del kernel, a cui rimandano i trailer `Link:`.

11.  [kernel.org](https://www.kernel.org/): panoramica delle attuali versioni Mainline, Stable e Longterm.
