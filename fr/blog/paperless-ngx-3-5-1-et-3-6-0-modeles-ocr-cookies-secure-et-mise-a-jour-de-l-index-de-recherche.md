---
title: "Paperless-ngx 3.5.1 et 3.6.0 : modèles OCR, cookies Secure et mise à jour de l’index de recherche"
navTitle: "Paperless-ngx 3.6.0"
description: "Paperless-ngx 3.6.0 introduit les modèles OCR et l’option PAPERLESS_COOKIE_SECURE, reconstruit l’index de recherche avec tantivy 0.27 et corrige des erreurs liées aux verrous, aux téléversements et aux appels d’API. Mettez à jour vers la version 3.6.0, vérifiez l’option de cookie en cas d’accès exclusivement HTTPS et planifiez la réindexation nécessaire."
date: "2026-12-11"
kategorie: "Paperless-ngx"
timeToRead: "6 min de lecture"
themen:
  - paperless-ngx
produkte:
  - "paperless-ngx"
protokolle:
  - "releases"
slug: "paperless-ngx-3-5-1-et-3-6-0-modeles-ocr-cookies-secure-et-mise-a-jour-de-l-index-de-recherche"
translationId: article-5e7eaf764beff600
translationOf: paperless-ngx-3-6-0
url: https://rafaelpfister.ch/fr/blog/paperless-ngx-3-5-1-et-3-6-0-modeles-ocr-cookies-secure-et-mise-a-jour-de-l-index-de-recherche
translationSourceHash: b699c993611ae85066c1e2627f38aa26c8a9f29863f4c31028e69eb04092d88e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-12T03:19:15.857Z
translationReview: automatic
---

# Paperless-ngx 3.5.1 et 3.6.0 : modèles OCR, cookies Secure et mise à jour de l’index de recherche

Paperless-ngx 3.5.1 est paru le 18 novembre 2026, et la version 3.6.0 le 11 décembre 2026. La version corrective résout des erreurs dans le chat IA, dans les tâches sans journal d’audit et lors du traitement en masse. La version 3.6.0 ajoute les modèles OCR, peut marquer les cookies de session, CSRF et de langue comme Secure, et comprend une réindexation forcée après la mise à jour de tantivy. Elle corrige également, entre autres, des blocages lors de la modification et du traitement simultanés de documents. Ces mises à jour s’adressent aux exploitants de Paperless-ngx 3.x. L’état précédent est décrit dans l’article [Paperless-ngx 3.4.1, 3.4.2 et 3.5.0 : ALLOWED_HOSTS plus strict, OIDC-2FA corrigée, opérations en masse asynchrones](/blog/paperless-ngx-3-5-0).

## Aperçu des versions

| Version | Date | Type | Points principaux |
|---|---|---|---|
| 3.5.1 | 18.11.2026 | Version corrective | Ajustement du streaming du chat, correctif pour les tâches sans journal d’audit, conservation de la sélection lors du traitement en masse mis en file d’attente |
| 3.6.0 | 11.12.2026 | Version fonctionnelle | Modèles OCR, `PAPERLESS_COOKIE_SECURE`, tantivy 0.27 avec réindexation, correctifs pour les verrous, les téléversements, le cache Redis et l’API |

## 3.5.1 : chat et traitement en masse

La version 3.5.1 ajuste le timing du streaming du chat et corrige le streaming des réponses du chat IA sous ASGI. Un autre correctif empêche les tâches d’utiliser `set_actor` lorsque le journal d’audit est désactivé. Après la mise en file d’attente d’une opération en masse, la sélection est conservée dans le traitement en masse. Les notes de version ne mentionnent ni avis de sécurité ni problèmes connus.

## 3.6.0 : modèles OCR pour des documents similaires

Les modèles OCR lisent du texte dans des zones définies d’un document et inscrivent le résultat dans un champ personnalisé, le titre, le numéro de série d’archivage ou la date de création. Chaque modèle dispose d’un mécanisme de correspondance qui décide, à partir du contenu du document, s’il doit être appliqué automatiquement. Pour une utilisation exclusivement manuelle, `None` est prévu comme correspondance.

Les zones se rapportent à la page du document d’exemple. Les modèles conviennent donc surtout aux documents ayant une mise en page identique. Si plusieurs modèles correspondent, le premier par ordre alphabétique renseigne une valeur ; les modèles suivants ne l’écrasent pas. L’OCR de zone lancé manuellement ou en masse écrase les champs qu’il renseigne. Si une zone ne fournit aucune valeur, le champ reste inchangé. La gestion nécessite les autorisations pour les modèles OCR ; pour les exécuter, un utilisateur doit être autorisé à modifier les documents concernés et à voir le modèle.

## 3.6.0 : cookies Secure et configuration du proxy

Avec `PAPERLESS_COOKIE_SECURE=<bool>`, les cookies de session, CSRF et de langue peuvent être dotés conjointement de l’attribut Secure. Les navigateurs n’envoient alors ces cookies que via HTTPS. Paperless-ngx recommande ce paramètre lorsque l’accès s’effectue exclusivement via HTTPS, par exemple derrière un proxy inverse avec terminaison TLS. N’activez pas l’option tant que Paperless-ngx doit aussi être accessible via HTTP, car les navigateurs n’enverront pas les cookies ainsi marqués dans ce cas.

La documentation de configuration précise également `PAPERLESS_ALLAUTH_TRUSTED_PROXY_COUNT` : la valeur représente le nombre de sauts de proxy de confiance dans chaque en-tête `X-Forwarded-For`, et non le nombre d’adresses IP. Un en-tête `X-Forwarded-For` ne doit être pris en compte que si les clients non fiables ne peuvent pas accéder directement à Paperless-ngx. La valeur influence également l’adresse utilisée par Django REST Framework pour la limitation des jetons d’API.

Lorsque `PAPERLESS_URL` est défini, Paperless-ngx accepte désormais, en plus de ses noms d’hôtes, les hôtes de bouclage `localhost`, `127.0.0.1` et `[::1]`. D’autres hôtes peuvent toujours être ajoutés avec `PAPERLESS_ALLOWED_HOSTS`. La valeur `*` autorise tous les hôtes.

## 3.6.0 : index de recherche, verrous et autres correctifs

Paperless-ngx met à jour tantivy vers la version 0.27 et reconstruit l’index de recherche. Le nouveau stemmer produit des racines différentes pour certains mots. Le projet augmente donc la version du schéma afin qu’une réindexation soit nécessaire au prochain démarrage. Après la mise à jour, vérifiez l’état de l’index et effectuez au besoin la réindexation documentée.

Un correctif évite les blocages entre les verrous de base de données et le verrou global du système de fichiers. Ils pouvaient survenir avec un nombre suffisant de modifications ou d’ingestions simultanées de documents sur des bases de données utilisant des verrous de ligne. Dans cet état, les opérations d’enregistrement suivantes attendaient derrière le verrou du système de fichiers jusqu’au redémarrage. La modification déplace les déplacements de fichiers après la fin de la transaction de base de données.

Autres correctifs importants pour l’exploitation :

- Les téléversements sont streamés vers le répertoire temporaire au lieu d’être entièrement lus en mémoire.
- Les entrées de cache sont signées afin que les valeurs placées dans Redis ne soient pas désérialisées.
- Les URL d’API non correspondantes et les identifiants de document non numériques renvoient des réponses JSON 404 ; l’activation de TOTP sans secret ni code renvoie HTTP 400.
- La limite de saisie semi-automatique est plafonnée afin qu’une valeur très élevée n’interrompe pas le processus.
- La liste de mots de passe n’est désormais séparée qu’aux retours à la ligne. Cela corrige les problèmes lors de la suppression de mots de passe PDF contenant une virgule.
- Le correctif de limitation des jetons derrière des proxys de confiance complète la configuration de proxy décrite ci-dessus.

Les notes de version mentionnent également des dépendances mises à jour avec des avis de sécurité ouverts. Elles n’attribuent à ces mises à jour ni numéros CVE, ni scores CVSS, ni versions affectées. Une évaluation de sécurité de ces mises à jour de dépendances individuelles reste donc ouverte au 11 décembre 2026.

## Problèmes connus

- **2FA locale avec OIDC malgré AMR `mfa` (3.4.0 à 3.4.2) :** L’erreur documentée dans l’article précédent est corrigée depuis la version 3.5.0.
- **Problèmes connus :** Les notes de version de 3.5.1 et 3.6.0 ne mentionnent aucun problème connu (état au 11 décembre 2026).
- **GHSA-c8f3-pqr2-rr24 :** Cet avis concerne les versions 3.0 à 3.3.2 et est corrigé à partir de 3.3.2. Il ne possède pas d’entrée CVE et a un score CVSS de 4.3 (modéré). La version 3.6.0 n’est pas concernée.

## Procédure recommandée

Mettez à jour vers la version 3.6.0. Créez auparavant une sauvegarde avec le Document Exporter ; les jetons d’API n’y sont pas inclus et doivent être recréés après une importation. Dans une installation Docker, arrêtez la pile, récupérez l’image avec `docker compose pull` puis redémarrez-la. `docker compose up` exécute les nouvelles migrations de base de données. Pour une installation Bare Metal, la documentation exige, avant de décompresser une nouvelle version, de supprimer l’arborescence source existante à l’exception des répertoires persistants et de la configuration ; mettez ensuite à jour les dépendances Python. Si nécessaire, effectuez la réindexation avec `python3 manage.py document_index reindex --if-needed` dans le répertoire `src`. Avant le redémarrage, vérifiez si `PAPERLESS_COOKIE_SECURE` correspond à l’accès HTTPS et si le nombre de sauts de proxy de confiance est correctement défini.

## Sources

1.  [GitHub : Paperless-ngx Release v3.5.1](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.5.1): Notes de version sur le streaming du chat, le journal d’audit et le traitement en masse.

2.  [GitHub : Paperless-ngx Release v3.6.0](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.6.0): Fonctionnalités, corrections de bugs et mises à jour de dépendances.

3.  [API GitHub : Release v3.5.1](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases/tags/v3.5.1): Date de publication et texte complet de la version.

4.  [API GitHub : Release v3.6.0](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases/tags/v3.6.0): Date de publication et texte de la version.

5.  [Paperless-ngx : documentation de configuration 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/configuration.md): `PAPERLESS_COOKIE_SECURE`, hôtes autorisés et sauts de proxy.

6.  [Paperless-ngx : documentation d’utilisation 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/usage.md): Fonctionnement, correspondance et autorisations des modèles OCR.

7.  [GitHub : Pull Request #14989](https://github.com/paperless-ngx/paperless-ngx/pull/14989): tantivy 0.27, racines de mots modifiées et réindexation forcée.

8.  [GitHub : Pull Request #14765](https://github.com/paperless-ngx/paperless-ngx/pull/14765): Cause et correctif des blocages lors de la modification et du traitement simultanés.

9.  [Paperless-ngx : documentation d’administration 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/administration.md): Sauvegarde, mise à jour Docker, mise à jour Bare Metal et réindexation.

10.  [GitHub Security Advisory GHSA-c8f3-pqr2-rr24](https://github.com/paperless-ngx/paperless-ngx/security/advisories/GHSA-c8f3-pqr2-rr24): Versions affectées et corrigées, ainsi que score CVSS.
