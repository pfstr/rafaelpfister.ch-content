---
title: "PostHog réinitialise les Personal API Keys : vérifier la notification, remplacer la clé, détecter les pannes"
navTitle: "Réinitialisation des clés PostHog"
description: "PostHog informe ses clients d’un incident de sécurité et réinitialise par précaution les Personal API Keys. Le fabricant n’a pas encore publié de communication publique. Cet article distingue les informations de la notification de ce qui peut être vérifié publiquement et décrit les étapes : vérifier la notification, inventorier les clés, en créer de nouvelles avec le scope minimal et rendre visibles les pannes silencieuses dans les automatisations."
date: "2026-12-09"
kategorie: "Cloudflare"
timeToRead: "7 min de lecture"
themen:
  - cloudflare-workers
produkte:
  - "cloudflare-workers"
protokolle:
  - "haertung"
  - "apis"
hauptthema: "cloudflare-workers"
slug: "posthog-reinitialise-les-personal-api-keys-verifier-la-notification-remplacer-la-cle-detecter"
translationId: article-23be33056892c527
translationOf: posthog-api-key-reset
url: https://rafaelpfister.ch/fr/blog/posthog-reinitialise-les-personal-api-keys-verifier-la-notification-remplacer-la-cle-detecter
translationSourceHash: 37db4b8741ad1d1e3fb57c615c1c9c481b53eb911c0b083c0e5dbf3fbef32135
translationModel: gpt-5.6-terra
translatedAt: 2026-12-09T09:42:15.920Z
translationReview: automatic
---

# PostHog réinitialise les Personal API Keys : vérifier la notification, remplacer la clé, détecter les pannes

Depuis début décembre 2026, PostHog envoie des avis de sécurité à ses clients et réinitialise par précaution les Personal API Keys. J’ai également reçu la notification : dans mon cas, un Cloudflare Worker récupère une fois par jour des données de web analytics via la Query API, et cette clé est précisément concernée. Je n’ai trouvé aucune communication publique de PostHog concernant l’incident jusqu’au 9 décembre 2026. Les informations suivantes proviennent donc de la notification aux clients et sont signalées comme telles.

## L’essentiel en bref

| Caractéristique | Information |
|---|---|
| Source | Notification client de PostHog par e-mail, identifiant interne INC-1107 ; aucun avis public (au 9 décembre 2026) |
| Incident selon PostHog | Le 16 novembre 2026, un attaquant a pu lire de petites parties de la mémoire vive des serveurs PostHog via une erreur dans une bibliothèque open source |
| Potentiellement concernés | Personal API Keys et autres données issues de requêtes traitées à ce moment-là ; sessions de connexion désormais expirées |
| Corrigé selon PostHog | sur tous les services concernés au plus tard le 6 décembre 2026 à 21:29 UTC |
| Indices d’exfiltration | selon PostHog, aucun, ni pour les clés, ni pour les événements ou autres données produit |
| Conséquence pour les clients | les Personal API Keys réinitialisées ne sont plus valides ; les automatisations qui les utilisent échouent jusqu’à ce qu’une nouvelle clé soit configurée |
| Non concerné | la clé de projet (`phc_…`) dans le snippet de tracking ; elle est publique et destinée uniquement à l’envoi d’événements |

## Ce que PostHog indique

Selon la notification, PostHog utilise une bibliothèque open source pour établir des connexions aux bases de données des clients. Une erreur dans cette bibliothèque permettait à une base de données contrôlée par l’attaquant de lire de petites parties de la mémoire vive des serveurs PostHog. Cette mémoire pouvait contenir des Personal API Keys et d’autres données provenant de requêtes traitées simultanément. PostHog indique avoir bloqué les comptes de l’attaquant et réinitialise toutes les clés utilisées durant la période concernée. Un e-mail distinct devrait suivre pour chaque clé réinitialisée.

PostHog recommande trois mesures : remplacer les clés réinitialisées, modifier par précaution les mots de passe et les clés des sources de données connectées, et examiner le journal d’activité de l’organisation pour détecter des modifications inconnues.

La notification ne mentionne ni la bibliothèque, ni un numéro CVE, ni le nombre de clients concernés. L’incident ne figure pas encore dans la page des Security Advisories du manuel PostHog.

## Ce qui peut être vérifié publiquement

Dans le dépôt public `PostHog/posthog`, plusieurs modifications relatives aux sources du Data Warehouse sont visibles autour de la date de correction mentionnée. Elles correspondent à la notification par leur date et leur contenu. PostHog n’établit pas lui-même ce lien ; cette attribution est mon appréciation.

| Heure (UTC) | Modification |
|---|---|
| 3 décembre 2026 | FreeTDS publie deux avis concernant des erreurs mémoire lors du traitement des réponses serveur, corrigées dans la version 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| 6 décembre 2026, 18:26 | PR #148798 : indicateur permettant de mettre en pause toutes les synchronisations d’un type de source |
| 7 décembre 2026, 10:08 | PR #148862 : la source MSSQL utilise désormais `python-tds` au lieu de `pymssql` et FreeTDS |
| 7 décembre 2026, 15:31 | PR #149029 : traitement plus strict des connexions MSSQL |
| 8 décembre 2026, 22:56 | PR #149766 : le secret d’une source doit être saisi à nouveau si l’URL ou le port change |

FreeTDS est la bibliothèque C par laquelle `pymssql` communique avec Microsoft SQL Server. L’avis GHSA-p7hq-f8v8-57jp décrit une lecture hors limites qu’un serveur préparé peut déclencher. Cela correspond au schéma décrit par PostHog. Il n’est pas confirmé qu’il s’agisse précisément de cette erreur.

## Vérifier la notification avant d’agir

Un e-mail au contenu tel que « Incident de sécurité, veuillez renouveler les API Keys » constitue également un modèle de phishing répandu. Tant que le fabricant ne confirme pas publiquement l’incident, son authenticité ne peut être vérifiée qu’à partir de l’e-mail lui-même et dans l’application.

- **Vérifier les en-têtes :** le domaine de l’expéditeur doit être `posthog.com`, et DKIM ainsi que DMARC doivent être valides (`dkim=pass`, `dmarc=pass` dans l’en-tête `Authentication-Results`).
- **Ne pas utiliser les liens de l’e-mail :** ouvrez PostHog depuis votre favori (`eu.posthog.com` ou `us.posthog.com`) et connectez-vous depuis là.
- **Consulter l’état dans l’application :** sous Settings, Personal API keys, vous pouvez voir quelles clés existent et quand elles ont été utilisées pour la dernière fois. Une clé réinitialisée n’y est plus valide.

Ne saisissez jamais une clé ou un mot de passe dans un formulaire auquel vous accédez via un lien d’e-mail. Une nouvelle clé est créée exclusivement dans l’application PostHog.

## Quelles clés sont concernées

PostHog propose deux types de clés souvent confondues.

| Clé | Préfixe | Usage | Concernée par la réinitialisation |
|---|---|---|---|
| Project API Key | `phc_` | Envoi d’événements ; figure dans le snippet de tracking et est visible dans le navigateur | non |
| Personal API Key | `phx_` | Accès en lecture et écriture à l’API au nom d’un utilisateur, limité par des scopes | oui, si elle a été utilisée durant la période concernée |

Les dommages possibles avec une Personal API Key exfiltrée dépendent de ses scopes. Une clé avec le seul scope `query:read` autorise les requêtes sur les données des projets partagés, mais pas les modifications des projets, utilisateurs ou Feature Flags. Une clé avec un accès complet permet tout ce que l’utilisateur lui-même est autorisé à faire.

## Mesures

### 1. Inventorier les clés

Recherchez tous les emplacements où une Personal API Key est enregistrée : secrets de Cloudflare Workers, secrets GitHub Actions, variables CI, fichiers `.env`, scripts sur des serveurs, outils BI. Dans le code, vous pouvez rechercher le nom de la variable ; la valeur elle-même ne devrait se trouver que dans le stockage de secrets.

```powershell
npx wrangler secret list
```

```powershell
gh secret list --repo <owner>/<repo>
```

Dans mon cas, il n’y avait précisément qu’un emplacement : un secret sur un Worker.

### 2. Créer une nouvelle clé avec le scope minimal

Créez une nouvelle clé dans PostHog sous Settings, Personal API keys. Limitez-la aux scopes dont l’automatisation a réellement besoin et aux projets qu’elle lit. Pour une simple évaluation via la Query API, `query:read` suffit. PostHog n’affiche la valeur qu’une seule fois.

Supprimez ensuite toutes les anciennes clés que vous ne pouvez plus attribuer.

### 3. Remplacer le secret et tester

Avec un Cloudflare Worker, le secret est remplacé sans nécessiter un nouveau déploiement du code. Wrangler demande la valeur de manière interactive ; elle n’apparaît donc pas dans l’historique du shell.

```powershell
npx wrangler secret put POSTHOG_PERSONAL_API_KEY
```

Une requête minimale vers la Query API permet de vérifier si la nouvelle clé fonctionne :

```powershell
$params = @{
  Method      = "Post"
  Uri         = "https://eu.posthog.com/api/projects/<Projekt-ID>/query/"
  Headers     = @{ Authorization = "Bearer $env:POSTHOG_PERSONAL_API_KEY" }
  ContentType = "application/json"
  Body        = '{"query":{"kind":"HogQLQuery","query":"select 1"}}'
}
Invoke-RestMethod @params
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `Method` | Méthode HTTP ; la Query API attend `POST` |
| `Uri` | Point de terminaison de la Query API ; `eu.posthog.com` pour le cloud UE, `us.posthog.com` pour le cloud US, suivi de l’ID numérique du projet |
| `Headers` | La Personal API Key comme token Bearer ; elle est ici lue depuis une variable d’environnement afin qu’elle ne figure pas dans le script |
| `ContentType` | L’API attend du JSON |
| `Body` | Une requête HogQL sans accès aux données (`select 1`), qui vérifie uniquement l’authentification et le scope |

</details>

Une clé valide renvoie un résultat avec la valeur `1`. Une clé réinitialisée renvoie le statut 401, une clé sans scope approprié renvoie 403.

### 4. Vérifier le journal d’activité et les sources de données

Vérifiez dans le journal d’activité de l’organisation les modifications depuis le 16 novembre 2026 que vous ne pouvez pas attribuer : nouveaux membres, nouvelles Personal API Keys, destinations ou exportations modifiées. Si vous avez connecté des sources de données externes dans le Data Warehouse, modifiez leurs mots de passe et leurs clés. Ces identifiants sont stockés chez PostHog et font partie des données traitées dans les requêtes.

## Rendre les pannes silencieuses visibles

Cette réinitialisation m’a révélé une faiblesse dans ma propre automatisation. Le Worker n’envoie un e-mail que si l’analyse contient un élément à signaler. Une erreur lors de la requête était uniquement écrite dans le journal. Avec une clé invalide, le Worker n’aurait donc plus envoyé d’e-mail, ce qui aurait été impossible à distinguer d’une journée sans résultat.

La modification est minime : si l’exécution planifiée échoue, le Worker envoie un bref e-mail avec le message d’erreur. Pour les statuts 401 ou 403, l’objet indique que la clé est invalide.

```ts
ctx.waitUntil(
  runDigest(env).catch(async (err) => {
    console.error("digest failed:", err);
    await reportFailure(env, err).catch((e) =>
      console.error("failure mail failed:", e),
    );
  }),
);
```

Cela vaut pour toute automatisation qui ne signale rien en temps normal : une défaillance de l’authentification nécessite sa propre notification. Un fournisseur peut révoquer une clé à tout moment, que ce soit à cause d’un incident, d’une fuite détectée ou d’une date d’expiration.

## Qualification au regard du droit de la protection des données (Suisse)

Dans cette configuration, PostHog est un sous-traitant. Selon l’art. 24, al. 3 de la loi sur la protection des données (LPD), le sous-traitant informe le responsable du traitement d’une violation de la sécurité des données dans les meilleurs délais. Avec cette notification, PostHog satisfait à cette obligation.

Le responsable du traitement, c’est-à-dire l’exploitant du site web ou de l’application, doit évaluer lui-même si une notification au PFPDT est nécessaire. L’art. 24, al. 1 LPD l’exige lorsque la violation est susceptible d’entraîner un risque élevé pour la personnalité ou les droits fondamentaux des personnes concernées. Les éléments déterminants sont les données accessibles avec la clé et l’existence éventuelle d’indices d’accès. Pour des données de web analytics pseudonymisées sans indice d’exfiltration, un risque élevé n’est généralement pas présent. Documentez cette évaluation par écrit avec la date et sa justification. Pour les responsables du traitement également soumis au RGPD, l’art. 33 RGPD s’applique, avec un délai de 72 heures et un seuil de notification inférieur.

## Sources

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): liste des avis publiés ; l’incident n’y figure pas au 9 décembre 2026.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personal API Keys, scopes et authentification.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): procédure par laquelle PostHog révoque les clés détectées et informe leur propriétaire.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): lecture et écriture hors limites lors du traitement des Compute Results, corrigées dans la version 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): écriture sur la pile pour des valeurs NUMERIC d’une précision de 75 à 77, corrigée dans la version 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): indicateur permettant de mettre en pause toutes les synchronisations d’un type de source.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): migration de la source MSSQL de pymssql et FreeTDS vers python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): traitement plus strict des connexions MSSQL.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): nouvelle saisie du secret lorsqu’une URL ou un port de source est modifié.

10.  [Cloudflare Docs: Secrets](https://developers.cloudflare.com/workers/configuration/secrets/): définir et lister les secrets des Workers.

11.  [Fedlex: loi sur la protection des données (LPD), art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): notification des violations de la sécurité des données.
