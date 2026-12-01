---
title: "Ignite 2026 : Microsoft prévoit des mises à jour de sécurité automatiques pour Exchange, SharePoint et Skype for Business sur site"
navTitle: "Ignite : sécuriser l’on-premises"
description: "Lors de la session Ignite BRK215, Microsoft annonce des mises à jour de sécurité automatiques pour les serveurs sur site à partir de décembre 2026, un mode de configuration standard et l’Emergency Mitigation Service 2.0 pour le premier trimestre 2027. Cet article résume la session et indique ce que les administrateurs Exchange peuvent vérifier dès aujourd’hui."
date: "2026-12-01"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "7 min de lecture"
themen:
  - exchange-onprem-hybrid
produkte:
  - "exchange-on-premises"
protokolle:
  - "haertung"
  - "migration"
slug: "ignite-2026-microsoft-prevoit-des-mises-a-jour-de-securite-automatiques-pour-exchange"
translationId: article-d5b203708c04632f
translationOf: ignite-2026-on-prem-absichern
url: https://rafaelpfister.ch/fr/blog/ignite-2026-microsoft-prevoit-des-mises-a-jour-de-securite-automatiques-pour-exchange
translationSourceHash: 8d6c752efe035133b4717f52ba06a4766d4f10fa1baaa8f5e9654134f859ade9
translationModel: gpt-5.6-terra
translatedAt: 2026-12-01T13:22:55.756Z
translationReview: automatic
---

# Ignite 2026 : Microsoft prévoit des mises à jour de sécurité automatiques pour Exchange, SharePoint et Skype for Business sur site

Lors de Microsoft Ignite 2026, Microsoft a présenté, dans la session BRK215 « Your On-prem estate: Act now. Reduce risk. », sa stratégie pour protéger les serveurs sur site d’Exchange, SharePoint et Skype for Business contre les attaques. La session a eu lieu le 19 novembre 2026 et un enregistrement ainsi que les diapositives sont disponibles. Matt Swann (VP et Distinguished Engineer, responsable de la sécurité des applications, de la détection des intrusions et de la réponse aux incidents pour OneDrive et SharePoint) et John Bergin (Director, responsable d’Exchange Server et de Skype for Business Server) y sont intervenus. Pour les administrateurs, trois nouveautés prévues sont importantes : les mises à jour de sécurité automatiques à partir de décembre 2026, un mode de configuration standard et l’Emergency Mitigation Service 2.0, tous deux annoncés pour le premier trimestre 2027.

## Situation initiale : attaques contre des serveurs accessibles et non corrigés

Microsoft cite trois groupes soutenus par des États qui attaquent les infrastructures sur site :

| Groupe | Méthode selon Microsoft |
|---|---|
| Linen Typhoon | Exploite des vulnérabilités dans des serveurs SharePoint accessibles depuis Internet et établit un accès persistant. |
| Violet Typhoon | Analyse les infrastructures web exposées et installe des web shells après une exploitation réussie. |
| Volt Typhoon | Attaque des appareils de périphérie accessibles publiquement, utilise des outils système existants (Living off the Land) et prépare des accès ultérieurs. |

Selon les diapositives, leur objectif commun est une infrastructure privilégiée accessible depuis Internet et recevant tardivement les mises à jour de sécurité. Linen Typhoon et Violet Typhoon sont les groupes que Microsoft a observés en juillet 2025 lors de l’exploitation des vulnérabilités SharePoint (ToolShell).

Microsoft cite comme deuxième facteur l’utilisation de l’IA par les attaquants. Les diapositives renvoient au rapport d’Anthropic sur l’opération GTG-1002, lors de laquelle un groupe soutenu par un État a utilisé l’IA pour la reconnaissance, la recherche de vulnérabilités, l’exploitation et les activités post-compromission, ainsi qu’aux observations de Google sur l’utilisation de l’IA tout au long de la chaîne d’attaque. Durant la session, les intervenants indiquent également que Microsoft reçoit nettement plus de signalements en double dans son programme de bug bounty. Microsoft y voit un indice que de nombreux chercheurs indépendants découvrent les mêmes vulnérabilités avec l’aide de l’IA.

Microsoft qualifie la combinaison de l’accessibilité depuis Internet, de vulnérabilités connues et d’un correctif tardif de risque central. Selon les diapositives, les vulnérabilités sont de plus en plus exploitées dans les heures suivant la publication du correctif, car les attaquants analysent les mises à jour et reconstruisent le défaut corrigé.

## Le délai de correction et la répartition des responsabilités

Microsoft divise le cycle de vie d’une vulnérabilité en quatre phases : découverte, création du correctif, publication, installation. Jusqu’à la publication, le principal risque est que les attaquants découvrent eux-mêmes la vulnérabilité. À partir de la publication, le risque d’exploitation augmente jusqu’à ce que le correctif soit installé sur tous les serveurs.

| Responsabilité | Tâche |
|---|---|
| Microsoft | Analyser la vulnérabilité, créer le correctif, le tester, le publier ; en cas de risque élevé, plus rapidement que dans le cycle habituel |
| Client | Installer le correctif sur tous ses serveurs ; appliquer jusque-là les mesures d’atténuation disponibles |

Lors de la session, les intervenants citent trois lacunes qu’ils constatent le plus souvent dans les environnements clients :

1.  **Versions qui ne sont plus prises en charge** : le support standard et les mises à jour de sécurité ont pris fin. Selon les intervenants, Microsoft rencontre encore parfois Exchange 2007 en production dans des environnements clients. Depuis la SU de novembre, Exchange 2016 et 2019 ne reçoivent plus non plus de mises à jour (voir [Mises à jour de sécurité Exchange de novembre 2026](/blog/exchange-security-updates-november-2026)).
2.  **Mises à jour manquantes** : des vulnérabilités connues restent ouvertes, car les mises à jour ne sont pas installées ou le sont tardivement.
3.  **Accessibilité directe depuis Internet et paramètres faibles** : serveurs sans reverse proxy en amont avec pré-authentification et avec des fonctions de protection désactivées. Les serveurs internes doivent en outre être protégés contre les mouvements latéraux.

## Ce que Microsoft prévoit : Configure, Protect, Patch

Sous le nom « On-Premises Baseline Security Mode », Microsoft regroupe trois domaines de travail. Ils s’appliquent aux versions prises en charge de SharePoint Server, Exchange Server et Skype for Business Server.

| Domaine | Disponible aujourd’hui | Prévu |
|---|---|---|
| Configure | Évaluation de la configuration | Mode de configuration standard avec les paramètres de sécurité recommandés par Microsoft et détection des écarts dans le temps (Configuration Drift) |
| Protect | Mesures d’atténuation provisoires, pour Exchange via l’Emergency Mitigation Service (service EM) | Emergency Mitigation Service 2.0, activé par défaut et doté de possibilités de contrôle étendues |
| Patch | Versions de sécurité plus rapides en cas de risque élevé, si nécessaire en dehors du cycle habituel (Out of Band) | Installation automatique des mises à jour de sécurité lorsque l’installation est retardée |

Les diapositives indiquent les dates suivantes :

| Date | Nouveauté | Produits |
|---|---|---|
| Décembre 2026 | Mises à jour de sécurité automatiques | Installations connectées (« connected ») de SharePoint Server, Exchange Server et Skype for Business Server |
| T1 2027 | Mode de configuration standard | Charges de travail sur site prises en charge |
| T1 2027 | Emergency Mitigation Service 2.0 | Exchange Server et Skype for Business Server ; SharePoint Server à partir de janvier 2027 |

Microsoft indique lui-même sur la diapositive que la disponibilité et l’étendue suivront les informations des équipes produit. Il s’agit de fonctionnalités prévues. Microsoft n’a pas expliqué en détail durant la session ce que « connected » implique techniquement ni comment concilier les mises à jour automatiques avec les fenêtres de maintenance et les processus de changement. Pour les environnements dotés de fenêtres de maintenance fixes, il s’agit de la principale question en suspens. L’article sera complété dès que Microsoft publiera la documentation à ce sujet.

Les intervenants soulignent que Microsoft continue d’investir dans les produits sur site. En parallèle, ils recommandent de migrer les charges de travail vers Microsoft 365 lorsque cela est possible. Ils justifient cela par le fait que Microsoft peut distribuer plus rapidement les mesures d’atténuation dans le cloud et y dispose d’une télémétrie centralisée.

## Ce que vous pouvez vérifier dès aujourd’hui

Microsoft recommande un ordre en quatre étapes : établir un inventaire, migrer ce qui peut l’être, mettre à niveau les serveurs restants vers des versions prises en charge, puis activer les mises à jour et les fonctions de protection.

### Tenir un inventaire

Pour chaque serveur, Microsoft recommande de consigner les informations suivantes : produit et build, niveau de mise à jour installé, fin du support, droit aux mises à jour de sécurité, accessibilité depuis Internet et personne responsable, prochaine mesure avec échéance. Les serveurs accessibles depuis Internet ou dont le support a pris fin sont prioritaires.

Pour Exchange, l’Exchange Health Checker fournit la plupart de ces informations, notamment le build, les mises à jour manquantes, Extended Protection, AMSI et les paramètres TLS :

```powershell
.\HealthChecker.ps1 -Server EX01
.\HealthChecker.ps1 -BuildHtmlServersReport
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-Server EX01` | Vérifie le serveur Exchange indiqué. Sans indication, le script vérifie le serveur local. |
| `-BuildHtmlServersReport` | Crée, à partir des résultats XML des exécutions précédentes, un rapport HTML sur tous les serveurs vérifiés. |

</details>

Pour SharePoint, Microsoft renvoie vers le SharePoint Health Analyzer.

### Vérifier l’Emergency Mitigation Service

Le service EM d’Exchange télécharge depuis Microsoft des mesures d’atténuation pour les vulnérabilités connues et les applique jusqu’à l’installation de la mise à jour de sécurité. Les commandes suivantes dans l’Exchange Management Shell indiquent s’il est actif et quelles mesures d’atténuation ont été appliquées :

```powershell
Get-OrganizationConfig | Format-List MitigationsEnabled
Get-ExchangeServer |
    Format-Table Name, MitigationsEnabled, MitigationsApplied, MitigationsBlocked
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `MitigationsEnabled` (organisation) | Indique si le service EM est activé pour toute l’organisation. |
| `MitigationsEnabled` (serveur) | Indique si le service EM est activé sur le serveur concerné. |
| `MitigationsApplied` | Répertorie les mesures d’atténuation appliquées sur le serveur. |
| `MitigationsBlocked` | Répertorie les mesures d’atténuation bloquées pour le serveur. |

</details>

Le service EM nécessite une connexion sortante vers l’Office Config Service (OCS). Si le serveur fonctionne sans accès à Internet, il ne peut pas récupérer les mesures d’atténuation.

### Réduire l’accessibilité depuis Internet

Microsoft recommande de ne pas rendre OWA et SharePoint directement accessibles depuis Internet, mais de les publier via un reverse proxy pris en charge avec pré-authentification. Pour chaque produit, les diapositives mentionnent les mesures de renforcement suivantes :

| Produit | Mesures |
|---|---|
| Exchange | Extended Protection, Download Domains, configuration TLS |
| SharePoint | Administration avec des droits minimaux, intégration AMSI, TLS et gestion des certificats |
| Skype for Business | Accès basé sur les rôles, TLS et Mutual TLS, gestion des certificats |

### AMSI et Defender Antivirus

Exchange et SharePoint transmettent les requêtes HTTP via AMSI (Antimalware Scan Interface) à la solution antivirus installée. Microsoft recommande de vérifier l’analyse AMSI du corps des requêtes pour les deux produits et de maintenir à jour le moteur et les signatures de Defender Antivirus. Selon Microsoft, les mesures d’atténuation et AMSI font gagner du temps ; ils ne remplacent pas l’installation des mises à jour de sécurité.

### Planifier la migration

Pour les charges de travail pouvant être migrées, Microsoft cite comme première étape le Mail Migration Advisor pour Exchange et une analyse pour SharePoint. Les clients éligibles bénéficient d’une assistance FastTrack pour la planification et la réalisation. Après la migration, les anciens serveurs doivent être mis hors service et les accès associés supprimés.

## Mise en perspective

La principale nouveauté réside dans les mises à jour de sécurité automatiques. Jusqu’à présent, l’installation relevait entièrement de l’exploitant. Si Microsoft installe désormais automatiquement les mises à jour lorsqu’un exploitant attend trop longtemps, le contrôle sur le calendrier change. Cela est pertinent pour les environnements dépendant de produits tiers (passerelles de chiffrement, solutions d’archivage, agents de transport), car les mises à jour ont à plusieurs reprises provoqué des effets secondaires par le passé. Dès que la documentation sera disponible, déterminez donc comment l’installation automatique peut être pilotée ou retardée et ce qui qualifie une installation de « connected ».

Indépendamment de cela, les recommandations de la session qui ne nécessitent aucune nouvelle fonctionnalité restent valables : n’exploiter que des versions prises en charge, installer les mises à jour de sécurité dans les jours qui suivent et ne pas rendre les serveurs directement accessibles depuis Internet.

## Sources

1.  [Microsoft Ignite 2026, session BRK215 : Your On-prem estate: Act now. Reduce risk.](https://ignite.microsoft.com/en-US/sessions/1787856605632001EFai-1791588269349001CPgM) : page de la session avec enregistrement, diapositives et transcription ; source des échéances et recommandations de cet article.

2.  [Microsoft Learn : Exchange Emergency Mitigation Service](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service) : fonctionnement, prérequis et configuration du service EM actuel.

3.  [Microsoft Learn : Configure Windows Extended Protection in Exchange Server](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-extended-protection) : prérequis et configuration d’Extended Protection.

4.  [CSS-Exchange : Exchange Health Checker](https://microsoft.github.io/CSS-Exchange/Diagnostics/HealthChecker/) : documentation et téléchargement du script, y compris tous les paramètres.

5.  [Microsoft Security Blog : Disrupting active exploitation of on-premises SharePoint vulnerabilities](https://www.microsoft.com/en-us/security/blog/2025/07/22/disrupting-active-exploitation-of-on-premises-sharepoint-vulnerabilities/) : analyse de juillet 2025 sur Linen Typhoon et Violet Typhoon.

6.  [Anthropic : Disrupting the first reported AI-orchestrated cyber espionage campaign](https://www.anthropic.com/news/disrupting-AI-espionage) : rapport sur l’opération GTG-1002 auquel les diapositives renvoient.
