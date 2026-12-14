---
title: "Multipath TCP (MPTCP) sous Linux : fonctionnement, histoire et vérification avant désactivation"
navTitle: "MPTCP sous Linux"
description: "Multipath TCP répartit une connexion TCP sur plusieurs chemins réseau. Depuis Go 1.24, de nombreux services Go écoutent via MPTCP sous Linux sans que personne ne l’ait configuré. Avec CVE-2026-98432, cela est devenu pertinent. Cet article explique le protocole, son histoire et comment vérifier si vous pouvez désactiver MPTCP."
date: "2026-11-02"
kategorie: "Noyau Linux"
timeToRead: "10 min de lecture"
themen:
  - linux-kernel
  - sicherheitsluecken
produkte:
  - "linux-kernel"
  - "sicherheitsluecken"
protokolle:
  - "tcp"
  - "haertung"
hauptthema: "linux-kernel"
slug: "multipath-tcp-mptcp-sous-linux-fonctionnement-historique-et-verification-avant-desactivation"
translationId: "article-1caab37cb0d7fce7"
translationOf: multipath-tcp-mptcp-erklaert
translationSourceHash: ed286b7e2e46aad3c6af5ec50235f2ec86e8c2479e47d26bc6bae91108b62236
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T03:19:11.450Z
translationReview: required
aktualisiert: 2026-12-13
url: https://rafaelpfister.ch/fr/blog/multipath-tcp-mptcp-sous-linux-fonctionnement-historique-et-verification-avant-desactivation
---

En vérifiant mon serveur domestique pour CVE-2026-98432, j’ai constaté que plusieurs services y écoutaient via Multipath TCP, notamment le Prometheus-node-exporter, le Pi-hole-Exporter et `tailscaled`, tous écrits en Go. Je n’avais jamais configuré cela. L’exploit root décrit publiquement jusqu’ici pour cette vulnérabilité exige précisément un tel listener MPTCP.

En bref : MPTCP est intégré au noyau officiel de Linux depuis le noyau 5.6 et est autorisé par défaut. Depuis Go 1.24, les programmes Go ouvrent automatiquement leurs listeners comme sockets MPTCP. Vous pouvez déterminer si vous pouvez désactiver MPTCP avec deux commandes et quelques compteurs du noyau. Sur la plupart des serveurs, aucun client n’utilise le protocole, et Go revient automatiquement au TCP normal après sa désactivation.

## Qu’est-ce que Multipath TCP ?

Une connexion TCP normale est liée à une seule paire d’adresses : IP source et port, IP de destination et port. Lorsqu’un smartphone passe du Wi-Fi au réseau mobile, l’IP source change et la connexion est interrompue. Multipath TCP étend TCP afin qu’une connexion puisse utiliser plusieurs chemins simultanément ou successivement, par exemple le Wi-Fi et le réseau mobile.

Techniquement, une connexion MPTCP se compose de plusieurs `Subflows`. Chaque subflow est, pour le réseau, une connexion TCP ordinaire passant par un chemin. L’application ne le voit pas : elle utilise un seul socket, et le noyau répartit les données entre les subflows. Afin que les données arrivent dans le bon ordre, MPTCP gère son propre numéro de séquence 64 bits au niveau de la connexion (Data Sequence Number), en plus des numéros de séquence des différents subflows.

MPTCP est négocié lors du handshake TCP normal. SYN, SYN/ACK et le premier ACK portent l’option TCP `MP_CAPABLE` (Option Kind 30), par laquelle les deux parties indiquent qu’elles parlent MPTCP et échangent des clés. D’autres subflows rejoignent ensuite la connexion avec l’option `MP_JOIN`. Si `MP_CAPABLE` est absent de la réponse, parce que le pair ne connaît pas MPTCP ou qu’une middlebox retire l’option, la connexion se poursuit comme un TCP ordinaire. Ce fallback fait partie du standard et explique pourquoi les serveurs compatibles MPTCP fonctionnent avec tous les clients TCP.

Sous Linux, MPTCP est un opt-in par socket : une application doit créer explicitement le socket avec le protocole `IPPROTO_MPTCP` (valeur 262). Un programme qui ne le fait pas continue d’utiliser TCP normal, même si MPTCP est actif dans le noyau.

## L’histoire

MPTCP est né dans les universités et a été déployé à grande échelle grâce à Apple. L’implémentation Linux est restée plus d’une décennie en dehors du noyau officiel avant d’y être intégrée sous une nouvelle forme.

| Date | Événement |
|---|---|
| vers 2009 | Des chercheurs de l’Université catholique de Louvain (UCLouvain) développent la première implémentation Linux sous la forme d’une branche de noyau distincte (multipath-tcp.org). |
| mars 2011 | RFC 6182 décrit l’architecture de Multipath TCP (Informational). |
| janvier 2013 | RFC 6824 spécifie MPTCP version 0 comme protocole expérimental. |
| septembre 2013 | iOS 7 paraît avec MPTCP, première utilisation commerciale à grande échelle. Apple utilise notamment MPTCP pour Siri. |
| juin 2015 | KT (Korea Telecom) lance un service commercial qui agrège Wi-Fi et LTE via MPTCP et permet aux smartphones d’atteindre 1 Gbit/s ; présenté à l’IETF 93. |
| 2017 | iOS 11 ouvre MPTCP aux développeurs d’applications via `URLSession` (`multipathServiceType`). |
| mars 2020 | RFC 8684 définit MPTCP version 1 comme Proposed Standard et remplace RFC 6824. |
| 29 mars 2020 | Linux 5.6 paraît avec une première prise en charge de MPTCP dans le noyau officiel, réécrite et uniquement pour la version 1. Des subflows supplémentaires ont été ajoutés dans les versions suivantes. |
| 2020 | 3GPP spécifie ATSSS (Access Traffic Steering, Switching, Splitting) pour la 5G dans la Release 16 ; MPTCP y répartit le trafic entre réseau mobile et Wi-Fi. |
| août 2023 | Go 1.21 introduit `SetMultipathTCP` pour les dialers et listeners, désactivé par défaut. |
| février 2025 | Go 1.24 active MPTCP par défaut pour les listeners (`ListenConfig`), les dialers restent en TCP. |
| octobre 2026 | CVE-2026-98432 : use-after-free dans le code IPv4-TCP ; l’exploit root présenté nécessite un listener MPTCP. |

La branche hors arbre d’UCLouvain prenait en charge les versions 0 et 1. Le noyau officiel ne connaît que la version 1 ; le projet recommande aujourd’hui exclusivement cette implémentation.

## Pourquoi MPTCP est actif sur de nombreux serveurs

Deux paramètres par défaut se rencontrent. Le noyau autorise les sockets MPTCP par défaut : le paramètre sysctl `net.mptcp.enabled` est réglé sur `1`. Et les programmes Go à partir de la version 1.24 créent chaque listener comme socket MPTCP, si le noyau l’autorise. Des services Go tels que les exportateurs Prometheus ou Tailscale écoutent donc via MPTCP dès qu’ils sont compilés avec Go 1.24 ou une version ultérieure.

Pour les clients normaux, rien ne change : ils n’envoient pas de `MP_CAPABLE`, et la connexion fonctionne en TCP. La surface d’attaque supplémentaire apparaît toutefois côté serveur, car chaque client qui envoie `MP_CAPABLE` atteint le code MPTCP du noyau.

## CVE-2026-98432

CVE-2026-98432 est un use-after-free lors de l’établissement de connexions IPv4-TCP avec des options IP (CVSS 3.1 : 9,8). Selon l’entrée CVE, Linux est concerné à partir de la version 4.4. Le défaut lui-même affecte chaque listener TCP, pas seulement MPTCP. Toutefois, seule une chaîne passant par un listener MPTCP a jusqu’ici été démontrée pour obtenir les droits root ; selon lilting.ch, Anthropic l’a présentée dans un environnement de laboratoire le 27 octobre 2026. La possibilité d’obtenir les droits root sans MPTCP reste ouverte.

En amont, le défaut est corrigé dans les noyaux stable 5.10.272, 5.15.223, 6.1.190, 6.6.159, 6.12.113, 6.18.56 et 7.2.10, ainsi que dans la branche principale 7.3 (commit « ipv4: free inet_opt and ireq_opt after an RCU grace period"). Ubuntu fournit désormais les correctifs pour les versions LTS 22.04, 24.04 et 26.04 : dans `linux` 5.15.0-203.213, 6.8.0-149.149 et 7.0.0-43.43 respectivement. Les distributions rétroportent les correctifs ; la version de paquet indiquée dans l’advisory de la distribution fait donc foi, et non la version majeure du noyau.

Désactiver MPTCP supprime la condition préalable de l’exploit présenté. La vulnérabilité dans le code IPv4-TCP reste présente jusqu’à l’installation et au démarrage du noyau mis à jour.

## Vérifier si MPTCP est actif et utilisé

### 1. Le noyau autorise-t-il MPTCP ?

```bash
sysctl net.mptcp.enabled
```

`1` signifie que les applications peuvent créer des sockets MPTCP. Si `sysctl` indique que la clé est inconnue, MPTCP n’est pas compilé dans le noyau et n’est pas disponible sur cet hôte.

### 2. Quels services écoutent via MPTCP ?

```bash
sudo ss -Mlnp
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `-M` | afficher uniquement les sockets MPTCP |
| `-l` | afficher uniquement les sockets à l’écoute (listeners) |
| `-n` | adresses et ports numériques, sans résolution de noms |
| `-p` | afficher le processus associé au socket ; nécessite les droits root pour les processus d’autres utilisateurs |

</details>

Chaque ligne correspond à un listener MPTCP. Le même port apparaît également avec `ss -tln` comme listener TCP ; c’est normal, car le noyau maintient en interne un socket TCP pour chaque listener MPTCP. Les noms des processus indiquent quels programmes sont concernés. Il s’agit généralement de programmes Go.

### 3. Un client a-t-il déjà utilisé MPTCP ?

Le noyau compte les handshakes MPTCP depuis le dernier démarrage. Les compteurs pertinents sont les suivants :

```bash
nstat -asz |
  grep -E 'MPTcpExt(MPCapable|MPCurrEstab)'
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `-a` | valeurs absolues depuis le démarrage du système au lieu de la différence depuis le dernier appel |
| `-s` | ne pas mettre à jour le fichier d’historique de `nstat` |
| `-z` | afficher aussi les compteurs à la valeur 0 |

</details>

| Compteur | Signification |
|---|---|
| `MPTcpExtMPCapableSYNRX` | SYN entrants avec `MP_CAPABLE` sur un listener MPTCP |
| `MPTcpExtMPCapableACKRX` | connexions MPTCP entrantes dont le handshake a été achevé |
| `MPTcpExtMPCapableSYNTX` | SYN sortants avec `MP_CAPABLE`, donc connexions que cet hôte souhaitait établir via MPTCP |
| `MPTcpExtMPCapableSYNACKRX` | connexions sortantes pour lesquelles le pair a confirmé MPTCP |
| `MPTcpExtMPCapableFallbackACK` | connexions côté serveur retombées sur TCP pendant le handshake |
| `MPTcpExtMPCapableFallbackSYNACK` | connexions côté client retombées sur TCP |
| `MPTcpExtMPCurrEstab` | connexions MPTCP actuellement établies |

Si `MPCapableSYNRX` et `MPCapableACKRX` sont à 0 après une durée de fonctionnement représentative, aucun client n’a utilisé MPTCP. Si `MPCapableSYNTX` est supérieur à 0, une application sur l’hôte établit elle-même des connexions MPTCP sortantes ; vous devriez identifier cette application avant de désactiver MPTCP. `ss -Mani` affiche les connexions MPTCP existantes avec les détails des subflows.

Les compteurs s’appliquent depuis le dernier redémarrage. Un serveur démarré il y a seulement une heure ne permet donc pas de tirer une conclusion fiable. En outre, le noyau compte par espace de noms réseau, comme expliqué dans la section suivante.

### 4. Vérifier les conteneurs séparément

`net.mptcp.enabled` s’applique par espace de noms réseau. Chaque conteneur disposant de son propre réseau (pont Docker, Podman, pods Kubernetes) possède sa propre valeur, et un nouvel espace de noms commence avec la valeur par défaut `1`, indépendamment du paramétrage sur l’hôte. Sur mon serveur domestique, après la désactivation sur l’hôte, tous les conteneurs sur bridge étaient toujours réglés sur `1` ; seuls les conteneurs utilisant `network_mode: host` ont repris `0`.

```bash
for c in $(docker ps -q); do
  pid=$(docker inspect -f '{{.State.Pid}}' "$c")
  name=$(docker inspect -f '{{.Name}}' "$c")
  echo "$name $(sudo nsenter -t "$pid" -n sysctl -n net.mptcp.enabled)"
done
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `docker ps -q` | ID de tous les conteneurs en cours d’exécution |
| `docker inspect -f '{{.State.Pid}}'` | PID du processus principal dans le conteneur, grâce auquel `nsenter` trouve l’espace de noms |
| `nsenter -t <pid>` | entrer dans les espaces de noms du processus indiqué |
| `-n` | entrer uniquement dans l’espace de noms réseau ; le système de fichiers et les outils restent ceux de l’hôte |
| `sysctl -n` | afficher uniquement la valeur, sans le nom de la clé |

</details>

`nsenter` présente l’avantage que ni `sysctl` ni `cat` ne doivent être présents dans le conteneur ; de nombreuses images (distroless, scratch) ne contiennent pas de shell. De la même manière, il est possible d’interroger `ss -Mln` et les compteurs `nstat` dans l’espace de noms d’un conteneur.

## Quand vous pouvez désactiver MPTCP

La désactivation ne pose pas de problème lorsque les compteurs de l’étape 3, sur l’hôte et dans les conteneurs, ne montrent aucune utilisation de MPTCP. Les programmes Go à l’écoute ne perdent rien : Go tente le socket MPTCP, reçoit une erreur du noyau, puis crée silencieusement un socket TCP. Les autres programmes qui demandent explicitement `IPPROTO_MPTCP` reçoivent l’erreur `ENOPROTOOPT`. Le fait qu’ils reviennent alors à TCP ou s’arrêtent dépend du logiciel ; testez ces services après la modification.

La prudence est de mise dans les cas suivants :

- **Accès hybride et agrégation de liens :** les routeurs ou proxys qui agrègent DSL, fibre optique et réseau mobile via MPTCP (par exemple OpenMPTCProuter ou des passerelles d’accès hybride de fournisseurs) dépendent de MPTCP.
- **Serveurs pour applications mobiles :** une application iOS propriétaire avec `multipathServiceType` ne profite des changements de réseau que si le serveur parle MPTCP. Les compteurs `MPCapableACKRX` indiquent si de tels clients sont présents.
- **MPTCP sortant :** les programmes démarrés avec `mptcpize` ou exécutés en Go avec `GODEBUG=multipathtcp=1` ou `3` établissent des connexions MPTCP sortantes. Cela est reconnaissable à `MPCapableSYNTX` supérieur à 0.

## Désactiver MPTCP

Il existe trois possibilités, selon la portée souhaitée.

### Pour l’ensemble de l’hôte

```bash
echo "net.mptcp.enabled = 0" |
  sudo tee /etc/sysctl.d/99-no-mptcp.conf
sudo sysctl --system
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `/etc/sysctl.d/99-no-mptcp.conf` | fichier de configuration lu au démarrage ; le paramètre persiste après les redémarrages |
| `sysctl --system` | recharger tous les fichiers sous `/etc/sysctl.d/` et les autres chemins standard, puis appliquer immédiatement les paramètres |

</details>

Le paramètre empêche uniquement la création de nouveaux sockets MPTCP. Les listeners déjà ouverts restent des sockets MPTCP jusqu’au redémarrage du service. Le plus simple est de redémarrer l’hôte ; après cela, `ss -Mln` doit renvoyer une liste vide.

### Pour les conteneurs

Dans les conteneurs disposant de leur propre réseau, définissez la valeur pour chaque conteneur. Docker autorise les sysctls de la zone `net.*`, tant que le conteneur n’utilise pas le réseau de l’hôte :

```yaml
services:
  app:
    sysctls:
      net.mptcp.enabled: 0
```

En appel direct, cela correspond à `docker run --sysctl net.mptcp.enabled=0 …`. La modification prend effet lors de la prochaine recréation du conteneur (`docker compose up -d`).

### Uniquement pour certains programmes Go

Au lieu de désactiver MPTCP dans le noyau, il est possible de réinitialiser le comportement par défaut de Go pour chaque service. La variable d’environnement `GODEBUG=multipathtcp=0` désactive MPTCP pour les listeners et les dialers. Pour un service systemd, cela se fait avec un drop-in :

```bash
sudo systemctl edit node_exporter
```

```ini
[Service]
Environment=GODEBUG=multipathtcp=0
```

Si le service définit déjà une variable `GODEBUG`, les entrées sont combinées dans une seule variable, séparées par des virgules. Cette possibilité ne fonctionne que pour les programmes Go et uniquement si le code n’appelle pas lui-même `SetMultipathTCP` ; un appel explicite dans le programme prévaut sur `GODEBUG`. Pour les projets Go maison, le même paramètre est disponible sous la forme `godebug multipathtcp=0` dans `go.mod` ou sous la forme `//go:debug multipathtcp=0` dans le paquet principal.

## Contrôle après la modification

```bash
sysctl net.mptcp.enabled
ss -Mln
```

Les valeurs attendues sont `0` et aucune ligne sous l’en-tête du tableau de `ss`. Les services continuent ensuite d’écouter sur les mêmes ports, visibles avec `ss -tln`. Vous pouvez annuler la modification en supprimant le fichier sous `/etc/sysctl.d/` et en redémarrant l’hôte.

## Historique des modifications

- **13 décembre 2026 :** Ajouté : Ubuntu fournit des paquets correctifs pour CVE-2026-98432 pour 22.04, 24.04 et 26.04. Corrigé : l’ancienne indication selon laquelle les correctifs Ubuntu étaient encore en attente n’est plus à jour.

## Sources

1.  [RFC 8684: TCP Extensions for Multipath Operation with Multiple Addresses](https://datatracker.ietf.org/doc/html/rfc8684): spécification de MPTCP version 1 (mars 2020) avec subflows, `MP_CAPABLE`, Data Sequence Number et fallback.

2.  [RFC 6824](https://datatracker.ietf.org/doc/rfc6824/): MPTCP version 0, expérimental (janvier 2013), remplacé par RFC 8684.

3.  [RFC 6182: Architectural Guidelines for Multipath TCP Development](https://datatracker.ietf.org/doc/rfc6182/): document d’architecture de mars 2011.

4.  [Linux Kernel Documentation: Multipath TCP](https://docs.kernel.org/networking/mptcp.html): opt-in via `IPPROTO_MPTCP`, codes d’erreur lors de la création de sockets, Path Manager.

5.  [Linux Kernel Documentation: MPTCP Sysfs variables](https://docs.kernel.org/networking/mptcp-sysctl.html): signification et valeur par défaut de `net.mptcp.enabled` et des autres sysctls MPTCP.

6.  [mptcp.dev](https://www.mptcp.dev/): site web du projet upstream avec FAQ, guide de débogage (`ss -Mani`, `nstat`) et informations sur macOS et iOS.

7.  [KernelNewbies: Linux 5.6](https://kernelnewbies.org/Linux_5.6): aperçu de la version incluant la première prise en charge de MPTCP dans le noyau officiel.

8.  [Go 1.21 Release Notes](https://go.dev/doc/go1.21): introduction de la prise en charge de MPTCP dans le paquet `net`, désactivée par défaut, avec fallback silencieux vers TCP.

9.  [Go 1.24 Release Notes](https://go.dev/doc/go1.24): MPTCP activé par défaut pour `ListenConfig` sous Linux.

10.  [Go: paramètres GODEBUG](https://go.dev/doc/godebug): valeurs 0 à 3 de `multipathtcp` ainsi que `godebug` dans `go.mod` et `//go:debug`.

11.  [Wikipedia: Multipath TCP](https://en.wikipedia.org/wiki/Multipath_TCP): aperçu des implémentations et des usages (UCLouvain, Apple, KT, 3GPP ATSSS).

12.  [Ubuntu Security: CVE-2026-98432](https://ubuntu.com/security/CVE-2026-98432): état des noyaux Ubuntu par version et paquets correctifs.

13.  [Anthropic: Discovering and exploiting vulnerabilities in critical, real-world software with Claude](https://www.anthropic.com/research/discovering-vulnerabilities-with-claude): documentation de l’exploit root présenté contre un listener MPTCP.

14.  [lilting.ch: CVE-2026-98432 Linux TCP Use-After-Free](https://lilting.ch/en/articles/linux-ipv4-tcp-options-uaf-mptcp-rce): analyse de l’exploitabilité, rôle de MPTCP et versions corrigées des noyaux stable.
