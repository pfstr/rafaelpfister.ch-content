---
title: "PostHog réinitialise les Personal API Keys : en-têtes d’e-mail vérifiés, la notification est authentique"
navTitle: "Réinitialisation de clés PostHog"
description: "PostHog informe ses clients par e-mail d’un incident de sécurité et réinitialise par précaution les Personal API Keys. Le fabricant n’a pour l’instant publié aucune communication publique. La vérification des en-têtes d’e-mail montre que SPF, DKIM et DMARC réussissent pour posthog.com : la notification est authentique. L’article contient le texte de la notification, l’analyse des en-têtes, les modifications vérifiables publiquement dans le dépôt PostHog et les mesures nécessaires."
date: "2026-12-09"
kategorie: "Vulnérabilités de sécurité"
timeToRead: "7 min de lecture"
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
translationSourceHash: 7747bb6bb9e0c161f4ff7d429bee7eabae06ba4b8509f86c23899b43bd986bae
translationModel: gpt-5.6-terra
translatedAt: 2026-12-10T03:20:50.454Z
translationReview: automatic
url: https://rafaelpfister.ch/fr/blog/posthog-reinitialise-les-personal-api-keys-verifier-la-notification-remplacer-la-cle-detecter
---

# PostHog réinitialise les Personal API Keys : en-têtes d’e-mail vérifiés, la notification est authentique

Depuis le 8 décembre 2026, PostHog envoie des avis de sécurité à ses clients et réinitialise par précaution les Personal API Keys. J’ai reçu une telle notification et vérifié ses en-têtes : l’e-mail provient de manière vérifiable de l’infrastructure d’envoi de PostHog. Je n’ai trouvé aucune communication publique du fabricant concernant l’incident jusqu’au 9 décembre 2026. Les informations relatives à l’incident proviennent donc de la notification aux clients et sont indiquées comme telles.

## L’essentiel en bref

| Caractéristique | Information |
|---|---|
| Source | Notification aux clients de PostHog par e-mail du 8 décembre 2026, référence interne INC-1107 ; aucun avis public (état au 9 décembre 2026) |
| Authenticité | SPF, DKIM et DMARC réussissent pour `posthog.com`; envoi via Amazon SES, adresse de réponse auprès de l’équipe Security de PostHog |
| Incident selon PostHog | Le 16 novembre 2026, un attaquant a pu lire de petites portions de la mémoire vive des serveurs PostHog via une erreur dans une bibliothèque Open Source |
| Potentiellement concernés | Personal API Keys et autres données issues de requêtes traitées à ce moment-là ; sessions de connexion désormais expirées |
| Corrigé selon PostHog | sur tous les services concernés jusqu’au 6 décembre 2026, 21:29 UTC |
| Indices d’exfiltration | selon PostHog, aucun, ni pour les clés ni pour les événements, Session Recordings ou autres données produit |
| Conséquence pour les clients | les Personal API Keys réinitialisées sont invalides ; les intégrations qui les utilisent échouent jusqu’à ce qu’une nouvelle clé soit enregistrée |
| Non concerné | la Project API Key (`phc_…`) ; elle est publique et destinée uniquement à l’envoi d’événements |

## Le texte de la notification

![Avis de sécurité de PostHog par e-mail intitulé « We're resetting your API key » : le 16 novembre, un attaquant aurait lu de petites portions de la mémoire vive du serveur via une erreur dans une bibliothèque tierce, la Personal API Key sera réinitialisée par précaution, l’erreur aurait été corrigée jusqu’au 6 décembre à 21:29 UTC](../images/posthog-key-reset-mail.png)

## Ce que communique PostHog

Selon la notification, PostHog utilise une bibliothèque Open Source pour établir des connexions aux bases de données des clients. Une erreur dans cette bibliothèque permettait à une base de données contrôlée par l’attaquant de lire de petites portions de la mémoire vive des serveurs PostHog. Cette mémoire pouvait contenir des Personal API Keys et d’autres données provenant de requêtes traitées simultanément. PostHog indique avoir bloqué les comptes de l’attaquant et réinitialise toutes les clés utilisées pendant la période concernée. Un e-mail distinct doit suivre pour chaque clé réinitialisée.

PostHog recommande trois mesures : remplacer les clés réinitialisées, modifier par précaution les mots de passe et les clés des sources de données connectées, et vérifier dans l’Activity Log l’existence de modifications inconnues dans l’organisation.

La bibliothèque, un numéro CVE et le nombre de clients concernés ne sont pas mentionnés dans la notification. L’incident ne figure pas encore sur la page des Security Advisories du manuel PostHog.

## L’e-mail est-il authentique ? Vérification des en-têtes

Un e-mail indiquant « incident de sécurité, veuillez renouveler vos API Keys » constitue également un modèle de phishing courant. Tant que le fabricant ne confirme pas publiquement l’incident, l’authenticité ne peut être vérifiée que par les en-têtes et dans l’application elle-même. Les lignes pertinentes des en-têtes de la notification, avec le destinataire et la personne expéditrice supprimés :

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
| DKIM | `dkim=pass` avec `header.d=posthog.com` ; la signature couvre `From`, `Reply-To`, `Subject`, `Date` et `Message-ID` | Le message a été signé avec une clé dont la partie publique est publiée dans le DNS de `posthog.com`. Le domaine correspond au domaine de l’expéditeur (alignment). |
| Sélecteur DKIM | `ko7criftaufkxyak4pe4mulhgiqmgb6e._domainkey.posthog.com` est un CNAME vers `…dkim.amazonses.com` | Easy DKIM d’Amazon SES : seule la personne qui administre la zone DNS de `posthog.com` peut définir cette entrée. |
| SPF | `spf=pass` pour `feedback.posthog.com` ; l’enregistrement SPF est `v=spf1 include:amazonses.com -all` | L’expéditeur d’enveloppe est un sous-domaine de `posthog.com`, ce qui suffit pour l’alignment en mode `aspf=r`. |
| DMARC | `dmarc=pass` ; la politique de `posthog.com` est `p=quarantine; sp=reject` | Un message falsifié avec l’expéditeur `posthog.com` n’aurait pas passé le contrôle DMARC et aurait été déplacé en quarantaine. |
| Serveur émetteur | `54.240.14.43`, PTR `a14-43.smtp-out.amazonses.com`, le nom résout à nouveau vers la même adresse IP | Envoi via Amazon SES, région `us-east-1` (selon `Message-ID` et `Feedback-ID`). |
| Horodatage | DKIM `t=1796764362` correspond au 8 décembre 2026, 21:12:42 UTC, identique à l’en-tête `Date` ; livraison une seconde plus tard | aucune anomalie |
| Adresse de réponse | `Reply-To: security@posthog.com` | Les réponses sont adressées à PostHog et non à un domaine tiers. |
| Liens | tous les liens pointent vers `app.posthog.com` et `posthog.com` | aucune référence à un domaine tiers |
| Exchange Online | `compauth=pass reason=100`, `SCL:1`, `SFV:NSPM` | classé par Microsoft comme authentifié et non indésirable |

Conclusion : l’e-mail a été envoyé via l’infrastructure d’envoi de PostHog et signé avec la clé DKIM du domaine `posthog.com`. Il ne s’agit pas de phishing. La vérification des en-têtes prouve l’origine du message, mais non le déroulement décrit ; à cet égard, PostHog reste l’unique source.

## Ce qui est vérifiable publiquement

Dans le dépôt public `PostHog/posthog`, plusieurs modifications des sources du Data Warehouse sont visibles autour de la date du correctif mentionnée. Elles correspondent à la notification tant sur le plan chronologique que sur le fond. PostHog n’établit pas lui-même ce lien ; l’attribution relève de mon appréciation.

| Heure (UTC) | Modification |
|---|---|
| 3 décembre 2026 | FreeTDS publie deux avis concernant des erreurs de mémoire lors du traitement de réponses de serveur, corrigées dans la version 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| 6 décembre 2026, 18:26 | PR #148798 : indicateur permettant de suspendre toutes les synchronisations d’un type de source |
| 7 décembre 2026, 10:08 | PR #148862 : la source MSSQL utilise désormais `python-tds` au lieu de `pymssql` et FreeTDS |
| 7 décembre 2026, 15:31 | PR #149029 : traitement plus strict des connexions MSSQL |
| 8 décembre 2026, 22:56 | PR #149766 : le secret d’une source doit désormais être saisi à nouveau lorsque l’URL ou le port change |

FreeTDS est la bibliothèque C par laquelle `pymssql` communique avec Microsoft SQL Server. L’avis GHSA-p7hq-f8v8-57jp décrit une lecture hors limites qu’un serveur préparé peut déclencher. Cela correspond au schéma décrit par PostHog. Il n’est pas confirmé qu’il s’agisse précisément de cette erreur.

## Quelles clés sont concernées

PostHog distingue deux types de clés souvent confondus.

| Clé | Préfixe | Objectif | Concernée par la réinitialisation |
|---|---|---|---|
| Project API Key | `phc_` | Envoyer des événements ; figure dans le snippet du site web ou de l’application et est publiquement visible | non |
| Personal API Key | `phx_` | Accès en lecture et en écriture à l’API au nom d’un utilisateur, limité par des scopes | oui, si elle a été utilisée durant la période concernée |

Le dommage possible avec une Personal API Key exfiltrée dépend de ses scopes. Une clé dotée d’un seul scope de lecture ne permet que ces requêtes. Une clé avec un accès complet permet tout ce que l’utilisateur lui-même est autorisé à faire, y compris modifier des projets, des membres et des Feature Flags.

## Mesures

1. **Vérifier les clés dans PostHog :** Sous Settings, Personal API keys, vous pouvez voir quelles clés existent et quand elles ont été utilisées pour la dernière fois. Supprimez les clés que vous ne parvenez plus à attribuer.
2. **Inventorier les emplacements d’utilisation :** Recherchez tous les emplacements où une Personal API Key est enregistrée : secrets CI, magasins de secrets de plateformes cloud, fichiers `.env`, scripts sur des serveurs, outils BI et intégrations de tiers.
3. **Créer une nouvelle clé avec le scope minimal :** Limitez la nouvelle clé aux scopes et projets dont l’intégration concernée a réellement besoin. PostHog n’affiche la valeur qu’une seule fois. Enregistrez-la directement dans le magasin de secrets, et non dans le code.
4. **Tester l’intégration :** Une clé réinitialisée est refusée par l’API avec le statut 401. Après le remplacement, vérifiez que chaque intégration reçoit à nouveau des données.
5. **Vérifier l’Activity Log :** Examinez depuis le 16 novembre 2026 les modifications que vous ne pouvez pas attribuer : nouveaux membres, nouvelles Personal API Keys, Destinations ou exports modifiés.
6. **Modifier les identifiants des sources de données connectées :** Si vous avez connecté des sources de données externes dans le Data Warehouse, modifiez leurs mots de passe et leurs clés. Ces identifiants sont stockés chez PostHog et font partie des données traitées dans les requêtes.

## Détecter les défaillances silencieuses

Une clé réinitialisée ne se remarque pas forcément immédiatement. Les intégrations qui ne génèrent un message que pour un résultat spécifique ne produisent plus de message avec une clé invalide, ce qui est impossible à distinguer d’une période sans résultat. Vérifiez donc, pour chaque tâche planifiée utilisant l’API PostHog, qu’une erreur d’authentification (statut 401 ou 403) déclenche sa propre notification. Un fournisseur peut révoquer une clé à tout moment, que ce soit en raison d’un incident, d’une fuite détectée ou d’une date d’expiration.

## Évaluation au regard de la protection des données (Suisse)

Dans cette configuration, PostHog est un sous-traitant. Selon l’art. 24, al. 3 de la loi sur la protection des données (LPD), le sous-traitant annonce au responsable du traitement, dans les meilleurs délais, toute violation de la sécurité des données. Par cette notification, PostHog remplit cette obligation.

Le responsable du traitement doit évaluer lui-même si une annonce au PFPDT est nécessaire. L’art. 24, al. 1 LPD l’exige lorsque la violation est susceptible d’entraîner un risque élevé pour la personnalité ou les droits fondamentaux des personnes concernées. Les éléments déterminants sont les données accessibles avec la clé et l’existence éventuelle d’indices d’accès. Consignez cette évaluation par écrit, avec la date et la motivation. Pour les responsables du traitement également soumis au RGPD, l’art. 33 RGPD s’applique, avec un délai de 72 heures et un seuil de notification plus bas.

## Sources

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): liste des avis publiés ; l’incident n’y figure pas au 9 décembre 2026.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personal API Keys, scopes et authentification.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): procédure par laquelle PostHog révoque les clés détectées et informe leur propriétaire.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): lecture et écriture hors limites lors du traitement de Compute Results, corrigées dans la version 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): écriture sur la pile pour les valeurs NUMERIC de précision 75 à 77, corrigée dans la version 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): indicateur permettant de suspendre toutes les synchronisations d’un type de source.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): migration de la source MSSQL de pymssql et FreeTDS vers python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): traitement plus strict des connexions MSSQL.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): nouvelle saisie du secret lorsque l’URL ou le port d’une source change.

10.  [Fedlex: Loi sur la protection des données (LPD), art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): annonce des violations de la sécurité des données.
