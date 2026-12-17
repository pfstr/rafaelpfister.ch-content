---
title: "Zimbra Collaboration 10.1.23 : 20 correctifs de sécurité, Modern UI 5.0.0 avec CSP et nouvel ordre d’installation"
navTitle: "Zimbra Collaboration 10.1.23"
description: "Zimbra Collaboration 10.1.23 du 17 décembre 2026 corrige 20 problèmes de sécurité, dont deux failles RCE authentifiées, une injection de commandes et Java4Shell dans l’OpenJDK fourni. Modern UI 5.0.0 s’installe séparément ; les Zimlets personnalisés doivent être adaptés au préalable et la CSP désactivée pendant la mise à jour."
date: "2026-12-17"
kategorie: "Zimbra"
timeToRead: "8 min de lecture"
themen:
  - zimbra
produkte:
  - "zimbra"
protokolle:
  - "releases"
  - "haertung"
slug: "zimbra-collaboration-10-1-23-20-correctifs-de-securite-modern-ui-5-0-0-avec-csp-et-nouvel-ordre"
translationId: article-c41cdb6af7612824
translationOf: zimbra-releases-10-1-23
url: https://rafaelpfister.ch/fr/blog/zimbra-collaboration-10-1-23-20-correctifs-de-securite-modern-ui-5-0-0-avec-csp-et-nouvel-ordre
translationSourceHash: a467b12f46acfe961aa0cf13a5fbae555a4c895c2eb0f4a8303162c8616976d5
translationModel: gpt-5.6-terra
translatedAt: 2026-12-17T09:38:22.789Z
translationReview: required
---

# Zimbra Collaboration 10.1.23 : 20 correctifs de sécurité, Modern UI 5.0.0 avec CSP et nouvel ordre d’installation

Zimbra a publié le 17 décembre 2026 la version corrective 10.1.23 de Zimbra Collaboration. Les notes de version recensent 20 correctifs de sécurité, dont deux failles d’exécution de code à distance authentifiées, une injection de commandes, une élévation de privilèges via `sudo`, un contournement de l’autorisation lors de la délégation de boîtes aux lettres et de nombreuses failles XSS dans le Classic Web Client. L’OpenJDK fourni passe à la version 17.0.21.1 et corrige ainsi Java4Shell (CVE-2026-114938). S’y ajoutent Modern UI 5.0.0 avec Content Security Policy (CSP), la MFA pour Exchange ActiveSync et une vingtaine de corrections de bugs. Cette version modifie l’installation : les paquets Modern UI sont installés séparément de `zimbra-patch`, et les Zimlets Modern personnalisés doivent être adaptés au préalable. Elle s’adresse à tous les opérateurs de Zimbra 10.1. La version précédente, avec les correctifs NGINX dans le proxy, est décrite dans l’article sur [Zimbra Collaboration 10.1.22](/blog/zimbra-releases-10-1-22).

## Aperçu des versions

| Version | Date | Type | Points principaux |
|---|---|---|---|
| 10.1.23 | 17.12.2026 | Version corrective | 20 correctifs de sécurité (notamment RCE, injection de commandes, XSS, OpenJDK 17.0.21.1 contre CVE-2026-114938), Modern UI 5.0.0 avec CSP, MFA pour ActiveSync, installation séparée des paquets Modern UI |

## Correctifs de sécurité dans la version 10.1.23

Le tableau des correctifs de sécurité des notes de version ne contient qu’une description par entrée, sans identifiant CVE, score CVSS ou classification ; les deux entrées OpenJDK font exception. La page Zimbra Security Advisories ne contenait encore aucune entrée concernant la version 10.1.23 le 17 décembre 2026. Aucun des correctifs n’est indiqué comme exploité dans les notes de version.

Correctifs côté serveur :

- **Exécution de code à distance authentifiée (deux failles) :** dans l’API SOAP d’administration, l’attribut `zimbraMtaMyNetworks` est désormais strictement validé ; lors de la génération de la configuration, l’attribut `zimbraSpamSubjectTag` est correctement échappé. Les deux failles nécessitent une authentification.
- **Injection de commandes dans `zmauditswatch` :** la faille permettait l’exécution de commandes système non autorisées lorsque `zimbra_additional_logging` est activé.
- **Élévation locale de privilèges :** les autorisations `sudo` pour l’outil `zmunbound` sont restreintes.
- **Contournement de l’autorisation lors de la délégation de boîtes aux lettres :** Zimbra a supprimé les anciens gestionnaires SOAP `GrantPermissionRequest` et `RevokePermissionRequest`. Vérifiez si des scripts ou intégrations personnalisés utilisent encore ces requêtes.
- **Envoi via des comptes virtuels externes :** des comptes virtuels externes pouvaient envoyer des messages au moyen de requêtes SOAP modifiées et les déposer dans le dossier « Envoyés » d’utilisateurs internes. Le serveur vérifie désormais que le compte correspond à l’utilisateur connecté et que le compte externe est autorisé à envoyer des messages (ZBUG-5175).

Correctifs dans le Web Client :

- **XSS réfléchie sur la page de connexion** via le paramètre GET `zrememberme`.
- **XSS stockée via des e-mails HTML spécialement conçus** dans le Classic Web App, qui exécutent du code de script lors de leur affichage ; les notes de version qualifient cette faille de critique.
- **Autres failles XSS dans le Classic Web Client :** adresses d’organisateurs spécialement conçues dans le calendrier (lors de la proposition d’une nouvelle heure de réunion), adresses de participants de ressources de calendrier, noms d’affichage d’expéditeurs, le sélecteur Attach Mail, la vue d’impression HTML des conversations (objet) et des dossiers partagés (métadonnées), aperçus de documents (métadonnées du créateur provenant d’archives importées), photos de contacts dans des carnets d’adresses partagés et pièces jointes XML.

Correctifs dans les composants fournis :

- **zimbra-php** est mis à jour vers la version 8.3.37 ; les notes de version mentionnent « multiple security vulnerabilities », mais pas d’identifiants CVE.
- **OpenJDK 17.0.21.1** corrige CVE-2026-114938 (Java4Shell). Oracle évalue la faille, en tant que CNA, à CVSS 3.1 8.1 (Heap-based Buffer Overflow, CWE-122, complexité d’attaque élevée, sans authentification via le réseau). L’évaluation CISA-ADP dans l’entrée CVE indique « Exploitation: none ». L’article [Java4Shell (CVE-2026-114938)](/blog/java4shell-cve-2026-114938) décrit le contexte et les conditions.
- **Truststore OpenJDK :** Zimbra a supprimé les certificats d’autorité de certification concernés du truststore afin de corriger CVE-2026-91403. Oracle évalue cette faille dans le composant JSSE à CVSS 3.1 9.1 (sans authentification via le réseau, impact sur la confidentialité et l’intégrité) ; CISA-ADP l’associe à CWE-327 et indique « Exploitation: none ». Les notes de version ne précisent pas quels certificats d’autorité de certification ont été supprimés.

Aucune des deux entrées CVE ne comporte d’entrée dans le catalogue CISA KEV (situation au 17 décembre 2026).

## Modern UI 5.0.0 et Content Security Policy

Le Modern Web App passe de la version 4.x à Modern UI 5.0.0, qui repose sur Node.js 24 LTS et npm 11 et prend nativement en charge la CSP. La politique est gérée via l’attribut `zimbraReverseProxyModernCSPPolicy`, et le mode via `zimbraReverseProxyModernCSP`. Lors de l’utilisation des Zimlets CloudSuite (Google Drive, Dropbox, Slack), leurs origines doivent être ajoutées à la politique.

Les Zimlets Modern personnalisés créés pour la version 10.1.22 ou antérieure doivent être reconstruits avec Node.js 24, npm 11 et `@zimbra/zimlet-cli` 20.0.0 avant l’installation des paquets Modern UI, puis adaptés à la CSP plus stricte. Selon le guide d’installation, les Zimlets pour le Classic Web App ne sont pas concernés.

Selon le guide d’installation, la CSP est activée par défaut dans les environnements multi-serveurs. Avant la mise à jour, définissez la CSP sur le premier serveur LDAP à `off`, vérifiez la valeur et redémarrez le proxy sur chaque serveur proxy (en tant qu’utilisateur `zimbra`) :

```bash
zmprov -l mcf zimbraReverseProxyModernCSP off
zmprov -l gcf zimbraReverseProxyModernCSP
zmproxyctl restart
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `-l` | `zmprov` écrit ou lit directement dans LDAP au lieu de passer par SOAP |
| `mcf` | modifyConfig : définit un attribut de configuration global |
| `gcf` | getConfig : affiche la valeur actuelle d’un attribut global |
| `off`, `report-only`, `enforce` | CSP désactivée, en journalisation uniquement ou appliquée |

</details>

Ce n’est qu’une fois tous les serveurs mis à jour et tous les Zimlets migrés que vous définissez la valeur sur `report-only` et vérifiez la console du navigateur à la recherche de violations de CSP ; en l’absence de violations, passez à `enforce`. Après chaque modification, `zmproxyctl restart` est nécessaire sur chaque serveur proxy. Les paramètres CSP au niveau du domaine peuvent remplacer le paramètre global.

## Autres nouveautés

- **Authentification :** MFA pour Exchange ActiveSync pour les domaines avec connexion Okta (mot de passe plus TOTP), MFA EAS prise en charge par l’IdP (`custom:idp-ropc`), un commutateur pour les appareils approuvés dans l’Admin Console et OAuth2 natif pour l’application native Zimbra. Pour la MFA EAS, le paquet `zimbra-extension-thirdparty-mfa` est également requis sur tous les serveurs de boîtes aux lettres. L’installation n’active pas la fonction. Un domaine ne doit être défini sur `custom:idp-ropc` que lorsque tous les serveurs de boîtes aux lettres sont en version 10.1.23 et que l’extension est installée. Les notes de version avertissent qu’un écart par rapport à l’ordre indiqué dans l’Admin Guide peut entraîner des échecs de connexion répétés, des blocages dus au Rejection Cache ou des comptes Okta verrouillés.
- **Modern Web App :** 27 langues africaines supplémentaires, un paramètre de mise à l’échelle du calendrier, des icônes Lucide, la recherche par expéditeur et objet, de nouveaux raccourcis clavier, l’autocomplétion via le Zimlet `zimbra-zimlet-autocomplete` ainsi qu’une vérification orthographique fondée sur un dictionnaire, qui peut être imposée avant l’envoi via `zimbraPrefSpellCheckBeforeSend`.

## Corrections de bugs

Parmi les bugs corrigés, les suivants sont particulièrement pertinents pour l’exploitation :

- ZBUG-5493 : NullPointerException lors de l’analyse MIME, entraînant des erreurs lors de la distribution LMTP.
- ZBUG-5676 : `zmrabbitmqctl` pouvait empêcher les redémarrages.
- ZBUG-5664 : les mots de passe longs avec `]]` étaient rejetés à tort.
- ZBUG-5079 : OutOfMemoryError lors de l’export REST ; ZBUG-4969 : les importations échouaient en mode maintenance.
- ZBUG-5723 et ZBUG-5655 : « Send as Attachment » dans ZCO 1952 et formatage de signature endommagé dans Outlook (ZCO, nouveau build 1953).
- ZBUG-5267, ZBUG-4722, ZBUG-2512 : erreurs EWS avec des boîtes aux lettres tierces dans le champ expéditeur, lors de la synchronisation avec Apple Mail et avec plusieurs comptes EWS.
- ZBUG-5440 : les pièces jointes dans Boxer via ActiveSync ne finissaient pas de se charger.
- ZBUG-5487 : la recherche dans le Modern Web App était limitée à 100 résultats.

## Installation du correctif

Le guide d’installation de la version 10.1.23 indique, pour les environnements multi-serveurs, l’ordre LDAP, LDS, MTA, Proxy puis Mailbox. Les correctifs sont cumulatifs, il n’existe pas de retour arrière automatique et il n’est pas possible de revenir à la version précédente après la mise à jour. Créez au préalable une sauvegarde complète et sauvegardez les configurations tierces telles que SAML, car le correctif les écrase.

Sur les serveurs de boîtes aux lettres, le guide distingue deux cas. Sans Zimlets Modern personnalisés, une mise à jour du système (`yum update` ou `apt upgrade`) est possible, qui met également à jour les paquets Modern UI. Avec des Zimlets Modern personnalisés, les paquets sont installés individuellement et les paquets Modern UI seulement après l’adaptation des Zimlets ; sous RHEL, les étapes sont les suivantes selon le guide (en tant que `root`, redémarrage en tant que `zimbra`) :

```bash
yum clean metadata
yum check-update
yum install zimbra-patch
yum install zimbra-modern-ui zimbra-modern-zimlets zimbra-zimlet-document-editor
su - zimbra
zmmailboxdctl restart
```

Sous Ubuntu, `apt-get update` remplace les deux commandes `yum` destinées à mettre à jour les métadonnées, et les paquets sont installés avec `apt-get install`. Pour les autres rôles, le guide indique les paquets `zimbra-ldap-patch`, `zimbra-lds-patch`, `zimbra-mta-patch` et `zimbra-proxy-patch`, avec les redémarrages correspondants. À partir du correctif 10.1.24, prévu selon les notes de version pour février 2027, `zimbra-patch` installera de nouveau les paquets Modern UI.

## Problèmes connus

- **Clé GPG expirée sous Ubuntu (ouvert) :** le guide d’installation de la version 10.1.23 indique toujours que la clé GPG des paquets Zimbra pour Ubuntu a expiré et qu’une nouvelle clé doit être obtenue avant la mise à jour ; le guide contient la commande correspondante.
- **Version NGINX dans les scanners de vulnérabilités (inchangé) :** le paquet `zimbra-nginx` est à la version build 1.24.0-1zimbra8.8b10 dans la version 10.1.23, tandis que la version NGINX dans le nom du paquet reste 1.24.0. Les scanners qui n’évaluent que le numéro de version peuvent donc continuer à signaler les failles NGINX corrigées dans la version 10.1.22. Les notes de version ne précisent pas ce qui a changé par rapport au build 8.8b9.
- Les notes de version de la 10.1.23 ne répertorient pas de problèmes connus distincts.

## État du support des autres branches

Sur la page Zimbra Releases, la fin du General Support pour la version 10.0 est indiquée au 30 juin 2025, et la fin de la Technical Guidance pour la version 9.0 au 30 juin 2025. La page ne mentionne pas de date de fin pour la branche 10.1 (situation au 17 décembre 2026).

## Procédure recommandée

Mettez à jour tous les serveurs Zimbra 10.1 vers la version 10.1.23. Vérifiez auparavant si des Zimlets Modern personnalisés sont utilisés et, le cas échéant, reconstruisez-les avec Node.js 24, npm 11 et `@zimbra/zimlet-cli` 20.0.0. Créez une sauvegarde complète, sauvegardez les configurations SAML et autres configurations tierces, définissez la CSP sur `off` et appliquez le correctif dans l’ordre LDAP, LDS, MTA, Proxy, Mailbox. N’installez les paquets Modern UI qu’après l’adaptation des Zimlets et activez ensuite la CSP avec `report-only` et `enforce`. N’activez la MFA EAS que lorsque tous les serveurs de boîtes aux lettres sont mis à jour et que l’extension est installée. Aucun correctif contenant ces corrections n’est indiqué sur la page Releases pour les versions 10.0 et 9.0 ; les deux branches ont atteint leur fin de support.

## Sources

1.  [Zimbra Wiki: Zimbra Releases/10.1.23](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23): notes de version avec la date, les nouveautés, les correctifs de sécurité, les corrections de bugs et la liste des paquets.

2.  [Zimbra Wiki: Patch Installation 10.1.23](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23/patch_installation): étapes d’installation, ordre, commandes CSP, paquets Modern UI, clé GPG et extension MFA EAS.

3.  [Zimbra Wiki: Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases): aperçu des versions avec l’état actuel des correctifs et la fin du support de 10.0 et 9.0.

4.  [Zimbra Wiki: Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories): aperçu des correctifs de sécurité ; les entrées pour la version 10.1.23 étaient encore absentes le 17 décembre 2026.

5.  [CVE.org: CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938): Java4Shell, Heap-based Buffer Overflow dans OpenJDK, CVSS 3.1 8.1 (Oracle).

6.  [CVE.org: CVE-2026-91403](https://www.cve.org/CVERecord?id=CVE-2026-91403): faille dans le composant JSSE de Java SE, CVSS 3.1 9.1 (Oracle).

7.  [Zimbra Collaboration 10.1.22 : correctifs pour cinq vulnérabilités NGINX dans le proxy](/blog/zimbra-releases-10-1-22): article sur la version précédente avec les correctifs NGINX et les points en suspens.

8.  [Java4Shell (CVE-2026-114938)](/blog/java4shell-cve-2026-114938): contexte de la faille OpenJDK, configurations affectées et solution de contournement.
