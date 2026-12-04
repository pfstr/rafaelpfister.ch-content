---
title: "Tailscale 1.104.4 à 1.106.3 : correctifs SSH et Serve, handshake post-quantique"
navTitle: "Tailscale 1.106.3"
description: "Tailscale 1.104.4 à 1.104.7 corrigent quatre failles dans Tailscale SSH et Serve, une élévation de privilèges dans l’installateur Windows et une faille dans le proxy du serveur API de l’opérateur Kubernetes. La version 1.106.3 protège les handshakes WireGuard avec ML-KEM-768 et introduit la Windowed UI en bêta sous Windows. Mettez à jour les clients vers la version 1.106.3."
date: "2026-12-03"
kategorie: "Réseau et VPN"
timeToRead: "6 min de lecture"
themen:
  - tailscale
  - vpn-fernzugriff
produkte:
  - "tailscale"
protokolle:
  - "releases"
  - "ssh"
  - "verschluesselung"
slug: "tailscale-1-104-4-a-1-106-3-correctifs-ssh-et-serve-handshake-post-quantique"
translationId: article-bf403f0f4a474256
translationOf: tailscale-1-106-3
url: https://rafaelpfister.ch/fr/blog/tailscale-1-104-4-a-1-106-3-correctifs-ssh-et-serve-handshake-post-quantique
translationSourceHash: 3c34d8848adfc79004104863ec1a15a507d10fc94f208b909c215973bf0fb515
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T00:32:49.905Z
translationReview: automatic
---

# Tailscale 1.104.4 à 1.106.3 : correctifs SSH et Serve, handshake post-quantique

Tailscale a publié les versions clientes 1.104.4, 1.104.5, 1.104.6, 1.104.7 et 1.106.3 entre le 28 octobre et le 2 décembre 2026. Les quatre patchs de la branche 1.104 corrigent les bulletins de sécurité TS-2026-014 à TS-2026-017 dans Tailscale SSH et Tailscale Serve, une élévation de privilèges dans l’installateur Windows, plusieurs problèmes de connexion ainsi que, avec Kubernetes Operator 1.104.7, le bulletin TS-2026-018. La version 1.106.3 est la nouvelle version stable : les handshakes WireGuard entre pairs pris en charge utilisent ML-KEM-768, Windows reçoit la Windowed UI en bêta ainsi que de nouvelles policies, et des correctifs sont apportés à toutes les plateformes. Ces versions concernent tous les opérateurs de clients Tailscale, en particulier les administrateurs utilisant Tailscale SSH, Tailscale Serve ou Kubernetes Operator. L’article [Qu’est-ce que Tailscale et quels avantages offre-t-il par rapport aux connexions VPN traditionnelles ?](/blog/tailscale-vorteile-vpn) décrit les bases de Tailscale.

## Vue d’ensemble des versions

| Version | Date | Type | Points principaux |
|---|---|---|---|
| 1.104.4 | 28.10.2026 | Version de sécurité | TS-2026-014 à TS-2026-017 (Tailscale SSH et Serve) |
| 1.104.5 | 02.11.2026 | Patch | Élévation de privilèges dans l’installateur Windows .exe corrigée, correctifs SSH et Serve |
| 1.104.6 | 10.11.2026 | Patch | Problèmes de connexion lors de connexions inactives, après Modern Standby (Windows) et avec DNS (macOS) |
| 1.104.7 | 12.11.2026 | Patch | Go 1.27.4 (problème de TLS ClientHello avec des middleboxes), Kubernetes Operator avec correctif pour TS-2026-018 |
| 1.106.3 | 02.12.2026 | Version stable | ML-KEM-768 dans le handshake WireGuard, Windowed UI (bêta) sous Windows, nouvelles policies, correctifs pour toutes les plateformes |

Selon le changelog, la version 1.104.3 n’a été publiée qu’en interne ; les versions 1.106.0, 1.106.1 et 1.106.2 étaient des release candidates exclusivement destinées aux tests.

## Correctifs de sécurité dans 1.104.4

Les quatre bulletins sont datés du 26 octobre 2026 et sont corrigés dans la version 1.104.4. Tailscale n’indique sur la page des bulletins ni numéros CVE, ni scores CVSS, ni niveau de gravité (état au 3 décembre 2026).

- **TS-2026-014, redirection de sockets Unix dans Tailscale SSH :** La vérification des chemins était uniquement lexicale et les opérations s’exécutaient en tant que root. Via `ssh -L`, des connexions privilégiées étaient possibles ; via `ssh -R`, des sockets pouvaient être remplacés, et une condition de concurrence contournait la liste d’autorisation des chemins. Il était ainsi possible d’accéder à des sockets réservés à root, comme le socket Docker ou le socket API local de `tailscaled`. Tailscale SSH est concerné lorsque les politiques d’accès autorisent le forwarding local ou distant. Depuis la version 1.104.4, le forwarding s’exécute au nom de l’utilisateur authentifié. Le bulletin indique comme solution de contournement la variable d’environnement `TS_SSH_DISABLE_FORWARDING=1` pour le service `tailscaled`, suivie d’un redémarrage ; Tailscale SSH reste alors actif.
- **TS-2026-015, déni de service dans Tailscale SSH :** Des messages répétés de changement de fenêtre et des variables d’environnement ajoutées pouvaient faire croître sans limite la consommation mémoire de `tailscaled`, y compris après la fin de la connexion. Cela entraîne un OOM kill de `tailscaled`, qui interrompt toutes les connexions du nœud. Une session SSH authentifiée autorisée par la politique est nécessaire.
- **TS-2026-016, Tailscale Serve avec des backends Unix :** Les redirections TCP vers des sockets Unix s’exécutaient en tant que root, et la protection contre les liens symboliques ne s’appliquait qu’au chargement de la configuration. Selon le bulletin, le socket API local permettait une prise de contrôle complète du nœud. Sont concernés les nœuds sur lesquels un opérateur local peut écrire des configurations Serve ou des utilisateurs locaux disposent d’un accès en écriture aux chemins de backend configurés. La version 1.104.4 vérifie à nouveau les chemins de backend à chaque connexion.
- **TS-2026-017, capabilities dans Tailscale Serve :** Une condition de concurrence dans des flux HTTP/2 parallèles pouvait permettre à des `Tailscale-App-Capabilities` d’un mount de parvenir dans des requêtes vers un autre mount. Sont concernés Serve avec TLS et au moins deux mounts ayant des exigences de capability différentes sur le même nœud.

Vérifiez dans la Tailnet Policy quels nœuds autorisent Tailscale SSH avec forwarding et sur quels nœuds Serve est configuré avec des backends de sockets Unix ou plusieurs mounts. Ces nœuds doivent être mis à jour en premier.

## Installateur Windows et correctifs de connexion dans 1.104.5 et 1.104.6

Selon le changelog, la version 1.104.5 corrige un problème dans l’installateur Windows .exe susceptible d’entraîner une élévation de privilèges lors de l’installation. Selon le fabricant, les installations existantes ne doivent pas être réinstallées. Tailscale ne mentionne aucun numéro de bulletin à ce sujet. Pour toutes les plateformes, la version 1.104.5 corrige des blocages de connexion dans Tailscale SSH, Serve et tsnet sur les réseaux avec perte de paquets. Les sessions SSH ne sont plus interrompues lorsqu’une autorisation en mode check expire, et les redémarrages SSH ne restent plus bloqués. Sous macOS, iOS et tvOS, les connexions sont plus fiables lorsque le réseau signale qu’une destination est inaccessible.

La version 1.104.6 corrige un problème rare de connexion lors de connexions inactives. Sous Windows, les appareils sans mode Always On ou Unattended rétablissent correctement la connexion après leur sortie de Modern Standby. Sous macOS, la gestion des erreurs avec plusieurs Network Extensions est améliorée, une condition de concurrence dans la configuration DNS est corrigée, et MagicDNS ne choisit plus un résolveur lié à un suffixe comme résolveur global lors des changements de réseau.

## Go 1.27.4 et Kubernetes Operator dans 1.104.7

Le client 1.104.7 est construit avec Go 1.27.4. Cela corrige un problème TLS ClientHello où certaines middleboxes perturbaient les connexions vers le Control Plane. L’image de conteneur 1.104.7 ne contient aucun changement autre que des mises à jour de bibliothèques.

Kubernetes Operator 1.104.7 corrige TS-2026-018 du 12 novembre 2026 : le proxy du serveur API identifiait les appelants de manière alternative via l’en-tête `X-Forwarded-For`. Un hôte sans identité Tailscale propre, accessible via une Subnet Route, pouvait ainsi se faire passer pour n’importe quel nœud du Tailnet, y compris un nœud disposant de droits d’administrateur de cluster. Sont concernées les ProxyGroups avec `spec.type: kube-apiserver` ou `k8s-proxy` en fonctionnement autonome, lorsque `acceptRoutes` est actif et qu’un ACL grant autorise les connexions d’hôtes issus de sous-réseaux. Le proxy in-process de l’opérateur n’est pas concerné. Depuis la version 1.104.7, seule l’adresse source de la connexion est prise en compte. Si des hôtes issus des sous-réseaux pouvaient atteindre le proxy, le bulletin recommande de vérifier les journaux d’audit Kubernetes afin de détecter des identités inattendues.

## Nouveautés de 1.106.3 pour toutes les plateformes

- **Protection post-quantique :** Les handshakes WireGuard entre pairs pris en charge utilisent ML-KEM-768 (Noise IKhfs) comme protection contre les attaques du type « store now, decrypt later ».
- **Workload Identity Federation :** La génération automatique de jetons ID est désormais également prise en charge pour Microsoft Azure. Le nouveau flag `auth-exchange-attempts` de `tailscale up` définit le nombre de tentatives d’échange de jetons pour Workload Identity Federation ou les clients OAuth.
- **Correctifs :** Après une panne réseau, les journaux client sont à nouveau envoyés sans redémarrer Tailscale, et `tailscale status` n’affiche plus d’avertissements de santé non pertinents au démarrage.

Le changelog ne précise pas quels pairs prennent en charge le handshake ML-KEM (état au 3 décembre 2026). Selon les informations disponibles, la protection s’applique entre des pairs utilisant tous deux une version prise en charge ; les anciens clients du Tailnet n’en bénéficient pas.

## Modifications spécifiques aux plateformes dans 1.106.3

### Windows

La Windowed UI est disponible en bêta sur les appareils 64 bits équipés de Windows 10 version 1903 ou ultérieure, si le Side Loading est activé, et elle est installée par défaut sur les appareils compatibles. La nouvelle policy `HideWindowedUI` permet de la bloquer. La policy `HiddenNetworkDevices` est également nouvelle sous Windows. Les avertissements et notifications de Device Posture s’affichent dans la Windowed UI. Le menu de la zone de notification prend en compte les modifications de `AlwaysOn.Enabled` sans redémarrage du client.

Sont notamment corrigés : une erreur lors du redémarrage de l’interface graphique pendant une mise à niveau, qui pouvait annuler l’ensemble de la mise à niveau ; un échec de configuration DNS lorsqu’un autre processus tel que Windows DNS Client avait ouvert le fichier hosts ; des politiques système modifiées directement dans le registre, que `tailscale syspolicy reload` signalait mais n’appliquait qu’après le redémarrage du service ; ainsi qu’un client qui, avec la policy `AlwaysOn.OverrideWithReason` active, apparaissait à tort comme déconnecté après son démarrage. Les connexions sortantes, y compris DNS-over-HTTPS, démarrent plus rapidement sur les appareils ayant de nombreuses routes ou interfaces réseau.

Les administrateurs qui déploient Tailscale via une policy et ne souhaitent pas encore introduire la Windowed UI peuvent définir `HideWindowedUI` avant le déploiement de la version 1.106.3.

### macOS

Les configurations gérées par le MDM ont désormais priorité sur les valeurs locales modifiables par l’utilisateur ; c’était auparavant l’inverse. Après la mise à jour, vérifiez que vos profils MDM contiennent les valeurs souhaitées. Sont également corrigés un problème de démarrage dû au réglage « Launch Tailscale at login », la sélection par MagicDNS d’un résolveur local spécifique à un suffixe comme résolveur global, un problème empêchant MagicSock de recevoir des paquets, ainsi qu’un cache DNS qui n’était pas vidé lors des changements de pairs. Les transferts Taildrop volumineux nécessitent moins de mémoire.

### Linux

Le débit augmente lorsque Tailscale communique simultanément avec plusieurs pairs. `tailscale status` indique à nouveau lorsqu’une version plus récente est disponible ; le même correctif est également inclus sous Windows.

### iOS et tvOS

Sous iOS, Tailscale peut être utilisé pour se connecter sur un appareil tvOS ; sous tvOS, il s’agit de la méthode par défaut. Le code QR et l’Auth Key restent accessibles via la touche Play/Pause. La policy `ExitNodesPicker=hide` masque le sélecteur d’Exit Node sous iOS. tvOS affiche dans le Top Shelf des actions rapides pour se connecter, utiliser ou fonctionner comme Exit Node. Le cache DNS lors des changements de pairs et une erreur de tampon pouvant bloquer les connexions sont corrigés sur les deux plateformes. L’article [Tailscale : comparaison entre Exit Node et routes de sous-réseau](/blog/tailscale-exit-node-subnet-routes) présente le contexte des Exit Nodes.

### Android

Des raccourcis du lanceur pour se connecter et se déconnecter sont disponibles par appui long sur l’icône de l’application et peuvent être utilisés par des applications d’automatisation. La résolution DNS lors du basculement entre Wi-Fi et réseau mobile est plus fiable. Sont corrigés un plantage en arrière-plan, l’absence de mises à jour du backend dans les Tailnets volumineux ou très utilisés, ainsi qu’une liste d’appareils qui affichait les appareils du Tailnet précédent après déconnexion ou changement de compte.

## Problèmes connus

Le changelog ne mentionne aucun problème connu pour les versions 1.104.4 à 1.106.3 (état au 3 décembre 2026). L’exigence issue de la version 1.104.1 reste en vigueur : macOS 13 Ventura ou ultérieur et iOS 16 ou ultérieur sont nécessaires. Le changelog n’indique pas si la version 1.106.3 modifie ces prérequis.

## Procédure recommandée

Mettez à jour les clients vers la version 1.106.3. Au minimum, la version 1.104.4 devrait être exécutée partout, car elle corrige TS-2026-014 à TS-2026-017 ; les nœuds utilisant Tailscale SSH et le forwarding ou Serve sont prioritaires. Jusqu’à la mise à jour, le forwarding dans Tailscale SSH peut être désactivé avec `TS_SSH_DISABLE_FORWARDING=1` dans l’environnement de `tailscaled`, comme l’indique TS-2026-014. Mettez à jour Kubernetes Operator vers la version 1.104.7 ou ultérieure si des ProxyGroups de type `kube-apiserver` ou `k8s-proxy` avec `acceptRoutes` sont utilisés, et vérifiez les journaux d’audit. Sous Windows, vous devriez décider avant le déploiement de la version 1.106.3 si la Windowed UI doit être bloquée via `HideWindowedUI` ; sous macOS, vérifiez après la mise à jour que les valeurs MDM sont appliquées comme prévu. Le changelog et les bulletins ne contiennent aucune information sur la fin de support des anciennes versions clientes (état au 3 décembre 2026).

## Sources

1.  [Tailscale : Changelog](https://tailscale.com/changelog) : entrées pour les versions 1.104.4, 1.104.5, 1.104.6, 1.104.7 et 1.106.3 avec la date et les modifications par plateforme, indications concernant 1.104.3 et les release candidates 1.106.0 à 1.106.2.

2.  [Tailscale : Security Bulletins](https://tailscale.com/security-bulletins) : TS-2026-014 à TS-2026-017 (corrigés dans 1.104.4) et TS-2026-018 (corrigé dans 1.104.7), avec description, prérequis et mesures.

3.  [Qu’est-ce que Tailscale et quels avantages offre-t-il par rapport aux connexions VPN traditionnelles ?](/blog/tailscale-vorteile-vpn) : bases de Tailscale.

4.  [Tailscale : comparaison entre Exit Node et routes de sous-réseau](/blog/tailscale-exit-node-subnet-routes) : contexte des Exit Nodes et des Subnet Routes.
