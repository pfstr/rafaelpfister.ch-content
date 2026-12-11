---
title: "Exchange Server SE CU1 de décembre 2026 : nouvelle clé de produit et mise à jour de sécurité requises"
navTitle: "Exchange SE CU1"
description: "Exchange Server SE CU1 et la mise à jour de sécurité KB5133456 sont parus le 10 décembre 2026. CU1 introduit notamment une nouvelle clé de produit ; le SU doit ensuite être installé afin de corriger 13 vulnérabilités répertoriées dans le Security Update Guide."
date: "2026-12-10"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "8 min de lecture"
themen:
  - exchange-updates
  - exchange-onprem-hybrid
  - sicherheitsluecken
produkte:
  - "exchange-updates"
protokolle:
  - "releases"
  - "powershell"
  - "haertung"
slug: "exchange-server-se-cu1-de-decembre-2026-nouvelle-cle-de-produit-et-mise-a-jour-de-securite"
translationId: article-08b353519fc8cb25
translationOf: exchange-se-cu1-dezember-2026
url: https://rafaelpfister.ch/fr/blog/exchange-server-se-cu1-de-decembre-2026-nouvelle-cle-de-produit-et-mise-a-jour-de-securite
translationSourceHash: 2849aa1bae1a84493018d14e2b46df96b8195ac5bcb90fedee01e7b2101c9d5b
translationModel: gpt-5.6-terra
translatedAt: 2026-12-11T03:20:14.112Z
translationReview: automatic
---

# Exchange Server SE CU1 de décembre 2026 : nouvelle clé de produit et mise à jour de sécurité requises

Microsoft a publié le 10 décembre 2026 la mise à jour cumulative 1 (CU1) pour Exchange Server SE ainsi que la mise à jour de sécurité KB5133456. Le Security Update Guide répertorie 13 vulnérabilités corrigées dans cette version ; aucune n'était connue publiquement à l'avance ni activement exploitée. Particularité de cette publication : CU1 seule ne protège pas contre ces vulnérabilités ; après la mise à niveau vers CU1, la mise à jour de sécurité est également requise.

## Versions d’Exchange pour lesquelles la mise à jour est disponible

Le 10 décembre 2026, les builds suivants sont disponibles pour Exchange Server SE :

- **Exchange Server SE, Exchange Server SE CU1 Dec26SU** : KB5133456, build 15.02.2956.6 (15.02.2956.006).
- **Exchange Server SE, Exchange Server SE CU1** : KB5086984, build 15.02.2956.4 (15.02.2956.004).

Vous pouvez comparer votre version avec la vue d’ensemble des [numéros de build d’Exchange](/tools/exchange-builds).

Exchange Server 2016 et Exchange Server 2019 ne reçoivent plus de mises à jour, le programme ESU Period 2 est terminé. Microsoft considère ces deux versions comme durablement vulnérables et recommande Exchange Server SE pour les installations sur site.

## Aperçu des vulnérabilités

| CVE | Type | CVSS |
| --- | --- | --- |
| CVE-2026-118155 | Élévation de privilèges | 8.8 |
| CVE-2026-118158 | Exécution de code à distance | 9.8 |
| CVE-2026-132569 | Exécution de code à distance | 8.1 |
| CVE-2026-132570 | Élévation de privilèges | 6.5 |
| CVE-2026-132571 | Divulgation d’informations | 5.9 |
| CVE-2026-132572 | Exécution de code à distance | 8.1 |
| CVE-2026-132573 | Usurpation | 9.3 |
| CVE-2026-132575 | Exécution de code à distance | 9.8 |
| CVE-2026-132576 | Élévation de privilèges | 6.5 |
| CVE-2026-132577 | Déni de service | 7.5 |
| CVE-2026-132578 | Usurpation | 7.4 |
| CVE-2026-139917 | Élévation de privilèges | 7.4 |
| CVE-2026-139921 | Élévation de privilèges | 5.4 |

[CVE-2026-118158](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) et [CVE-2026-132575](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) sont des vulnérabilités critiques d’exécution de code à distance avec un CVSS de 9.8. Microsoft indique pour les deux une erreur use-after-free (CWE-416), par laquelle un attaquant non authentifié peut exécuter du code sur le réseau.

Pour [CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569), Microsoft estime que l’exploitation est plus probable dans la version actuelle du logiciel. La vulnérabilité a un CVSS de 8.1 et repose sur un dépassement de tampon basé sur le tas (CWE-122). Selon la FAQ, un attaquant non authentifié peut envoyer une pièce jointe préparée à un serveur concerné et exécuter du code sur le serveur sans interaction de l’utilisateur.

[CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) est une vulnérabilité d’élévation de privilèges avec un CVSS de 8.8. Microsoft décrit une autorisation incorrecte (CWE-863), par laquelle un attaquant authentifié peut augmenter ses privilèges sur le réseau. Pour les 13 CVE, Microsoft ne signale ni divulgation publique ni exploitation active.

## Installer CU1 et la mise à jour de sécurité dans le bon ordre

CU1 apporte des correctifs pour des problèmes non liés à la sécurité ainsi que de nouvelles fonctionnalités. Microsoft mentionne notamment des correctifs pour des résultats de recherche eDiscovery erronés, le déchiffrement des messages IRM après l’activation de UseMSIPC, la configuration des certificats POP et IMAP après une mise à niveau, ainsi qu’un problème de réplication Active Directory lors d’Exchange SE PrepareSchema sur un maître de schéma Windows Server 2025.

Avec CU1, les prérequis et les licences changent également. CU1 nécessite .NET Framework, Visual C++ 14 Redistributable et IIS URL Rewrite ; UCMA ainsi que les redistribuables Visual C++ 2012 et 2013 ne sont plus nécessaires. Lors de la mise à niveau d’Exchange Server 2019 ou d’Exchange SE RTM vers CU1, une nouvelle clé de produit Exchange SE est en principe requise. Microsoft indique une exception pour les serveurs utilisés uniquement pour l’administration hybride. Lors d’une nouvelle installation destinée à l’administration hybride, il est possible de choisir le mode d’évaluation de 180 jours pendant l’installation, puis d’exécuter le Hybrid Configuration Wizard.

Le Security Update Guide répond explicitement à la question de la protection : CU1 sans le SU de décembre ne protège pas contre les vulnérabilités mentionnées. Installez donc KB5133456 après KB5086984. Le SU corrige en outre un problème d’informations de disponibilité erronées de Microsoft Graph dans un environnement hybride Exchange SE.

CU1 prend en charge TLS 1.3 pour SMTP. Le SMTP entrant est activé par défaut ; une configuration supplémentaire est nécessaire pour le SMTP sortant et Edge Transport. Les certificats ECC sont activés par défaut à partir de CU1. Pour Federation Trust, le certificat Exchange OAuth et l’authentification basée sur les revendications AD FS lorsqu’elle est configurée, Microsoft indique que des certificats RSA restent requis.

## Problèmes connus

Les articles KB relatifs à CU1 et au SU ne contiennent, à la date du 10 décembre 2026, aucune section consacrée aux problèmes connus. L’annonce de l’équipe Exchange du 8 décembre traite uniquement du SU pour Exchange SE RTM ; à cette date, aucune annonce principale distincte pour CU1 et KB5133456 n’était documentée.

La vulnérabilité OWA ouverte CVE-2026-145693 n’est pas affectée par le nouveau SU. Le correctif permanent devrait paraître dans une future mise à jour Exchange SE. La mitigation M2.1.0 reste donc requise, comme décrit dans l’[article sur les mises à jour de sécurité de décembre](/blog/exchange-security-updates-dezember-2026). Les serveurs disposant de la mitigation pour CVE-2026-42897 sont déjà mitigés contre CVE-2026-145693. La protection ne s’applique pas aux accès OWA avec Internet Explorer ou Microsoft Edge en mode Internet Explorer. M2.1.0 doit apparaître sous `MitigationsApplied` et ne doit pas figurer sous `MitigationsBlocked`.

## Installation et suivi

Avant et après l’installation, vérifiez avec le [Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker) le niveau de mise à jour et les autres étapes requises. Microsoft recommande de redémarrer le serveur avant d’installer une mise à jour. Installez CU1 si le serveur n’est pas encore à ce niveau, puis KB5133456. Redémarrez le serveur une fois l’installation terminée et vérifiez que tous les services Exchange sont démarrés. Selon Microsoft, des services désactivés indiquent une installation interrompue. En cas d’erreurs pendant ou après l’installation, Microsoft indique le [script SetupAssist](https://aka.ms/ExSetupAssist).

Selon Microsoft, Exchange Online est déjà protégé contre les vulnérabilités corrigées par le SU. Le SU doit néanmoins être installé sur les serveurs Exchange ainsi que sur les serveurs et postes de travail équipés d’Exchange Management Tools. Après l’installation d’un SU, modifiez le certificat Auth et exécutez à nouveau le Hybrid Configuration Wizard. Les mises à jour de sécurité sont cumulatives ; Microsoft déconseille leur désinstallation.

## Procédure recommandée

Planifiez la mise à niveau vers CU1 avec la clé de produit requise et les nouveaux prérequis. Installez ensuite KB5133456 sur tous les serveurs Exchange SE et systèmes équipés d’Exchange Management Tools, vérifiez le build 15.02.2956.6 ainsi que les services, et maintenez la mitigation M2.1.0 active. Pour Exchange Server 2016 et 2019, la migration vers Exchange Server SE est requise, car ces versions ne reçoivent plus de mises à jour de sécurité.

## Sources

1.  [Cumulative Update 1 for Exchange Server Subscription Edition: December 10, 2026 (KB5086984)](https://support.microsoft.com/help/5086984) : CU1, problèmes non liés à la sécurité corrigés et package de téléchargement.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition CU1: December 10, 2026 (KB5133456)](https://support.microsoft.com/help/5133456) : mise à jour de sécurité, liste des CVE, correctif hybride et indication concernant Health Checker.

3.  [December 2026 Security Updates](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec) : CVSS, types de vulnérabilités, évaluations de l’exploitation, CWE et FAQ sur les 13 CVE.

4.  [Exchange Server build numbers and release dates](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates) : builds de CU1 et CU1 Dec26SU ainsi que statut de prise en charge des anciennes versions.

5.  [Release notes for Exchange Server Subscription Edition (SE)](https://learn.microsoft.com/en-us/exchange/release-notes) : nouveaux prérequis, licences, TLS 1.3 et certificats ECC dans CU1.

6.  [Upgrade to Exchange Server SE CU1 Product Key](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1) : exigence de clé de produit et exception pour les serveurs d’administration hybride.

7.  [Released: December 2026 Exchange Server Security Updates](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442) : remarques d’installation, Health Checker, Exchange Management Tools et correctif en attente pour CVE-2026-145693.

8.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server](https://cert.europa.eu/publications/security-advisories/2026-023/) : mitigation OWA M2.1.0 toujours en vigueur et limitation avec les clients Internet Explorer.
