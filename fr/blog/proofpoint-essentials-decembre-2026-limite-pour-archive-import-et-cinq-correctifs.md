---
title: "Proofpoint Essentials décembre 2026 : limite pour Archive Import et cinq correctifs"
navTitle: "Proofpoint Essentials 14.12.2026"
description: "La version de Proofpoint Essentials du 14 décembre 2026 limite les fichiers EML individuels dans Archive Import à 375 Mo et corrige cinq erreurs, notamment concernant Release & Approve et la date d’expiration du Azure Client Secret. Aucune action n’est requise pour cette version ; l’autorisation Graph Mail-Advanced.ReadWrite.All de la version de novembre doit toutefois toujours être ajoutée avant la fin de l’année."
date: "2026-12-14"
kategorie: "Proofpoint"
timeToRead: "3 min de lecture"
themen:
  - proofpoint
  - microsoft-365-exchange
produkte:
  - "proofpoint-essentials"
  - "proofpoint-releases"
  - "exchange-online"
  - "entra"
protokolle:
  - "releases"
  - "apis"
slug: "proofpoint-essentials-decembre-2026-limite-pour-archive-import-et-cinq-correctifs"
translationId: article-4ca94bfdde66871d
translationOf: proofpoint-essentials-dezember-2026
url: https://rafaelpfister.ch/fr/blog/proofpoint-essentials-decembre-2026-limite-pour-archive-import-et-cinq-correctifs
translationSourceHash: 131f5ca6acce0b589447f742fe8c1e59fe21038eb0f3a889142e8217b52af995
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T13:26:18.401Z
translationReview: required
---

# Proofpoint Essentials décembre 2026 : limite pour Archive Import et cinq correctifs

Le 14 décembre 2026, Proofpoint a publié les notes de version de Proofpoint Essentials, le service cloud de sécurité des e-mails destiné aux petites et moyennes entreprises. Selon Proofpoint, cette version sera disponible pour tous les clients d’ici le 18 décembre 2026 et ne requiert aucune action. Elle introduit une limite de taille de 375 Mo par fichier EML dans Archive Import et corrige cinq erreurs, dont une qui pouvait entraîner l’ajout erroné d’adresses du propre domaine à la Safe Senders List lors d’actions en masse avec Release & Approve. Les notes de version ne mentionnent aucun correctif de sécurité avec CVE. Cette version s’adresse aux administrateurs et partenaires qui gèrent Proofpoint Essentials ; elle ne concerne pas les opérateurs de Proofpoint Protection Server (PPS, On-Premises). La modification de la version du 12 novembre 2026 reste en suspens, décrite dans l’article sur [Proofpoint Essentials novembre 2026](/blog/proofpoint-essentials-november-2026) : One-Click Message Pull et Automatic Remediation nécessitent, à partir du 1er janvier 2027, l’autorisation Microsoft Graph `Mail-Advanced.ReadWrite.All`.

## Vue d’ensemble des versions

| Version | Date | Type | Points clés |
|---|---|---|---|
| Version du 14 décembre 2026 | 14.12.2026 (déploiement jusqu’au 18.12.2026) | Amélioration et correctifs | Fichiers EML dans Archive Import limités à 375 Mo, cinq correctifs (Safe Senders List, import CSV, détails des journaux, bannière d’erreur, date d’expiration du Azure Client Secret) |

## Archive Import : 375 Mo maximum par fichier EML

Selon les notes de version, Archive Import applique désormais une limite aux fichiers EML individuels : chaque fichier ne peut pas dépasser 375 Mo. Les notes de version n’indiquent pas comment Proofpoint Essentials traite les fichiers plus volumineux (état au 14 décembre 2026). Si vous prévoyez d’importer des données historiques, vérifiez au préalable si certains fichiers EML dépassent 375 Mo et traitez-les séparément.

## Correctifs

Selon Proofpoint, cette version corrige les erreurs suivantes :

- **Release & Approve en tant qu’action en masse :** Des adresses du propre domaine pouvaient être ajoutées par erreur à la Safe Senders List. Après le déploiement de la version, vérifiez si la Safe Senders List de votre organisation contient des entrées avec des adresses de votre propre domaine générées par cette action en masse et supprimez-les si nécessaire. Les notes de version n’indiquent pas d’étape spécifique à ce sujet ; elles ne mentionnent pas les entrées existantes.
- **Import CSV :** L’adresse principale d’un utilisateur était répétée dans les colonnes d’alias.
- **Détails des journaux :** Pour les messages contenant une pièce jointe, les détails des journaux indiquaient « Attachment: none ».
- **Intégrations :** Une bannière d’erreur s’affichait malgré une intégration réussie.
- **Azure Client Secret :** La date d’expiration du Azure Client Secret correspond désormais, dans le tableau des clients et dans les paramètres Azure, au secret effectivement utilisé par Proofpoint Essentials. Utilisez la date d’expiration affichée après le déploiement pour planifier le renouvellement du secret dans l’application Entra.

## Problèmes connus

Les notes de version du 14 décembre 2026 ne mentionnent aucun problème connu. Un point du précédent article reste ouvert :

- **Autorisation Graph `Mail-Advanced.ReadWrite.All` (en attente) :** Selon la version du 12 novembre 2026, One-Click Message Pull et Automatic Remediation nécessiteront cette autorisation d’application après le 1er janvier 2027. Selon le Microsoft 365 Developer Blog, Microsoft appliquera à partir du 31 décembre 2026 la restriction concernant la modification de propriétés sensibles des messages envoyés ou reçus via l’API Graph ; la page ne mentionne aucun report (état au 14 décembre 2026). La version de décembre ne change rien à cela. Les étapes pour Microsoft Integration App et les applications Entra créées manuellement figurent dans l’article sur [Proofpoint Essentials novembre 2026](/blog/proofpoint-essentials-november-2026).

## Procédure recommandée

Aucune action n’est nécessaire pour la version du 14 décembre 2026 ; Proofpoint la déploiera auprès de tous les clients d’ici le 18 décembre 2026. Si ce n’est pas encore fait, ajoutez l’autorisation `Mail-Advanced.ReadWrite.All` dans l’application Entra pour Proofpoint Essentials avant le 31 décembre 2026 et faites accorder le consentement administrateur. Après le déploiement, vérifiez la date d’expiration désormais correctement affichée du Azure Client Secret ainsi que la Safe Senders List afin d’y repérer d’éventuelles entrées avec des adresses de votre propre domaine. Avant un Archive Import, vérifiez si certains fichiers EML dépassent la limite de 375 Mo.

## Sources

1.  [Proofpoint Essentials: Notes de version](https://help.proofpoint.com/Essentials/Additional_Resources/Release_Notes): entrées du 14 décembre 2026 (déploiement jusqu’au 18 décembre 2026, limite dans Archive Import, cinq correctifs) et du 12 novembre 2026 (autorisation `Mail-Advanced.ReadWrite.All` à partir du 1er janvier 2027).

2.  [Microsoft 365 Developer Blog: Graph API updates to sensitive email properties](https://devblogs.microsoft.com/microsoft365dev/graph-api-updates-to-sensitive-email-properties/): application à partir du 31 décembre 2026, autorisations Mail-Advanced avec consentement administrateur, aucun report mentionné.
