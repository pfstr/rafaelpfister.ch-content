---
title: "Rclone 1.76.0 : nombreux correctifs de sécurité, correctifs VFS et nouveaux backends"
navTitle: "Rclone 1.76.0"
description: "Rclone 1.76.0, publié le 6 novembre 2026, corrige des failles de sécurité dans serve, rc et plusieurs backends, dont une faille du proxy d’authentification dans serve sftp avec un CVSS de 8.1, corrige cinq erreurs dans la couche VFS et bloque par défaut les redirections HTTPS vers HTTP. Les opérateurs de montages, de services serve et de rc devraient effectuer la mise à jour et vérifier les nouveaux paramètres par défaut."
date: "2026-11-11"
kategorie: "Rclone"
timeToRead: "7 min de lecture"
themen:
  - rclone
produkte:
  - "rclone"
protokolle:
  - "releases"
  - "storage"
slug: "rclone-1-76-0-nombreuses-corrections-de-securite-correctifs-vfs-et-nouveaux-backends"
translationId: article-aa7be1fdff77b8cc
translationOf: rclone-1-76-0
translationSourceHash: 656ec69634638a0e21e69f2fbabe362ea68c2f0c24f793223bf6218d16ad132a
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:32:23.392Z
translationReview: automatic
url: https://rafaelpfister.ch/fr/blog/rclone-1-76-0-nombreuses-corrections-de-securite-correctifs-vfs-et-nouveaux-backends
---

# Rclone 1.76.0 : nombreux correctifs de sécurité, correctifs VFS et nouveaux backends

Rclone 1.76.0 est sorti le 6 novembre 2026, environ quatre semaines après la version 1.75.2 (9 octobre 2026). Le changelog compte vingt entrées dans la section Security, dont une faille dans le proxy d’authentification de `rclone serve sftp` avec un CVSS de 8.1, des fuites d’identifiants lors de redirections dans les backends Swift, NetStorage, Seafile et Ulozto, ainsi que plusieurs sorties via des liens symboliques dans le backend `local`. S’y ajoutent cinq correctifs dans la couche VFS, qui prend en charge `rclone mount` et les commandes serve, des améliorations du backend S3, deux nouveaux backends (Dosya et Infomaniak kDrive) et la nouvelle commande `index`. Certains paramètres par défaut changent : les redirections HTTPS vers HTTP sont refusées, les écouteurs TCP multipath sont désactivés et les motifs glob dans les filtres sont évalués plus strictement. Cette version s’adresse à toutes les personnes qui utilisent Rclone pour des montages, la synchronisation, des sauvegardes ou comme serveur avec `rclone serve` et `rclone rcd`. Pour en savoir plus sur les montages dans des conteneurs, consultez l’article [Exploiter de manière fiable des montages Rclone dans Docker](/blog/rclone-mount-in-docker-container).

## Vue d’ensemble des versions

| Version | Date | Type | Points principaux |
|---|---|---|---|
| 1.76.0 | 06.11.2026 | Version fonctionnelle | Correctifs de sécurité dans serve sftp (CVSS 8.1), rc, lib/http, local et quatre backends ; Go 1.27.3 ; cinq correctifs VFS ; protection contre les redirections `--allow-https-downgrade` ; nouveaux backends Dosya et Infomaniak kDrive ; commande `index` |

La version la plus récente jusqu’alors était 1.75.2. Aucune version corrective 1.76.x n’avait été publiée au 11 novembre 2026.

## Correctifs de sécurité avec avis

Le projet Rclone a publié les vulnérabilités suivantes en tant que GitHub Security Advisories le 6 novembre 2026. Toutes indiquent 1.76.0 comme version corrigée, et aucune ne dispose d’un identifiant CVE (état au 11 novembre 2026, marqué « CVE-PENDING » dans le changelog).

- **GHSA-66qv-66mg-9h74, CVSS 8.1 (élevé) :** Avec `rclone serve sftp` et `--auth-proxy`, la clé de cache du proxy d’authentification ne contenait pas le type d’authentification. Une clé publique connue pouvait ainsi être réutilisée comme mot de passe si le proxy d’authentification traitait différemment l’authentification par clé et par mot de passe, que l’attaquant et la victime utilisaient le même nom d’utilisateur et la même IP cliente, et que l’entrée de cache était encore valide (par défaut, 300 secondes d’inactivité). Des IP clientes identiques peuvent notamment apparaître derrière un NAT, un hôte bastion ou un répartiteur de charge. Selon l’avis, les autres protocoles serve ne sont pas affectés. Le champ des versions affectées indique « >= 1.51.0, <= 1.76.0 », tandis que celui de la version corrigée indique 1.76.0 ; l’entrée de correctif dans le changelog de 1.76.0 fait foi.
- **GHSA-vmgx-g9c5-669p, CVSS 4.2 :** Avec `serve sftp`, `serve ftp`, `serve http` et `serve webdav` utilisant `--auth-proxy`, une révocation dans le proxy d’authentification ne prenait pas effet tant qu’une réponse mise en cache existait. À partir de 1.76.0, une révocation prend effet dans les cinq minutes. `serve s3` n’est pas affecté.
- **GHSA-hwj7-wp9g-wrv9, CVSS 5.3 :** Le temps de réponse de la vérification bcrypt permettait de distinguer les noms d’utilisateur valides des noms invalides avec `--htpasswd` et `--user`. Sont notamment concernés `serve http`, `serve webdav`, `serve restic`, `serve s3`, `rcd` avec `--rc-htpasswd` et le point de terminaison Metrics avec `--metrics-htpasswd`, dans les versions 1.56.0 à 1.75.2. Les mots de passe ne sont toutefois pas divulgués.
- **GHSA-f8p4-8g4j-q3m2, CVSS 5.5 :** Si le serveur rc fonctionnait sans authentification HTTP, un client ayant accès au port pouvait épuiser la mémoire du processus avec une grande requête JSON vers une méthode non autorisée (déni de service, versions 1.46.0 à 1.75.2). La version 1.76.0 limite la taille des requêtes et refuse les appels non autorisés avant de lire le corps. Comme solution de contournement, l’avis recommande l’authentification HTTP pour rc et une limite de corps au niveau du proxy inverse ; selon l’avis, une liaison à localhost ne sépare pas les comptes utilisateurs locaux les uns des autres.
- **GHSA-m97j-7x65-wh93, CVSS 4.8 :** Les backends Swift, NetStorage et Seafile transmettaient des identifiants lors de redirections vers un autre hôte ou de HTTPS vers HTTP. L’exploitation n’est possible que si le point de terminaison configuré redirige lui-même, par exemple via un proxy. Comme solution de contournement, l’avis recommande uniquement des points de terminaison `https://` et aucun proxy qui rétrograde vers HTTP.
- **GHSA-3xpx-hjg2-vrjh, CVSS 4.8 :** Le backend Ulozto envoyait les en-têtes `X-Auth-Token` et `X-User-Token` lors de redirections de liens de téléchargement. Pour l’exploiter, un attaquant doit se trouver dans une position réseau lui permettant de rediriger le trafic CDN.
- **GHSA-r5wv-vqqh-2r9c, CVSS 4.0 :** Avec `--links` et `--metadata`, le backend `local` pouvait, via un lien symbolique injecté, écrire des attributs `user.*` en dehors du répertoire cible. Jusqu’à la mise à jour, l’avis recommande de ne pas utiliser les deux options ensemble lorsque des tiers peuvent influencer la cible.

En outre, la version 1.76.0 corrige dans le backend `local` d’autres cas sans avis distinct, dans lesquels `MkdirMetadata`, `Remove`, `Rmdir` et `DirMove` pouvaient agir via des liens symboliques en dehors du répertoire racine.

## Dépendances et paramètres par défaut modifiés

Rclone 1.76.0 est compilé avec Go 1.27.3. Le changelog mentionne CVE-2026-111943 : Go ajoute dans `crypto/x509` une liste de blocage pour les certificats intermédiaires compromis (CVSS 6.8 selon l’évaluation CISA-ADP, Go affecté avant 1.26.10 et de 1.27.0 jusqu’avant 1.27.3). En outre, `golang.org/x/net` a été mis à jour vers v0.62.0 et `github.com/andybalholm/brotli` vers v1.2.7, ce dernier en raison de CVE-2026-111497 ; l’article sur [CVE-2026-111497 dans le décodeur Brotli](/blog/brotli-cve-2026-111497) explique le contexte de cette faille.

Les écouteurs TCP multipath sont désactivés par défaut à partir de 1.76.0. Le changelog le justifie par CVE-2026-98432 ; l’entrée CVE décrit un use-after-free dans la pile TCP du noyau Linux (CVSS 9.8, corrigé notamment dans 6.1.190, 6.6.159, 6.12.113 et 6.18.56). Les mises à jour du noyau de la distribution fournissent le correctif proprement dit ; Rclone ne fait que réduire sa propre surface d’attaque. Le changelog ne mentionne aucun indicateur pour les réactiver.

Vue d’ensemble des changements de comportement par défaut :

- **Redirections :** Rclone refuse les redirections de HTTPS vers HTTP. Le nouvel indicateur `--allow-https-downgrade` permet de les autoriser à nouveau.
- **Filtres :** `[!...]` dans les motifs glob est désormais une classe de caractères négative, `[^...]` exclut `/`. Avant une utilisation en production, vérifiez les fichiers de filtres et les règles `--include`/`--exclude` qui emploient de telles classes avec `--dry-run`.
- **local :** `--copy-links` ne suit plus les boucles de liens symboliques. Sans droits root, Rclone ne définit plus que les droits de propriété qu’un utilisateur normal est autorisé à définir. Un manque d’espace disque interrompt désormais les transferts multithread avec une erreur fatale.
- **Validation des paramètres :** Les indications de taille trop grandes, NaN et les durées qui débordent sont refusés, tout comme les indications de temps `--bwlimit` sans deux-points ou avec signe.
- **bisync :** `--max-delete` prend en compte `--track-renames`; les valeurs supérieures à 100 sont refusées.
- **operations :** `--immutable` agit désormais aussi avec `copyto`, `moveto` et lors de la copie de fichiers individuels.
- **Obsolète :** `--rc-web-gui` ainsi que, pour `serve s3`, l’option `--no-cleanup`, qui est désormais un alias du nouveau `--directory-markers`.

Après la mise à jour, exécutez une fois les scripts et unités qui appellent Rclone avec des paramètres fixes, puis vérifiez les messages d’erreur concernant des valeurs refusées.

## Montage et cache VFS

Pour `rclone mount`, le changelog mentionne un correctif : les instances VFS n’étaient pas libérées en cas d’échec des montages ni lors du démontage. Dans la couche VFS, utilisée conjointement par les commandes mount et serve, la version 1.76.0 corrige cinq erreurs :

- Un truncate réduisant la taille d’un fichier non mis en cache était perdu.
- Renommer un répertoire pendant l’expiration du cache de répertoire provoquait un plantage.
- Des entrées virtuelles restaient présentes dans des répertoires supprimés.
- Après un renommage ne différant que par la casse ou la normalisation Unicode, les entrées apparaissaient en double.
- Les téléversements d’un fichier modifié ne démarraient pas tant que le fichier continuait à être lu.

Le dernier point concerne les montages avec cache VFS sur lesquels un fichier modifié continue d’être lu alors qu’il doit être téléversé. Dans ces configurations, observez la file d’attente des téléversements après la mise à jour et effectuez un test d’écriture et de lecture, comme décrit dans le [plan de test pour les montages Rclone](/blog/cloud-mount-testen-dummy-pdfs).

## Backend S3 et Proton Drive

Dans le backend S3, Rclone ne met plus les téléversements avec Object Lock en mémoire tampon lorsque la valeur MD5 de la source est connue. La nouvelle commande de backend `link` propose des overrides signés pour les en-têtes de réponse. S’ajoutent les régions Fastly EU Central 1 et Scaleway IT-MIL, plusieurs régions Huawei OBS, ainsi que les fournisseurs Autonomys Auto Drive, Clever Cloud Cellar, Infomaniak Swiss Backup, Neon Object Storage et RelAix.Storage. Les téléversements multithread calculent les sommes de contrôle dans des opérations de lecture de 1 MiB ; après une restauration, la classe de stockage effective est affichée. Ont été corrigés `rmdir` au niveau racine avec `--s3-directory-markers` ainsi que les URL présignées pour GCS, Linode et Ceph.

Pour `rclone serve s3`, la version 1.76.0 apporte l’indicateur `--directory-markers` ainsi que des modifications concernant les tags, ETags, ETags multipart et écritures conditionnelles. Il a également été corrigé que les buckets ne pouvaient pas être supprimés après un téléversement multipart interrompu.

Le changelog de 1.76.0 ne contient aucune entrée concernant le backend Proton Drive. Les derniers correctifs à ce sujet datent de 1.75.0 (logique de nouvelle tentative, blocages lors d’erreurs de validation, dates de modification incorrectes) et de 1.75.1 (les fichiers téléversés avec 1.75.0 ne pouvaient pas être lus dans les applications Proton). L’article [Proton Drive sous Linux](/blog/proton-drive-linux-status) décrit l’état de la prise en charge de Proton Drive sous Linux.

## Autres nouveautés

Les deux nouveaux backends sont Dosya (Kaya) et Infomaniak kDrive. La nouvelle commande `index` écrit des listes de répertoires statiques dans un remote et peut, lors des exécutions suivantes, réindexer uniquement les répertoires modifiés. Rclone prend en charge CRC-32C comme hachage, `sync` peut contrôler l’ordre des transferts selon des motifs, et la vue des répertoires de `serve http` et `serve webdav` est triée et remaniée. Selon le changelog, l’interface graphique n’est plus considérée comme bêta. Les statistiques ne comptent plus `totalBytes` deux fois lors de copies côté serveur, et `serve sftp` signale une erreur lors d’un `rmdir` sur un fichier, au lieu de supprimer le fichier.

## Procédure recommandée

La version cible est 1.76.0. La mise à jour est particulièrement urgente sur les systèmes utilisant `rclone serve sftp --auth-proxy`, `rclone rcd` ou `--rc` sans authentification HTTP, des services serve protégés par `--htpasswd`, ainsi que des remotes de type Swift, NetStorage, Seafile ou Ulozto. Pour les installations à partir des binaires officiels, `rclone selfupdate` met à jour le fichier exécutable et vérifie le téléchargement par hachage et signature ; avec `rclone selfupdate --check`, Rclone indique au préalable quelle version serait installée. Pour les installations à partir de paquets deb ou rpm, la documentation indique `--package deb` ou `--package rpm`. Les montages et processus serve en cours n’utilisent la nouvelle version qu’après un redémarrage. Vérifiez ensuite les règles de filtrage avec des classes de caractères, les planifications `--bwlimit` et les configurations dépendantes de redirections HTTP. Ni le changelog ni la page de publication ne mentionnent de problèmes connus pour 1.76.0 (état au 11 novembre 2026).

## Sources

1.  [Rclone : Changelog](https://rclone.org/changelog/) : entrées concernant 1.76.0 (6 novembre 2026) ainsi que 1.75.0 à 1.75.2 avec les correctifs de sécurité et les modifications de mount, VFS, S3 et Proton Drive.

2.  [GitHub : rclone v1.76.0](https://github.com/rclone/rclone/releases/tag/v1.76.0) : page de publication avec binaires et renvoi au changelog.

3.  [GitHub : avis de sécurité de rclone](https://github.com/rclone/rclone/security/advisories) : aperçu des avis publiés le 6 novembre 2026.

4.  [GHSA-66qv-66mg-9h74](https://github.com/rclone/rclone/security/advisories/GHSA-66qv-66mg-9h74) : serve sftp, cache du proxy d’authentification sans type d’authentification, CVSS 8.1.

5.  [GHSA-vmgx-g9c5-669p](https://github.com/rclone/rclone/security/advisories/GHSA-vmgx-g9c5-669p) : la révocation dans le proxy d’authentification n’agit pas lorsqu’une réponse est mise en cache, CVSS 4.2.

6.  [GHSA-hwj7-wp9g-wrv9](https://github.com/rclone/rclone/security/advisories/GHSA-hwj7-wp9g-wrv9) : détection de noms d’utilisateur par timing bcrypt avec `--htpasswd`, CVSS 5.3.

7.  [GHSA-f8p4-8g4j-q3m2](https://github.com/rclone/rclone/security/advisories/GHSA-f8p4-8g4j-q3m2) : épuisement de mémoire dans le serveur rc par des requêtes JSON trop volumineuses, CVSS 5.5.

8.  [GHSA-m97j-7x65-wh93](https://github.com/rclone/rclone/security/advisories/GHSA-m97j-7x65-wh93) : fuites d’identifiants lors de redirections dans Swift, NetStorage et Seafile, CVSS 4.8.

9.  [GHSA-3xpx-hjg2-vrjh](https://github.com/rclone/rclone/security/advisories/GHSA-3xpx-hjg2-vrjh) : fuite de jeton lors de redirections dans le backend Ulozto, CVSS 4.8.

10.  [GHSA-r5wv-vqqh-2r9c](https://github.com/rclone/rclone/security/advisories/GHSA-r5wv-vqqh-2r9c) : sortie via lien symbolique avec `--links --metadata` dans le backend local, CVSS 4.0.

11.  [CVE.org : CVE-2026-111943](https://www.cve.org/CVERecord?id=CVE-2026-111943) : liste de blocage pour les certificats intermédiaires compromis dans Go `crypto/x509`, corrigé dans Go 1.27.3.

12.  [CVE.org : CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432) : use-after-free dans la pile TCP du noyau Linux, CVSS 9.8, motif de la désactivation des écouteurs TCP multipath.

13.  [Rclone : rclone selfupdate](https://rclone.org/commands/rclone_selfupdate/) : documentation sur la mise à jour automatique, `--check` et `--package`.

14.  [CVE-2026-111497 : faille dans le décodeur Brotli](/blog/brotli-cve-2026-111497) : contexte de la faille Brotli traitée par la version 1.76.0 via la mise à jour de dépendance.
