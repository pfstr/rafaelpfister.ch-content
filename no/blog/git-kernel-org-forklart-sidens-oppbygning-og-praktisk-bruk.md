---
title: "git.kernel.org explained: site structure and practical use"
navTitle: "git.kernel.org"
description: "git.kernel.org is the Git hosting service for Linux kernel development. This overview explains the repository list, path scheme, summary, log, tree and commit views, URL search parameters, and the short URLs referenced by kernel CVEs."
date: "2026-10-29"
kategorie: "Linux kernel"
timeToRead: "9 min read"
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
translationSourceHash: 3a9cf373d0ed63e5b142b2be83939295ce0dbe62f6aeb0b5494d63af24d8224f
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:32:43.946Z
translationReview: automatic
url: https://rafaelpfister.ch/no/blog/git-kernel-org-forklart-sidens-oppbygning-og-praktisk-bruk
---

[git.kernel.org](https://git.kernel.org/) is the Git server of kernel.org. It hosts Linus Torvalds' main development branch, the stable kernels, linux-next, hundreds of subsystem and developer trees, as well as tools such as `git` itself, `e2fsprogs` and the Linux man pages. The web interface is a customised version of [cgit](https://git.zx2c4.com/cgit/about/) (identified in the footer as `cgit 1.3.1-korg`). It is read-only: there are no accounts, issues or pull requests. Kernel development takes place through mailing lists, whose archive is available at [lore.kernel.org](https://lore.kernel.org/); git.kernel.org displays the result, namely the commits that maintainers have incorporated into their trees.

Typical reasons to visit include a CVE entry referring to a kernel commit, determining whether a particular fix is included in a kernel version, or reading an individual source file without cloning the entire repository.

## The home page: repository list

The home page lists all public repositories in a table. Grouping follows the file path on the server: each intermediate heading such as `pub/scm/fs` or `pub/scm/linux` is a directory, with repositories listed below it using their path relative to that directory.

<details class="options-details">
<summary>Overview of columns</summary>

| Column | Content |
|---|---|
| Name | Path of the repository below the group, e.g. `xfs/xfs-linux.git` below `pub/scm/fs` |
| Description | Contents of the `description` file in the repository. “Unnamed repository; edit this file …” is Git's default text and only means that the operator has not set a description |
| Owner | responsible person or group (e.g. “XFS FS Group”, “Infra Team”) |
| Idle | Time since the last commit on any branch; a small value indicates an actively maintained tree |
| Links | Direct links to the repository's `summary`, `log` and `tree` views |

</details>

The most important groups:

| Group | Content |
|---|---|
| `pub/scm/linux` | Kernel trees: mainline, stable, linux-next, plus the personal and subsystem trees of maintainers |
| `pub/scm/fs` | File systems together with userspace tools (ext2/3/4, XFS, fscrypt, fsverity) |
| `pub/scm/libs` | Libraries such as `libcap`, `libgpiod`, `libtraceevent` |
| `pub/scm/git` | The Git project itself (`git.git`) with HTML documentation and man pages |
| `pub/scm/docs` | Documentation sources, including `man-pages` and the PGP keys of kernel developers (`kernel/pgpkeys.git`) |
| `pub/scm/infra` | kernel.org infrastructure, e.g. the cgit fork and the Gitolite server's transparency logs |
| `pub/scm/bluetooth`, `devel`, `editors` | BlueZ, developer tools such as `sparse` and `pahole`, Linus Torvalds' `uemacs` |

The list is very long because every maintainer with an account can store their own trees under `pub/scm/linux/kernel/git/`. The search field at the top right filters the list by name, description and owner. The search can also be called directly as a URL, e.g. `https://git.kernel.org/?q=xfs`.

## The path scheme of kernel trees

Kernel repositories follow this pattern:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/<konto>/<repository>.git/
```

`<konto>` is the maintainer's username on kernel.org, not necessarily their full name (`akpm` is Andrew Morton, `acme` is Arnaldo Carvalho de Melo). For most questions, three trees are sufficient:

| Tree | Path | Purpose |
|---|---|---|
| Mainline | `torvalds/linux.git` | Linus Torvalds' development branch; releases such as `v7.3`, `v7.4-rc1` etc. are created here |
| Stable | `stable/linux.git` | Maintained versions with fixes (`v7.3.1`, `v7.3.2` …) and long-term kernels; one branch per version series, e.g. `linux-7.3.y` |
| linux-next | `next/linux-next.git` | Daily integrated state of all subsystem trees for the next merge window |

A fix usually passes through these trees in this order: it first lands in the responsible subsystem's tree, appears in linux-next, is incorporated into mainline by Linus Torvalds during the merge window via a pull-request email, and is then backported to stable branches. The responsible subsystem tree is specified in the `MAINTAINERS` file in the kernel source code (lines with `T: git …`).

## Repository views

Clicking a repository name opens the `summary` view. The tab bar above it leads to the other views; a drop-down field to the left selects the branch to which all views apply.

<details class="options-details">
<summary>Overview of views</summary>

| View | Content |
|---|---|
| about | Repository README, if available |
| summary | Branches with the latest commit, newest tags with download links, the last ten commits and clone URLs |
| refs | Complete list of all branches and tags |
| log | Commit history with search field; columns for age, commit message, author, changed files and lines |
| tree | File tree for the selected branch or commit, with links to `plain` (raw file) and `log` (file history) |
| commit | Metadata and diff of an individual commit |
| diff | Difference between two commits or between a commit and its predecessor |
| stats | Commit statistics by author for a selectable period |

</details>

In the `summary` view, the tag block is useful for identifying the current version: mainline shows release candidates (`v7.3-rc7`) and releases (`v7.3`). The download links generate an archive on request and are therefore not always available; for completed releases, the tarballs on [kernel.org](https://kernel.org/) or `cdn.kernel.org` are the intended source, also with PGP signature.

At the end of the `summary` view are the clone URLs. Besides `https://` and the unencrypted `git://`, a mirror at Google (`kernel.googlesource.com`) is listed, providing the same content.

## Searching the history

The search field in the `log` view has a drop-down menu with four modes. Each mode is also available as a URL parameter, allowing searches to be bookmarked or linked in tickets:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=grep&q=CVE
```

<details class="options-details">
<summary>Options explained</summary>

| Parameter | Effect |
|---|---|
| `qt=grep` | Searches commit messages (“log msg” selection) |
| `qt=author` | Searches the author field (name or email address) |
| `qt=committer` | Searches the committer field, i.e. the person who accepted the commit |
| `qt=range` | Displays a range in Git notation, e.g. `q=v7.3-rc6..v7.3-rc7` for all commits between two tags |
| `q=` | Search term or range |
| `h=` | Branch to which the search applies, e.g. `h=linux-7.3.y` in the stable tree |
| `ofs=` | Offset for pagination (git.kernel.org shows 200 commits per page) |

</details>

The range `v7.3-rc6..v7.3-rc7` directly answers the question “What changed between two versions?” in the browser. In the stable tree, `qt=range&q=v7.3.1..v7.3.2&h=linux-7.3.y` shows all fixes added with a stable update.

## Reading a commit

An individual commit can be addressed using its full SHA-1 hash:

```text
https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=<sha>
```

The view shows the author, committer, date, parent commit (`parent`), full commit message and diff. At the end of a kernel commit message are trailers such as `Signed-off-by:`, `Reviewed-by:` and `Fixes: <sha> ("Titel")`. The `Fixes:` line names the commit that introduced the bug; this helps determine from which version a system is affected. `Link:` usually refers to the related discussion on lore.kernel.org, while `Cc: stable@vger.kernel.org` marks the fix for backporting to stable kernels.

Replacing `commit` in the URL with `patch` makes the server return the commit as a patch file in mail format (`text/plain`), which can be applied with `git am` or `patch`.

## Short URLs in CVE entries

Since the kernel project began assigning CVE numbers itself, entries in the CVE list and the NVD have referred to short URLs in the form `https://git.kernel.org/stable/c/<sha>`. git.kernel.org redirects these via HTTP 301 to the commit view in the appropriate tree:

| Short URL | Destination |
|---|---|
| `https://git.kernel.org/stable/c/<sha>` | Commit in the stable tree `stable/linux.git` |
| `https://git.kernel.org/linus/<sha>` | Commit in mainline `torvalds/linux.git` |

A CVE entry generally lists several such links: one per stable branch to which the fix was backported, and one for mainline. The hashes differ because each backport is a separate commit. The backport's commit message names the hash of the original in mainline, either as a `commit <sha> upstream.` line or as `[ Upstream commit <sha> ]`.

## Checking whether a fix is included in a version

The web interface does not show which tags contain a commit. A local clone is required for this. For this purpose, a clone without file contents is sufficient, loading only the commit history:

```bash
git clone --filter=blob:none --no-checkout https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `clone` | Creates a local copy of the repository |
| `--filter=blob:none` | Partial clone: loads commits and directory structures, file contents (blobs) only when needed |
| `--no-checkout` | Does not create a working directory; not needed for history queries |
| URL | HTTPS clone URL from the `summary` view of the stable tree |

</details>

Then, a command in the cloned directory answers the question of the first version containing the fix:

```bash
git describe --contains <sha>
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `describe` | Describes a commit relative to a tag |
| `--contains` | Searches for the oldest tag containing the commit instead of the most recent preceding tag |
| `<sha>` | Commit hash, e.g. from the short URL in the CVE entry |

</details>

The output has the form `v7.3.2~14`: the fix is included from `v7.3.2`. `git tag --contains <sha>` lists all tags containing the commit. If only a single file or a revision is needed for reading, the `tree` and `plain` views can be used in the browser instead of cloning.

For the complete source code for building, a shallow clone of a tag is sufficient:

```bash
git clone --depth 1 --branch v7.3 https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
```

<details class="options-details">
<summary>Options explained</summary>

| Option | Effect |
|---|---|
| `--depth 1` | Downloads only the latest commit without history; the download shrinks from several GB to a few hundred MB |
| `--branch v7.3` | Selects the tag or branch to check out |
| URL | Clone URL of mainline |

</details>

## Tracking changes

Each repository offers an Atom feed for its default branch at `…/<repository>.git/atom/`, and for mainline this is `https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/atom/`. A feed reader can therefore show new commits without the page needing to be visited regularly. For mainline, the feed generates many entries per day during the merge window; for releases and stable updates, the version overview on [kernel.org](https://kernel.org/) or its feed is the quieter source.

## Sources

1.  [git.kernel.org](https://git.kernel.org/): Repository list with groups, owner and idle columns; search field on the home page.

2.  [torvalds/linux.git](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/): Mainline with summary, log and tree views, clone URLs and Atom feed.

3.  [stable/linux.git](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/): Stable and long-term kernels, one branch per version series.

4.  [cgit](https://git.zx2c4.com/cgit/about/): Upstream of the web interface, documentation of URL parameters.

5.  [Kernel Docs: Everything you ever wanted to know about Linux -stable releases](https://docs.kernel.org/process/stable-kernel-rules.html): Rules for backports, trailer `Cc: stable` and reference to the upstream commit.

6.  [Kernel Docs: CVEs](https://docs.kernel.org/process/cve.html): CVE assignment by the kernel project and structure of the entries.

7.  [Kernel Docs: Submitting patches](https://docs.kernel.org/process/submitting-patches.html): Meaning of the trailers `Fixes:`, `Link:`, `Signed-off-by:`.

8.  [git-describe](https://git-scm.com/docs/git-describe): Man page, option `--contains`.

9.  [git-clone](https://git-scm.com/docs/git-clone): Man page, options `--filter`, `--depth`, `--branch`, `--no-checkout`.

10.  [lore.kernel.org](https://lore.kernel.org/): Archive of kernel mailing lists referred to by the `Link:` trailers.
