---
title: "PostHog réinitialise les Personal API Keys : en-têtes d’e-mail vérifiés, la notification est authentique"
navTitle: "Réinitialisation de clé PostHog"
description: "PostHog informe ses clients par e-mail d’un incident de sécurité et réinitialise par précaution les Personal API Keys. Aucune communication publique du fabricant n’a été publiée à ce jour. La vérification des en-têtes d’e-mail montre que SPF, DKIM et DMARC réussissent pour posthog.com : la notification est authentique. L’article contient le texte de la notification, l’analyse des en-têtes, les modifications vérifiables publiquement dans le dépôt PostHog et les étapes nécessaires."
date: "2026-12-09"
kategorie: "Failles de sécurité"
timeToRead: "8 min de lecture"
themen:
  - sicherheitsluecken
produkte:
  - "sicherheitsluecken"
  - "mail-header-analyzer"
protokolle:
  - "mail-auth"
  - "haertung"
  - "apis"
hauptthema: "sicherheitsluecken"
slug: "posthog-reinitialise-les-personal-api-keys-verifier-la-notification-remplacer-la-cle-detecter"
translationId: article-23be33056892c527
translationOf: posthog-api-key-reset
translationSourceHash: d2a0cfe4c08a7c7dfeee7ea42087beb7b3df8c9feab1f26629edc07d0fe1a074
translationModel: gpt-5.6-terra
translatedAt: 2026-12-09T10:34:42.751Z
translationReview: automatic
url: https://rafaelpfister.ch/fr/blog/posthog-reinitialise-les-personal-api-keys-verifier-la-notification-remplacer-la-cle-detecter
---

# PostHog réinitialise les Personal API Keys : en-têtes d’e-mail vérifiés, la notification est authentique

Depuis le 8 décembre 2026, PostHog envoie des alertes de sécurité à ses clients et réinitialise par précaution les Personal API Keys. J’ai reçu une telle notification et vérifié ses en-têtes : l’e-mail provient de manière vérifiable de l’infrastructure d’envoi de PostHog. Je n’ai trouvé aucune communication publique du fabricant concernant l’incident jusqu’au 9 décembre 2026. Les informations sur l’incident proviennent donc de la notification aux clients et sont indiquées comme telles.

## L’essentiel en bref

| Caractéristique | Information |
|---|---|
| Source | Notification aux clients de PostHog par e-mail du 8 décembre 2026, identifiant interne INC-1107 ; aucun advisory public (état au 9 décembre 2026) |
| Authenticité | SPF, DKIM et DMARC réussissent pour `posthog.com`; envoi via Amazon SES, adresse de réponse auprès de l’équipe Security de PostHog |
| Incident selon PostHog | Le 16 novembre 2026, un attaquant a pu, via un défaut dans une bibliothèque Open Source, lire de petites parties de la mémoire vive des serveurs PostHog |
| Potentiellement concernés | Personal API Keys et autres données provenant de requêtes traitées à ce moment-là ; sessions de connexion désormais expirées |
| Corrigé selon PostHog | sur tous les services concernés jusqu’au 6 décembre 2026, 21:29 UTC |
| Indices d’exfiltration | selon PostHog, aucun, ni pour les clés, ni pour les events, Session Recordings ou autres données produit |
| Conséquence pour les clients | les Personal API Keys réinitialisées ne sont plus valides ; les intégrations qui les utilisent échouent jusqu’à ce qu’une nouvelle clé soit configurée |
| Non concerné | la Project API Key (`phc_…`) ; elle est publique et destinée uniquement à l’envoi d’events |

## Le texte de la notification

![Alerte de sécurité de PostHog par e-mail intitulée « We're resetting your API key » : le 16 novembre, un attaquant aurait lu de petites parties de la mémoire vive du serveur via un défaut dans une bibliothèque tierce, la Personal API Key serait réinitialisée par précaution, le défaut aurait été corrigé jusqu’au 6 décembre à 21:29 UTC](../images/posthog-key-reset-mail.png)

## Ce que PostHog communique

Selon la notification, PostHog utilise une bibliothèque Open Source pour établir des connexions aux bases de données de clients. Un défaut dans cette bibliothèque permettait à une base de données contrôlée par un attaquant de lire de petites parties de la mémoire vive des serveurs PostHog. Cette mémoire pouvait contenir des Personal API Keys et d’autres données provenant de requêtes traitées simultanément. PostHog affirme avoir bloqué les comptes de l’attaquant et réinitialise toutes les clés utilisées pendant la période concernée. Un e-mail distinct doit suivre pour chaque clé réinitialisée.

PostHog recommande trois mesures : remplacer les clés réinitialisées, modifier par précaution les mots de passe et les clés des sources de données connectées, et vérifier dans l’Activity Log de l’organisation les modifications inconnues.

La bibliothèque, un numéro CVE et le nombre de clients concernés ne sont pas mentionnés dans la notification. L’incident ne figure pas encore sur la page des Security Advisories du manuel PostHog.

## L’e-mail est-il authentique ? Vérification des en-têtes

Un e-mail au contenu « incident de sécurité, veuillez renouveler vos API Keys » est également un modèle de phishing courant. Tant que le fabricant ne confirme pas publiquement l’incident, l’authenticité ne peut être vérifiée que dans les en-têtes et dans l’application elle-même. Voici les lignes pertinentes des en-têtes de la notification, le destinataire et la personne expéditrice ayant été retirés :

```text
Authentication-Results: mx.microsoft.com 1; spf=pass (sender IP is
 54.240.14.43) smtp.mailfrom=feedback.posthog.com; dkim=pass (signature was
 verified) header.d=posthog.com;dkim=pass (signature was verified)
 header.d=amazonses.com;dmarc=pass action=none
 header.from=posthog.com;compauth=pass reason=100
Received: from a14-43.smtp-out.amazonses.com (54.240.14.43) by
 ...mail.protection.outlook.com with Microsoft SMTP Server
 (version=TLS1_3, cipher=TLS_AES_256_GCM_SHA384);
 Tue, 8 Dec 2026 21:12:43 +0000
DKIM-Signature: v=1; a=rsa-sha256; q=dns/txt; c=relaxed/simple;
	s=ko7criftaufkxyak4pe4mulhgiqmgb6e; d=posthog.com; t=1796764362;
	h=From:Reply-To:To:Subject:MIME-Version:Content-Type:Message-ID:Date;
From: ... <...@posthog.com>
Reply-To: security@posthog.com
Return-Path: ...@feedback.posthog.com
```

| Point de contrôle | Constat | Évaluation |
|---|---|---|
| DKIM | `dkim=pass` avec `header.d=posthog.com`; la signature couvre `From`, `Reply-To`, `Subject`, `Date` et `Message-ID` | Le message a été signé avec une clé dont la partie publique est publiée dans le DNS de `posthog.com`. Le domaine correspond au domaine de l’expéditeur (alignment). |
| Sélecteur DKIM | `ko7criftaufkxyak4pe4mulhgiqmgb6e._domainkey.posthog.com` est un CNAME vers `…dkim.amazonses.com` | Easy DKIM d’Amazon SES : seul l’administrateur de la zone DNS `posthog.com` peut définir cette entrée. |
| SPF | `spf=pass` pour `feedback.posthog.com`; l’enregistrement SPF est `v=spf1 include:amazonses.com -all` | L’expéditeur d’enveloppe est un sous-domaine de `posthog.com`, ce qui suffit pour l’alignment en mode `aspf=r`. |
| DMARC | `dmarc=pass`; la politique de `posthog.com` est `p=quarantine; sp=reject` | Un message falsifié avec l’expéditeur `posthog.com` aurait échoué au contrôle DMARC et aurait été placé en quarantaine. |
| Serveur d’envoi | `54.240.14.43`, PTR `a14-43.smtp-out.amazonses.com`, le nom résout à nouveau vers la même IP | Envoi via Amazon SES, région `us-east-1` (d’après `Message-ID` et `Feedback-ID`). |
| Horodatage | DKIM `t=1796764362` correspond au 8 décembre 2026, 21:12:42 UTC, identique à l’en-tête `Date` ; livraison une seconde plus tard | aucune anomalie |
| Adresse de réponse | `Reply-To: security@posthog.com` | Les réponses sont envoyées à PostHog et non à un domaine tiers. |
| Liens | tous les liens pointent vers `app.posthog.com` et `posthog.com` | aucune référence à un domaine tiers |
| Exchange Online | `compauth=pass reason=100`, `SCL:1`, `SFV:NSPM` | classé par Microsoft comme authentifié et non comme spam |

Conclusion : l’e-mail a été envoyé via l’infrastructure d’envoi de PostHog et signé avec la clé DKIM du domaine `posthog.com`. Il ne s’agit pas de phishing. La vérification des en-têtes établit l’origine du message, mais pas le déroulement décrit ; pour cela, PostHog reste la seule source.

### Reproduire la vérification

Copiez les en-têtes complets de la notification (dans Outlook via Fichier, Propriétés, En-têtes Internet) et analysez-les, par exemple avec l’[analyseur d’en-têtes d’e-mail](/tools/header-analyzer) de ce site, qui traite les en-têtes exclusivement dans le navigateur. Les entrées DNS peuvent être interrogées indépendamment :

```powershell
Resolve-DnsName -Type TXT _dmarc.posthog.com
```

```powershell
Resolve-DnsName -Type TXT feedback.posthog.com
```

```powershell
$selector = "ko7criftaufkxyak4pe4mulhgiqmgb6e"
Resolve-DnsName -Type CNAME "$selector._domainkey.posthog.com"
```

Quel que soit le résultat : n’utilisez aucun lien de l’e-mail. Ouvrez PostHog depuis votre favori (`eu.posthog.com` ou `us.posthog.com`) et vérifiez l’état de vos clés directement dans l’application.

## Ce qui est vérifiable publiquement

Dans le dépôt public `PostHog/posthog`, plusieurs modifications apportées aux sources du Data Warehouse sont visibles autour du moment indiqué pour le correctif. Elles correspondent à la notification dans le temps et sur le fond. PostHog n’établit lui-même aucun lien ; cette attribution est mon appréciation.

| Heure (UTC) | Modification |
|---|---|
| 3 décembre 2026 | FreeTDS publie deux advisories concernant des erreurs mémoire lors du traitement de réponses de serveur, corrigées dans la version 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| 6 décembre 2026, 18:26 | PR #148798 : flag permettant de mettre en pause toutes les synchronisations d’un type de source |
| 7 décembre 2026, 10:08 | PR #148862 : la source MSSQL utilise désormais `python-tds` au lieu de `pymssql` et FreeTDS |
| 7 décembre 2026, 15:31 | PR #149029 : traitement plus strict des connexions MSSQL |
| 8 décembre 2026, 22:56 | PR #149766 : le secret d’une source doit désormais être saisi à nouveau si l’URL ou le port change |

FreeTDS est la bibliothèque C par laquelle `pymssql` communique avec Microsoft SQL Server. L’advisory GHSA-p7hq-f8v8-57jp décrit une lecture hors limites qu’un serveur préparé peut déclencher. Cela correspond au scénario décrit par PostHog. Il n’est pas confirmé qu’il s’agisse précisément de cette erreur.

## Quelles clés sont concernées

PostHog distingue deux types de clés souvent confondus.

| Clé | Préfixe | Objectif | Concernée par la réinitialisation |
|---|---|---|---|
| Project API Key | `phc_` | envoyer des events ; elle apparaît dans le snippet du site web ou de l’application et est publiquement visible | non |
| Personal API Key | `phx_` | accès en lecture et écriture à l’API au nom d’un utilisateur, limité par des scopes | oui, si elle a été utilisée pendant la période concernée |

Les dommages possibles avec une Personal API Key exfiltrée dépendent de ses scopes. Une clé disposant d’un seul scope de lecture ne permet que ces requêtes. Une clé avec accès complet permet tout ce que l’utilisateur lui-même est autorisé à faire, y compris des modifications aux projets, membres et Feature Flags.

## Mesures

1. **Vérifier les clés dans PostHog :** Sous Settings, Personal API keys, vous voyez quelles clés existent et quand elles ont été utilisées pour la dernière fois. Supprimez les clés que vous ne parvenez plus à identifier.
2. **Inventorier les emplacements d’utilisation :** Recherchez tous les emplacements où une Personal API Key est enregistrée : CI secrets, stockages de secrets de plateformes cloud, fichiers `.env`, scripts sur des serveurs, outils BI et intégrations de fournisseurs tiers.
3. **Créer une nouvelle clé avec le scope minimal :** Limitez la nouvelle clé aux scopes et projets dont l’intégration concernée a réellement besoin. PostHog n’affiche la valeur qu’une seule fois. Enregistrez-la directement dans le stockage de secrets et non dans le code.
4. **Tester l’intégration :** Une clé réinitialisée est refusée par l’API avec le statut 401. Après le remplacement, vérifiez que chaque intégration reçoit à nouveau des données.
5. **Vérifier l’Activity Log :** Examinez les modifications depuis le 16 novembre 2026 que vous ne parvenez pas à identifier : nouveaux membres, nouvelles Personal API Keys, Destinations ou exports modifiés.
6. **Modifier les identifiants des sources de données connectées :** Si vous avez connecté des sources de données externes dans le Data Warehouse, modifiez leurs mots de passe et clés. Ces identifiants sont stockés chez PostHog et font partie des données traitées dans les requêtes.

## Identifier les pannes silencieuses

Une clé réinitialisée ne se remarque pas nécessairement immédiatement. Les intégrations qui ne génèrent un message que pour un résultat précis ne produisent plus de message avec une clé invalide, ce qui est impossible à distinguer d’une période sans constat. Vérifiez donc, pour chaque tâche planifiée utilisant l’API PostHog, qu’une erreur d’authentification (statut 401 ou 403) déclenche une notification distincte. Un fournisseur peut révoquer une clé à tout moment, que ce soit en raison d’un incident, d’une fuite détectée ou d’une date d’expiration.

## Qualification au regard du droit de la protection des données (Suisse)

Dans cette configuration, PostHog est un sous-traitant. Selon l’art. 24, al. 3 de la loi sur la protection des données (LPD), le sous-traitant annonce au responsable du traitement, dans les meilleurs délais, une violation de la sécurité des données. Avec cette notification, PostHog satisfait à cette obligation.

Le responsable du traitement doit lui-même déterminer si une annonce au PFPDT est nécessaire. L’art. 24, al. 1 LPD l’exige si la violation est susceptible d’entraîner un risque élevé pour la personnalité ou les droits fondamentaux des personnes concernées. Les éléments déterminants sont les données accessibles avec la clé et l’existence éventuelle d’indices d’accès. Consignez l’évaluation par écrit, avec la date et la justification. Pour les responsables du traitement également soumis au RGPD, l’art. 33 RGPD s’applique, avec un délai de 72 heures et un seuil de notification plus bas.

## Sources

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): liste des advisories publiés ; l’incident n’y est pas mentionné au 9 décembre 2026.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personal API Keys, scopes et authentification.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): procédure par laquelle PostHog révoque les clés détectées et informe leur propriétaire.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): lecture et écriture hors limites lors du traitement de Compute Results, corrigées dans la version 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): écriture sur la pile pour des valeurs NUMERIC d’une précision de 75 à 77, corrigée dans la version 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): flag permettant de mettre en pause toutes les synchronisations d’un type de source.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): migration de la source MSSQL de pymssql et FreeTDS vers python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): traitement plus strict des connexions MSSQL.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): nouvelle saisie du secret en cas de modification de l’URL ou du port d’une source.

10.  [Fedlex: loi sur la protection des données (LPD), art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): annonce des violations de la sécurité des données.
