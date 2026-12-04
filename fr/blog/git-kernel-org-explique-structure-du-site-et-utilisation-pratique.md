---
title: "git.kernel.org expliqué : structure du site et utilisation pratique"
navTitle: "git.kernel.org"
description: "git.kernel.org est l’hébergement Git du développement du noyau Linux. Cet aperçu explique la liste des dépôts, le schéma des chemins, les vues summary, log, tree et commit, les paramètres de recherche dans l’URL et les URL courtes auxquelles renvoient les CVE du noyau."
date: "2026-10-29"
kategorie: "Noyau Linux"
timeToRead: "9 min de lecture"
themen:
  - linux-kernel
produkte:
  - "linux-kernel"
protokolle:
  - "releases"
  - "troubleshooting"
slug: "git-kernel-org-explique-structure-du-site-et-utilisation-pratique"
translationId: "article-91dab903d58c6173"
translationOf: git-kernel-org-erklaert
translationSourceHash: 3a9cf373d0ed63e5b142b2be83939295ce0dbe62f6aeb0b5494d63af24d8224f
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:30:28.090Z
translationReview: automatic
url: https://rafaelpfister.ch/fr/blog/git-kernel-org-explique-structure-du-site-et-utilisation-pratique
---

[git.kernel.org](https://git.kernel.org/) est le serveur Git de kernel.org. On y trouve la branche de développement principale de Linus Torvalds, les noyaux stables, linux-next, des centaines d’arbres de sous-systèmes et de développeurs, ainsi que des outils tels que `git` lui-même, `e2fsprogs` ou les pages de manuel Linux. L’interface web est une version adaptée de [cgit](https://git.zx2c4.com/cgit/about/) (indiquée dans le pied de page comme `cgit 1.3.1-korg`). Elle est en lecture seule : il n’y a ni comptes, ni issues, ni pull requests. Le développement du noyau se déroule via des listes de diffusion, dont l’archive se trouve sur [lore.kernel.org](https://lore.kernel.org/) ; git.kernel.org affiche le résultat, c’est-à-dire les commits que les mainteneurs ont intégrés dans leurs arbres.

Les raisons typiques de consulter le site sont une entrée CVE renvoyant à un commit du noyau, la question de savoir si un correctif donné est inclus dans une version du noyau, ou la lecture d’un fichier source individuel sans cloner tout le dépôt.

## La page d’accueil : liste des dépôts

La page d’accueil répertorie tous les dépôts publics dans un tableau. Le regroupement suit le chemin de fichier sur le serveur : chaque intertitre tel que `pub/scm/fs` ou `pub/scm/linux` est un répertoire ; en dessous figurent les dépôts avec leur chemin relatif à ce répertoire.

<details class="options-details">
<summary>Aperçu des colonnes</summary>

| Colonne | Contenu |
|---|---|
| Nom | Chemin du dépôt sous le groupe, p. ex. `xfs/xfs-linux.git` sous `pub/scm/fs` |
| Description | Contenu du fichier `description` dans le dépôt. « Unnamed repository; edit this file … » est le texte standard de Git et signifie seulement que l’opérateur n’a pas défini de description |
| Propriétaire | personne ou groupe responsable (p. ex. « XFS FS Group », « Infra Team ») |
| Inactif | temps écoulé depuis le dernier commit sur n’importe quelle branche ; une petite valeur indique un arbre activement maintenu |
| Liens | accès directs aux vues `summary`, `log` et `tree` du dépôt |

</details>

Les groupes les plus importants :

| Groupe | Contenu |
|---|---|
| `pub/scm/linux` | Arbres du noyau : mainline, stable, linux-next, ainsi que les arbres personnels et de sous-systèmes des mainteneurs |
| `pub/scm/fs` | Systèmes de fichiers et outils userspace (ext2/3/4, XFS, fscrypt, fsverity) |
| `pub/scm/libs` | Bibliothèques telles que `libcap`, `libgpiod`, `libtraceevent` |
| `pub/scm/git` | Le projet Git lui-même (`git.git`) avec documentation HTML et pages de manuel |
| `pub/scm/docs` | Sources de documentation, dont `man-pages` et les clés PGP des développeurs du noyau (`kernel/pgpkeys.git`) |
| `pub/scm/infra` | Infrastructure de kernel.org, p. ex. le fork de cgit et les journaux de transparence du serveur Gitolite |
| `pub/scm/bluetooth`, `devel`, `editors` | BlueZ, outils de développement tels que `sparse` et `pahole`, `uemacs` de Linus Torvalds |

La liste est très longue, car sous `pub/scm/linux/kernel/git/` seulement, chaque mainteneur disposant d’un compte peut déposer ses propres arbres. Le champ de recherche en haut à droite filtre la liste par nom, description et propriétaire. La recherche peut aussi être appelée directement sous forme d’URL, p. ex. `https://git.kernel.org/?q=xfs`.

## Le schéma des chemins des arbres du noyau

Les dépôts du noyau suivent le modèle suivant :

```text
https://git.kernel.org/pub/scm/linux/kernel/git/<konto>/<repository>.git/
```

`<konto>` est le nom d’utilisateur du mainteneur sur kernel.org, pas nécessairement son nom complet (`akpm` est Andrew Morton, `acme` est Arnaldo Carvalho de Melo). Pour la plupart des questions, trois arbres suffisent :

| Arbre | Chemin | Objectif |
|---|---|---|
| Mainline | `torvalds/linux.git` | Branche de développement de Linus Torvalds ; c’est là que naissent les versions `v7.3`, `v7.4-rc1` etc. |
| Stable | `stable/linux.git` | Versions maintenues avec correctifs (`v7.3.1`, `v7.3.2` …) et noyaux à long terme ; une branche par série de versions, p. ex. `linux-7.3.y` |
| linux-next | `next/linux-next.git` | État fusionné quotidiennement de tous les arbres de sous-systèmes pour la prochaine fenêtre de fusion |

Un correctif traverse généralement ces arbres dans cet ordre : il arrive d’abord dans l’arbre du sous-système responsable, apparaît dans linux-next, est intégré dans la mainline par Linus Torvalds pendant la fenêtre de fusion via un e-mail de pull request, puis rétroporté vers les branches stable. L’arbre de sous-système responsable est indiqué dans le fichier `MAINTAINERS` du code source du noyau (lignes commençant par `T: git …`).

## Les vues d’un dépôt

Un clic sur le nom d’un dépôt ouvre la vue `summary`. La barre d’onglets au-dessus mène aux autres vues ; à sa gauche, une liste déroulante sélectionne la branche à laquelle se rapportent toutes les vues.

<details class="options-details">
<summary>Aperçu des vues</summary>

| Vue | Contenu |
|---|---|
| about | README du dépôt, s’il est disponible |
| summary | Branches avec le dernier commit, tags les plus récents avec lien de téléchargement, dix derniers commits et URL de clonage |
| refs | Liste complète de toutes les branches et de tous les tags |
| log | Historique des commits avec champ de recherche ; colonnes ancienneté, message de commit, auteur, fichiers et lignes modifiés |
| tree | Arborescence de fichiers pour la branche ou le commit sélectionné, avec des liens vers `plain` (fichier brut) et `log` (historique du fichier) |
| commit | Métadonnées et diff d’un commit individuel |
| diff | Différence entre deux commits ou entre un commit et son prédécesseur |
| stats | Statistiques de commits par auteur sur une période sélectionnable |

</details>

Dans la vue `summary`, le bloc de tags est utile pour connaître la version actuelle : la mainline affiche les release candidates (`v7.3-rc7`) et les versions finales (`v7.3`). Les liens de téléchargement génèrent une archive à la demande et ne sont donc pas toujours disponibles ; pour les versions finalisées, les tarballs sur [kernel.org](https://kernel.org/) ou `cdn.kernel.org` constituent la voie de téléchargement prévue, également avec signature PGP.

À la fin de la vue `summary` se trouvent les URL de clonage. Outre `https://` et le protocole non chiffré `git://`, un miroir chez Google (`kernel.googlesource.com`) est indiqué ; il fournit le même contenu.

## Rechercher dans l’historique

Le champ de recherche de la vue `log` comporte une liste déroulante avec quatre modes. Chaque mode est également disponible comme paramètre d’URL, ce qui permet d’enregistrer des recherches en favoris ou de les lier dans des tickets :

```text
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=grep&q=CVE
```

<details class="options-details">
<summary>Explication des options</summary>

| Paramètre | Effet |
|---|---|
| `qt=grep` | recherche dans les messages de commit (sélection « log msg ») |
| `qt=author` | recherche dans le champ auteur (nom ou adresse e-mail) |
| `qt=committer` | recherche dans le champ committer, c’est-à-dire la personne qui a intégré le commit |
| `qt=range` | affiche une plage en notation Git, p. ex. `q=v7.3-rc6..v7.3-rc7` pour tous les commits entre deux tags |
| `q=` | terme recherché ou plage |
| `h=` | branche à laquelle se rapporte la recherche, p. ex. `h=linux-7.3.y` dans l’arbre stable |
| `ofs=` | décalage pour la pagination (git.kernel.org affiche 200 commits par page) |

</details>

La plage `v7.3-rc6..v7.3-rc7` répond directement dans le navigateur à la question « Qu’est-ce qui a changé entre deux versions ? ». Dans l’arbre stable, `qt=range&q=v7.3.1..v7.3.2&h=linux-7.3.y` affiche tous les correctifs ajoutés avec une mise à jour stable.

## Lire un commit

Un commit individuel peut être adressé via son hash SHA-1 complet :

```text
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=<sha>
```

La vue affiche l’auteur, le committer, la date, le commit parent (`parent`), le message de commit complet et le diff. À la fin d’un message de commit du noyau figurent des trailers tels que `Signed-off-by:`, `Reviewed-by:` et `Fixes: <sha> ("Titel")`. La ligne `Fixes:` indique le commit qui a introduit l’erreur ; elle permet de déterminer à partir de quelle version un système est affecté. `Link:` renvoie généralement à la discussion associée sur lore.kernel.org, `Cc: stable@vger.kernel.org` marque le correctif à rétroporter dans les noyaux stable.

En remplaçant `commit` dans l’URL par `patch`, le serveur fournit le commit sous forme de fichier patch au format e-mail (`text/plain`), qui peut être appliqué avec `git am` ou `patch`.

## URL courtes dans les entrées CVE

Depuis que le projet noyau attribue lui-même des numéros CVE, les entrées de la liste CVE et de la NVD renvoient à des URL courtes de la forme `https://git.kernel.org/stable/c/<sha>`. git.kernel.org les redirige via HTTP 301 vers la vue du commit dans l’arbre correspondant :

| URL courte | Destination |
|---|---|
| `https://git.kernel.org/stable/c/<sha>` | Commit dans l’arbre stable `stable/linux.git` |
| `https://git.kernel.org/linus/<sha>` | Commit dans la mainline `torvalds/linux.git` |

Une entrée CVE mentionne généralement plusieurs liens de ce type : un par branche stable dans laquelle le correctif a été rétroporté, et un pour la mainline. Les hash diffèrent, car chaque rétroport est un commit distinct. Le message de commit du rétroport indique le hash de l’original dans la mainline, soit sous forme de ligne `commit <sha> upstream.`, soit sous forme de `[ Upstream commit <sha> ]`.

## Vérifier si un correctif est inclus dans une version

L’interface web n’indique pas dans quels tags un commit est inclus. Un clone local est nécessaire pour cela. À cette fin, un clone sans contenu de fichiers, qui ne télécharge que l’historique des commits, suffit :

```bash
git clone --filter=blob:none --no-checkout https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `clone` | crée une copie locale du dépôt |
| `--filter=blob:none` | Clone partiel : télécharge les commits et les structures de répertoires, le contenu des fichiers (blobs) seulement à la demande |
| `--no-checkout` | ne crée pas de répertoire de travail ; inutile pour interroger l’historique |
| URL | URL de clonage HTTPS de la vue `summary` de l’arbre stable |

</details>

Ensuite, une commande dans le répertoire cloné répond à la question de la première version contenant le correctif :

```bash
git describe --contains <sha>
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `describe` | décrit un commit relativement à un tag |
| `--contains` | recherche le tag le plus ancien contenant le commit, plutôt que le tag le plus récent antérieur |
| `<sha>` | hash du commit, p. ex. provenant de l’URL courte dans l’entrée CVE |

</details>

La sortie a la forme `v7.3.2~14` : le correctif est inclus à partir de `v7.3.2`. `git tag --contains <sha>` répertorie tous les tags contenant le commit. Si l’on a besoin uniquement d’un fichier individuel ou d’un état à consulter, on peut utiliser les vues `tree` et `plain` dans le navigateur plutôt qu’un clone.

Pour disposer du code source complet à compiler, un clone superficiel d’un tag suffit :

```bash
git clone --depth 1 --branch v7.3 https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `--depth 1` | télécharge uniquement le dernier commit sans historique ; le téléchargement passe de plusieurs Go à quelques centaines de Mo |
| `--branch v7.3` | sélectionne le tag ou la branche à extraire |
| URL | URL de clonage de la mainline |

</details>

## Suivre les modifications

Chaque dépôt propose un flux Atom de la branche par défaut sous `…/<repository>.git/atom/`, donc pour la mainline `https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/atom/`. Un lecteur de flux affiche ainsi les nouveaux commits sans qu’il soit nécessaire de consulter régulièrement la page. Pour la mainline, le flux génère de nombreuses entrées par jour pendant la fenêtre de fusion ; pour les versions et les mises à jour stable, l’aperçu des versions sur [kernel.org](https://kernel.org/) ou son flux est une source plus calme.

## Sources

1.  [git.kernel.org](https://git.kernel.org/) : liste des dépôts avec groupes, colonnes propriétaire et inactif ; champ de recherche de la page d’accueil.

2.  [torvalds/linux.git](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/) : mainline avec vues summary, log, tree, URL de clonage et flux Atom.

3.  [stable/linux.git](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/) : noyaux stable et longterm, une branche par série de versions.

4.  [cgit](https://git.zx2c4.com/cgit/about/) : amont de l’interface web, documentation des paramètres d’URL.

5.  [Kernel Docs: Everything you ever wanted to know about Linux -stable releases](https://docs.kernel.org/process/stable-kernel-rules.html) : règles de rétroportage, trailer `Cc: stable` et renvoi vers le commit amont.

6.  [Kernel Docs: CVEs](https://docs.kernel.org/process/cve.html) : attribution des CVE par le projet noyau et structure des entrées.

7.  [Kernel Docs: Submitting patches](https://docs.kernel.org/process/submitting-patches.html) : signification des trailers `Fixes:`, `Link:`, `Signed-off-by:`.

8.  [git-describe](https://git-scm.com/docs/git-describe) : page de manuel, option `--contains`.

9.  [git-clone](https://git-scm.com/docs/git-clone) : page de manuel, options `--filter`, `--depth`, `--branch`, `--no-checkout`.

10.  [lore.kernel.org](https://lore.kernel.org/) : archive des listes de diffusion du noyau auxquelles renvoient les trailers `Link:`.
