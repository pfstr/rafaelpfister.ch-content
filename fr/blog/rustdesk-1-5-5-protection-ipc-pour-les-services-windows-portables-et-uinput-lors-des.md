---
title: "RustDesk 1.5.5 : protection IPC pour les services Windows portables et uinput lors des changements de session"
navTitle: "RustDesk 1.5.5"
description: "Sous Windows, RustDesk 1.5.5 authentifie le service IPC de la variante portable et, sous Linux, révoque les connexions uinput lors des changements de session logind. La version ajoute des options pour les Custom Clients et corrige des problèmes de presse-papiers, de refus de connexion et de commande au clavier. Mettez les clients à jour vers la version 1.5.5 et tenez compte des limitations connues."
date: "2026-12-09"
kategorie: "Assistance à distance et support"
timeToRead: "6 min de lecture"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-5-protection-ipc-pour-les-services-windows-portables-et-uinput-lors-des"
translationId: article-ba8e0c85975108cf
translationOf: rustdesk-1-5-5
url: https://rafaelpfister.ch/fr/blog/rustdesk-1-5-5-protection-ipc-pour-les-services-windows-portables-et-uinput-lors-des
translationSourceHash: 7c2c8f91d6db3efa1f65730015b8f97fe0616972d5f2c092a2bca9c2bac4bb73
translationModel: gpt-5.6-terra
translatedAt: 2026-12-10T03:23:10.314Z
translationReview: automatic
---

# RustDesk 1.5.5 : protection IPC pour les services Windows portables et uinput lors des changements de session

RustDesk a publié la version 1.5.5 le 8 décembre 2026. Le client authentifie le service IPC de la variante Windows portable avant la transmission du jeton et, sous Linux, déconnecte les connexions uinput lors d’un changement de session logind active. S’y ajoutent des possibilités de contrôle pour les Custom Clients ainsi que des correctifs concernant le presse-papiers, les connexions refusées et la commande au clavier. Cette version s’adresse aux opérateurs de clients RustDesk gérés et aux utilisateurs de la variante Windows portable. L’état précédent est décrit dans l’article [RustDesk 1.5.4 : IPC Unix avec vérification du pair, 2FA Telegram sans repli TLS et installateur sans règles de pare-feu](/blog/rustdesk-1-5-4).

## Vue d’ensemble des versions

| Version | Date | Type | Points clés |
|---|---|---|---|
| 1.5.5 | 08.12.2026 | Version client | Authentification du service IPC de la variante Windows portable, révocation d’uinput lors des changements de session logind, options Custom Client, correctifs du presse-papiers et des connexions |

Le serveur open source `rustdesk-server` n’a pas reçu de nouvelle version pour cette version client. Sa liste des versions indique toujours la version 1.1.16 du 20 juillet 2026 comme version actuelle.

## La variante Windows portable vérifie l’IPC avant la transmission du jeton

Dans la variante Windows portable, le processus principal RustDesk possède l’écouteur IPC, tandis qu’un assistant LocalSystem se reconnecte. Selon la PR #17455, le processus principal pouvait démarrer l’assistant après l’échec de création de l’écouteur. L’assistant transmettait alors son jeton à usage unique avant d’avoir vérifié le propriétaire du pipe connecté.

La version 1.5.5 attend la création de l’écouteur avant les deux chemins d’élévation. L’assistant vérifie le processus lancé à partir de son heure de création et du chemin natif du fichier exécutable. Il vérifie ensuite le PID et la session du serveur de pipe, puis effectue le handshake de jeton sur la même connexion. Les workers d’écran et de curseur ne reçoivent la mémoire partagée qu’après un handshake réussi. RustDesk refuse les connexions provenant d’un lanceur ou d’un fichier exécutable inattendu.

Pour les opérateurs de clients portables, la vérification du chemin est pertinente : la PR décrit une identité de chemin, mais pas d’attestation distincte des octets mappés dans les processus. Pour Logon, le compte doit disposer de l’autorisation `WRITE_DAC` pour le répertoire du fichier exécutable, sans quoi l’assistant ne démarre pas. Dans la sortie Sciter empaquetée, ce répertoire se trouve sous `%LOCALAPPDATA%` de l’utilisateur lançant l’application.

## Linux : révoquer uinput lors d’un changement de session active

Après avoir perdu le seat, le service Linux peut conserver une connexion uinput vers une session de bureau. La PR #17483 s’abonne donc aux changements de la session `seat0` active de logind et révoque les connexions de clavier, de souris et de contrôle dès que la surveillance signale un changement. Le serveur Wayland géré peut alors redémarrer pour la session active et ouvrir de nouveaux canaux d’entrée.

Ce redémarrage déconnecte les viewers actifs et les sessions de terminal. Un redémarrage de logind ou de System D-Bus suspend uinput jusqu’à ce que la surveillance soit à nouveau disponible ; le Wayland-`--server` géré redémarre ensuite une fois. Pour les serveurs Root-Greeter sans DRM ou avec `RUSTDESK_FORCED_DISPLAY_SERVER=x11`, la vérification du seat reste applicable. Si un changement de session intervient entre la mise à jour du service et son démarrage, le démarrage attend le cycle de service suivant.

## Fonctions de contrôle des connexions et Custom Clients

Avec l’option locale `allow-close-other-connections-on-remote-desktop-window-close` et la valeur `Y`, RustDesk peut fermer les autres connexions vers le même pair lors de la fermeture du dernier onglet ou de la dernière fenêtre de bureau à distance. Cela concerne le transfert de fichiers, les tunnels TCP, RDP, la caméra et le terminal. L’option est désactivée par défaut. Plusieurs vues de bureau du même pair restent ouvertes tant que l’une d’elles l’est encore.

L’association s’effectue au sein d’un processus contrôleur via l’ID du pair. Un ID de pair et une adresse IP de la même machine sont considérés comme des cibles différentes. Une connexion en cours d’établissement peut manquer l’ordre de fermeture si le canal de commandes Rust et le flux d’événements Flutter ne sont pas encore initialisés.

Les Custom Clients reçoivent trois nouvelles options pour les actions de connexion sortante sur l’appareil de contrôle :

- `hide-view-camera-menu` masque « View camera ».
- `hide-terminal-menu` masque « Terminal » et « Terminal (Run as administrator) ».
- `hide-tcp-tunneling-menu` masque « TCP tunneling and RDP ».

Les options agissent sur les cartes de pair, les menus d’ID distant, les sous-menus d’approbation des demandes et la barre d’outils de session, dans la mesure où la plateforme concernée propose l’action. Une valeur manquante ou `N` conserve les menus habituels. Les démarrages en ligne de commande, les liens `rustdesk://`, la création de sessions et les autorisations sur l’appareil contrôlé ne sont pas modifiés.

## Autres correctifs

- **Presse-papiers macOS :** RustDesk annule la vérification du propriétaire de l’URL de fichier introduite dans la version 1.5.4, après que des utilisateurs ont signalé des plantages lors de l’accès au presse-papiers. Le code revient ainsi à l’état de la version 1.5.3. Un fichier copié depuis le pair doit être recollé sur le Mac dans les 30 secondes.
- **Presse-papiers Windows :** En mode File-only, RustDesk refuse les demandes de formats non valides ou non autorisés. Les transferts de fichiers via le presse-papiers sont conservés.
- **Connexions refusées :** Après un refus manuel, l’hôte attend jusqu’à une seconde que l’autre extrémité ferme la connexion. L’autre extrémité a ainsi le temps de recevoir le motif de fermeture. En cas de relay bloqué, la livraison n’est donc pas garantie.
- **Commande au clavier :** Avec la touche Tabulation, le focus peut à nouveau passer aux boutons de dialogue dans l’enregistreur de raccourcis. Les combinaisons Tab modifiées restent disponibles pour l’enregistrement.
- **Noms de session :** La liste déroulante de l’onglet CM affiche les noms de session.

Les notes de version ne mentionnent aucun numéro CVE ni aucune valeur CVSS. La page des Security Advisories du projet ne signale aucune advisory publiée au 9 décembre 2026.

## Problèmes connus

- **Protection contre le rollback pour les mises à jour signées :** ouverte. Les sources relatives à la version 1.5.5 ne mentionnent aucun changement.
- **Variante Windows portable :** Un nouveau démarrage peut échouer si un assistant est bloqué. Selon la PR #17455, l’écouteur se rétablit dans les 15 secondes. Pour Logon, `WRITE_DAC` est requis dans le répertoire du fichier exécutable.
- **Trusted Devices V2 :** Les limites connues concernant la révocation asynchrone et l’expiration selon l’horloge système de l’hôte ne sont pas traitées dans les sources relatives à la version 1.5.5.
- **Repli relay avec `--mask`, nom de pipe préalablement occupé et réponses de stratégie non authentifiées :** les sources relatives à la version 1.5.5 ne mentionnent aucun changement à ce sujet.
- **Prise de contrôle de l’écouteur IPC Unix, gestes Android et capture DRM :** les sources relatives à la version 1.5.5 ne mentionnent aucun changement à ce sujet.
- **Presse-papiers de fichiers macOS :** Les fichiers provenant du pair doivent être collés dans les 30 secondes. Cette limitation est de nouveau présente, car le correctif de la version 1.5.4 a été annulé en raison de plantages.
- **Linux-uinput :** Lors d’un redémarrage de logind ou de System D-Bus, RustDesk suspend uinput jusqu’au rétablissement de la surveillance et redémarre le Wayland-`--server` géré. Les viewers actifs et les terminaux ouverts sont alors déconnectés.
- **Fermeture d’autres connexions :** Une connexion en cours d’établissement peut manquer l’ordre de fermeture si les canaux nécessaires ne sont pas encore initialisés.

## Procédure recommandée

Mettez les clients à jour vers la version 1.5.5. Pour les installations Windows portables, vérifiez l’autorisation `WRITE_DAC` pour le répertoire du fichier exécutable si RustDesk est utilisé lors du Logon. Prévoyez des interruptions de session lors des redémarrages de logind ou de System D-Bus sur les appareils Linux équipés d’un serveur Wayland géré. N’activez la nouvelle option de fermeture des autres connexions qu’après un test, si les transferts de fichiers, les sessions de terminal ou les tunnels doivent également être arrêtés lors de la fermeture de la dernière fenêtre de bureau à distance. Les notes de version ne mentionnent aucune commande de mise à jour ni aucun délai de support (état au 9 décembre 2026).

## Sources

1.  [GitHub : RustDesk Release 1.5.5](https://github.com/rustdesk/rustdesk/releases/tag/1.5.5) : notes de version avec date, fonctions et correctifs.

2.  [GitHub : RustDesk Releases](https://github.com/rustdesk/rustdesk/releases) : liste des versions avec 1.5.5 et 1.5.4.

3.  [GitHub : PR #17455, IPC du service portable](https://github.com/rustdesk/rustdesk/pull/17455) : authentification du service IPC, handshake de jeton et limites connues.

4.  [GitHub : PR #17483, uinput lors des changements de session logind](https://github.com/rustdesk/rustdesk/pull/17483) : révocation des connexions uinput, redémarrage Wayland et limitations.

5.  [GitHub : PR #17447, fermer d’autres connexions](https://github.com/rustdesk/rustdesk/pull/17447) : option, comportement et limitation de timing connue.

6.  [GitHub : PR #17442, masquer les menus dans les Custom Clients](https://github.com/rustdesk/rustdesk/pull/17442) : options et champ d’application pour la caméra, le terminal et le tunneling TCP.

7.  [GitHub : PR #17476, presse-papiers de fichiers macOS](https://github.com/rustdesk/rustdesk/pull/17476) : annulation de la vérification du propriétaire, rapports de plantage et limitation de 30 secondes.

8.  [GitHub : PR #17463, mode File-only sous Windows](https://github.com/rustdesk/rustdesk/pull/17463) : refus des formats de presse-papiers non autorisés.

9.  [GitHub : PR #17445, connexions refusées](https://github.com/rustdesk/rustdesk/pull/17445) : délai d’attente pour la transmission du motif de fermeture.

10.  [GitHub : PR #17421, Tab dans l’enregistreur de raccourcis](https://github.com/rustdesk/rustdesk/pull/17421) : focus clavier et enregistrement des raccourcis.

11.  [GitHub : RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories) : aucune advisory publiée au 9 décembre 2026.

12.  [GitHub : rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases) : toujours la version 1.1.16 du 20 juillet 2026.

13.  [RustDesk 1.5.4 : IPC Unix avec vérification du pair, 2FA Telegram sans repli TLS et installateur sans règles de pare-feu](/blog/rustdesk-1-5-4) : état de la version précédente.
