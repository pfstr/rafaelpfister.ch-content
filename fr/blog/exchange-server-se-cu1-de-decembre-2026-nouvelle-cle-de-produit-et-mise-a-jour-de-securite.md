---
title: "Exchange Server SE CU1 de décembre 2026 : nouvelle clé de produit et mise à jour de sécurité requises"
navTitle: "Exchange SE CU1"
description: "Exchange Server SE CU1 et la mise à jour de sécurité KB5133456 sont parus le 10 décembre 2026. CU1 introduit notamment une nouvelle clé de produit ; la SU doit ensuite être installée afin de corriger 13 vulnérabilités répertoriées dans le Security Update Guide."
date: "2026-12-10"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "10 min de lecture"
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
translationSourceHash: 13ff91998db8479dea6ee8f2a8b7e384149e1ca23198861147e0418850c63b7e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-11T10:53:50.584Z
translationReview: automatic
aktualisiert: 2026-12-11
url: https://rafaelpfister.ch/fr/blog/exchange-server-se-cu1-de-decembre-2026-nouvelle-cle-de-produit-et-mise-a-jour-de-securite
---

# Exchange Server SE CU1 de décembre 2026 : nouvelle clé de produit et mise à jour de sécurité requises

Microsoft a publié le 10 décembre 2026 la mise à jour cumulative 1 (CU1) pour Exchange Server SE ainsi que la mise à jour de sécurité KB5133456. Le Security Update Guide recense 13 vulnérabilités corrigées par cette version ; aucune n'était connue publiquement à l'avance ni exploitée activement. Particularité de cette publication : CU1 seule ne protège pas contre ces vulnérabilités ; la mise à jour de sécurité est également requise après la mise à niveau vers CU1.

## Versions d’Exchange pour lesquelles la mise à jour est disponible

Le 10 décembre 2026, les builds suivants sont disponibles pour Exchange Server SE :

- **Exchange Server SE, Exchange Server SE CU1 Dec26SU** : KB5133456, build 15.02.2956.6 (15.02.2956.006).
- **Exchange Server SE, Exchange Server SE CU1** : KB5086984, build 15.02.2956.4 (15.02.2956.004).

Vous pouvez comparer votre version avec la liste des [numéros de build d’Exchange](/tools/exchange-builds).

Exchange Server 2016 et Exchange Server 2019 ne reçoivent plus de mises à jour ; le programme ESU de période 2 est terminé. Microsoft considère les deux versions comme durablement vulnérables et recommande Exchange Server SE pour les installations locales.

## Vue d’ensemble des vulnérabilités

| CVE | Type | CVSS |
| --- | --- | --- |
| CVE-2026-118155 | Élévation de privilèges | 8.8 |
| CVE-2026-118158 | Exécution de code à distance | 9.8 |
| CVE-2026-132569 | Exécution de code à distance | 8.1 |
| CVE-2026-132570 | Élévation de privilèges | 6.5 |
| CVE-2026-132571 | Divulgation d’informations | 5.9 |
| CVE-2026-132572 | Exécution de code à distance | 8.1 |
| CVE-2026-132573 | Usurpation d’identité | 9.3 |
| CVE-2026-132575 | Exécution de code à distance | 9.8 |
| CVE-2026-132576 | Élévation de privilèges | 6.5 |
| CVE-2026-132577 | Déni de service | 7.5 |
| CVE-2026-132578 | Usurpation d’identité | 7.4 |
| CVE-2026-139917 | Élévation de privilèges | 7.4 |
| CVE-2026-139921 | Élévation de privilèges | 5.4 |

[CVE-2026-118158](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) et [CVE-2026-132575](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) sont des vulnérabilités critiques d’exécution de code à distance avec un score CVSS de 9.8. Microsoft indique pour les deux une erreur use-after-free (CWE-416), qui permet à un attaquant non authentifié d’exécuter du code via le réseau.

Pour [CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569), Microsoft estime que l’exploitation est plus probable dans la version actuelle du logiciel. La vulnérabilité a un score CVSS de 8.1 et repose sur un dépassement de tampon basé sur le tas (CWE-122). Selon la FAQ, un attaquant non authentifié peut envoyer une pièce jointe préparée à un serveur concerné et exécuter du code sur ce serveur sans interaction de l’utilisateur.

[CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) est une vulnérabilité d’élévation de privilèges avec un score CVSS de 8.8. Microsoft décrit une autorisation incorrecte (CWE-863), qui permet à un attaquant authentifié d’élever ses privilèges via le réseau. Pour les 13 CVE, Microsoft ne signale ni divulgation publique ni exploitation active.

## Installer CU1 et la mise à jour de sécurité dans le bon ordre

CU1 apporte des correctifs pour des problèmes non liés à la sécurité ainsi que de nouvelles fonctionnalités. Microsoft mentionne notamment des correctifs pour des résultats de recherche eDiscovery erronés, le déchiffrement de messages IRM après l’activation de UseMSIPC, la configuration des certificats POP et IMAP après une mise à niveau, ainsi qu’un problème de réplication Active Directory lors d’Exchange SE PrepareSchema sur un maître de schéma Windows Server 2025.

Avec CU1, les prérequis et les licences évoluent également. CU1 requiert .NET Framework, Visual C++ 14 Redistributable et IIS URL Rewrite ; UCMA ainsi que les redistribuables Visual C++ 2012 et 2013 ne sont plus nécessaires. Selon l’annonce de l’équipe Exchange, vous pouvez supprimer les anciens redistribuables après la mise à niveau, à condition qu’aucun autre logiciel du serveur ne les utilise.

### Nouvelle clé de produit

Exchange SE RTM acceptait encore la clé Exchange 2019. À partir de CU1, une clé de produit Exchange SE distincte est requise, pour chaque mise à niveau sur place depuis Exchange Server 2019 ou Exchange SE RTM avec une clé Standard ou Enterprise, ainsi que pour toute nouvelle installation de CU1. Sans nouvelle clé, le serveur fonctionne en mode d’évaluation avec des fonctionnalités limitées. Selon Microsoft, vous trouverez la clé de licence en volume dans le Centre d’administration Microsoft 365, sous **Billing > Your products > View downloads and keys** (interface allemande : Abrechnung > Ihre Produkte).

Le programme d’installation demande la clé après la vérification réussie des prérequis. Pour une mise à niveau sans assistance, transmettez-la comme paramètre :

```powershell
.\Setup.exe /m:Upgrade /IAcceptExchangeServerLicenseTerms_DiagnosticDataON /ProductKey:"<Produktkey>"
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `.\Setup.exe` | Démarre le programme d’installation depuis le répertoire actuel. Microsoft exige le chemin complet ou le préfixe `.\`, voir [Installation et suivi](#installation-und-nachbereitung). |
| `/m:Upgrade` | Met à niveau l’installation Exchange existante vers CU1. |
| `/IAcceptExchangeServerLicenseTerms_DiagnosticDataON` | Accepte les conditions de licence et active l’envoi de données de diagnostic ; avec `_DiagnosticDataOFF`, il reste désactivé. L’ancien commutateur sans complément ne fonctionne plus depuis les CU de septembre 2021. |
| `/ProductKey:"<Produktkey>"` | Enregistre la nouvelle clé Exchange SE. Avec `0000-0000-0000-0000-0000`, le serveur continue de fonctionner en mode d’évaluation. |

</details>

Selon Microsoft, le changement est unique : lorsqu’un serveur est sous CU1 ou une version ultérieure, vous n’avez pas à saisir à nouveau la clé lors des CU suivants. Microsoft mentionne une exception pour les serveurs utilisés uniquement pour l’administration hybride : la mise à niveau sur place ne nécessite pas de nouvelle clé et, pour une nouvelle installation, il est possible de choisir le mode d’évaluation de 180 jours durant l’installation, puis d’exécuter le Hybrid Configuration Wizard.

### Mise à jour de sécurité après CU1

Le Security Update Guide répond explicitement à la question de la protection : CU1 sans la SU de décembre ne protège pas contre les vulnérabilités mentionnées. Installez donc KB5133456 après KB5086984. La SU corrige également un problème d’informations de disponibilité Microsoft Graph incorrectes dans un environnement hybride Exchange SE.

### TLS 1.3, certificats et ActiveSync

CU1 prend en charge TLS 1.3 sur Windows Server 2022 et 2025 pour tous les protocoles, désormais également pour SMTP ; Windows Server 2019 ne prend pas en charge TLS 1.3. Lors d’une nouvelle installation de CU1 sur ces systèmes d’exploitation, TLS 1.3 est activé par défaut. Selon l’équipe Exchange, une mise à niveau vers CU1 ne modifie pas les paramètres TLS existants. Pour SMTP, seul TLS 1.3 entrant sur le frontend du serveur de boîtes aux lettres est activé automatiquement. Pour les connexions sortantes, définissez `FrontendProxyEnabled` sur le connecteur d’envoi ; pour les serveurs Edge Transport, une valeur de Registre est nécessaire :

```powershell
# Serveur de boîtes aux lettres : SMTP sortant via TLS 1.3
Set-SendConnector "Name des Connectors" -FrontendProxyEnabled $true

# Serveur Edge Transport : SMTP via TLS 1.3
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\ExchangeServer\v15\Diagnostics" -Name "Tls13AdditionalProcesses" -Value "EdgeTransport" -Type String
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-FrontendProxyEnabled $true` | Achemine les e-mails sortants du connecteur via le service de transport frontend, qui prend en charge TLS 1.3. Cela modifie le flux de messagerie ; vérifiez ensuite la remise. |
| `Tls13AdditionalProcesses` = `EdgeTransport` | Active également TLS 1.3 pour le processus de transport du serveur Edge. |

</details>

Les certificats ECC sont activés par défaut à partir de CU1 ; la clé de Registre auparavant nécessaire à ECC n’est plus requise. Pour Federation Trust, le certificat OAuth Exchange et l’authentification basée sur des revendications AD FS lorsqu’elle est configurée, Microsoft continue d’exiger des certificats RSA.

L’annonce de l’équipe Exchange mentionne également deux nouveautés mineures. La durée de validité des certificats auto-signés était jusqu’ici fixée à cinq ans ; avec CU1, `New-ExchangeCertificate` reçoit les paramètres `-NotBefore` et `-NotAfter`, qui permettent de définir vous-même le début et la fin de validité. En outre, les clients Exchange ActiveSync très anciens ou non pris en charge peuvent désormais être bloqués par Setting Override selon leur version de client. La documentation des deux fonctions n’était pas encore disponible le 11 décembre 2026 : la référence des cmdlets ne répertorie pas encore les deux paramètres et les instructions liées concernant le blocage EAS ne sont pas encore accessibles. Microsoft signale dans l’annonce elle-même que la documentation peut être incomplète lors de la publication.

## Problèmes connus

Les articles KB relatifs à CU1 et à la SU ne contenaient aucune section sur les problèmes connus au 10 décembre 2026. L’annonce de l’équipe Exchange du 8 décembre traite uniquement de la SU pour Exchange SE RTM ; à cette date, aucune annonce principale distincte pour CU1 et KB5133456 n’était documentée.

La vulnérabilité OWA ouverte CVE-2026-145693 n’est pas affectée par la nouvelle SU. Le correctif permanent devrait paraître dans une future mise à jour d’Exchange SE. La mesure d’atténuation M2.1.0 reste donc requise, comme décrit dans l’[article sur les mises à jour de sécurité de décembre](/blog/exchange-security-updates-dezember-2026). Les serveurs disposant de la mesure d’atténuation pour CVE-2026-42897 sont déjà protégés contre CVE-2026-145693. La protection ne s’applique pas aux accès OWA avec Internet Explorer ou Microsoft Edge en mode Internet Explorer. M2.1.0 doit apparaître sous `MitigationsApplied` et ne doit pas figurer sous `MitigationsBlocked`.

## Installation et suivi

Avant et après l’installation, vérifiez l’état des mises à jour et les autres étapes nécessaires avec le [Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker). Microsoft recommande de redémarrer le serveur avant l’installation d’une mise à jour afin que les mises à jour Windows en attente soient entièrement terminées. Testez CU1 d’abord dans un environnement de laboratoire si possible. Pour une installation sans assistance, démarrez le programme d’installation avec le chemin complet vers `Setup.exe` ou, depuis le répertoire de la CU, avec le préfixe `.\`. Sinon, selon l’équipe Exchange, le programme d’installation peut signaler une réussite alors que l’installation n’a pas été exécutée. Installez CU1 si le serveur n’est pas encore à ce niveau, puis KB5133456. Redémarrez le serveur après la fin de l’installation et vérifiez que tous les services Exchange sont démarrés. Selon Microsoft, des services désactivés indiquent une installation interrompue. En cas d’erreurs pendant ou après l’installation, Microsoft cite le [script SetupAssist](https://aka.ms/ExSetupAssist).

Selon Microsoft, Exchange Online est déjà protégé contre les vulnérabilités corrigées par la SU. La SU doit néanmoins être installée sur les serveurs Exchange ainsi que sur les serveurs et postes de travail dotés des Exchange Management Tools. Si vous modifiez le certificat Auth après l’installation d’une SU, exécutez à nouveau le Hybrid Configuration Wizard. Les mises à jour de sécurité sont cumulatives ; Microsoft déconseille leur désinstallation.

## Procédure recommandée

Planifiez la mise à niveau vers CU1 avec la clé de produit requise et les nouveaux prérequis ; sur Windows Server 2022 et 2025, vérifiez également si vous souhaitez activer TLS 1.3 pour SMTP sortant et sur les serveurs Edge. Installez ensuite KB5133456 sur tous les serveurs Exchange SE et systèmes dotés des Exchange Management Tools, vérifiez le build 15.02.2956.6 ainsi que les services, et laissez la mesure d’atténuation M2.1.0 active. Pour Exchange Server 2016 et 2019, la migration vers Exchange Server SE est requise, car ces versions ne reçoivent plus de mises à jour de sécurité. Exchange SE RTM reste pris en charge selon la règle N-1 et, d’après l’équipe Exchange, recevra des mises à jour de sécurité jusqu’à la publication de la CU suivante. Les environnements hybrides et les archives cloud pour boîtes aux lettres locales exigent en revanche la CU la plus récente.

## Sources

1.  [Cumulative Update 1 for Exchange Server Subscription Edition: December 10, 2026 (KB5086984)](https://support.microsoft.com/help/5086984): CU1, problèmes non liés à la sécurité corrigés et package de téléchargement.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition CU1: December 10, 2026 (KB5133456)](https://support.microsoft.com/help/5133456): mise à jour de sécurité, liste des CVE, correctif hybride et indication concernant Health Checker.

3.  [December 2026 Security Updates](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec): CVSS, types de vulnérabilités, évaluations de l’exploitation, CWE et FAQ sur les 13 CVE.

4.  [Exchange Server build numbers and release dates](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): builds de CU1 et CU1 Dec26SU ainsi que statut de support des versions plus anciennes.

5.  [Release notes for Exchange Server Subscription Edition (SE)](https://learn.microsoft.com/en-us/exchange/release-notes): nouveaux prérequis, licences, TLS 1.3 et certificats ECC dans CU1.

6.  [Upgrade to Exchange Server SE CU1 Product Key](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1): exigence de clé de produit et exception pour les serveurs d’administration hybride.

7.  [Released: December 2026 Exchange Server Security Updates](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442): instructions d’installation, Health Checker, Exchange Management Tools et correctif en attente pour CVE-2026-145693.

8.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server](https://cert.europa.eu/publications/security-advisories/2026-023/): mesure d’atténuation OWA M2.1.0 toujours nécessaire et limitation pour les clients Internet Explorer.

9.  [Released: Exchange Subscription Edition (SE) Cumulative Update 1 – Microsoft Community Hub](https://techcommunity.microsoft.com/blog/exchange/released-exchange-subscription-edition-se-cumulative-update-1/4581076): annonce du 10 décembre 2026 avec clé de produit, prérequis, TLS 1.3, durée de validité des certificats, blocage des clients EAS, instructions d’installation et règles de support.

10. [Exchange Server TLS configuration best practices – Microsoft Learn](https://learn.microsoft.com/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-tls-configuration): prise en charge de TLS 1.3 selon le système d’exploitation ainsi que commandes pour SMTP sortant et Edge Transport.

11. [Upgrade Exchange to the latest Cumulative Update – Microsoft Learn](https://learn.microsoft.com/exchange/plan-and-deploy/install-cumulative-updates): syntaxe des mises à niveau sans assistance et commutateurs de licence.
