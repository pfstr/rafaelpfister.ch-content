---
title: "RustDesk 1.5.3 : connexion avec approbation, destinations de relais vérifiées et IPC Windows renforcé"
navTitle: "RustDesk 1.5.3"
description: "RustDesk 1.5.3 permet des connexions sans mot de passe avec approbation par le correspondant, n’accepte plus les requêtes de relais que pour des adresses proposées et authentifie les pipes IPC sous Windows. Les stratégies serveur ne peuvent plus modifier les paramètres sensibles. Une mise à jour de tous les clients est recommandée."
date: "2026-11-11"
kategorie: "Assistance à distance et support"
timeToRead: "5 min de lecture"
themen:
  - fernwartung
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-3-connexion-avec-approbation-cibles-de-relais-verifiees-et-ipc-windows-renforcee"
translationId: article-557eece28ec889f1
translationOf: rustdesk-1-5-3
translationSourceHash: 514f53bd3d54bedf2f91dd04006d448eed435ae9f456d14aab12ed2aa032295d
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:35:20.741Z
translationReview: automatic
url: https://rafaelpfister.ch/fr/blog/rustdesk-1-5-3-connexion-avec-approbation-cibles-de-relais-verifiees-et-ipc-windows-renforcee
---

# RustDesk 1.5.3 : connexion avec approbation, destinations de relais vérifiées et IPC Windows renforcé

RustDesk a publié la version 1.5.3 du client le 9 novembre 2026, huit jours après la 1.5.1. Aucune version 1.5.2 n’est répertoriée sur la page des versions. Cette version apporte une nouvelle fonction (établissement de connexion avec approbation par le correspondant), une modification de la logique de relais et 22 corrections de bugs. Plusieurs concernent des processus liés à la sécurité : vérification des adresses de relais et des UUID de relais, authentification des Named Pipes sous Windows, clés de configuration verrouillées dans les stratégies serveur et, de nouveau, le transfert de l’installateur sous Windows. Le fabricant ne mentionne ni CVE ni Security Advisory à ce sujet (état au 11 novembre 2026). Cette version s’adresse à tous ceux qui exploitent des clients RustDesk, en particulier sous Windows et avec leur propre serveur. L’état précédent, avec mises à jour signées et Trusted Devices V2, est décrit dans l’article [RustDesk 1.5.1 : mises à jour signées, Trusted Devices V2 et renforcement du transfert de fichiers](/blog/rustdesk-1-5-1).

## Les versions en bref

| Version | Date | Type | Points clés |
|---|---|---|---|
| 1.5.3 | 09.11.2026 | Version client | Request approval, relais uniquement vers des adresses proposées, authentification IPC sous Windows, clés verrouillées dans les stratégies, corrections de l’installateur (F-Secure, Junction), corrections pour macOS, DRM, Wayland, Android et iOS |

Le serveur open source (`rustdesk-server`) n’a pas reçu de nouvelle version ; la dernière reste la 1.1.16 du 20 juillet 2026.

## Nouvelle fonction : Request approval

Avec la PR n°16784, il est possible d’établir une connexion sans mot de passe RustDesk. Le correspondant doit l’accepter dans une boîte de dialogue. Selon la PR, dans ce mode, le client n’envoie aucun mot de passe, quelle qu’en soit la source, y compris depuis le stockage local ou le carnet d’adresses. Un mot de passe explicitement transmis est ignoré. Le choix apparaît dans le sous-menu « Request approval » du menu déroulant de l’ID et dans les menus des cartes de pairs, avec les types de connexion pris en charge par la plateforme et le correspondant (connexion, transfert de fichiers et autres).

Pour les scripts et raccourcis, la PR indique le paramètre de ligne de commande `--request-approval` et le paramètre URI `request-approval=true`. Le mode est conservé lors d’une reconnexion, du déplacement d’une session dans une autre fenêtre et d’autres connexions depuis la barre d’outils distante. Les connexions normales conservent leur comportement habituel en matière de mot de passe.

Selon la PR, les limites suivantes s’appliquent :

- Les méthodes d’authentification disponibles ne sont pas négociées avec le correspondant. Si seule l’authentification par mot de passe est autorisée de son côté ou si des restrictions s’appliquent à l’écran de connexion, elles restent appliquées comme auparavant.
- Si une fenêtre existe déjà pour le même pair et le même type de connexion, RustDesk l’active sans modifier le type d’authentification. Pour une nouvelle connexion avec approbation, fermez d’abord la session existante.
- Avec le multiplexage de tunnel, un tunnel déjà approuvé peut être réutilisé sans nouvelle demande.

La PR ne contient aucune indication sur la compatibilité avec des versions plus anciennes du correspondant.

## Relais uniquement vers des adresses proposées

La PR n°16858 comble une faille dans la négociation de relais. Jusqu’à présent, le côté contrôlé reprenait sans vérification l’adresse de relais et l’UUID d’un message `RequestRelay` transféré et se connectait à l’adresse indiquée. Désormais, le côté contrôlé mémorise les adresses de relais qui lui ont été proposées, ainsi que le relais qu’il choisirait lui-même (32 entrées au maximum, valables dix minutes à partir du dernier message). Il rejette les requêtes utilisant un autre relais avant la résolution de noms. Les deux côtés rejettent également les UUID vides, de plus de 128 octets ou contenant d’autres caractères que des lettres ASCII, des chiffres, `-` et `_`. Selon la PR, cela correspond à la vérification déjà effectuée par hbbs.

Une requête rejetée ne reçoit aucune réponse ; la tentative de relais du contrôleur expire donc au lieu d’afficher un message d’erreur. Un relais supprimé de la configuration n’est plus accepté au plus tard dix minutes après son dernier message.

Une restriction est pertinente pour les exploitants de leur propre serveur : si hbbs s’exécute avec l’option marquée comme obsolète `--mask`, le repli sur un relais après une tentative WebRTC échouée est rejeté lorsque hbbs a réécrit l’adresse de relais pour le LAN. Ce point était encore ouvert lors de la fusion. Vérifiez si votre instance hbbs utilise `--mask` et testez les connexions relais après la mise à jour.

## Autres corrections liées à la sécurité

- **IPC Windows (PR n°16755) :** Selon la PR, d’autres utilisateurs pouvaient jusqu’à présent créer des instances serveur supplémentaires des Named Pipes pour l’IPC principal et de service, et ainsi intercepter des connexions à RustDesk, lire les données IPC ou falsifier des réponses de configuration. Les clients ouvrent désormais les pipes sans ce droit et authentifient le serveur avant l’échange de données. Les pipes de service doivent appartenir à SYSTEM. Selon la PR, un déni de service reste possible si un attaquant occupe le nom de pipe en premier, et les versions plus anciennes avec des règles d’accès plus permissives ne peuvent pas établir de connexion avant la mise à jour.
- **Stratégies (PR n°16696) :** Les stratégies distribuées par le serveur via heartbeat ne peuvent plus modifier les paramètres sensibles. Sont notamment verrouillés `api-server`, `custom-rendezvous-server`, `relay-server`, `key`, `2fa`, `bot`, `enable-trusted-devices`, `trusted-device-expiration-days` et `websocket-port`. Restent configurables, par exemple, `approve-mode`, `verification-method`, `access-mode`, `whitelist`, `id-whitelist` et `allow-auto-update`. Les clés rejetées sont consignées sans leur valeur. L’auteur décrit explicitement cette modification comme un renforcement limité : les réponses de stratégie ne sont toujours pas authentifiées.
- **Installateur Windows (PR n°16889, n°16908, n°16871) :** Le transfert via une Named Pipe introduit avec la version 1.5.1 a de nouveau été supprimé, car, selon la PR, il empêchait l’installation sur les systèmes avec F-Secure DeepGuard et « Stop service » (erreur `0x800700E8`). La protection des fichiers préparés repose désormais sur les DACL restrictives de la version 1.5.1 et sur des répertoires de staging dédiés, dont les handles restent ouverts pendant le transfert. Si `C:\Windows\Temp` est redirigé via une Junction, l’installateur utilise à la place le dossier ProgramData du système, plutôt que d’interrompre l’opération avec une erreur.
- **macOS (PR n°16729, n°16879) :** Le Privacy Mode est désactivé à la fin de la session avant le verrouillage, et le démon de service démarre directement au lieu de passer par `sh`.
- **Liste blanche IP (PR n°16692) :** Les espaces autour des entrées de la liste blanche IP sont ignorés.

Si l’installation sous Windows échoue avec F-Secure, testez la version 1.5.3 sur un appareil concerné avant un déploiement généralisé. Selon la PR n°16889, la confirmation de la correction F-Secure par la personne ayant signalé le problème était encore en attente lors de la fusion. Si vous distribuez jusqu’à présent des valeurs de configuration, telles que des serveurs API, ID ou relais, via des stratégies, vous devrez désormais les définir autrement.

## Corrections de bugs par plateforme

- **Windows :** La désinstallation se poursuit après des erreurs de synchronisation de la configuration, une nouvelle tentative est effectuée pour l’IPC de service avant la fermeture de l’interface graphique, et le marqueur de propriétaire du presse-papiers est écrit en premier.
- **Linux :** L’écran de connexion sous greetd avec Wayland est fourni via DRM, les contenus d’écran inchangés ne sont pas réencodés sous DRM, les erreurs de capture Wayland non mappées s’affichent avec leur message réel au lieu de « x11 expected ».
- **Android :** Plus de plantage avec des contenus du presse-papiers dépassant 1 Mo, les frames sont copiées avant la libération de l’image, l’hébreu et l’indonésien sont correctement associés à partir d’anciens codes de paramètres régionaux.
- **iOS :** L’écran de démarrage suit le Dark Mode du système.
- **Autres :** Le port forwarding garde le handle KCP ouvert et envoie un motif de fermeture, les barres latérales de la fenêtre d’acceptation restent sur le moniteur actuel sous Windows, les périphériques d’entrée audio ne sont recherchés que parmi les périphériques d’entrée, la taille minimale de la fenêtre principale Sciter n’est plus mise à l’échelle deux fois.

## Problèmes connus

- **Protection contre le rollback pour les mises à jour signées (depuis 1.5.1) :** ouverte. Les notes de version de la 1.5.3 ne mentionnent aucun changement à ce sujet.
- **Variante portable sous Windows (depuis 1.5.1) :** Selon la PR n°15914, le renforcement a été déplacé vers une branche séparée. Les notes de version de la 1.5.3 ne mentionnent aucun changement à ce sujet.
- **Trusted Devices V2 (depuis 1.5.1) :** Les limites connues (révocation asynchrone, expiration selon l’horloge système de l’hôte) ne sont pas traitées dans les notes de version de la 1.5.3.
- **Repli de relais avec `--mask` (nouveau) :** ouvert selon la PR n°16858.
- **Nom de pipe occupé à l’avance (nouveau) :** un déni de service reste possible selon la PR n°16755.
- **Demande UAC interrompue (nouveau) :** Selon la PR n°16889, les fichiers préparés restent dans le répertoire protégé et peuvent être supprimés par un administrateur.
- **Réponses de stratégie (nouveau) :** toujours non authentifiées. Pour les déploiements utilisant HTTP plutôt que HTTPS, les options restant autorisées peuvent être manipulées selon la PR n°16696.

## Procédure recommandée

La version cible pour tous les clients est la 1.5.3. Étant donné que, selon la PR n°16755, les versions plus anciennes ne peuvent pas établir de connexion avec les pipes IPC renforcées avant la mise à jour, mettez à jour simultanément sous Windows tous les composants RustDesk d’un appareil. Avant le déploiement, vérifiez si vous distribuez des adresses de serveur ou des clés via des stratégies, si hbbs fonctionne avec `--mask` et si F-Secure est utilisé sur les systèmes cibles. Le serveur API devrait être accessible via HTTPS, comme déjà recommandé pour la version 1.5.1. Le serveur open source ne doit pas être mis à jour pour cette version. Les notes de version ne fournissent aucune indication sur les périodes de support (état au 11 novembre 2026).

## Sources

1.  [GitHub : RustDesk Release 1.5.3](https://github.com/rustdesk/rustdesk/releases/tag/1.5.3) : notes de version avec date, nouvelle fonction, modification et corrections de bugs.

2.  [GitHub : RustDesk Releases](https://github.com/rustdesk/rustdesk/releases) : liste des versions sans publication de la version 1.5.2.

3.  [GitHub : PR n°16784, request approval](https://github.com/rustdesk/rustdesk/pull/16784) : déroulement, paramètres et limites de la connexion avec approbation.

4.  [GitHub : PR n°16858, relais uniquement vers des adresses proposées](https://github.com/rustdesk/rustdesk/pull/16858) : liste d’autorisation des adresses de relais, vérification des UUID et restriction avec `--mask`.

5.  [GitHub : PR n°16755, Windows IPC server auth](https://github.com/rustdesk/rustdesk/pull/16755) : sécurisation des Named Pipes, compatibilité et risque restant.

6.  [GitHub : PR n°16696, clés verrouillées dans les stratégies](https://github.com/rustdesk/rustdesk/pull/16696) : options verrouillées et toujours autorisées, absence d’authentification des réponses.

7.  [GitHub : PR n°16889, suppression du transfert par pipe dans l’installateur](https://github.com/rustdesk/rustdesk/pull/16889) : lien avec F-Secure DeepGuard et comportement en cas de demande UAC interrompue.

8.  [GitHub : PR n°16908, protection du répertoire de l’installateur](https://github.com/rustdesk/rustdesk/pull/16908) : répertoires de staging dédiés avec handles ouverts.

9.  [GitHub : PR n°16871, staging de l’installateur avec Junction](https://github.com/rustdesk/rustdesk/pull/16871) : recours à ProgramData lorsque Windows Temp est redirigé.

10.  [GitHub : RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories) : aucun advisory publié (état au 11 novembre 2026).

11.  [GitHub : rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases) : dernière version serveur 1.1.16 du 20 juillet 2026.

12.  [RustDesk 1.5.1 : mises à jour signées, Trusted Devices V2 et renforcement du transfert de fichiers](/blog/rustdesk-1-5-1) : état de la version précédente.
