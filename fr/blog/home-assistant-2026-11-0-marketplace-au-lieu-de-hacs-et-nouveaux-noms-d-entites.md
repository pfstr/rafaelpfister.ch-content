---
title: "Home Assistant 2026.11.0 : Marketplace au lieu de HACS et nouveaux noms d’entités"
navTitle: "Home Assistant 2026.11.0"
description: "Home Assistant 2026.11.0 intègre HACS sous la forme d’un Marketplace, recombine les noms d’entités à partir de l’appareil et de l’entité, et apporte de nombreux changements non rétrocompatibles. Avant la mise à jour, vérifiez les tableaux de bord, les modèles et la détection de présence via la FRITZ!Box."
date: "2026-11-05"
kategorie: "Home Assistant et IoT"
timeToRead: "6 min de lecture"
themen:
  - smart-home-iot
produkte:
  - "home-assistant"
protokolle:
  - "releases"
slug: "home-assistant-2026-11-0-marketplace-au-lieu-de-hacs-et-nouveaux-noms-d-entites"
translationId: article-6fe587829541b0ff
translationOf: home-assistant-2026-11-0
translationSourceHash: d07c8ff4aef287cb9685483d8e49b9d03dc0e61cb6ccbf0ef655e3243ef8284a
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:19:23.293Z
translationReview: automatic
url: https://rafaelpfister.ch/fr/blog/home-assistant-2026-11-0-marketplace-au-lieu-de-hacs-et-nouveaux-noms-d-entites
---

# Home Assistant 2026.11.0 : Marketplace au lieu de HACS et nouveaux noms d’entités

Home Assistant 2026.11.0 est paru le 4 novembre 2026 et succède à la version 2026.10.4. Cette version intègre l’ancien Home Assistant Community Store (HACS) sous forme de Marketplace directement dans Home Assistant, modifie la construction des noms d’entités et contient une longue liste de changements non rétrocompatibles, notamment des modifications des Device Trackers de FRITZ!Box Tools et de l’authentification via des adresses non locales. Selon le billet de blog de publication, 38 nouvelles intégrations sont ajoutées. Les notes de version ne mentionnent pas de correctif de sécurité avec CVE. Cette version s’adresse à tous les opérateurs de Home Assistant, en particulier aux installations avec des Custom Integrations issues de HACS, comme celles utilisées dans les articles sur la [Midea PortaSplit](/blog/midea-portasplit-home-assistant) et sur [digitalSTROM](/blog/digitalstrom-home-assistant).

## Les versions en bref

| Version | Date | Type | Points clés |
|---|---|---|---|
| 2026.11.0 | 04.11.2026 | Version mensuelle | HACS devient le Marketplace, nouveaux noms d’entités, Device Trackers des scanners réseau toujours associés à un appareil, contrôle d’authentification pour les adresses non locales, plus de dossier `deps`, 38 nouvelles intégrations |

## Marketplace : HACS devient une partie de Home Assistant

Avec la version 2026.11, HACS devient, selon le billet de blog de publication, une partie de Home Assistant et s’appelle désormais Marketplace. Les administrateurs le trouvent sous Paramètres > Marketplace et y installent des intégrations, des cartes de tableau de bord, des thèmes et des modèles ; aucun compte GitHub n’est nécessaire. Après l’installation d’une intégration, le redémarrage n’est plus requis, mais les mises à jour nécessitent toujours un redémarrage.

Home Assistant migre les installations HACS existantes lors du premier démarrage après la mise à jour. Les projets installés restent installés et continuent de recevoir des mises à jour ; les Custom Repositories et les entités de mise à jour sont repris. Selon l’éditeur, aucune intervention n’est nécessaire. L’installateur HACS prend fin avec Home Assistant 2026.11, une installation HACS séparée n’est plus possible avec cette version et l’ancien HACS ne recevra plus de nouvelles versions. Signalez désormais les erreurs dans l’issue tracker de Home Assistant.

Lors de la première ouverture, le Marketplace affiche un avertissement indiquant que les projets communautaires ne sont ni testés, ni vérifiés, ni pris en charge par le projet Home Assistant. Vous devez confirmer cet avertissement avant d’installer ou de mettre à jour. Les projets hors catalogue peuvent être ajoutés via « Add from link » ; une connexion GitHub par Device Sign-in est nécessaire à cet effet et ne lit que des informations publiques.

Pour la Midea PortaSplit, cela concerne la Custom Integration `Midea AC LAN` et la carte `apexcharts-card`, à condition que les deux aient été installées via HACS. Selon les informations sur la migration, elles restent installées et continuent de recevoir des mises à jour. Le risque lié à la chaîne d’approvisionnement des Custom Integrations, décrit dans l’article sur la [sécurisation de la PortaSplit](/blog/midea-portasplit-home-assistant-absichern), demeure avec le Marketplace, comme le montre l’avertissement de risque de l’éditeur. Après la mise à jour, vérifiez sous Paramètres > Marketplace que tous les projets et Custom Repositories auparavant installés via HACS sont présents.

## Nouveaux noms d’entités

À partir de la version 2026.11, les noms d’entités se composent du nom de l’entité et de son contexte, généralement le nom de l’appareil. Les noms attribués manuellement sont migrés selon les mêmes règles, l’ancien nom étant conservé comme alias. Les cartes, badges et lignes sans nom propre affichent désormais le nom de l’appareil suivi du nom de l’entité au lieu du Friendly Name. Selon les notes de version, les ID d’entité, les automatisations et les scripts ne sont pas concernés.

Pour les modèles, l’éditeur recommande les fonctions `entity_name()`, `device_name()` et `area_name()`; l’attribut `friendly_name` devrait être marqué comme obsolète ultérieurement. Après la mise à jour, contrôlez les libellés modifiés dans vos tableaux de bord et adaptez les modèles qui évaluent `friendly_name`.

## FRITZ!Box Tools et Device Tracker

Les trackers des scanners réseau, notamment FRITZ!Box Tools, UniFi Network, NETGEAR et Nmap Tracker, sont désormais toujours associés à un appareil. Les entités de tracker renommées reçoivent le nom de l’appareil au début de leur nom. Les nouveaux trackers de ces intégrations sont toujours créés désactivés ; auparavant, ils étaient actifs lorsqu’une autre intégration connaissait déjà l’adresse MAC de l’appareil. Les trackers existants conservent leur état, activé ou désactivé.

Pour les automatisations de présence via la FRITZ!Box, comme la sortie automatique décrite dans l’[article digitalSTROM](/blog/digitalstrom-home-assistant), cela signifie que les trackers existants continuent de fonctionner. En revanche, vous devez d’abord activer le tracker d’un smartphone nouvellement ajouté avant qu’il fournisse un état dans les automatisations.

Le changelog répertorie également plusieurs correctifs pour FRITZ!Box Tools, notamment concernant la création des interrupteurs WLAN, le filtrage des hôtes FRITZ!Box sans adresse IP dans les Device Trackers, une boucle de rechargement pour les appareils sans données de trafic et un message d’erreur plus compréhensible en cas d’identifiants invalides dans l’assistant de configuration. L’intégration FRITZ!Box Call Monitor signale désormais une erreur de configuration lorsque les autorisations sont manquantes.

## Midea et digitalSTROM

Les améliorations apportées à Midea dans le billet de blog de publication concernent l’intégration officielle `Midea`, qui fait partie de Core depuis Home Assistant 2026.8. La Custom Integration `Midea AC LAN` (domaine `midea_ac_lan`) est distincte. Sont nouveaux : des commandes et un capteur de progression pour les lave-linge et sèche-linge, des capteurs de porte pour les réfrigérateurs, des entités de chauffe-eau, un interrupteur marche/arrêt pour les purificateurs d’air et un interrupteur pour le signal sonore des déshumidificateurs. Pour les climatiseurs, le changelog mentionne un bouton `reset_filter` permettant de marquer le filtre comme nettoyé. L’intégration a atteint le niveau de qualité Platinum. Selon la page de l’intégration, les commandes et les requêtes d’état fonctionnent localement ; le cloud n’est nécessaire que pour le token et la clé des appareils V3.

Le changelog de 2026.11.0 ne contient aucune entrée concernant digitalSTROM. L’intégration décrite dans l’[article digitalSTROM](/blog/digitalstrom-home-assistant) est une Custom Integration ; si elle est intégrée via HACS comme Custom Repository, la migration décrite vers le Marketplace s’applique.

## Autres changements non rétrocompatibles

La liste complète figure dans le billet de blog de publication. Les points suivants sont particulièrement pertinents pour l’exploitation :

- **Auth :** Lors d’un accès via une adresse IP non locale, le schéma, l’hôte et le port du navigateur doivent correspondre à l’adresse vue par Home Assistant ; sinon, l’authentification échoue avec « Invalid client id ». Le contrôle précédent acceptait ces adresses en raison d’une erreur dès qu’elles comportaient un port. Dans ce cas, indiquez votre reverse proxy dans les Trusted Proxies de l’intégration HTTP ou utilisez un nom de domaine.
- **Dépendances Python :** Home Assistant n’installe plus de paquets dans le dossier `deps` du répertoire de configuration. Seules les installations Core hors environnement virtuel sont concernées ; les installations OS, Supervised et en conteneur ne le sont pas. Après la mise à jour, le dossier `deps` peut être supprimé.
- **SMTP :** Une pièce jointe illisible entraîne désormais une erreur ; auparavant, le message était envoyé sans pièce jointe.
- **Telegram :** L’ancienne plateforme `notify` est supprimée. Utilisez les entités Notify du bot Telegram et l’action `notify.send_message`.
- **Z-Wave :** zwave-js-server 3.11.0 ou une version plus récente (schéma 51), l’application Z-Wave JS à partir de 1.9.0 ou Z-Wave JS UI à partir de v11.24.2 sont requis.
- **Uptime Kuma :** Les versions antérieures à 2.0.0 ne sont plus prises en charge.
- **Philips Hue :** L’effet lumineux `"None"` est supprimé ; `"off"` s’applique à la place.
- **Matter et Electra Smart :** `climate.turn_on` reprend le dernier mode actif. Pour un mode précis, utilisez `climate.set_hvac_mode`.
- **Intervalle d’interrogation :** Pour Hayward Omnilogic, Hive, Keenetic NDMS2, Kraken, Plaato et Risco, un intervalle personnalisé est ignoré et l’intervalle par défaut est utilisé. Control4 interroge toujours toutes les 5 secondes ; pour utiliser un autre intervalle, désactivez l’interrogation et appelez `homeassistant.update_entity` depuis une automatisation.

L’intégration Flipr a été supprimée, car l’entreprise qui la développait a été liquidée.

## Nouvelles fonctions

Outre le Marketplace, le billet de blog de publication mentionne notamment l’exclusion d’entités, d’appareils, de zones, d’étages ou de labels individuels d’une cible, le copier-coller de sections de tableau de bord, une carte de date et une carte d’alerte avec éditeur visuel. Le tableau de bord Énergie peut dériver un capteur d’énergie d’un capteur de puissance. Pour le dépannage, un filtre « Triggered by » est disponible dans l’activité, ainsi que des logs en direct par intégration et la suppression de statistiques sur une période donnée. Les sauvegardes et les médias peuvent être enregistrés sur des supports de stockage locaux. Les caméras Matter 1.5 avec WebRTC, ainsi que LoRaWAN (ChirpStack, The Things Network, SenseCAP) et Zigbee Green Power sont désormais pris en charge.

Dans la carte d’alerte, l’option `color` s’appelle désormais `alert_color`; seuls les tableaux de bord que vous avez vous-même créés en YAML doivent être adaptés. La nouvelle intégration Debug console exécute du code Python dans Home Assistant, dispose d’un accès complet et doit donc être activée dans `configuration.yaml`; seuls les administrateurs peuvent l’utiliser.

## Procédure recommandée

La version cible est 2026.11.0. Avant la mise à jour, lisez les changements non rétrocompatibles du billet de blog de publication pour les intégrations que vous utilisez. Après la mise à jour, vérifiez dans le Marketplace que tous les anciens projets HACS ont été repris, contrôlez vos tableaux de bord et modèles en raison des nouveaux noms d’entités et activez, si nécessaire, les nouveaux Device Trackers créés. En cas d’accès via un reverse proxy, testez l’authentification. Au 5 novembre 2026, les avis de sécurité du dépôt GitHub de Home Assistant Core ne contiennent aucune entrée attribuée à la version 2026.11.0 ; le billet de blog de publication ne contient aucune indication sur des problèmes connus.

## Sources

1.  [Home Assistant: 2026.11: A lot in store!](https://www.home-assistant.io/blog/2026/11/04/release-202611/): Billet de blog de publication avec le Marketplace, les noms d’entités, les nouvelles intégrations et les changements non rétrocompatibles.

2.  [Home Assistant: Full changelog for Home Assistant 2026.11](https://www.home-assistant.io/changelogs/core-2026.11): Changelog complet, notamment les entrées concernant FRITZ!Box Tools, FRITZ!Box Call Monitor et Midea.

3.  [GitHub: home-assistant/core Release 2026.11.0](https://github.com/home-assistant/core/releases/tag/2026.11.0): Tag de version publié le 4 novembre 2026.

4.  [Home Assistant: Midea](https://www.home-assistant.io/integrations/midea/): Documentation de l’intégration officielle Midea, introduite dans la version 2026.8, avec contrôle local.

5.  [GitHub: Security Advisories home-assistant/core](https://github.com/home-assistant/core/security): Avis de sécurité publiés, au 5 novembre 2026 sans entrée concernant 2026.11.0.

6.  [Midea PortaSplit in Home Assistant: Einrichtung und Dashboard](/blog/midea-portasplit-home-assistant): Installation de Midea AC LAN et apexcharts-card via HACS.

7.  [Midea PortaSplit in Home Assistant absichern](/blog/midea-portasplit-home-assistant-absichern): Risque lié à la chaîne d’approvisionnement des Custom Integrations.

8.  [digitalSTROM mit Home Assistant verbinden](/blog/digitalstrom-home-assistant): Intégration locale digitalSTROM et présence via la FRITZ!Box.
