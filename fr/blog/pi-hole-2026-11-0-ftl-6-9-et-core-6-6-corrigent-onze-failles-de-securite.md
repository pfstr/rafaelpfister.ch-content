---
title: "Pi-hole 2026.11.0 : FTL 6.9 et Core 6.6 corrigent onze failles de sécurité"
navTitle: "Pi-hole 2026.11.0"
description: "L’image Docker Pi-hole 2026.11.0 regroupe FTL v6.9 et Core v6.6 et corrige notamment une exécution de code administrateur via files.gravity (CVSS 7.2) ainsi que plusieurs failles de liens symboliques dans l’installateur. Les filtres regex, webserver.acl et l’API des sessions présentent en partie un comportement différent ; vérifiez ces points après la mise à jour."
date: "2026-11-12"
kategorie: "Réseau et DNS"
timeToRead: "7 min de lecture"
themen:
  - smart-home-iot
produkte:
  - "pihole"
protokolle:
  - "releases"
  - "dns"
  - "container"
slug: "pi-hole-2026-11-0-ftl-6-9-et-core-6-6-corrigent-onze-failles-de-securite"
translationId: article-0eb045e8f65bedd0
translationOf: pihole-2026-11-0
translationSourceHash: 40fc4eb0e3e789a18e4ff99254170e9dec7bb7182e65d094113f0d509b32f3e8
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:29:06.562Z
translationReview: automatic
url: https://rafaelpfister.ch/fr/blog/pi-hole-2026-11-0-ftl-6-9-et-core-6-6-corrigent-onze-failles-de-securite
---

# Pi-hole 2026.11.0 : FTL 6.9 et Core 6.6 corrigent onze failles de sécurité

Pi-hole a publié l’image Docker 2026.11.0 le 11 novembre 2026. Elle contient Pi-hole FTL v6.9 et Pi-hole Core v6.6, publiés le même jour ; selon l’éditeur, la Web Interface reste en v6.6.1. Les deux versions des composants corrigent onze avis de sécurité, dont quatre de gravité élevée (CVSS 7.2 à 7.3). FTL v6.9 met également à jour dnsmasq, SQLite et le moteur regex TRE, et modifie le comportement des filtres regex, de `webserver.acl` et de certaines parties de l’API. Cette version s’adresse à tous les opérateurs de Pi-hole, aussi bien dans un conteneur Docker qu’en installation bare metal. Selon les notes de version, la précédente version 2026.10.1 du 31 octobre 2026 apportait surtout une image de base Alpine actualisée (3.24.3).

## Les versions en bref

| Version | Date | Type | Points clés |
|---|---|---|---|
| Docker 2026.11.0 | 11.11.2026 | Publication d’image | regroupe FTL v6.9, Core v6.6 et Web v6.6.1 ; `setpriv` au lieu de `sudo`, rotation des journaux via la crontab du conteneur |
| FTL v6.9 | 11.11.2026 | Version mineure | sept avis (dont un élevé), dnsmasq v2.93+42, SQLite 3.54.1, mise à jour de TRE avec comportement regex modifié |
| Core v6.6 | 11.11.2026 | Version mineure | cinq avis (quatre élevés, un moyen), l’installateur n’écrit plus dans `/etc/pihole` qu’en tant qu’utilisateur `pihole` |
| Web v6.6.1 | 17.10.2026 | inchangé | aucune nouvelle version dans cette publication |

## Correctifs de sécurité de gravité élevée

Les avis sont publiés depuis le 11 novembre 2026. Aucun identifiant CVE n’avait été attribué aux avis examinés à cette date ; selon le texte, il est demandé pour l’avis concernant `files.gravity` (état au 12 novembre 2026).

- **GHSA-pj9m-9623-2g75 (FTL) et GHSA-cq9w-mv93-mxh7 (Core), CVSS 7.2 :** Exécution de code par un administrateur authentifié (CWE-78, CWE-89). FTL 6.8 avait assoupli la vérification du chemin, de sorte que `files.gravity` pouvait contenir un guillemet simple. `gravity.sh` insérait cette valeur sans protection dans une instruction SQL `ATTACH` ; via le shell sqlite3 de FTL, il était ainsi possible d’exécuter des commandes du système d’exploitation en tant qu’utilisateur `pihole`, selon l’avis dans les installations Docker comme bare metal. Core jusqu’à 6.5 et FTL 6.8 sont concernés. Core échappe désormais la valeur, FTL lie le chemin comme paramètre dans Teleporter. L’éditeur souligne que les deux paquets doivent être mis à jour ensemble.
- **GHSA-wp3p-45h3-2v82 (Core), CVSS 7.3 :** Correctif incomplet des failles de liens symboliques d’octobre (CWE-59, CWE-61). `pihole -r` et `pihole -up` continuaient à suivre les liens symboliques lors de l’écriture de `install.log`, `migration_backup_v6` et `hosts/custom.list` dans `/etc/pihole`. Cela nécessite l’exécution de code en tant qu’utilisateur `pihole` et qu’un administrateur lance ensuite une réparation ou une mise à jour en tant que root. Les versions jusqu’à 6.5 sont concernées.
- **GHSA-5w4v-f65m-323f (Core), CVSS 7.3 :** root suivait des liens symboliques et des chemins issus de la configuration lors du téléchargement de `macvendor.db`, dans `pihole checkout` et dans `pihole uninstall`.
- **GHSA-jvg9-fm8x-2jqq (Core), CVSS 7.3 :** `pihole -d` suivait des liens symboliques dans des répertoires appartenant à l’utilisateur `pihole`. root pouvait ainsi copier des fichiers arbitraires dans le journal de débogage, en écraser d’autres ou modifier leur propriétaire.

Core v6.6 écrit donc `install.log`, la sauvegarde de migration, `hosts/custom.list` et `macvendor.db` uniquement en tant qu’utilisateur `pihole`. `pihole -d` ne fonctionne plus non plus en tant que root dans ces répertoires.

## Hachages de mots de passe dans le journal de débogage

**GHSA-qfq3-88xg-765w (Core), CVSS 5.3 :** Le journal de débogage de `pihole -d`, et donc aussi les téléversements vers le service Tricorder, contenait le hachage du mot de passe Web, le hachage du mot de passe d’application et le secret TOTP. Core v6.6 retire ces valeurs du journal. Si vous avez téléversé un journal de débogage par le passé, l’éditeur recommande de changer le mot de passe et les mots de passe d’application, puis de reconfigurer l’authentification à deux facteurs.

## Correctifs de sécurité de gravité faible dans FTL

- **GHSA-x6xh-vxcm-g8rm, CVSS 3.8 :** Les sessions d’application sans `webserver.api.app_sudo` et les sessions CLI pouvaient lister toutes les sessions API et mettre fin arbitrairement à l’une d’elles.
- **GHSA-87wp-wm3p-8cxm, CVSS 3.7 :** Les entrées IPv4 dans `webserver.acl` ne s’appliquaient pas aux clients IPv4 sur un `webserver.port` double pile tel que `+80`.
- **GHSA-cg4p-5r3r-m54p, CVSS 3.1 :** Une modification de mot de passe via `pihole-FTL --config` ou `pihole setpassword` pouvait être annulée par une écriture simultanée de la configuration via l’API ; l’ancien mot de passe et ses sessions restaient alors valides.
- **GHSA-fj2f-pgf2-j888, CVSS 2.2 :** Les requêtes enregistrées avec `misc.privacylevel` 3 pouvaient atteindre la base de données à long terme après l’abaissement du niveau.
- **GHSA-9mh9-95wj-4w4q et GHSA-9hh4-j8jf-6c96, CVSS 2.2 chacun :** Un plantage lors de la lecture des métriques pendant le rechargement du fichier hosts, ainsi qu’une utilisation après libération lors d’un import Teleporter au format v5. Les deux nécessitent une session valide.

## Changements de comportement après la mise à jour

Selon les notes de version, FTL v6.9 n’est délibérément pas une v6.8.1, car la mise à jour de TRE modifie l’évaluation de certains filtres regex enregistrés :

- **Regex :** Une limite inférieure manquante (`{,n}`, `{,}`) signifie désormais `{0,n}` ou `{0,}`. Plus de trois groupes imbriqués avec correspondance approximative et les références arrière dans des répétitions non limitées sont rejetés.
- **DNS local :** Les entrées dans `dns.cnameRecords` présentant un nom de domaine invalide ou une TTL ne tenant pas dans un entier sont rejetées.
- **webserver.acl :** Les entrées IPv4 s’appliquent à tous les ports, y compris les ports double pile. Les entrées IPv6, hormis `::ffff:a.b.c.d`, ne correspondent plus qu’aux clients IPv6 ; `[::]/0` n’autorise donc plus les clients IPv4.
- **API des sessions :** Les sessions d’application sans `webserver.api.app_sudo` et les sessions CLI reçoivent le statut 403 avec `GET /api/auth/sessions` et `DELETE /api/auth/session/{id}`. Une session peut toujours se terminer elle-même avec `DELETE /api/auth`.
- **Serveur Web :** Les requêtes contenant plus de 64 en-têtes sont rejetées. `/api/info/system` renvoie une erreur au lieu de valeurs nulles lorsque les moyennes de charge ne sont pas lisibles.
- **API DHCP :** `DELETE /api/dhcp/leases/{ip}` répond avec 503 au lieu de 400 lorsque le résolveur n’a pas traité la requête à temps.
- **Mot de passe :** Un mot de passe défini via `pihole setpassword` ou `pihole-FTL --config` n’est plus écrasé par la modification suivante de la configuration dans la Web Interface.

Après la mise à jour, vérifiez les filtres regex comportant des limites inférieures ou des références arrière, les entrées dans `webserver.acl` (en particulier `[::]/0`) ainsi que les scripts ou intégrations qui listent ou terminent des sessions avec des mots de passe d’application.

## DNS, DHCP et autres correctifs dans FTL v6.9

Le dnsmasq intégré passe à v2.93+42 et inclut en outre un correctif dans `blockdata_alloc()`, qui n’a pas encore été intégré en amont. Selon les notes de version, sont notamment corrigés une lecture hors limites du tas dans `zone_status()` (DNSSEC), une écriture hors limites du tas dans `blockdata_read()`, un dépassement du tampon de noms DNS, une erreur off-by-one dans l’option DHCPv6 FQDN, ainsi que des SERVFAIL pour des réponses joker plus profondes et des réponses perdues avec le pipelining TCP. Avec DNSSEC activé, dnsmasq réserve des emplacements TCP supplémentaires pour ses propres requêtes de validation, afin que celle-ci fonctionne même si les clients épuisent la limite de connexions TCP. L’amont non filtré de Quad9 est désormais marqué comme validant DNSSEC.

Pour la configuration et l’API, FTL v6.9 corrige notamment des modifications perdues lors de deux changements de configuration simultanés, un worker TCP qui conservait `pihole.toml.lock` jusqu’à 300 secondes, ainsi que des variables `FTLCONF_` ignorées lorsque FTL démarrait sans `pihole.toml`. Le serveur Web pouvait auparavant rester bloqué à 100 % de charge CPU et ne plus accepter de connexions. Dans les conteneurs, `/api/info/system` signalait jusqu’ici la charge de l’hôte. Pour l’exploitation, il est également pertinent que `gravity.db` ne soit rouvert que lorsque le fichier a changé ; selon l’éditeur, cela représentait la plus grande part de la charge CPU de FTL au repos. SQLite passe à 3.54.1.

## Modifications dans Core v6.6 et dans l’image Docker

Pour la réduction des privilèges de root vers l’utilisateur `pihole`, Core v6.6 passe de `sudo` à `setpriv`; `sudo` n’est donc plus une dépendance. Selon l’éditeur, les commandes administratives telles que `pihole -up` nécessitent toujours les droits root. La rotation des journaux est désormais assurée par logrotate quotidien du système ; la rotation forcée nocturne de Pi-hole est supprimée, car elle entrait en conflit avec l’exécution système et faisait tourner les journaux deux fois. D’autres correctifs concernent `pihole flush quiet`, `pihole updatechecker` et un avertissement lorsqu’un dépôt local pour git n’est pas marqué comme sûr (jusqu’ici, `pihole -v` affichait alors uniquement N/A). La capacité non nécessaire `CAP_IPC_LOCK` a été supprimée.

L’image Docker adopte le passage à `setpriv` et planifie la rotation des journaux via la crontab du conteneur. L’image nocturne est désormais construite depuis la branche `development`.

## Procédure recommandée

La version cible est l’image Docker 2026.11.0 ou, pour les installations bare metal, FTL v6.9 avec Core v6.6. La faille via `files.gravity` n’étant corrigée qu’avec les deux composants, vous devez mettre à jour FTL et Core ensemble. Créez auparavant une sauvegarde avec Teleporter (Settings, Teleporter dans la Web Interface ou `pihole-FTL --teleporter`), comme le recommande l’éditeur, et lisez les journaux de modifications en raison des changements de comportement. Mettez à jour les installations bare metal avec `pihole -up`. Dans le conteneur, `pihole -up` et `pihole -r` sont désactivés selon la documentation ; remplacez-y l’image. Avec Docker Compose, exécutez les commandes suivantes dans le répertoire de `docker-compose.yml` selon la documentation :

```bash
docker compose pull
docker compose down
docker compose up -d
```

Pour les installations avec `docker run`, la documentation indique `docker pull pihole/pihole:latest`, puis `docker stop pihole` et `docker rm pihole`, ainsi qu’un nouveau `docker run` avec les arguments précédents. Si vous avez auparavant téléversé un journal de débogage, changez également les mots de passe et reconfigurez la 2FA. Les notes de version ne contiennent aucune indication concernant des problèmes connus ou des délais de support (état au 12 novembre 2026).

## Sources

1.  [GitHub : pi-hole/docker-pi-hole Release 2026.11.0](https://github.com/pi-hole/docker-pi-hole/releases/tag/2026.11.0) : Notes de version de l’image Docker avec les versions des composants, les modifications Docker et la liste des onze avis.

2.  [GitHub : pi-hole/FTL Release v6.9](https://github.com/pi-hole/FTL/releases/tag/v6.9) : Correctifs de sécurité, mises à jour de dnsmasq et SQLite, changements de comportement pour les regex, ACL et l’API.

3.  [GitHub : pi-hole/pi-hole Release v6.6](https://github.com/pi-hole/pi-hole/releases/tag/v6.6) : Correctifs de sécurité Core, passage à setpriv, modifications de la rotation des journaux.

4.  [GitHub : pi-hole/web Release v6.6.1](https://github.com/pi-hole/web/releases/tag/v6.6.1) : État de la Web Interface au 17 octobre 2026, inchangée dans 2026.11.0.

5.  [GitHub : pi-hole/docker-pi-hole Release 2026.10.1](https://github.com/pi-hole/docker-pi-hole/releases/tag/2026.10.1) : Image précédente avec Alpine 3.24.3.

6.  [GitHub Advisory GHSA-pj9m-9623-2g75](https://github.com/pi-hole/FTL/security/advisories/GHSA-pj9m-9623-2g75) : Exécution de code administrateur via files.gravity, CVSS 7.2, versions concernées et corrigées, CVE demandée.

7.  [GitHub Advisory GHSA-wp3p-45h3-2v82](https://github.com/pi-hole/pi-hole/security/advisories/GHSA-wp3p-45h3-2v82) : Correctif incomplet de lien symbolique dans l’installateur, CVSS 7.3, conditions requises.

8.  [Pi-hole Blog : Pi-hole FTL v6.9 and Core v6.6 released](https://pi-hole.net/blog/2026/11/11/pi-hole-ftl-v6-9-and-core-v6-6-released/) : Annonce avec indications de mise à jour et recommandation après des téléversements de journaux de débogage.

9.  [Pi-hole Docs : Upgrading Pi-hole in Docker](https://docs.pi-hole.net/docker/upgrading/) : Commandes de mise à jour pour Docker Compose et docker run, pihole -up désactivé dans le conteneur.
