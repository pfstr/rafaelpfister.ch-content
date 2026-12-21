---
title: "Pi-hole 2026.12.0 : FTL 6.9.1, Core 6.7 et Web 6.6.2 corrigent 21 failles de sécurité"
navTitle: "Pi-hole 2026.12.0"
description: "L’image Docker Pi-hole 2026.12.0 regroupe FTL v6.9.1, Core v6.7 et Web v6.6.2 et corrige 21 avis de sécurité, dont un plantage de FTL sans authentification (CVSS 7.5). Mettez à jour rapidement, puis vérifiez la désactivation temporaire du blocage, les installations SysV et le répertoire de l’interface Web."
date: "2026-12-20"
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
slug: "pi-hole-2026-12-0-ftl-6-9-1-core-6-7-et-web-6-6-2-corrigent-21-failles-de-securite"
translationId: article-cd1f47c6ddb5325e
translationOf: pihole-2026-12-0
url: https://rafaelpfister.ch/fr/blog/pi-hole-2026-12-0-ftl-6-9-1-core-6-7-et-web-6-6-2-corrigent-21-failles-de-securite
translationSourceHash: 920fd94f9c6085945a6cdc115730f24d3aafcc0b25498ea8c7495460850f45a6
translationModel: gpt-5.6-terra
translatedAt: 2026-12-21T03:19:03.476Z
translationReview: automatic
---

# Pi-hole 2026.12.0 : FTL 6.9.1, Core 6.7 et Web 6.6.2 corrigent 21 failles de sécurité

Pi-hole a publié l’image Docker 2026.12.0 le 20 décembre 2026. Elle contient Pi-hole FTL v6.9.1, Pi-hole Core v6.7 et l’interface Web v6.6.2, publiés le même jour. Ensemble, ces versions corrigent 21 avis de sécurité dans FTL, Core, l’interface Web et l’image Docker, dont sept de gravité élevée (CVSS 7.1 à 7.5). Selon l’éditeur, quatre failles peuvent être exploitées sans authentification, dont un plantage de FTL via du JSON imbriqué qui arrête simultanément DNS, DHCP et l’interface Web. Un avis concerne le correctif incomplet de `files.gravity` de la version précédente. FTL et Core modifient également le comportement lors de la désactivation temporaire du blocage, sur les installations SysV et avec `pihole -up`. Cette version s’adresse à tous les opérateurs de Pi-hole, tant dans un conteneur Docker qu’en installation bare metal. La version précédente est décrite dans l’article sur [Pi-hole 2026.11.0](/blog/pihole-2026-11-0).

## Les versions en bref

| Version | Date | Type | Points clés |
|---|---|---|---|
| Docker 2026.12.0 | 20.12.2026 | Version de l’image | regroupe FTL v6.9.1, Core v6.7 et Web v6.6.2 ; la tâche Gravity hebdomadaire s’exécute en tant que `pihole`, Alpine 3.25.1, liste de blocage par défaut sur les nouveaux volumes |
| FTL v6.9.1 | 20.12.2026 | Version corrective | douze avis (trois élevés), dnsmasq v2.93+73, désactivation temporaire du blocage uniquement en mémoire vive |
| Core v6.7 | 20.12.2026 | Version mineure | six avis (trois élevés), `pihole -up` requiert un répertoire d’interface Web appartenant à root, démarrage de FTL sous SysV via `setpriv` |
| Web v6.6.2 | 20.12.2026 | Version corrective | deux avis (faible) concernant l’injection HTML |

Selon les notes de version, FTL v6.9.1 est un rétroportage de correctifs de la branche `development` vers v6.9, sans les travaux sur v7. FTL v6.9.1 et Core v6.7 sont coordonnés : ce n’est qu’avec Core v6.7 que `pihole status` affiche correctement l’état du blocage pendant une désactivation limitée dans le temps.

## Correctifs de sécurité de gravité élevée

Les avis sont publiés depuis le 20 décembre 2026. Aucune ID CVE n’avait été attribuée aux avis examinés (état au 20 décembre 2026).

- **GHSA-x9cg-8x46-m9cp (FTL), CVSS 7.5 :** FTL analyse le corps de chaque requête API comme JSON avant de vérifier l’authentification. Des accolades profondément imbriquées provoquaient un dépassement de pile dans les threads du serveur Web (CWE-674) ; l’ensemble du processus `pihole-FTL` plantait, emportant avec lui DNS, DHCP et l’interface Web. La seule condition est un accès réseau au port Web (80/443 par défaut sur toutes les interfaces). FTL jusqu’à la version 6.9 est concerné ; le problème est corrigé dans la version 6.9.1 avec une pile de worker de 1 Mio.
- **GHSA-6c3v-crx4-3m84 (FTL), CVSS 7.5 :** Avec `debug.api` activé, FTL écrivait des ID de session et des jetons CSRF dans le journal, ce qui permettait de prendre le contrôle d’une session administrateur. La journalisation de ces valeurs a été supprimée.
- **GHSA-6pg7-pmq5-4h96 (FTL), CVSS 7.3 :** `pihole-FTL --config` suivait en tant que root un lien symbolique préparé dans `/etc/pihole` et pouvait écraser des fichiers. Les fichiers sont désormais créés sans suivre les liens symboliques.
- **GHSA-w7rx-qw93-3qff (Core), CVSS 7.3 :** `pihole -up`, `pihole -r` et la désinstallation exécutaient git en tant que root dans le répertoire que `webserver.paths.webroot` désigne dans `pihole.toml` (CWE-73). Toute personne capable d’exécuter du code en tant qu’utilisateur `pihole` pouvait y déposer un dépôt ; si un administrateur lançait ensuite `sudo pihole -up`, une commande de l’attaquant était exécutée en tant que root. Core jusqu’à la version 6.6 est concerné.
- **GHSA-f93f-5q2v-8j5p (Core), CVSS 7.2 :** Un type de liste non numérique dans une `gravity.db` importée via Teleporter était évalué comme une expression arithmétique Bash dans `gravity.sh`. Avec une session administrateur ou via une sauvegarde restaurée, il était ainsi possible d’exécuter des commandes en tant qu’utilisateur `pihole`. `gravity.sh` ignore désormais ces listes.
- **GHSA-vr2p-4hp8-g79m (Core), CVSS 7.2 :** Le correctif de Core v6.6 pour `files.gravity` était incomplet. Un chemin qui en était dérivé continuait d’être utilisé sans protection dans deux scripts `sed` et permettait l’exécution de commandes en tant que `pihole`. Les chemins sont désormais remplacés comme du texte brut.
- **GHSA-hpcg-cr66-qwx8 (Docker), CVSS 7.1 :** La crontab root de l’image redirigeait la sortie de la mise à jour Gravity hebdomadaire vers `/var/log/pihole/pihole_updateGravity.log`, un répertoire de l’utilisateur `pihole` (CWE-59). Un lien symbolique placé à cet emplacement permettait à root de tronquer et d’écraser des fichiers arbitraires. La condition est l’exécution de code en tant que `pihole` dans le conteneur. Les images jusqu’à 2026.11.0 sont concernées ; à partir de 2026.12.0, la tâche s’exécute en tant que `pihole`. Selon l’avis, le modèle Cron pour les installations bare metal n’est pas concerné.

## Correctifs de sécurité de gravité moyenne

- **GHSA-98xj-5r5x-f23f (FTL), CVSS 5.9 :** Dépassement de tas lors de la réécriture d’une réponse CNAME bloquée avec EDNS0. Selon l’éditeur, cette faille est exploitable sans authentification.
- **GHSA-26pj-8pxh-x5rj (FTL), CVSS 5.9 :** Plantage dans FTL v6.7 à v6.9 lors d’une réponse Regex `;reply=CNAME` dû à un pointeur non valide. Seuls les filtres Regex avec cette cible sont concernés.
- **GHSA-rq38-vgp4-7mff (FTL), CVSS 6.6 :** Un chemin de journal sous `/proc/self/root` contournait la vérification de la racine Web et permettait l’exécution de Lua en tant que root.
- **GHSA-6xgq-xmm6-w3c4 (FTL), CVSS 4.3 :** Des réponses sans authentification pouvaient remplir la mémoire partagée jusqu’à ce que FTL s’arrête.
- **GHSA-v533-5hm8-mf45 (Core), CVSS 6.7 :** `pihole -r` et `pihole -up` exécutaient `git reset --hard` et `chmod -R` en tant que root dans le répertoire indiqué dans `pihole.toml`, sans vérifier qu’il s’agissait de l’interface Web.
- **GHSA-x2mh-9q5v-9x64 (Core), CVSS 5.0 :** `pihole -d` lisait toujours en tant que root des chemins de journal configurés en dehors de `/var/log/pihole` ; le correctif de Core v6.6 ne couvrait que ce répertoire.
- **GHSA-83v3-2gr8-2982 (Core), CVSS 4.4 :** Sur les systèmes sans systemd ni OpenRC, le script d’initialisation SysV définissait les capabilities de FTL comme des capabilities de fichier sur un binaire exécutable par tous ; chaque utilisateur local les obtenait ainsi. FTL démarre désormais via `setpriv` avec des capabilities ambiantes.

## Correctifs de sécurité de gravité faible

- **GHSA-gf3w-7wxc-j4qx (FTL), CVSS 2.5 :** Sur les installations SysV, la liste DNS personnalisée était accessible en écriture à tous, car FTL réinitialisait l’umask.
- **GHSA-vq9w-xj6w-rh9q (FTL), CVSS 3.8 :** Un import Teleporter au format v5 ignorait `misc.readOnly`. Les importations sont désormais refusées en mode lecture seule.
- **GHSA-p3p4-4hfw-mmww (FTL), CVSS 3.3 :** Il n’y avait aucun verrouillage pour les codes 2FA. L’authentification est désormais bloquée après dix codes non valides.
- **GHSA-g8j4-29cw-fhvc (FTL), CVSS 3.1 :** Une authentification durant un changement de mot de passe pouvait réussir avec l’ancien mot de passe.
- **GHSA-mr56-6wh4-727j (FTL), CVSS 3.1 :** Avec `debug.api`, les hachages et les sels de mots de passe étaient consignés et lisibles par les sessions d’application en lecture seule.
- **GHSA-hvwr-4qf7-6223 et GHSA-g47g-4gqx-cmf6 (Web), CVSS 2.8 chacun :** Injection HTML dans l’affichage de version du pied de page et dans le tableau des baux DHCP par un utilisateur local `pihole`. Web v6.6.2 échappe les deux sorties.

Si vous avez activé `debug.api` et partagé des journaux, GHSA-6c3v-crx4-3m84 et GHSA-mr56-6wh4-727j concernent également ces journaux. Les notes de version et le billet de blog ne contiennent pas de recommandation de modification des mots de passe (état au 20 décembre 2026).

## Comportement modifié après la mise à jour

- **Désactivation temporaire du blocage :** FTL v6.9.1 ne conserve une désactivation limitée dans le temps qu’en mémoire vive. Auparavant, elle était écrite dans `pihole.toml` ; un redémarrage avant l’expiration du minuteur laissait le blocage désactivé durablement. Un redémarrage met désormais fin à la désactivation. Pendant l’exécution du minuteur, `dns.blocking.active` et `GET /api/config/dns/blocking/active` affichent la valeur configurée, `GET /api/dns/blocking` la valeur réelle. Définir `active = true` ne prend effet qu’après l’expiration du minuteur.
- **Cache DNS :** La désactivation du blocage ne vide plus le cache DNS ; son activation continue de le vider.
- **Installations SysV :** Sans systemd ni OpenRC, FTL ne démarre pas lorsqu’une capability requise ne peut pas être accordée. Le service indique lesquelles manquent.
- **`pihole -up`, `pihole -r` et désinstallation :** Le répertoire de l’interface Web doit être un checkout appartenant à root, sinon les commandes refusent de s’exécuter. Les scripts de Pi-hole sont également installés avec root comme propriétaire.
- **Docker :** La tâche Gravity hebdomadaire s’exécute en tant que `pihole` plutôt qu’en tant que root. Les nouveaux volumes reçoivent la liste de blocage par défaut dans la base de données Gravity.

Après la mise à jour, vérifiez les scripts ou intégrations qui désactivent temporairement le blocage via l’API et évaluent `dns.blocking.active` : pour l’état réel, `GET /api/dns/blocking` fait foi. Sur les installations SysV, vérifiez après la mise à jour que FTL a démarré.

## DNS et autres correctifs dans FTL v6.9.1

Le dnsmasq intégré passe à v2.93+73 et contient des correctifs de la branche amont `master` pour la validation DNSSEC et les accès mémoire hors limites. FTL répond désormais aux correspondances Regex avec `;reply=CNAME` par `NOERROR`. Les requêtes à rejeter sont également rejetées via TCP, et les requêtes dupliquées reçoivent à nouveau la réponse. FTL vérifie désormais chaque domaine d’une chaîne CNAME provenant du cache. Les entrées de liste avec un point final étaient auparavant comptées comme valides, mais jamais appliquées ; elles le sont maintenant. D’autres correctifs concernent des erreurs de comptage pour les requêtes dupliquées et les pages de blocage de l’amont répondues depuis le cache, ainsi que des ID réutilisés pour les domaines et les clients avec `database.DBimport = false`.

Dans le serveur Web, les ports d’écoute ne sont plus transmis aux workers TCP forkés, et un serveur Web arrêté sans port ne se bloque plus. Les réponses `GET /api/config` et `PATCH` pouvaient lire une valeur qu’une modification simultanée avait déjà libérée. La récupération WAL après un arrêt non propre n’apparaît plus comme une erreur dans le journal. Concernant DHCP, les notes de version ne mentionnent aucun changement à part la mise à jour de dnsmasq.

## Modifications dans Core v6.7 et l’image Docker

Core v6.7 empêche les exécutions parallèles de `pihole -g`, corrige la restauration de sauvegarde et prend en compte les modifications de listes effectuées pendant une exécution de Gravity. `pihole status` interroge désormais FTL pour l’état du blocage, `pihole tail` traite les chemins de journal contenant des espaces. Les tâches Cron de l’utilisateur `pihole` s’exécutent également avec cronie, car le fichier Cron `HOME=/` définit. Le code de migration des bases de données Gravity antérieures à v5 a été supprimé.

L’image Docker est basée sur Alpine 3.25.1 et génère des attestations SBOM avec BuildKit lors de la compilation.

## Procédure recommandée

Mettez à jour vers l’image Docker 2026.12.0 ou, pour les installations bare metal, vers FTL v6.9.1, Core v6.7 et Web v6.6.2. L’éditeur présente la mise à jour comme la mesure la plus importante, car quatre failles sont exploitables sans authentification. Si l’interface Web de Pi-hole est accessible depuis Internet ou depuis des réseaux non fiables, GHSA-x9cg-8x46-m9cp vous concerne directement. Créez auparavant une sauvegarde avec Teleporter (Settings, Teleporter dans l’interface Web ou `pihole-FTL --teleporter`) et lisez les changelogs, comme le recommande l’éditeur. Mettez à jour les installations bare metal avec `pihole -up` ; le répertoire de l’interface Web doit pour cela être un checkout appartenant à root. Dans le conteneur, `pihole -up` et `pihole -r` sont désactivés selon la documentation ; remplacez-y l’image et conservez les volumes. Avec Docker Compose, exécutez les commandes suivantes, selon la documentation, dans le répertoire de la `docker-compose.yml` :

```bash
docker compose pull
docker compose down
docker compose up -d
```

Pour les installations avec `docker run`, la documentation indique `docker pull pihole/pihole:latest`, puis `docker stop pihole` et `docker rm pihole`, ainsi qu’un nouveau `docker run` avec les arguments précédents. Ni les notes de version ni le billet de blog ne mentionnent de problèmes connus ou de délais de support ; l’article sur 2026.11.0 ne comportait pas non plus de points ouverts (état au 20 décembre 2026).

## Sources

1.  [GitHub : pi-hole/docker-pi-hole Release 2026.12.0](https://github.com/pi-hole/docker-pi-hole/releases/tag/2026.12.0) : notes de version de l’image Docker avec les versions des composants, les modifications Docker et la liste des 21 avis.

2.  [GitHub : pi-hole/FTL Release v6.9.1](https://github.com/pi-hole/FTL/releases/tag/v6.9.1) : douze avis, modifications de comportement lors de la désactivation du blocage, dnsmasq v2.93+73, correctifs DNS et serveur Web.

3.  [GitHub : pi-hole/pi-hole Release v6.7](https://github.com/pi-hole/pi-hole/releases/tag/v6.7) : six avis Core, prérequis pour pihole -up, modifications pour SysV et Gravity.

4.  [GitHub : pi-hole/web Release v6.6.2](https://github.com/pi-hole/web/releases/tag/v6.6.2) : deux avis concernant l’injection HTML et correctifs mineurs.

5.  [GitHub Advisory GHSA-x9cg-8x46-m9cp](https://github.com/pi-hole/FTL/security/advisories/GHSA-x9cg-8x46-m9cp) : plantage de FTL sans authentification via du JSON imbriqué, CVSS 7.5, versions concernées jusqu’à 6.9.

6.  [GitHub Advisory GHSA-w7rx-qw93-3qff](https://github.com/pi-hole/pi-hole/security/advisories/GHSA-w7rx-qw93-3qff) : git en tant que root dans un chemin issu de pihole.toml, CVSS 7.3, conditions.

7.  [GitHub Advisory GHSA-hpcg-cr66-qwx8](https://github.com/pi-hole/docker-pi-hole/security/advisories/GHSA-hpcg-cr66-qwx8) : lien symbolique dans le répertoire de journal de la tâche Gravity de l’image Docker, CVSS 7.1, bare metal non concerné.

8.  [Pi-hole Blog : Pi-hole FTL v6.9.1, Core v6.7, Web v6.6.2 and Docker 2026.12.0 released](https://pi-hole.net/blog/2026/12/20/pi-hole-ftl-v6-9-1-core-v6-7-web-v6-6-2-and-docker-2026-12-0-released/) : annonce avec conseils de mise à jour, sauvegarde Teleporter et priorisation des failles sans authentification.

9.  [Pi-hole Docs : Upgrading Pi-hole in Docker](https://docs.pi-hole.net/docker/upgrading/) : commandes de mise à jour pour Docker Compose et docker run, pihole -up désactivé dans le conteneur.
