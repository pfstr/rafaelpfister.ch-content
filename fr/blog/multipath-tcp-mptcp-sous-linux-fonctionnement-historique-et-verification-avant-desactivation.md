---
title: "Multipath TCP (MPTCP) sous Linux : fonctionnement, histoire et vérification avant désactivation"
navTitle: "MPTCP sous Linux"
description: "Multipath TCP répartit une connexion TCP sur plusieurs chemins réseau. Depuis Go 1.24, de nombreux services Go sous Linux écoutent via MPTCP sans que personne ne l’ait configuré. Avec CVE-2026-98432, cela est devenu pertinent. Cet article explique le protocole, son histoire et comment vérifier si vous pouvez désactiver MPTCP."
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
translationSourceHash: 5a2b73ecf7f3fb3fbb763f3da90549c12e66276076ba6d07605d6e5f0ddff03c
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:23:33.673Z
translationReview: automatic
url: https://rafaelpfister.ch/fr/blog/multipath-tcp-mptcp-sous-linux-fonctionnement-historique-et-verification-avant-desactivation
---

En vérifiant mon serveur domestique pour CVE-2026-98432, j’ai constaté que plusieurs services y écoutaient via Multipath TCP, notamment le Prometheus-node-exporter, le Pi-hole-Exporter et `tailscaled`, tous écrits en Go. Je n’avais jamais configuré cela. L’exploit root décrit publiquement jusqu’à présent pour cette vulnérabilité nécessite précisément un tel listener MPTCP.

En bref : MPTCP fait partie du noyau officiel sous Linux depuis le noyau 5.6 et est autorisé par défaut. Depuis Go 1.24, les programmes Go ouvrent automatiquement leurs listeners en tant que sockets MPTCP. Vous pouvez déterminer si vous pouvez désactiver MPTCP à l’aide de deux commandes et de quelques compteurs du noyau. Sur la plupart des serveurs, aucun client n’utilise le protocole, et Go revient automatiquement au TCP normal après sa désactivation.

## Qu’est-ce que Multipath TCP ?

Une connexion TCP normale est liée à exactement une paire d’adresses : IP source et port, IP de destination et port. Lorsqu’un smartphone passe du Wi-Fi au réseau mobile, l’IP source change et la connexion est interrompue. Multipath TCP étend TCP afin qu’une connexion puisse utiliser plusieurs chemins simultanément ou successivement, par exemple le Wi-Fi et le réseau mobile.

Techniquement, une connexion MPTCP se compose de plusieurs `Subflows`. Chaque subflow est, pour le réseau, une connexion TCP classique sur un chemin. L’application ne le voit pas : elle travaille avec un seul socket, et le noyau répartit les données entre les subflows. Afin que les données arrivent dans le bon ordre, MPTCP utilise son propre numéro de séquence sur 64 bits au niveau de la connexion (Data Sequence Number), en plus des numéros de séquence de chaque subflow.

MPTCP est négocié lors du handshake TCP normal. SYN, SYN/ACK et le premier ACK portent l’option TCP `MP_CAPABLE` (Option Kind 30), avec laquelle les deux parties indiquent qu’elles parlent MPTCP et échangent des clés. D’autres subflows rejoignent ensuite la connexion avec l’option `MP_JOIN`. Si `MP_CAPABLE` est absent de la réponse, parce que l’autre partie ne connaît pas MPTCP ou qu’une middlebox supprime l’option, la connexion continue en TCP classique. Ce fallback fait partie du standard et explique pourquoi les serveurs compatibles MPTCP fonctionnent avec tous les clients TCP.

Sous Linux, MPTCP est opt-in par socket : une application doit créer explicitement le socket avec le protocole `IPPROTO_MPTCP` (valeur 262). Un programme qui ne le fait pas continue d’utiliser le TCP normal, même si MPTCP est actif dans le noyau.

## L’histoire

MPTCP est né dans les universités et a été déployé à grande échelle via Apple. L’implémentation Linux est restée pendant plus d’une décennie hors du noyau officiel, avant d’y être intégrée sous une nouvelle forme.

| Date | Événement |
|---|---|
| à partir d’environ 2009 | Des chercheurs de l’Université catholique de Louvain (UCLouvain) développent la première implémentation Linux sous forme de branche de noyau séparée (multipath-tcp.org). |
| mars 2011 | RFC 6182 décrit l’architecture de Multipath TCP (Informational). |
| janvier 2013 | RFC 6824 spécifie MPTCP version 0 comme protocole expérimental. |
| septembre 2013 | iOS 7 sort avec MPTCP, première utilisation commerciale à grande échelle. Apple utilise notamment MPTCP pour Siri. |
| juin 2015 | KT (Korea Telecom) lance un service commercial qui agrège Wi-Fi et LTE via MPTCP et permet jusqu’à 1 Gbit/s sur les smartphones ; il est présenté à l’IETF 93. |
| 2017 | iOS 11 ouvre MPTCP aux développeurs d’applications via `URLSession` (`multipathServiceType`). |
| mars 2020 | RFC 8684 définit MPTCP version 1 comme Proposed Standard et remplace RFC 6824. |
| 29 mars 2020 | Linux 5.6 sort avec une première prise en charge de MPTCP dans le noyau officiel, réécrite et uniquement pour la version 1. Les subflows supplémentaires sont arrivés dans les versions suivantes. |
| 2020 | La 3GPP spécifie ATSSS (Access Traffic Steering, Switching, Splitting) pour la 5G dans Release 16 ; MPTCP y répartit le trafic entre réseau mobile et Wi-Fi. |
| août 2023 | Go 1.21 introduit `SetMultipathTCP` pour les dialers et listeners, désactivé par défaut. |
| février 2025 | Go 1.24 active MPTCP par défaut pour les listeners (`ListenConfig`), les dialers restent en TCP. |
| octobre 2026 | CVE-2026-98432 : use-after-free dans le code IPv4-TCP ; l’exploit root montré nécessite un listener MPTCP. |

La branche hors arbre d’UCLouvain prenait en charge les versions 0 et 1. Le noyau officiel ne connaît que la version 1 ; le projet recommande aujourd’hui exclusivement cette implémentation.

## Pourquoi MPTCP est actif sur de nombreux serveurs

Deux réglages par défaut se combinent. Le noyau autorise les sockets MPTCP par défaut : le réglage sysctl `net.mptcp.enabled` est défini sur `1`. Et les programmes Go à partir de la version 1.24 créent chaque listener comme socket MPTCP, si le noyau le permet. Des services Go tels que les exporteurs Prometheus ou Tailscale écoutent donc via MPTCP dès qu’ils sont compilés avec Go 1.24 ou une version plus récente.

Cela ne change rien pour les clients normaux : ils n’envoient pas de `MP_CAPABLE`, et la connexion se fait en TCP. La surface d’attaque supplémentaire existe toutefois côté serveur, car tout client qui envoie également `MP_CAPABLE` atteint le code MPTCP du noyau.

## CVE-2026-98432

CVE-2026-98432 est un use-after-free lors de l’établissement de connexions IPv4-TCP avec des options IP (CVSS 3.1 : 9.8). Selon l’entrée CVE, Linux est concerné à partir de la version 4.4. Le défaut lui-même affecte tous les listeners TCP, pas uniquement MPTCP. Toutefois, seule une chaîne passant par un listener MPTCP a jusqu’ici été démontrée pour une exploitation jusqu’aux droits root ; selon lilting.ch, Anthropic l’a présentée le 27 octobre 2026 dans un environnement de laboratoire. Il reste à déterminer si les droits root peuvent aussi être obtenus sans MPTCP.

En amont, le défaut est corrigé dans les noyaux Stable 5.10.272, 5.15.223, 6.1.190, 6.6.159, 6.12.113, 6.18.56 et 7.2.10, ainsi que dans Mainline 7.3 (commit « ipv4: free inet_opt and ireq_opt after an RCU grace period"). Le 30 octobre 2026, Ubuntu répertoriait encore les versions LTS 22.04, 24.04 et 26.04 comme « Vulnerable, work in progress » ; pour 26.04, le correctif est prévu dans `linux` 7.0.0-43.43. Les distributions rétroportent les correctifs ; c’est donc la version de paquet de l’advisory de la distribution qui fait foi, et non la version majeure du noyau.

Désactiver MPTCP supprime la condition nécessaire à l’exploit montré. La vulnérabilité dans le code IPv4-TCP demeure jusqu’à l’installation et au démarrage du noyau mis à jour.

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
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-M` | n’afficher que les sockets MPTCP |
| `-l` | n’afficher que les sockets en écoute (listeners) |
| `-n` | adresses et ports numériques, sans résolution de noms |
| `-p` | afficher le processus associé au socket ; requiert les droits root pour les processus d’autres utilisateurs |

</details>

Chaque ligne est un listener MPTCP. Le même port apparaît également avec `ss -tln` comme listener TCP ; c’est normal, car le noyau maintient en interne un socket TCP pour chaque listener MPTCP. Les noms des processus indiquent quels programmes sont concernés. Il s’agit généralement de programmes Go.

### 3. Un client a-t-il déjà utilisé MPTCP ?

Le noyau compte les handshakes MPTCP depuis le dernier démarrage. Les compteurs pertinents :

```bash
nstat -asz |
  grep -E 'MPTcpExt(MPCapable|MPCurrEstab)'
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-a` | valeurs absolues depuis le démarrage du système au lieu de la différence depuis le dernier appel |
| `-s` | ne pas mettre à jour le fichier d’historique de `nstat` |
| `-z` | afficher aussi les compteurs ayant la valeur 0 |

</details>

| Compteur | Signification |
|---|---|
| `MPTcpExtMPCapableSYNRX` | SYN entrants avec `MP_CAPABLE` sur un listener MPTCP |
| `MPTcpExtMPCapableACKRX` | connexions MPTCP entrantes dont le handshake a été achevé |
| `MPTcpExtMPCapableSYNTX` | SYN sortants avec `MP_CAPABLE`, c’est-à-dire les connexions que cet hôte a voulu établir via MPTCP |
| `MPTcpExtMPCapableSYNACKRX` | connexions sortantes pour lesquelles l’autre partie a confirmé MPTCP |
| `MPTcpExtMPCapableFallbackACK` | connexions côté serveur retombées sur TCP pendant le handshake |
| `MPTcpExtMPCapableFallbackSYNACK` | connexions côté client retombées sur TCP |
| `MPTcpExtMPCurrEstab` | connexions MPTCP actuellement établies |

Si `MPCapableSYNRX` et `MPCapableACKRX` sont à 0 après une durée de fonctionnement représentative, aucun client n’a utilisé MPTCP. Si `MPCapableSYNTX` est supérieur à 0, une application sur l’hôte établit elle-même des connexions MPTCP sortantes ; vous devriez identifier cette application avant de désactiver MPTCP. Les connexions MPTCP existantes sont affichées par `ss -Mani` avec des détails sur les subflows.

Les compteurs s’appliquent depuis le dernier redémarrage. Un serveur démarré il y a seulement une heure ne fournit donc pas d’indication fiable. De plus, le noyau compte par espace de noms réseau, comme expliqué dans la section suivante.

### 4. Vérifier les conteneurs séparément

`net.mptcp.enabled` s’applique par espace de noms réseau. Chaque conteneur disposant de son propre réseau (pont Docker, Podman, pods Kubernetes) a sa propre valeur, et un nouvel espace de noms commence avec la valeur par défaut `1`, indépendamment du réglage sur l’hôte. Sur mon serveur domestique, après la désactivation sur l’hôte, tous les conteneurs sur bridge restaient à `1` ; seuls les conteneurs avec `network_mode: host` adoptaient `0`.

```bash
for c in $(docker ps -q); do
  pid=$(docker inspect -f '{{.State.Pid}}' "$c")
  name=$(docker inspect -f '{{.Name}}' "$c")
  echo "$name $(sudo nsenter -t "$pid" -n sysctl -n net.mptcp.enabled)"
done
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `docker ps -q` | ID de tous les conteneurs en cours d’exécution |
| `docker inspect -f '{{.State.Pid}}'` | PID du processus principal dans le conteneur, via lequel `nsenter` trouve l’espace de noms |
| `nsenter -t <pid>` | entrer dans les espaces de noms du processus indiqué |
| `-n` | entrer uniquement dans l’espace de noms réseau ; le système de fichiers et les outils restent ceux de l’hôte |
| `sysctl -n` | n’afficher que la valeur, sans nom de clé |

</details>

`nsenter` présente l’avantage que ni `sysctl` ni `cat` ne doivent être présents dans le conteneur ; de nombreuses images (distroless, scratch) ne contiennent pas de shell. De la même façon, vous pouvez interroger `ss -Mln` et les compteurs `nstat` dans l’espace de noms d’un conteneur.

## Quand vous pouvez désactiver MPTCP

La désactivation ne pose pas de problème si les compteurs de l’étape 3 sur l’hôte et dans les conteneurs ne montrent aucune utilisation de MPTCP. Les programmes Go en écoute n’y perdent rien : Go tente le socket MPTCP, reçoit une erreur du noyau et crée silencieusement un socket TCP. Les autres programmes qui demandent explicitement `IPPROTO_MPTCP` reçoivent l’erreur `ENOPROTOOPT`. Leur retour à TCP ou leur interruption dépend du logiciel ; testez ces services après la modification.

La prudence est de mise dans les cas suivants :

- **Accès hybride et agrégation de liens :** les routeurs ou proxys qui agrègent DSL, fibre et réseau mobile via MPTCP (par exemple OpenMPTCProuter ou les passerelles d’accès hybride de fournisseurs) dépendent de MPTCP.
- **Serveurs pour applications mobiles :** une application iOS propriétaire avec `multipathServiceType` ne profite du changement de réseau que si le serveur parle MPTCP. Les compteurs `MPCapableACKRX` indiquent si de tels clients sont présents.
- **MPTCP sortant :** les programmes démarrés avec `mptcpize` ou exécutés dans Go avec `GODEBUG=multipathtcp=1` ou `3` établissent des connexions MPTCP sortantes. Cela est reconnaissable à `MPCapableSYNTX` supérieur à 0.

## Désactiver MPTCP

Il existe trois possibilités, selon la portée souhaitée.

### Pour l’ensemble de l’hôte

```bash
echo "net.mptcp.enabled = 0" |
  sudo tee /etc/sysctl.d/99-no-mptcp.conf
sudo sysctl --system
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `/etc/sysctl.d/99-no-mptcp.conf` | fichier de configuration lu au démarrage ; le réglage persiste après les redémarrages |
| `sysctl --system` | recharger et appliquer immédiatement tous les fichiers sous `/etc/sysctl.d/` et dans les autres chemins standard |

</details>

Le réglage empêche uniquement la création de nouveaux sockets MPTCP. Les listeners déjà ouverts restent des sockets MPTCP jusqu’au redémarrage du service. Le plus simple est de redémarrer l’hôte ; ensuite, `ss -Mln` doit renvoyer une liste vide.

### Pour les conteneurs

Dans les conteneurs disposant de leur propre réseau, définissez la valeur par conteneur. Docker autorise les sysctls de la zone `net.*`, tant que le conteneur n’utilise pas le réseau de l’hôte :

```yaml
services:
  app:
    sysctls:
      net.mptcp.enabled: 0
```

En appel direct, cela correspond à `docker run --sysctl net.mptcp.enabled=0 …`. La modification prend effet lors de la prochaine recréation du conteneur (`docker compose up -d`).

### Uniquement pour certains programmes Go

Au lieu de désactiver MPTCP dans le noyau, le comportement standard de Go peut être réinitialisé par service. La variable d’environnement `GODEBUG=multipathtcp=0` désactive MPTCP pour les listeners et les dialers. Pour un service systemd, cela se fait via un drop-in :

```bash
sudo systemctl edit node_exporter
```

```ini
[Service]
Environment=GODEBUG=multipathtcp=0
```

Si le service définit déjà une variable `GODEBUG`, les entrées sont combinées dans une seule variable, séparées par des virgules. Cette possibilité ne fonctionne que pour les programmes Go et seulement si le code n’appelle pas lui-même `SetMultipathTCP` ; un appel explicite dans le programme prévaut sur `GODEBUG`. Pour vos propres projets Go, le même réglage est disponible sous la forme `godebug multipathtcp=0` dans le `go.mod` ou comme `//go:debug multipathtcp=0` dans le paquet principal.

## Contrôle après la modification

```bash
sysctl net.mptcp.enabled
ss -Mln
```

Vous devez obtenir `0` et aucune ligne sous l’en-tête du tableau de `ss`. Les services continuent ensuite d’écouter sur les mêmes ports, visibles avec `ss -tln`. Vous pouvez annuler la modification en supprimant le fichier sous `/etc/sysctl.d/` et en redémarrant l’hôte.

## Sources

1.  [RFC 8684: TCP Extensions for Multipath Operation with Multiple Addresses](https://datatracker.ietf.org/doc/html/rfc8684): spécification de MPTCP version 1 (mars 2020) avec subflows, `MP_CAPABLE`, Data Sequence Number et fallback.

2.  [RFC 6824](https://datatracker.ietf.org/doc/rfc6824/): MPTCP version 0, expérimental (janvier 2013), remplacé par RFC 8684.

3.  [RFC 6182: Architectural Guidelines for Multipath TCP Development](https://datatracker.ietf.org/doc/rfc6182/): document d’architecture de mars 2011.

4.  [Linux Kernel Documentation: Multipath TCP](https://docs.kernel.org/networking/mptcp.html): opt-in via `IPPROTO_MPTCP`, codes d’erreur lors de la création de sockets, gestionnaire de chemins.

5.  [Linux Kernel Documentation: MPTCP Sysfs variables](https://docs.kernel.org/networking/mptcp-sysctl.html): signification et valeur par défaut de `net.mptcp.enabled` et des autres sysctls MPTCP.

6.  [mptcp.dev](https://www.mptcp.dev/): site web du projet upstream avec FAQ, guide de débogage (`ss -Mani`, `nstat`) et indications concernant macOS et iOS.

7.  [KernelNewbies: Linux 5.6](https://kernelnewbies.org/Linux_5.6): aperçu de la version avec la première prise en charge de MPTCP dans le noyau officiel.

8.  [Go 1.21 Release Notes](https://go.dev/doc/go1.21): introduction de la prise en charge de MPTCP dans le paquet `net`, désactivée par défaut, avec fallback silencieux vers TCP.

9.  [Go 1.24 Release Notes](https://go.dev/doc/go1.24): MPTCP activé par défaut pour `ListenConfig` sous Linux.

10.  [Go: paramètres GODEBUG](https://go.dev/doc/godebug): valeurs 0 à 3 de `multipathtcp` ainsi que `godebug` dans `go.mod` et `//go:debug`.

11.  [Wikipedia: Multipath TCP](https://en.wikipedia.org/wiki/Multipath_TCP): aperçu des implémentations et des utilisations (UCLouvain, Apple, KT, 3GPP ATSSS).

12.  [Ubuntu Security: CVE-2026-98432](https://ubuntu.com/security/CVE-2026-98432): état des noyaux Ubuntu par version et versions de correctifs prévues.

13.  [lilting.ch: CVE-2026-98432 Linux TCP Use-After-Free](https://lilting.ch/en/articles/linux-ipv4-tcp-options-uaf-mptcp-rce): analyse de l’exploitabilité, rôle de MPTCP et versions corrigées des noyaux Stable.
