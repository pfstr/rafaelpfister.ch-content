---
title: "Home Assistant 2026.11.1 à 2026.12.0 : Home Assistant Link, nouvelle commande des covers et correctifs FRITZ!Box"
navTitle: "Home Assistant 2026.12.0"
description: "Home Assistant 2026.12.0 renomme Home Assistant Cloud en Home Assistant Link, introduit un nouveau dialogue pour les covers, des déclencheurs de boutons étendus et de nombreux changements incompatibles avec les versions précédentes. Les versions correctives 2026.11.1 à 2026.11.3 contiennent des correctifs pour FRITZ!Box Tools, Midea et le Marketplace. Avant la mise à jour, vérifiez les changements concernant les covers, Z-Wave, Matter et les boutons FRITZ!Box."
date: "2026-12-02"
kategorie: "Home Assistant et IoT"
timeToRead: "7 min de lecture"
themen:
  - smart-home-iot
produkte:
  - "home-assistant"
protokolle:
  - "releases"
slug: "home-assistant-2026-11-1-a-2026-12-0-home-assistant-link-nouvelle-commande-des-covers-et"
translationId: article-8132b25b4b6da3f7
translationOf: home-assistant-2026-12-0
url: https://rafaelpfister.ch/fr/blog/home-assistant-2026-11-1-a-2026-12-0-home-assistant-link-nouvelle-commande-des-covers-et
translationSourceHash: 575a14efe083d7d4bcf87c38145f13d5e6da5105d274d9b7bd959ef6082157a9
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:19:14.747Z
translationReview: automatic
---

# Home Assistant 2026.11.1 à 2026.12.0 : Home Assistant Link, nouvelle commande des covers et correctifs FRITZ!Box

Depuis Home Assistant 2026.11.0, les versions correctives 2026.11.1 (9 novembre 2026), 2026.11.2 (16 novembre 2026) et 2026.11.3 (23 novembre 2026) sont parues, ainsi que la version mensuelle 2026.12.0 le 2 décembre 2026. Les versions correctives contiennent des correctifs pour des intégrations, notamment FRITZ!Box Tools, Midea et le Marketplace introduit avec 2026.11, ainsi que plusieurs modifications qui empêchent les identifiants d’apparaître dans les journaux et les données de diagnostic. La version 2026.12.0 renomme Home Assistant Cloud en Home Assistant Link, introduit un nouveau dialogue pour les covers, des déclencheurs de boutons supplémentaires et 15 nouvelles intégrations, et supprime les intégrations Crownstone et Fitbit. Les notes de version ne mentionnent aucun correctif de sécurité avec CVE. La mise à jour s’adresse à tous les opérateurs de Home Assistant ; les personnes qui utilisent des covers, Z-Wave, Matter, ZHA ou les boutons de FRITZ!Box Tools dans des automatisations devraient lire au préalable les changements incompatibles avec les versions précédentes. La version précédente est décrite dans l’article sur [Home Assistant 2026.11.0](/blog/home-assistant-2026-11-0).

## Aperçu des versions

| Version | Date | Type | Points essentiels |
|---|---|---|---|
| 2026.11.1 | 09.11.2026 | Version corrective | Midea ferme les connexions aux appareils lors de l’arrêt, correctifs Marketplace, ID de webhook aléatoire pour les événements ONVIF, validation de l’encodage de la payload MQTT |
| 2026.11.2 | 16.11.2026 | Version corrective | Détection de la version FRITZ!OS et diagnostic des anciens FRITZ!Repeater, midea-local 15.2.0, aioftp 0.28.3 (security), mots de passe et valeurs de configuration absents des journaux et données de diagnostic |
| 2026.11.3 | 23.11.2026 | Version corrective | Cinq correctifs FRITZ!Box Tools, Midea supprime les entités AC non prises en charge, correctifs Marketplace, plus de valeurs d’en-tête de RESTful Command dans le journal |
| 2026.12.0 | 02.12.2026 | Version mensuelle | Home Assistant Link, nouveau dialogue pour les covers, déclencheurs de boutons pour appuis multiples et maintien, tableau de bord Énergie avec flux de batterie, 15 nouvelles intégrations, Crownstone et Fitbit supprimés |

## Versions correctives 2026.11.1 à 2026.11.3

Les trois versions correctives ne contiennent pas de nouvelles fonctions, mais des correctifs et des mises à jour de dépendances pour certaines intégrations. Pour l’exploitation, les modifications concernant les données sensibles sont particulièrement importantes :

- **2026.11.1 :** ONVIF utilise un ID de webhook aléatoire pour les événements, MQTT valide l’encodage de la payload et gère un encodage inconnu lors de la réception.
- **2026.11.2 :** Le mot de passe de Solar-Log et les identifiants de compte d’Alexa Devices sont masqués dans les données de diagnostic, `empty_config_schema` ne journalise plus les valeurs de configuration, et la dépendance aioftp de l’intégration Yi est mise à niveau vers 0.28.3 avec la mention « (security) ». `input_text.set_value` rejette les valeurs qui ne correspondent pas au modèle défini.
- **2026.11.3 :** RESTful Command n’écrit plus les valeurs d’en-tête dans le journal, go2rtc ne rajoute pas les flux contenant des identifiants dans l’URL, et les identifiants de Switcher sont masqués dans les données de diagnostic. Pour l’authentification, Home Assistant accepte de grands en-têtes de réponse lors de la récupération du client IndieAuth-`client_id`.

Les notes de version ne mentionnent aucun numéro CVE ou advisory pour aucun de ces points. Si vous avez partagé des données de diagnostic ou des journaux issus de versions antérieures, vérifiez s’ils contenaient des mots de passe ou des en-têtes API.

Le Marketplace a reçu des correctifs dans 2026.11.1 et 2026.11.3 : les erreurs de connexion liées à la limitation de débit sont journalisées sans traceback, le README est rechargé après l’installation ou la désinstallation, le contenu résolu est conservé lorsque l’installation depuis le catalogue emprunte un autre chemin, et le fichier gzip d’une carte de tableau de bord reçoit les mêmes droits de fichier que la carte elle-même.

## FRITZ!Box Tools

La version 2026.11.2 corrige la détection de la version FRITZ!OS et le diagnostic des anciens FRITZ!Repeater. La version 2026.11.3 contient cinq correctifs supplémentaires : la disponibilité des interrupteurs de profil est affichée correctement, l’intégration appelle moins souvent l’API de la FRITZ!Box, l’option SSL manquante est ajoutée aux anciennes entrées de configuration, aucune Unique ID en double ne survient plus lors de la migration des interrupteurs, et le dialogue de nouvelle authentification renvoie à la documentation sur les identifiants.

Selon le changelog, 2026.12.0 supprime de FRITZ!Box Tools les boutons obsolètes Cleanup et Firmware Update. Selon la documentation de l’intégration, une entité Update affiche l’état du firmware. Avant la mise à jour, vérifiez si des automatisations, scripts ou tableaux de bord utilisent l’un de ces deux boutons. Le changelog mentionne également des capteurs de lien pour les appareils connectés, des notes de version dans l’entité Update, un correctif pour le nettoyage des appareils obsolètes, la conservation des capteurs enregistrés pendant le redémarrage de la FRITZ!Box et une solution de contournement pour les interrogations échouant sur le Wi-Fi invité. FRITZ!Box Call Monitor reçoit un flux Reconfigure permettant de modifier la configuration ultérieurement.

Pour la détection de présence via la FRITZ!Box, telle qu’elle est décrite dans l’[article digitalSTROM](/blog/digitalstrom-home-assistant), les notes de version ne mentionnent aucun autre changement de comportement pour les Device Trackers. Ce qui est indiqué dans l’article précédent sur les trackers nouvellement créés reste valable : ils sont créés désactivés et doivent être activés avant utilisation.

## Midea et digitalSTROM

L’intégration officielle `Midea` ferme les connexions aux appareils à partir de 2026.11.1 lorsque Home Assistant s’arrête, et évite une récupération en double des appareils après vérification de la clé. La version 2026.11.2 met la bibliothèque midea-local à niveau vers 15.2.0 et ajoute des traductions pour les modes des humidificateurs. La version 2026.11.3 met midea-local à jour vers 15.2.1 et supprime, pour les climatiseurs, les entités de fonctions non prises en charge par l’appareil. Après la mise à jour, vérifiez si des tableaux de bord ou automatisations renvoient vers une telle entité désormais supprimée. En 2026.12.0, des entités pour les micro-ondes et un interrupteur Anion pour les déshumidificateurs de type A1 sont ajoutés.

L’intégration personnalisée `Midea AC LAN`, utilisée dans les articles sur le [Midea PortaSplit](/blog/midea-portasplit-home-assistant), est distincte de ces changements. Les correctifs Marketplace sont pertinents pour elle si elle est installée via le Marketplace ; 2026.12.0 lit notamment d’anciennes valeurs `hacs.json` et traite l’absence de version HACS comme non définie.

Ni les versions correctives ni le changelog de 2026.12.0 ne contiennent d’entrée concernant digitalSTROM.

## Home Assistant Link et nouvelles fonctions dans 2026.12.0

Home Assistant Cloud s’appelle Home Assistant Link à partir de 2026.12. Selon le billet de blog de publication, le service reste le même et aucune action n’est nécessaire ; l’intégration continue d’utiliser le domaine `cloud`, la configuration YAML, les automatisations et les scripts continuent de fonctionner. Les sauvegardes Cloud s’appellent désormais sauvegardes hors site. Le changelog mentionne également, pour la connexion à distance via Link, l’option d’exiger des certificats client, et Home Assistant enregistre désormais la dernière utilisation d’un Long-lived Access Token.

Le nouveau dialogue Cover affiche une représentation du cover permettant de définir sa position ; les covers avec tilt obtiennent un commutateur entre position et tilt ainsi que des positions favorites. Le déclencheur « Button pressed » couvre désormais les télécommandes physiques et les interrupteurs muraux avec double, triple et quadruple pression ; les déclencheurs « Button held » et « Button hold ended » ainsi que la condition « Button is being held » sont nouveaux. Selon le billet de blog de publication, ZHA et ISY/IoX les prennent entièrement en charge.

Dans le tableau de bord Énergie, les batteries peuvent signaler séparément les flux du réseau, du solaire, de la maison et de l’injection, la capacité de la batterie peut être reprise depuis un capteur, et le diagramme d’électricité affiche le coût net. Pour le dépannage, un dialogue détaille le démarrage, un point de menu Health est disponible par intégration et, sur la page Stockage, une carte de base de données est proposée pour tous les types d’installation. Le serveur MCP de Home Assistant fournit un ensemble d’outils « Home Assistant », accessible uniquement aux administrateurs et pouvant être limité à la lecture seule. La prochaine génération de commande vocale est disponible en aperçu sous Labs.

## Changements incompatibles avec les versions précédentes dans 2026.12.0

La liste complète compte 38 entrées et figure dans le billet de blog de publication. Pour l’exploitation, les points suivants sont particulièrement pertinents :

- **Covers avec tilt :** Avec BleBox, Lutron Caséta et Qbus, le basculement du tilt ouvre des lamelles qui sont fermées à 100. Pour les fermer à 0, utilisez l’action Close tilt. Avec Overkiz, l’ouverture du tilt d’une pergola bioclimatique Somfy définit la valeur sur 60 ; pour conserver la position précédente, définissez la position de tilt sur 100. Les stores Somfy RTS ne prenant en charge que le tilt perdent Open, Close et Stop.
- **Z-Wave :** Les Device Classes des shutters changent, les déclencheurs de fenêtre ne les détectent plus. Utilisez des déclencheurs Cover. zwave-js-server 3.12.0 ou ultérieur est requis, ainsi que l’application Z-Wave JS à partir de 1.11.0 ou Z-Wave JS UI à partir de v11.26.2.
- **Matter, ZHA et HomeKit Device :** Les appareils dotés de plusieurs sorties reçoivent un Child Device par sortie, les noms affichés changent. Avec Matter, les Device Classes des covers changent également. Vérifiez les regroupements, templates et automatisations.
- **UniFi Network :** Les entités de port et de prise sont attribuées à des Child Devices, ce qui concerne `device_entities()` et `device_id()` dans les templates. Les Entity IDs restent inchangés.
- **Supervisor :** La commande Websocket `supervisor/api` exige des droits d’administrateur. Les requêtes Ingress contiennent l’en-tête `X-Forwarded-Prefix`; `X-Ingress-Path` est obsolète et sera supprimé en 2027.12. Les applications ne doivent évaluer qu’un seul des deux en-têtes, sinon le chemin est appliqué deux fois.
- **Recorder et SQL :** Les noms de base de données dans les URL sont décodés selon URL. Écrivez un `%` littéral sous la forme `%25`.
- **SmartThings :** Les nouvelles configurations ne peuvent plus utiliser l’authentification via Home Assistant Cloud et nécessitent un Personal Access Token avec un plan API actif.
- **System Bridge :** Les actions Power, Open, Keypress et Text exigent des droits d’administrateur ; les erreurs font échouer l’action.
- **AprilAire :** Les adresses MAC sont migrées au premier démarrage. La migration ne peut pas être annulée ; après une rétrogradation, la configuration échoue avec « Invalid MAC address ».
- **Fitbit et Crownstone :** Les deux intégrations sont supprimées. Les utilisateurs de Fitbit configurent Google Health puis suppriment les entrées Fitbit ; aucune migration automatique n’est proposée.
- **Intégrations personnalisées :** Les Data Entry Flows avec de simples chaînes comme type d’étape déclenchent une `TypeError`. Les intégrations concernées doivent utiliser `FlowResultType` ou les helpers de flux.

## Problèmes connus

L’article précédent ne répertoriait aucun Known Issue ouvert. Les notes de version de 2026.11.1 à 2026.12.0 ne mentionnent pas non plus de Known Issues. Les Security Advisories du dépôt GitHub de Home Assistant Core ne contiennent, au 2 décembre 2026, aucune entrée publiée en novembre ou décembre 2026.

## Procédure recommandée

Mettez à jour vers 2026.12.0. Avant la mise à jour, lisez les changements incompatibles avec les versions précédentes dans le billet de blog de publication pour les intégrations que vous utilisez, en particulier concernant les covers, Z-Wave, Matter, ZHA et UniFi. Créez auparavant une sauvegarde, car des migrations telles que celle d’AprilAire ne peuvent pas être annulées. Avec Z-Wave, mettez d’abord à jour zwave-js-server ou l’application Z-Wave JS. Dans les automatisations et tableaux de bord, remplacez les boutons supprimés Cleanup et Firmware Update de FRITZ!Box Tools et contrôlez après la mise à jour les climatiseurs Midea afin de détecter les entités supprimées, ainsi que le Marketplace afin de vérifier que toutes les intégrations personnalisées sont chargées. Si vous souhaitez rester sur 2026.11.x, installez au minimum 2026.11.3, qui contient les correctifs pour FRITZ!Box Tools, Midea et le Marketplace.

## Sources

1.  [Home Assistant: 2026.12: Under cover](https://www.home-assistant.io/blog/2026/12/02/release-202612/): Billet de blog de publication avec Home Assistant Link, dialogue Cover, déclencheurs de boutons, tableau de bord Énergie, intégrations supprimées et changements incompatibles avec les versions précédentes.

2.  [Home Assistant: Full changelog for Home Assistant 2026.12](https://www.home-assistant.io/changelogs/core-2026.12): Changelog complet, incluant notamment les entrées concernant FRITZ!Box Tools, FRITZ!Box Call Monitor, Midea, Marketplace et HTTP.

3.  [GitHub: home-assistant/core Releases](https://github.com/home-assistant/core/releases): Version 2026.12.0 du 2 décembre 2026 et 2026.11.3 du 23 novembre 2026 avec liste complète des modifications.

4.  [GitHub: home-assistant/core Release 2026.11.1](https://github.com/home-assistant/core/releases/tag/2026.11.1): Version corrective du 9 novembre 2026 avec correctifs pour Midea, Marketplace, ONVIF et MQTT.

5.  [GitHub: home-assistant/core Release 2026.11.2](https://github.com/home-assistant/core/releases/tag/2026.11.2): Version corrective du 16 novembre 2026 avec mises à jour de FRITZ!Box, Midea et aioftp ainsi que des identifiants masqués dans les données de diagnostic.

6.  [Home Assistant: AVM FRITZ!Box Tools](https://www.home-assistant.io/integrations/fritz/): Documentation de l’intégration avec entités Button et Update.

7.  [GitHub: Security Advisories home-assistant/core](https://github.com/home-assistant/core/security): Avis de sécurité publiés, état au 2 décembre 2026 sans entrée de novembre ou décembre 2026.

8.  [Home Assistant 2026.11.0: Marketplace statt HACS und neue Entitätsnamen](/blog/home-assistant-2026-11-0): État précédent avec Marketplace et modifications des Device Trackers FRITZ!Box.

9.  [Midea PortaSplit in Home Assistant: Einrichtung und Dashboard](/blog/midea-portasplit-home-assistant): Installation de l’intégration personnalisée Midea AC LAN.

10.  [digitalSTROM mit Home Assistant verbinden](/blog/digitalstrom-home-assistant): Intégration locale digitalSTROM et présence via la FRITZ!Box.
