---
title: "RustDesk 1.5.4 : IPC Unix avec vérification des pairs, 2FA Telegram sans repli TLS et installateur sans règles de pare-feu"
navTitle: "RustDesk 1.5.4"
description: "RustDesk 1.5.4 vérifie sous Linux et macOS les expéditeurs des messages IPC, empêche que le jeton du bot Telegram apparaisse dans les journaux ou soit transmis via des connexions sans certificat valide, et applique l’autorisation du clavier sous Android. Parmi les nouveautés figurent un paramètre d’installation empêchant les règles de pare-feu et la capture DRM dans tous les paquets Linux. La mise à jour de tous les clients est recommandée."
date: "2026-12-07"
kategorie: "Assistance à distance et support"
timeToRead: "6 min de lecture"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-4-ipc-unix-avec-verification-des-pairs-2fa-telegram-sans-repli-tls-et-installateur"
translationId: article-7749e048aece8765
translationOf: rustdesk-1-5-4
url: https://rafaelpfister.ch/fr/blog/rustdesk-1-5-4-ipc-unix-avec-verification-des-pairs-2fa-telegram-sans-repli-tls-et-installateur
translationSourceHash: 7cdeb674e741531d9d4a541605cf6c2aeb9e07e7c34e567a0d9ea63012af02ca
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T04:23:47.357Z
translationReview: automatic
---

# RustDesk 1.5.4 : IPC Unix avec vérification des pairs, 2FA Telegram sans repli TLS et installateur sans règles de pare-feu

RustDesk a publié la version 1.5.4 du client le 5 décembre 2026, près de quatre semaines après la 1.5.3. Cette version apporte dix nouvelles fonctionnalités, deux modifications et 54 corrections de bogues. Les éléments pertinents pour la sécurité sont la vérification des identifiants des pairs pour l’IPC Unix sous Linux et macOS, la gestion du jeton du bot Telegram lors de l’authentification à deux facteurs, l’application de l’autorisation du clavier sous Android et l’absence du mot de passe prédéfini du carnet d’adresses lors de l’envoi des informations système. Le fabricant ne mentionne ni CVE ni Security Advisory à ce sujet (état au 7 décembre 2026). Pour les administrateurs, le nouveau paramètre d’installation `FIREWALLRULES` sous Windows, la capture DRM dans tous les paquets Linux et l’intervalle de heartbeat configurable vers le serveur API sont également pertinents. L’état précédent est décrit dans l’article [RustDesk 1.5.3 : connexion avec approbation, destinations de relais vérifiées et IPC Windows renforcé](/blog/rustdesk-1-5-3).

## Aperçu des versions

| Version | Date | Type | Points clés |
|---|---|---|---|
| 1.5.4 | 05.12.2026 | Version client | Authentification IPC Unix, jeton Telegram sans journal ni repli TLS, autorisation du clavier Android, aucun mot de passe du carnet d’adresses dans l’envoi Sysinfo, `FIREWALLRULES` pour l’installateur Windows, capture DRM dans tous les paquets Linux, intervalle de heartbeat, rustls 0.23.46, 54 corrections de bogues |

Entre les versions 1.5.3 et 1.5.4, seule la build Nightly est listée sur la page des versions. Le serveur open source (`rustdesk-server`) n’a pas reçu de nouvelle version ; la dernière reste la 1.1.16 du 20 juillet 2026.

## Correctifs pertinents pour la sécurité

### IPC Unix avec vérification des identifiants des pairs (PR #17235)

Sous Linux et macOS, l’écouteur principal vérifie les identifiants des pairs fournis par le noyau avant de traiter les messages IPC. Selon la PR, cela concerne notamment la synchronisation de configuration ainsi que les modifications de mots de passe et d’identifiants, qui n’étaient jusqu’alors pas vérifiées par rapport à l’identité de l’expéditeur. L’écouteur n’accepte désormais que root ou son propre UID et, pour les versions installées, uniquement l’exécutable attendu. Les commandes d’administration root vérifient l’UID et l’exécutable du serveur avant d’envoyer une configuration ou des identifiants, et les messages de synchronisation du service provenant de clients non root doivent correspondre à l’UID et au PID du processus qui détient le socket utilisateur. La PR a été fusionnée le 30 novembre 2026.

La PR mentionne les limitations suivantes :

- Si, après une mise à niveau de paquet, un écouteur encore en cours d’exécution ne peut pas résoudre son propre chemin d’exécutable, il refuse la reprise. Selon la PR, la solution consiste à redémarrer le processus qui détient le socket.
- Si une copie installée et une copie portable partagent l’UID et le socket, le résultat dépend de celle qui détient le socket. Gérez un écouteur installé avec l’interface graphique de la même installation.
- Sous Nix, l’écouteur refuse les pairs dont l’exécutable pointe vers un autre chemin `/nix/store`. Selon l’auteur, une mise à niveau avec des générations mixtes n’a pas été testée.

### Jeton du bot Telegram lors de l’authentification à deux facteurs (PR #17375)

L’API du bot Telegram attend le jeton dans le chemin de l’URL. Selon la PR, RustDesk écrivait jusqu’à présent le jeton dans le fichier journal à chaque connexion 2FA lorsque `api.telegram.org` n’était pas accessible. En cas d’erreur TLS, le client répétait en outre la requête en acceptant des certificats non valides, de sorte qu’une partie située sur le chemin réseau pouvait obtenir le jeton et le code 2FA. RustDesk envoie désormais les requêtes Telegram une seule fois via rustls avec vérification des certificats (sur le bureau, par rapport aux certificats racine du système d’exploitation), sans repli et sans URL dans les messages d’erreur. La sortie de débogage masque les champs de jeton.

Les réseaux utilisant une interception TLS dont l’autorité de certification n’est pas approuvée par le système d’exploitation ne peuvent donc plus joindre Telegram ; l’auteur le décrit comme intentionnel. Si vous utilisez Telegram pour la 2FA derrière un tel proxy, l’autorité de certification d’interception doit figurer dans le magasin de certificats du système ou Telegram doit être exclu de l’interception. La PR ne mentionne aucune mesure pour les fichiers journaux d’anciennes versions.

### Autres correctifs

- **Autorisation du clavier Android (PR #17061) :** selon la PR, les entrées de souris, tactiles et de clavier d’un homologue étaient transmises même lorsque l’autorisation du clavier était désactivée. Les trois gestionnaires vérifient désormais l’autorisation au préalable. Comme changement de comportement, un clic de l’homologue ne réveille plus l’écran lorsque l’entrée n’est pas autorisée ; pour les sessions en affichage seul, l’utilisateur doit allumer l’écran sur l’appareil.
- **Envoi Sysinfo (PR #17130) :** le mot de passe prédéfini du carnet d’adresses n’est plus envoyé au serveur API avec les informations système. Les autres informations système continuent d’être transmises.
- **Mode confidentialité (PR #17090, #17333) :** corrections lors de l’initialisation et de la restauration après un plantage de l’affichage.
- **Terminaux root sous Linux (PR #17395) :** limités au bureau root actif.
- **Presse-papiers (PR #17065, #17113) :** les services de presse-papiers ne démarrent qu’après autorisation ; sous Windows, une fuite dans les réponses du presse-papiers est corrigée.
- **rustls (PR #17371) :** mis à jour vers la version 0.23.46.

## Nouvelles fonctionnalités pour l’exploitation et le déploiement

### Installateur Windows sans règles de pare-feu (PR #17107)

L’installateur reconnaît le paramètre `FIREWALLRULES`. La PR indique les appels suivants :

```powershell
msiexec /i RustDesk.msi /qn FIREWALLRULES=N
RustDesk.exe --silent-install FIREWALLRULES=N
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `/i RustDesk.msi` | installe le paquet MSI |
| `/qn` | installation sans interface utilisateur |
| `--silent-install` | installation silencieuse avec l’installateur EXE |
| `FIREWALLRULES=N` | ne crée aucune règle de pare-feu ; `Y`, `y` ou `1` les créent, `N`, `n` ou `0` les omettent |

</details>

Sans paramètre, l’installateur utilise le choix enregistré ; sinon, il crée les règles. Les deux installateurs enregistrent le choix dans le registre, afin que les mises à niveau MSI et les réinstallations EXE l’appliquent. Une désinstallation supprime toujours les règles de pare-feu et efface également le choix enregistré ; après une désinstallation complète, une nouvelle installation requiert à nouveau le paramètre. L’option n’existe qu’en ligne de commande. Selon la PR, la désinstallation de mise à niveau d’un paquet plus ancien peut recréer brièvement les règles avant que le nouveau paquet ne les supprime.

### Capture DRM dans tous les paquets Linux (PR #17089)

La capture DRM/KMS n’est plus fournie dans le paquet séparé `rustdesk-unattended-wayland`, mais dans tous les paquets Linux (deb, rpm, SUSE-rpm, Arch). Le paquet deb remplace `rustdesk-unattended-wayland`. La fonctionnalité est désactivée par défaut et s’active avec l’option `allow-drm-capture` : dans l’interface graphique (case à cocher « Use DRM screen capture » dans la section Wayland des paramètres généraux), via `sudo rustdesk --option allow-drm-capture Y` ou au moyen d’une stratégie ou d’un Custom Client.

Selon la PR :

- Les utilisateurs qui passent de `rustdesk-unattended-wayland` trouvent la capture DRM désactivée et doivent l’activer.
- Toute modification de l’option redémarre tous les processus `--server`, interrompt les sessions en cours et ferme les sessions de terminal ouvertes.
- Tout utilisateur local pouvant ouvrir l’interface graphique peut activer l’option pour l’ensemble du système. Si cela ne doit pas être possible, fixez la valeur au moyen d’une stratégie ou d’un Custom Client.
- Si libdrmtap ne peut pas être chargée, par exemple avec une ancienne glibc, l’option et l’indication sont masquées et la capture continue via PipeWire.

### Autres nouveautés

- **Intervalle de heartbeat (PR #17256) :** l’option `api-idle-heartbeat-interval-seconds` définit la fréquence à laquelle un appareil inactif envoie un heartbeat au serveur API. La valeur par défaut est de 15 secondes ; les valeurs autorisées vont de 15 à 300 secondes. Selon la PR, cette fonctionnalité est destinée aux appareils disposant d’une connexion facturée au volume. Un heartbeat est envoyé immédiatement lors d’un changement de serveur API.
- **Custom Clients (PR #16968, #17092, #17318) :** texte personnalisé pour le bouton Quit des clients Incoming-only, masquage de la connexion par nom d’utilisateur et mot de passe, masquage des actions et menus de la barre d’outils de session.
- **macOS (PR #17135) :** affichage d’une caméra distante.
- **Autres :** mode clavier dans les paramètres d’affichage (PR #17236), build Linux pour riscv64 dans la CI (PR #16374), barres latérales redimensionnables pour le carnet d’adresses et les appareils accessibles (PR #17153). La carte d’information SELinux obsolète a été supprimée (PR #17197).

## Corrections de bogues par plateforme

- **macOS :** panic au démarrage, enregistrement audio interrompu lors d’une interruption du flux ScreenCaptureKit, éjection du DMG lors de la mise à jour, URL de fichiers dans le presse-papiers.
- **Windows :** affichage des lecteurs lors du tri, tailles de fichiers dans les listes de fichiers, Unicode dans Auto-Type, touches de navigation avec indicateur Extended, vérification des mises à jour dans le registre, indication en cas de service absent, assistant de terminal 32 bits (ConPTY), tailles d’icônes.
- **Linux :** disposition des fenêtres après minimisation, défilement horizontal via uinput, mouvement relatif de la souris, curseurs X11 vides, arrière-plan transparent à partir de Flutter 3.27, pas de démarrage de `--server` en veille, AppImage sur aarch64.
- **Wayland :** flux non associés, portails uniquement avec DMA-BUF (p. ex. niri), aucune indication de sélection en présence d’un jeton de restauration, pas de défilement discrets.
- **Android :** commutateur de journalisation, synchronisation du service d’entrée, orientation de la souris virtuelle, gestionnaire de fichiers au-dessus de la barre de navigation.
- **Autres :** sélection de langue pour le norvégien, ordre d’initialisation de libsodium, propagation des erreurs avec TCP et WebSocket, transmission de la raison de fermeture lors de l’arrêt, comparaison de fichiers avec heure de modification en secondes entières.

## Problèmes connus

- **Protection contre le rollback pour les mises à jour signées (depuis 1.5.1) :** toujours ouvert. Les notes de version de 1.5.4 ne mentionnent aucun changement à ce sujet.
- **Variante portable sous Windows (depuis 1.5.1) :** les notes de version de 1.5.4 ne mentionnent aucun changement à ce sujet.
- **Trusted Devices V2 (depuis 1.5.1) :** les limites connues (révocation asynchrone, expiration selon l’horloge système de l’hôte) ne sont pas traitées dans les notes de version de 1.5.4.
- **Repli de relais avec `--mask` (depuis 1.5.3) :** les notes de version de 1.5.4 ne mentionnent aucun changement à ce sujet.
- **Nom de pipe déjà occupé (depuis 1.5.3) :** les notes de version de 1.5.4 ne mentionnent aucun changement à ce sujet.
- **Réponses de stratégie (depuis 1.5.3) :** toujours non authentifiées. Les notes de version de 1.5.4 ne mentionnent aucun changement à ce sujet.
- **Reprise de l’écouteur IPC Unix (nouveau) :** après une mise à niveau de paquet, la reprise peut échouer si l’ancien écouteur ne résout pas son chemin d’exécutable (PR #17235). Sous macOS, selon la revue, l’ancien écouteur consigne un refus bien que la reprise réussisse.
- **Gestes Android (nouveau) :** si l’autorisation est retirée pendant un geste de balayage ou de glissement, le service d’entrée peut, selon la PR #17061, rester bloqué au milieu du geste.
- **Capture DRM (nouveau) :** selon la PR #17089, les paquets aarch64 et Arch, l’écran de connexion GDM et SELinux sous Fedora/RHEL n’avaient pas été vérifiés lors de la fusion.

## Procédure recommandée

Mettez à jour tous les clients vers la version 1.5.4. Sous Linux et macOS, après la mise à niveau du paquet, partez du principe que le processus RustDesk en cours doit être redémarré si l’interface graphique n’établit pas de connexion avec l’écouteur (PR #17235). Avant le déploiement, vérifiez si vous utilisez la 2FA Telegram derrière un proxy d’interception TLS, si les règles de pare-feu doivent être supprimées sous Windows via `FIREWALLRULES=N` et si les appareils Linux utilisent jusqu’ici `rustdesk-unattended-wayland` ; la capture DRM doit alors être activée après la mise à jour. Le serveur open source ne doit pas être mis à jour pour cette version. Les notes de version ne donnent aucune information sur les périodes de support (état au 7 décembre 2026).

## Sources

1.  [GitHub : RustDesk Release 1.5.4](https://github.com/rustdesk/rustdesk/releases/tag/1.5.4) : notes de version avec la date, les nouvelles fonctionnalités, les modifications et les corrections de bogues.

2.  [GitHub : RustDesk Releases](https://github.com/rustdesk/rustdesk/releases) : liste des versions, entre 1.5.3 et 1.5.4, uniquement une build Nightly.

3.  [GitHub : PR #17235, authentification IPC Unix](https://github.com/rustdesk/rustdesk/pull/17235) : vérification des identifiants des pairs, compatibilité et limitations.

4.  [GitHub : PR #17375, jeton du bot Telegram](https://github.com/rustdesk/rustdesk/pull/17375) : jeton dans les journaux, repli TLS et comportement derrière une interception TLS.

5.  [GitHub : PR #17061, autorisation du clavier Android](https://github.com/rustdesk/rustdesk/pull/17061) : application de l’autorisation et changement de comportement.

6.  [GitHub : PR #17130, Sysinfo sans mot de passe du carnet d’adresses](https://github.com/rustdesk/rustdesk/pull/17130) : suppression du mot de passe de l’envoi.

7.  [GitHub : PR #17107, installateur sans règles de pare-feu](https://github.com/rustdesk/rustdesk/pull/17107) : paramètre `FIREWALLRULES`, appels et comportement lors de la mise à niveau et de la désinstallation.

8.  [GitHub : PR #17089, capture DRM dans tous les paquets Linux](https://github.com/rustdesk/rustdesk/pull/17089) : option `allow-drm-capture`, changement de paquet et vérifications ouvertes.

9.  [GitHub : PR #17256, intervalle de heartbeat](https://github.com/rustdesk/rustdesk/pull/17256) : option `api-idle-heartbeat-interval-seconds`, valeur par défaut et plage.

10.  [GitHub : RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories) : aucun advisory publié (état au 7 décembre 2026).

11.  [GitHub : rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases) : dernière version du serveur 1.1.16 du 20 juillet 2026.

12.  [RustDesk 1.5.3 : connexion avec approbation, destinations de relais vérifiées et IPC Windows renforcé](/blog/rustdesk-1-5-3) : état de la version précédente.
