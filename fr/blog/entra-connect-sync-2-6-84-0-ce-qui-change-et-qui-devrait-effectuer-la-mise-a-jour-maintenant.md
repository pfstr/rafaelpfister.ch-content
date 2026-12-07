---
slug: "entra-connect-sync-2-6-84-0-ce-qui-change-et-qui-devrait-effectuer-la-mise-a-jour-maintenant"
title: "Entra Connect Sync 2.6.84.0 : ce qui change et qui devrait mettre à jour dès maintenant"
navTitle: "Entra Connect 2.6.84"
description: "Cette version de sécurité apporte la prise en charge des passkeys et des modifications de l’authentification des applications, de PowerShell et de Password Hash Sync. La version précédente a été retirée ; la mise à jour exige donc une décision graduée."
date: "2026-07-17"
kategorie: "Microsoft Entra"
timeToRead: "11 min de lecture"
themen:
  - microsoft-entra
  - active-directory-entra
draft: false
translationOf: "entra-connect-2-6-84-0"
translationId: article-85bd27acb917e406
translationReview: required
translationSourceHash: 4e86004e407daebf40b699b8d68db7ba6deace4a27e31e29e727635342d2dfd0
translatedAt: 2026-12-07T03:28:13.197Z
translationModel: gpt-5.6-terra
url: https://rafaelpfister.ch/fr/blog/entra-connect-sync-2-6-84-0-ce-qui-change-et-qui-devrait-effectuer-la-mise-a-jour-maintenant
---

# Entra Connect Sync 2.6.84.0 : ce qui change et qui devrait mettre à jour dès maintenant

Microsoft a publié Entra Connect Sync 2.6.84.0 le 7 juillet 2026 en tant que version de sécurité et recommande une mise à niveau rapide. Dans le même temps, la version précédente directe 2.6.79.0 a été retirée en raison d’un problème d’installation découvert ultérieurement. La conséquence n’est ni « installer immédiatement partout », ni « attendre et ignorer » : les systèmes concernés et ceux qui sortiront bientôt du support devraient migrer rapidement, tandis que les autres peuvent d’abord tester la mise à jour de manière contrôlée.

## Pourquoi cette version mérite une prudence particulière

La branche 2.6 d’Entra Connect Sync a connu un démarrage difficile. Un bref retour en arrière, car il est pertinent pour la décision de mise à jour :

- **2.6.1.0** (février 2026) corrigeait notamment un problème où la modification de la configuration du connecteur Entra ID dans Synchronization Service Manager supprimait les paramètres de l’Application-Based Authentication, entraînant l’échec de l’assistant et de la rotation des certificats. Une recommandation remarquable s’appliquait donc à toutes les versions 2.5 : ne tout simplement pas utiliser l’interface d’administration du produit.
- **2.6.3.0** (mars 2026) était un correctif urgent pour un problème où la mise à niveau automatique pouvait arrêter inopinément le serveur Entra Connect. La solution provisoire de l’époque : la mise à niveau automatique détecte les fichiers de configuration modifiés manuellement et ignore simplement ces serveurs.
- **2.6.79.0** (juin 2026) a été entièrement retirée après sa publication. Le programme d’installation n’est plus disponible ; selon Microsoft, les personnes ayant installé cette version doivent la désinstaller et installer la version 2.6.84.0. Microsoft ne documente pas précisément quel était le problème.

À ce jour, la version 2.6.84.0 est uniquement disponible au téléchargement via le centre d’administration Microsoft Entra (« Released for download »). Aucun déploiement de mise à niveau automatique n’a encore été annoncé. C’est également un signal : Microsoft ne déploie pas encore cette version à grande échelle sur les installations existantes.

## Nouvelles fonctionnalités

### Authentification résistante au phishing dans l’assistant d’installation (préversion)

L’assistant d’installation prend désormais en charge la connexion avec des passkeys et des clés de sécurité FIDO2 via Windows Web Account Manager (WAM). Contexte : depuis 2024/2025, Microsoft impose progressivement l’authentification multifacteur pour les connexions aux interfaces d’administration Azure et Entra, et de nombreuses organisations ont limité leurs comptes d’administrateur, via Conditional Access, à des méthodes résistantes au phishing (FIDO2, passkeys, authentification basée sur des certificats). Or, ces comptes correctement sécurisés ne pouvaient jusqu’à présent pas se connecter dans l’assistant Entra Connect, car la boîte de dialogue de connexion intégrée ne prenait pas en charge ces méthodes. En pratique, cela conduisait à des contournements peu élégants : par exemple, des « comptes de configuration » dédiés avec des exigences d’authentification plus faibles, uniquement pour permettre à l’assistant de s’exécuter. Cette lacune est désormais comblée, même si ce n’est pour l’instant qu’en préversion.

### Prise en charge du cloud souverain français

La version 2.6.84.0 prend en charge l’environnement de cloud souverain français, notamment Pass-through Authentication, Seamless Single Sign-On, Password Writeback et la supervision par l’agent Health. Dans ce contexte, un problème a été corrigé : le nom du cloud Application Proxy n’était pas correctement résolu dans le France Cloud, et l’inscription PTA échouait avec « EnvironmentName attribute is invalid ».

## Changements de comportement en détail

La partie la plus intéressante de cette version ne réside pas dans les nouvelles fonctionnalités, mais dans les changements de comportement. Plusieurs d’entre eux corrigent des choix de conception qui ont provoqué des surprises en pratique.

### La mise à niveau automatique ne détruit plus les fichiers de configuration personnalisés

C’est le changement avec le plus long historique. Jusqu’à présent, la mise à niveau automatique écrasait entièrement le fichier `miiserver.exe.config` lors de la mise à jour. Les adaptations manuelles étaient perdues. Cela semble être un cas marginal, mais ce ne l’était pas : Microsoft avait lui-même demandé aux administrateurs dans des environnements FIPS de modifier précisément ce fichier afin que Password Hash Synchronization fonctionne avec le mode FIPS activé. Quiconque avait suivi les instructions officielles disposait donc d’un fichier de configuration « modifié ».

Les conséquences sont apparues comme problème connu lors de la mise à niveau vers 2.5.190.0 et 2.6.1.0 : si le programme d’installation détecte un fichier `miiserver.exe.config` modifié, il le laisse intact ; mais la nouvelle liaison d’assembly manque alors, et le service de synchronisation échoue après la mise à niveau avec `System.IO.FileLoadException: Could not load file or assembly 'System.Diagnostics.DiagnosticSource, Version=6.0.0.1'`. La solution documentée : ajouter manuellement une redirection bindingRedirect dans la section `assemblyBinding` de `miiserver.exe.config` (sous `%programfiles%\Microsoft Azure AD Sync\Bin`) :

```xml
<dependentAssembly>
  <assemblyIdentity name="System.Diagnostics.DiagnosticSource" publicKeyToken="cc7b13ffcd2ddd51" culture="neutral" />
  <bindingRedirect oldVersion="0.0.0.0-8.0.0.0" newVersion="8.0.0.0" />
</dependentAssembly>
```

Redémarrez ensuite le service ADSync. Le correctif 2.6.3.0 n’a atténué le problème que pour la mise à niveau automatique : les serveurs concernés étaient simplement ignorés et restaient sur leur ancienne version. Avec la version 2.6.84.0 arrive la véritable solution : le processus de mise à niveau fusionne les personnalisations client avec la nouvelle configuration et valide le résultat avant de l’appliquer. Lors d’une mise à niveau manuelle depuis une version concernée, il reste toutefois conseillé de vérifier au préalable l’état de `miiserver.exe.config` et de sauvegarder le fichier : le mécanisme de fusion est nouveau et n’a donc pas encore fait ses preuves en pratique.

### Application-Based Authentication : fin du repli silencieux et de la migration silencieuse

Pour rappel : depuis la version 2.5.76.0, l’Application-Based Authentication (ABA) est généralement disponible et constitue la norme. Au lieu de l’ancien compte Directory Synchronization Accounts (un compte cloud avec un mot de passe enregistré), le serveur de synchronisation s’authentifie en tant qu’application Entra ID avec un certificat, idéalement protégé par TPM. Il s’agit d’une architecture nettement plus robuste : aucun mot de passe ne peut être divulgué et les informations d’identification sont liées à la machine.

La version 2.6.84.0 corrige deux comportements qui compromettaient ce gain de sécurité :

**Plus de repli silencieux.** Si la configuration ABA échouait dans l’assistant, l’installation revenait jusqu’ici silencieusement au compte hérité. Résultat : l’administrateur pensait disposer d’une connexion basée sur un certificat, alors que le serveur fonctionnait en réalité avec l’ancien compte à mot de passe. Un modèle classique de fail-open. Désormais, l’assistant s’interrompt avec un message d’erreur clair (« Microsoft Entra Connect could not configure application-based authentication for this server. Setup cannot continue. »), afin que la cause réelle soit corrigée au lieu d’être masquée.

**Plus de migration automatique en arrière-plan.** Jusqu’à présent, Entra Connect faisait passer automatiquement les serveurs existants du compte hérité à ABA pendant le fonctionnement de la synchronisation. Bien intentionné du point de vue de la sécurité, mais présentant un risque important du point de vue de l’exploitation : une méthode d’authentification change sans concertation, sans fenêtre de changement, sans que personne ne le sache. Et si quelque chose échoue alors (problèmes TPM, conflits Conditional Access, pare-feu), la synchronisation s’arrête. Désormais, seules les nouvelles installations configurent ABA automatiquement ; les serveurs existants ne changent que lorsqu’un administrateur démarre l’assistant et sélectionne explicitement **Configure application-based authentication to Microsoft Entra ID**. La migration revient ainsi à sa place : dans un changement planifié.

En complément, la gestion du TPM a été améliorée : l’installation teste désormais à l’avance la capacité d’un certificat à signer et traite correctement la vérification de signature TPM. Sur les serveurs dotés d’un micrologiciel TPM défectueux, incapable de générer une signature valide, l’installation revient de manière contrôlée à un certificat logiciel. Cela aussi a un historique : les échecs ABA liés au TPM se sont étendus sur plusieurs versions précédentes (2.5.79.0, 2.5.190.0), notamment en raison d’incompatibilités entre les implémentations TPM et la procédure de signature standard de la bibliothèque MSAL.

### Les cmdlets PowerShell exigent désormais une connexion administrateur explicite

Un changement que les opérateurs de scripts doivent connaître : les cmdlets `Set-ADSyncAADCompanyFeature` et `Set-ADSyncAADPasswordSyncState`, qui modifient la configuration cloud, exigent désormais le paramètre `-AADUsername` pour une authentification administrateur interactive. L’assistant lui-même n’écrit plus les modifications cloud avec des informations d’identification de service enregistrées, mais via une connexion MSAL interactive. L’assistant de désinstallation demande aussi des informations d’identification administrateur pour nettoyer la configuration cloud ; si cette étape est ignorée, seul le nettoyage local est effectué.

Le contexte suit le même fil conducteur que pour ABA : les actions contre le tenant doivent être attribuées à une identité d’administrateur réelle et traçable, plutôt qu’à un compte de service anonyme. Cela correspond à un correctif de bug de la même version : jusqu’à présent, la journalisation d’audit administrateur consignait l’identité du compte de service lors de modifications des règles de synchronisation au lieu de celle de l’administrateur réellement intervenu ; une piste d’audit qui manque son objectif. Les deux éléments réunis permettent enfin un audit exploitable. Conséquence pratique : toute personne qui appelait jusqu’ici ces cmdlets sans surveillance dans des scripts doit repenser ces processus : l’authentification interactive et l’automatisation ne font pas bon ménage.

### Suppression de l’auto-réparation de PHS

Le changement le plus discret, mais conceptuellement le plus intéressant : Password Hash Synchronization ne réactive plus elle-même son indicateur de fonctionnalité cloud en arrière-plan. Si cet indicateur est désactivé, un administrateur doit le réactiver explicitement.

Auparavant, si PHS était désactivé au niveau du tenant, délibérément ou accidentellement, la fonctionnalité s’« auto-réparait » et se réactivait. Pour les environnements ayant volontairement désactivé PHS — par exemple pour des raisons de conformité, parce qu’aucun hash de mot de passe ne doit transiter vers le cloud, ou pendant une phase de migration — il s’agissait d’une fonctionnalité qui passait outre une décision documentée de l’administrateur. Il était difficile de justifier qu’un mécanisme synchronisant des hash de mots de passe se réactive de sa propre initiative.

Il ne faut toutefois pas taire le revers : l’auto-réparation a aussi sauvé des environnements dans lesquels l’indicateur avait été désactivé par une erreur ou un script défaillant sans que personne ne s’en aperçoive. Cette protection disparaît désormais. Toute personne utilisant PHS en production, ne serait-ce que comme solution de repli pour la connexion d’urgence, devrait à l’avenir surveiller activement l’état de PHS, par exemple via Entra Connect Health ou en consultant les valeurs de heartbeat de la synchronisation.

### Composants mis à jour : SQL LocalDB 2022, MSAL, runtime VC++

La modernisation des composants inclus est moins spectaculaire, mais attendue depuis longtemps :

- **SQL Server LocalDB 2019 → 2022.** La base de données interne d’Entra Connect reposait jusqu’ici sur SQL Server 2019 Express LocalDB, une version dont le support standard a pris fin en février 2025. Avec SQL Server 2022, l’installation repose à nouveau sur une version encore prise en charge.
- **MSAL 4.64.1 → 4.83.3.** Microsoft Authentication Library est le composant central pour toute obtention de jetons (ABA, connexion à l’assistant, PowerShell). Le saut d’une vingtaine de versions mineures apporte les correctifs et améliorations accumulés de la bibliothèque.
- **Visual C++ Redistributable 2013 → 2015–2022 (14.42).** Ici, ce qui est remarquable est moins la mise à jour que l’héritage : jusqu’à cette version, Entra Connect dépendait d’un environnement d’exécution dont le support avait expiré en avril 2024. La dépendance à VC++ 2013 est désormais entièrement supprimée.

Cela concorde avec l’indication générale des notes de version selon laquelle « multiple security vulnerabilities in bundled third-party dependencies » ont été corrigées. C’est probablement la raison principale de la qualification de version de sécurité : des composants inclus obsolètes ne sont pas un problème cosmétique pour un produit fonctionnant avec des droits proches de ceux d’un administrateur de domaine, au cœur de l’infrastructure d’identité.

## Les autres correctifs

Pour être complet, voici les correctifs restants :

- **Recherche Metaverse dans Synchronization Service Manager** réparée. Après l’avertissement de ne pas utiliser du tout l’interface dans les versions précédentes, elle semble désormais à nouveau maintenue.
- **Rapport de diagnostic PowerShell (HTML)** s’affiche à nouveau correctement ; pertinent pour toutes les personnes qui utilisent `Invoke-ADSyncDiagnostics` pour les cas de support.
- **Connecteur SQL générique :** la création de profil échouait parce que les paramètres obligatoires n’étaient pas renseignés lors de la configuration. Concerne les environnements qui connectent des annuaires supplémentaires via le connecteur GSQL.
- **China Cloud :** le nom d’instance n’était pas correctement résolu par l’API du point de terminaison de découverte, ce qui pouvait faire échouer la détection de l’instance cloud.
- **Journalisation d’audit administrateur** consigne désormais l’administrateur réel plutôt que le compte de service lors de modifications des règles de synchronisation (voir ci-dessus).

## Délais de support : qui doit tout de même agir maintenant

Depuis mars 2023, Entra Connect Sync 2.x applique une politique de retrait stricte : chaque version sort du support douze mois après la sortie de la version qui lui succède. Les délais actuels :

| Version | Fin du support |
| --- | --- |
| 2.5.3.0 | **31 juillet 2026** |
| 2.5.76.0 | 1er septembre 2026 |
| 2.5.79.0 | 23 octobre 2026 |
| 2.5.190.0 | 2 février 2027 |
| 2.6.1.0 | 10 mars 2027 |
| 2.6.3.0 | 7 juillet 2027 |

Les personnes encore sur la version 2.5.3.0 n’ont donc plus que deux semaines de support. La question n’est pas de savoir s’il faut mettre à jour, mais seulement vers quelle version. Microsoft souligne en outre que les versions sorties du support peuvent cesser de fonctionner « unexpectedly » ; pour les versions 1.x retirées, la synchronisation est désormais effectivement désactivée côté serveur. Les prérequis minimaux restent .NET Framework 4.7.2 et TLS 1.2 ; le programme d’installation est disponible exclusivement dans le centre d’administration Entra (Entra ID → Entra Connect → Get started), et non plus dans le Download Center.

## Recommandation selon la version de départ

Microsoft recommande de mettre à jour « as soon as possible ». Cette même recommandation figurait toutefois mot pour mot pour la version 2.6.79.0, celle qui a ensuite été retirée. L’historique récent des versions — programme d’installation retiré, correctif urgent à cause de serveurs arrêtés, avertissements concernant l’interface sur plusieurs versions — justifie une évaluation sobre plutôt qu’un réflexe.

Mon appréciation pour des environnements typiques :

**Attendre quelques semaines est défendable** si vous utilisez une version encore prise en charge (2.5.190.0 ou ultérieure), qu’aucun des problèmes corrigés ne vous touche de manière urgente et qu’aucune des nouvelles fonctionnalités n’est nécessaire. D’après les notes de version, les vulnérabilités corrigées se trouvent dans des composants tiers inclus ; un serveur Entra Connect devrait de toute façon être suffisamment isolé — aucun accès Internet sauf aux points de terminaison Microsoft, aucune connexion interactive, traitement Tier 0 — pour que ce délai soit acceptable. Si la version reste quelques semaines sans rappel et que Microsoft lance le déploiement de la mise à niveau automatique, ce sera un signal de qualité nettement meilleur que n’importe quelle annonce.

**Vous devriez agir rapidement** si l’un de ces points s’applique :

- **Vous avez installé la version 2.6.79.0.** L’instruction est alors sans ambiguïté : désinstallez-la et installez la version 2.6.84.0, n’attendez pas.
- **Vous utilisez la version 2.5.3.0** (fin du support le 31 juillet 2026) ou une version encore plus ancienne, déjà expirée.
- **L’un des problèmes corrigés vous touche concrètement**, par exemple la configuration ABA sur des serveurs TPM, le connecteur GSQL ou l’exigence d’audit selon laquelle les modifications de règles doivent être attribuées au bon administrateur.

Pour la mise à niveau elle-même, appliquez la procédure habituelle, particulièrement recommandée avec cet historique de versions : exportez au préalable la configuration — l’assistant propose **View or export current configuration** — installez d’abord la mise à jour sur un serveur en mode staging et vérifiez-y les cycles de synchronisation, l’assistant et la rotation des certificats, puis seulement ensuite sur le serveur actif. Si vous disposez d’un fichier `miiserver.exe.config` personnalisé, sauvegardez-le avant la mise à jour et vérifiez ensuite si le nouveau mécanisme de fusion a correctement repris les adaptations. Et si vous exécutez des scripts avec `Set-ADSyncAADCompanyFeature` ou `Set-ADSyncAADPasswordSyncState`, testez-les avant le déploiement en production ; sinon, ils échoueront sur le nouveau paramètre obligatoire.

## Sources

1. [Microsoft Entra Connect: Version release history – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/reference-connect-version-history): Notes de version officielles pour 2.6.84.0, y compris l’avis de retrait de 2.6.79.0, le tableau de retrait du support et le problème connu lié au fichier miiserver.exe.config modifié.
1. [Microsoft Entra Connect: Upgrade from a previous version to the latest – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-upgrade-previous-version): Procédure de mise à niveau, y compris la migration swing via un serveur en mode staging.
1. [Authenticate to Microsoft Entra ID by using application identity – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/authenticate-application-id): Fonctionnement de l’Application-Based Authentication, qui remplace le compte de service hérité.
1. [Microsoft Entra Connect: Phishing-resistant authentication – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-passwordless-authentication): La nouvelle connexion par passkey/FIDO2 dans l’assistant d’installation via Windows Web Account Manager.
1. [Microsoft Entra Connect: Automatic upgrade – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-automatic-upgrade): Mécanisme et prérequis de la mise à niveau automatique, dont le déploiement pour la version 2.6.84.0 est encore en attente.
1. [Auditing administrator events in Microsoft Entra Connect Sync – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/admin-audit-logging): La journalisation d’audit administrateur, dont l’attribution d’identité pour les règles de synchronisation a été corrigée dans cette version.
1. [SQL Server 2019 – Microsoft Lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/sql-server-2019): Dates de support de la base LocalDB précédemment fournie, dont le support standard a pris fin en février 2025.
