---
title: "Connecter l’interface d’administration SEPPmail à Active Directory : configurer l’authentification LDAP à partir de la version 15.0.6"
navTitle: "Connexion admin LDAP"
description: "Depuis le firmware 15.0.6, les administrateurs de l’appliance SEPPmail peuvent s’authentifier auprès d’un serveur LDAP externe tel qu’Active Directory, y compris avec le mappage de groupes vers le groupe local admin. Configuration pas à pas sous User > Advanced Settings."
date: "2026-07-29"
kategorie: "SEPPmail"
timeToRead: "7 min de lecture"
themen:
  - seppmail
slug: "connecter-l-interface-d-administration-seppmail-a-active-directory-configurer-l"
translationId: "article-21092a3dad6b84cb"
draft: false
translationOf: seppmail-admin-gui-ldap-authentifizierung
translationSourceHash: 0f5a9a8d3839f66037e2d86b84866d34f2ba21592ab0f247de7bbc435be3b7bf
translationModel: gpt-5.6-terra
translatedAt: 2026-12-07T03:24:58.359Z
translationReview: automatic
aktualisiert: 2026-10-25
url: https://rafaelpfister.ch/fr/blog/connecter-l-interface-d-administration-seppmail-a-active-directory-configurer-l
---

# Connecter l’interface d’administration SEPPmail à Active Directory : configurer l’authentification LDAP à partir de la version 15.0.6

Jusqu’au firmware 15.0.5, l’interface d’administration de SEPPmail Secure E-Mail Gateway ne connaissait que les comptes locaux. Pour travailler proprement, il fallait créer un utilisateur local distinct pour chaque administrateur et l’ajouter au groupe admin. Cela fonctionne, mais présente les inconvénients habituels des comptes locaux : mots de passe propres à chaque appliance, absence de procédure d’offboarding centralisée et impossibilité d’appliquer les stratégies de mots de passe du service d’annuaire. Cela change avec la version corrective 15.0.6. L’interface d’administration peut, si souhaité, authentifier les administrateurs auprès d’un serveur LDAP externe tel qu’Active Directory et mapper les groupes AD vers les groupes locaux de l’appliance.

Les autres changements de la version sont résumés dans l’article [SEPPmail 15.0.6 et 15.0.6.1](/blog/seppmail-releases-15-0-6-und-15-0-6-1). Il est ici uniquement question de la nouvelle authentification externe.

## Ce que permet cette fonction

Selon les Extended Release Notes, la version 15.0.6 ajoute une nouvelle section **External Authentication** sous **User > Advanced Settings**. L’interface d’administration s’authentifie ainsi auprès d’un serveur LDAP externe, et les groupes externes (par exemple les groupes de sécurité AD) sont mappés vers les groupes locaux de l’appliance.

Les utilisateurs authentifiés de manière externe apparaissent localement sur l’appliance et se comportent comme des utilisateurs locaux, à une différence près : leur mot de passe ne peut pas être modifié sur l’appliance, car il est stocké sur le serveur LDAP externe. La gestion des mots de passe est donc entièrement transférée à l’annuaire.

Point important pour bien distinguer les deux fonctions : l’appliance connaissait déjà une authentification externe, mais uniquement pour l’interface web GINA, configurée pour chaque Managed Domain (section External authentication dans la configuration du domaine). La nouveauté de la version 15.0.6 est que l’accès à l’interface d’administration elle-même passe désormais aussi par LDAP.

Je vérifie encore si le HIN Mailgateway a également reçu la connexion LDAP et compléterai ensuite l’article. Les appliances HIN reposant sur le même firmware SEPPmail, je pars de ce principe.

## Prérequis

Trois éléments doivent être disponibles avant la configuration :

- **Firmware 15.0.7 ou plus récent :** La fonctionnalité est arrivée avec la version 15.0.6. Depuis le 2 septembre 2026, la version corrective 15.0.7 est disponible ; elle corrige notamment un contournement de l’obligation MFA (SEC-100) et une injection de commandes dans le traitement de la configuration (CVE-2026-84830). L’appliance devrait disposer au minimum de cette version ; la branche fonctionnelle 15.1 (actuellement le correctif 15.1.0.1 du 29 septembre 2026) contient également la fonctionnalité.
- **Un annuaire compatible LDAP :** Active Directory, OpenLDAP ou équivalent. Si les utilisateurs ne sont présents que dans Entra ID, qui ne parle pas lui-même LDAP, [Microsoft Entra Domain Services](/blog/microsoft-entra-domain-services-ldap-kerberos) fait le lien.
- **Un compte de liaison dans l’annuaire :** Un compte de service dédié, non privilégié et disposant d’un accès en lecture, que l’appliance utilise pour effectuer la recherche LDAP. Pas un administrateur de domaine.
- **Un groupe AD pour les administrateurs de la passerelle :** Par exemple, un groupe de sécurité SEPPmail-Admins, qui sera ensuite mappé vers le groupe local admin. L’appartenance à ce groupe déterminera alors l’accès administratif complet.

TLS est activé par défaut dans les paramètres de connexion et doit le rester ; les identifiants des administrateurs ne doivent pas circuler en clair sur le réseau. L’appliance doit pouvoir joindre le serveur LDAP sur le port configuré (généralement 636 pour LDAPS).

## Configuration sous User > Advanced Settings

La configuration se trouve dans l’interface d’administration sous **User > Advanced Settings**, dans la section **External Authentication**, et comporte quatre blocs.

**1. Connection Settings :** La case à cocher *Authenticate users to external LDAP server (e.g. Active Directory)* active la fonction. Viennent ensuite l’adresse du serveur, le port, l’option *TLS required*, ainsi que le Bind DN et le Bind Password du compte de service.

**2. User Attributes :** Cette section définit comment l’appliance trouve les objets utilisateur : la LDAP Object Class (généralement person dans Active Directory), la Search Base (l’OU ou le conteneur sous lequel se trouvent les comptes administrateurs) et l’attribut e-mail (par défaut : mail).

**3. Group Attributes :** De manière analogue, les informations concernant les objets groupe afin que l’appliance puisse résoudre les appartenances aux groupes.

**4. Mapping Settings :** La partie déterminante. Sous *Remote Group*, le groupe du serveur LDAP est sélectionné ; sous *Local Group*, un ou plusieurs groupes locaux vers lesquels il est mappé. Pour un accès administratif complet, il s’agit du groupe admin ; ses membres ont les mêmes droits que l’utilisateur standard admin. Pour différencier les droits, il est possible de mapper à la place vers des groupes restreints tels que readonly admin ou vers des groupes fonctionnels de l’appliance.

Avant l’enregistrement, il est utile d’utiliser le **Login Test** intégré : avec le nom d’utilisateur et le mot de passe d’un compte de test, il permet de vérifier la connexion, la recherche et l’authentification avant l’activation de la configuration.

## Exemples de configuration

Les valeurs suivantes doivent être adaptées à votre environnement (domaine d’exemple example.com). Les noms des champs correspondent à la section External Authentication de l’appliance.

### Active Directory

| Champ | Valeur |
|---|---|
| Server | dc01.example.com |
| Port | 636 |
| TLS required | activé |
| Bind DN | CN=svc-seppmail,OU=ServiceAccounts,DC=example,DC=com |
| Bind Password | Mot de passe du compte de service |
| User: LDAP Object Class | person |
| User: Search Base | OU=IT,DC=example,DC=com |
| User: E-Mail Attribute | mail |
| Group: LDAP Object Class | group |
| Group: Search Base | OU=Groups,DC=example,DC=com |
| Mapping: Remote Group | SEPPmail-Admins |
| Mapping: Local Group | admin |

Remarques concernant Active Directory : tout contrôleur de domaine accessible convient comme serveur ; dans les environnements comportant plusieurs sites, il est recommandé d’utiliser un DC du même site ou un alias pointant vers plusieurs DC. Le port 636 correspond à LDAPS ; le certificat du DC doit donc pouvoir être validé par l’appliance. La Search Base doit être suffisamment restreinte pour contenir les comptes administrateurs, mais pas l’ensemble de l’annuaire. L’attribut mail doit être renseigné sur les comptes AD.

### OpenLDAP

| Champ | Valeur |
|---|---|
| Server | ldap01.example.com |
| Port | 636 |
| TLS required | activé |
| Bind DN | cn=seppmail,ou=services,dc=example,dc=com |
| Bind Password | Mot de passe du compte de service |
| User: LDAP Object Class | inetOrgPerson |
| User: Search Base | ou=people,dc=example,dc=com |
| User: E-Mail Attribute | mail |
| Group: LDAP Object Class | groupOfNames |
| Group: Search Base | ou=groups,dc=example,dc=com |
| Mapping: Remote Group | seppmail-admins |
| Mapping: Local Group | admin |

Remarques concernant OpenLDAP : dans les configurations typiques, les utilisateurs sont stockés sous forme d’inetOrgPerson dans ou=people. Pour les groupes, groupOfNames est le choix le plus fiable, car l’appartenance y est représentée via l’attribut member avec le DN complet. À l’inverse, les groupes posixGroup ne référencent leurs membres que sous forme de memberUid (nom d’utilisateur au lieu du DN) ; la capacité de l’appliance à les résoudre n’est pas documentée et doit être vérifiée avec le Login Test avant le basculement. Si le serveur ne fonctionne qu’avec STARTTLS sur le port 389, le port correspondant doit être renseigné dans le champ Server ; la connexion ne doit en aucun cas être non chiffrée.

## Consignes d’exploitation

Trois points méritent attention avant que la connexion LDAP ne devienne l’unique moyen d’accéder à l’appliance :

- **Conserver un accès local d’urgence.** Les mots de passe des utilisateurs externes sont stockés sur le serveur LDAP. Si l’annuaire est inaccessible (problème réseau, maintenance AD, ou si la passerelle doit justement résoudre un problème sur ce même réseau), un compte administrateur local avec un mot de passe conservé de manière sécurisée reste nécessaire. L’utilisateur standard admin ne doit donc pas être supprimé, mais maintenu comme accès d’urgence documenté.
- **La MFA reste pertinente.** La version 15.0.6 a également revu la connexion MFA : le second facteur n’est plus ajouté au mot de passe, mais demandé dans un champ séparé. L’authentification externe ne remplace pas le second facteur. Une vulnérabilité permettant, sous certaines conditions, un accès avant l’achèvement de toutes les étapes MFA n’est corrigée qu’à partir de la version 15.0.7.
- **Offboarding via l’annuaire.** C’est le véritable bénéfice de l’intégration : lorsqu’un administrateur quitte l’entreprise, il suffit de désactiver le compte AD ou de le retirer du groupe mappé. La mise à jour auparavant nécessaire des comptes locaux sur chaque appliance n’est plus requise. Les objets utilisateur authentifiés de manière externe, visibles localement, devraient néanmoins être comparés périodiquement avec l’annuaire.

## Conclusion

L’authentification LDAP pour l’interface d’administration comble une lacune de longue date de l’appliance : les accès administrateur peuvent désormais être gérés de manière centralisée dans l’annuaire, plutôt que par appareil. Avec le champ MFA séparé, la version 15.0.6 améliore ainsi nettement la connexion à l’interface d’administration en une seule version. Toute personne qui introduit cette fonction devrait maintenir un mappage de groupes volontairement restrictif et conserver l’accès local d’urgence.

## Historique des modifications

- **25 octobre 2026 :** Version minimale recommandée relevée de 15.0.6.1 à 15.0.7, qui corrige un contournement de l’obligation MFA (SEC-100) et CVE-2026-84830. Ajout : la branche fonctionnelle 15.1 (actuellement 15.1.0.1) contient également la fonctionnalité.

## Sources

1.  [SEPPmail Extended Release Notes 15.0](https://downloads.seppmail.com/extrelnotes/150/ERN15.0.html) : entrée relative à l’authentification de l’interface d’administration, avec description de la fonctionnalité, emplacement de configuration et comportement des utilisateurs authentifiés de manière externe ; correctifs de sécurité de la version 15.0.7 (SEC-100, CVE-2026-84830).

2.  [Documentation SEPPmail – « User > Advanced Settings »](https://docs.seppmail.com/ch/07_mi_15_usr_04_advanced-settings.html) : référence des champs de la section External Authentication (Connection, User Attributes, Group Attributes, Mapping, Login Test).

3.  [Documentation SEPPmail – « Groups »](https://docs.seppmail.com/ch/07_mi_16_groups.html) : groupes prédéfinis de l’appliance ; les membres du groupe admin disposent d’un accès administratif sans restriction.

4.  [Documentation SEPPmail – « Revision History »](https://docs.seppmail.com/ch/20_revision-history.html) : notes de version officielles pour la version 15.0.6, avec l’entrée relative à l’authentification de l’interface d’administration auprès de serveurs LDAP externes, ainsi que pour les versions suivantes 15.0.7, 15.1.0 et 15.1.0.1.

5.  [SEPPmail 15.0.6 et 15.0.6.1 : correctifs de sécurité et nouvelles fonctions d’administration](/blog/seppmail-releases-15-0-6-und-15-0-6-1) : aperçu de toutes les modifications des deux versions.
