---
title: "Outlook.com a rejeté des e-mails sans enregistrement DMARC : erreur AS9031519"
navTitle: "Outlook.com : AS9031519"
description: "Du 5 au 9 novembre 2026, Outlook.com, Hotmail et Live ont rejeté les messages provenant de domaines sans enregistrement DMARC avec l’erreur 550 5.7.1 et la mention AS9031519, même pour de faibles volumes d’envoi. Microsoft a retiré la règle antispam erronée. Ce que les opérateurs ont mesuré, comment vérifier votre propre domaine et ce que révèle l’indice de sécurité des e-mails pour les communes suisses."
date: "2026-11-10"
kategorie: "SMTP et flux de messagerie"
timeToRead: "8 min de lecture"
themen:
  - smtp-mailflow
  - microsoft-365-exchange
hauptthema: "smtp-mailflow"
produkte:
  - "exchange-online"
protokolle:
  - "mail-auth"
  - "dns"
  - "smtp"
  - "troubleshooting"
related:
  - dns-records-e-mail-stolpersteine
  - microsoft-365-compauth-reason-codes
slug: "outlook-com-rejette-les-e-mails-sans-enregistrement-dmarc-erreur-as9031519"
translationId: "article-84656f0bf3da2006"
translationOf: outlook-com-dmarc-ablehnung-as9031519
translationSourceHash: 7eb25d0198524295a5139024e4b3a8f0c4d749e29bd94b14d1e8f03abb6ebf1e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-21T03:22:49.535Z
translationReview: required
aktualisiert: 2026-12-20
url: https://rafaelpfister.ch/fr/blog/outlook-com-rejette-les-e-mails-sans-enregistrement-dmarc-erreur-as9031519
---

# Outlook.com a rejeté des e-mails sans enregistrement DMARC : erreur AS9031519

Du 5 au 9 novembre 2026, Outlook.com, Hotmail, Live et MSN ont rejeté une partie des messages provenant de domaines sans enregistrement DMARC avec l’erreur suivante :

```text
550 5.7.1 Message rejected: Message lacks SPF/DKIM/DMARC Auth Records
(AS9031519)
```

Microsoft a retiré la modification apportée aux règles antispam et confirmé le rétablissement du flux de messagerie.

## Ce que Microsoft documente

Les directives Postmaster d’Outlook.com ne contiennent toujours que la règle du 5 mai 2025 : les domaines qui envoient plus de 5 000 messages par jour à des comptes Outlook.com doivent satisfaire SPF et DKIM et publier un enregistrement DMARC avec au moins `p=none`, aligné via SPF ou DKIM. Les messages qui ne remplissent pas ces conditions arrivent d’abord dans le dossier Courrier indésirable, puis peuvent être rejetés avec l’erreur suivante :

```text
550; 5.7.515 Access denied, sending domain [SendingDomain] does not meet
the required authentication level.
```

Pour tous les autres expéditeurs, la même page ne formule qu’une recommandation. La mention `AS9031519` et le texte d’erreur `Message lacks SPF/DKIM/DMARC Auth Records` n’apparaissent ni dans les directives Postmaster ni dans l’article de support concernant 5.7.515.

Dans Microsoft Q&A, un modérateur identifié comme « Microsoft External Staff » a confirmé après la fin de l’incident qu’une modification des règles antispam avait classé à tort des messages légitimes comme des violations SPF. Microsoft a retiré cette modification et l’état indiqué était « Service Restored ». La directive Postmaster publique ne mentionne toujours aucune obligation générale de DMARC pour les expéditeurs à faible volume.

## Ce que les opérateurs ont mesuré

Les données les plus solides proviennent de fournisseurs de messagerie qui ont analysé leurs journaux et publié leurs résultats sur la liste de diffusion mailop ainsi que dans leurs propres articles de blog (MailRoute, Mythic Beasts, MXroute, Fastmail, one.com, EasyDMARC). Pour la période de l’incident, les observations concordent :

- **Déclencheur :** Le domaine expéditeur ne possédait pas d’enregistrement DMARC. SPF et DKIM étaient valides et alignés dans les cas documentés. Le texte d’erreur cite certes les trois mécanismes, mais les rejets concernaient des domaines sans enregistrement DMARC.
- **Volume :** Des domaines n’envoyant que quelques messages par semaine ont également été touchés, bien en dessous du seuil de 5 000 par jour.
- **Destinataires :** Seules les boîtes aux lettres grand public étaient concernées (outlook.com, hotmail.com, live.com, msn.com et des variantes nationales comme hotmail.de ou outlook.be). Selon les rapports disponibles, les tenants Exchange Online destinataires n’ont pas rejeté les messages avec cette erreur.
- **Irrégulier :** Seule une partie des messages était rejetée. Un nouvel envoi du même message pouvait aboutir.
- **Résolution :** Un enregistrement avec `v=DMARC1; p=none` suffisait dans les cas documentés. Après sa publication, Outlook.com recommençait à accepter les messages après quelques minutes à environ une heure et demie.

Deux analyses précisent davantage le déclencheur : chez one.com, seuls les domaines pour lesquels la requête de `_dmarc.<domain>` se terminait par `NXDOMAIN` étaient rejetés. Les domaines pour lesquels le nom existait mais aucun enregistrement TXT n’était présent (`NOERROR` sans réponse) n’y étaient pas concernés. MXroute a trouvé dans un journal 367 domaines expéditeurs rejetés, dont 286 avec `NXDOMAIN` sur `_dmarc`. Cette délimitation repose sur les données d’opérateurs individuels et n’est pas définitivement établie.

Microsoft a confirmé par la suite qu’une modification des règles antispam avait provoqué les rejets, l’a retirée et a rétabli le flux de messagerie.

## Cas particulier : Microsoft 365 comme expéditeur

Les tenants Microsoft 365 ont été touchés de manière disproportionnée en tant qu’expéditeurs. Microsoft 365 ne crée pas d’enregistrement DMARC pour un domaine propre et, tant que DKIM n’est pas activé pour le domaine, Exchange Online signe avec le domaine `onmicrosoft.com` du tenant. Le rapport de non-remise encapsulait en outre le rejet dans un second code d’état faisant référence à SPF :

```text
550 5.7.23 The message was rejected because of Sender Policy Framework
violation -> 550 5.7.1 Message rejected: Message lacks SPF/DKIM/DMARC
Auth Records (AS9031519)
```

Dans ces cas, l’enregistrement SPF était généralement correct. L’erreur interne après la flèche était déterminante.

## Vérifier son propre domaine

L’enregistrement TXT est interrogé sous `_dmarc.<domain>` :

```bash
dig +short TXT _dmarc.example.com
```

```powershell
Resolve-DnsName -Type TXT -Name _dmarc.example.com
```

<details class="options-details">
<summary>Explication des options</summary>

| Option | Effet |
|---|---|
| `+short` | `dig` affiche uniquement le contenu de l’enregistrement |
| `TXT` ou `-Type TXT` | Type d’enregistrement interrogé |
| `_dmarc.example.com` ou `-Name` | Nom interrogé : le libellé `_dmarc` avant le domaine expéditeur |

</details>

Une sortie vide avec `dig +short` ou l’erreur `DNS name does not exist` avec `Resolve-DnsName` signifie qu’aucun enregistrement DMARC n’existe. Pour les sous-domaines : si `news.example.com` envoie des messages et ne possède pas son propre enregistrement, l’enregistrement du domaine organisationnel `example.com` s’applique conformément à la RFC 7489.

Le [contrôle DNS des e-mails](https://rafaelpfister.ch/tools/mail-check) de cette page vérifie DMARC avec SPF, DKIM et l’alignement en une seule opération.

## Mesure immédiate et étapes suivantes

Pendant l’incident, cette entrée a rétabli la distribution vers Outlook.com dans les cas documentés :

```text
_dmarc.example.com.  3600  IN  TXT  "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com"
```

`p=none` ne modifie pas le traitement de vos e-mails chez les autres destinataires et peut donc être publié sans préparation. La balise `rua` n’était pas nécessaire à l’acceptation par Outlook.com durant l’incident. Sans `rua`, toutefois, aucun rapport agrégé n’est demandé, et sans ces rapports, il manque la base de toute étape ultérieure. L’adresse doit correspondre à une boîte aux lettres ou à un service d’analyse qui traite les rapports XML.

`p=none` ne protège pas le domaine contre les abus. Durant l’incident, l’enregistrement ne remplissait que la condition d’acceptation appliquée par erreur. Pour une protection efficace, procédez comme suit :

1. Recenser tous les systèmes qui envoient avec le domaine (serveur de messagerie, service de newsletter, ERP, boutique en ligne, scanner).
2. Maintenir SPF complet et valide pour ces systèmes, avec au plus dix recherches DNS.
3. Activer DKIM avec son propre domaine, dans Microsoft 365 pour chaque domaine via le portail Defender.
4. Analyser les rapports agrégés pendant quelques semaines et corriger les sources non alignées.
5. Relever la politique à `p=quarantine`, puis à `p=reject`.

Le [guide pour les administrateurs DNS](https://rafaelpfister.ch/blog/dns-records-e-mail-stolpersteine) décrit les erreurs fréquentes lors de la publication de ces enregistrements (enregistrements SPF en double, clés DKIM trop longues, nom de zone ajouté automatiquement).

## L’effet en Suisse : 152 communes en cinq jours

L’[indice de sécurité des e-mails Suisse](https://dns-drift.com/) vérifie chaque nuit les enregistrements DNS de 3 364 organisations suisses, dont 2 078 communes. Le [journal des modifications](https://dns-drift.com/aenderungen) montre depuis le 6 novembre une vague de nouveaux enregistrements DMARC publiés. La date indiquée est celle de la comparaison nocturne.

| Comparaison | Organisations nouvellement dotées d’un enregistrement DMARC | dont communes |
|---|---|---|
| 19 octobre au 5 novembre | au plus 5 par jour | au plus 4 par jour |
| 6 novembre | 4 | 4 |
| 7 novembre | 22 | 21 |
| 8 novembre | 1 | 1 |
| 9 novembre | 2 | 2 |
| 10 novembre | 140 | 124 |

En cinq jours, 169 organisations ont publié pour la première fois un enregistrement DMARC, dont 152 communes. Le nombre d’organisations sans DMARC dans l’indice est passé de 817 à 650. Le calendrier coïncide avec les rejets chez Outlook.com. Je n’ai pas demandé les raisons aux communes elles-mêmes.

Les enregistrements présentent les caractéristiques suivantes :

- **Politique :** 139 des 152 communes ont défini `p=none`, cinq `p=quarantine`, trois `p=reject`. Pour cinq d’entre elles, l’enregistrement se limite à `v=DMARC1` sans balise `p=`, et est donc invalide.
- **Rapports :** 114 enregistrements contiennent exclusivement `v=DMARC1; p=none`. Au total, 124 des 152 communes n’ont renseigné aucune adresse `rua` et ne reçoivent donc aucun rapport.
- **Changements centralisés :** Les modifications sont regroupées. Le 10 novembre, 32 communes genevoises se sont ajoutées, dont les serveurs de messagerie fonctionnent tous sous `acg-geneve.ch`, ainsi que 26 communes zurichoises et 19 communes fribourgeoises. Le 7 novembre, il s’agissait de huit communes nidwaldiennes et de sept communes tessinoises. Le regroupement par serveur de messagerie et par canton indique que des prestataires informatiques ont défini les enregistrements pour toutes les communes qu’ils gèrent en une seule opération.

Durant l’incident, ces enregistrements ont suffi dans les cas documentés pour la distribution vers Outlook.com. Ils ne protègent pas encore les domaines communaux contre les expéditeurs falsifiés : sans `rua`, aucun rapport agrégé n’est demandé pour préparer un relèvement ultérieur de la politique. À ce moment-là, 537 des 2 078 communes de l’indice ne possédaient toujours pas d’enregistrement DMARC.

## Mise en contexte

Microsoft a retiré la règle antispam erronée. Les exigences publiées pour les expéditeurs à fort volume restent inchangées : depuis mai 2025, Microsoft exige SPF, DKIM et DMARC des domaines qui envoient plus de 5 000 messages quotidiens à Outlook.com, et recommande ces mécanismes à tous les expéditeurs. L’incident montre qu’un enregistrement DMARC avec `p=none` et `rua` constitue aussi une base pertinente pour les petits expéditeurs. Il permet d’analyser les sources d’envoi avant de relever la politique à `quarantine` ou `reject`.

## Historique des modifications

- **20 décembre 2026 :** Correction : AS9031519 n’était pas une nouvelle obligation générale de DMARC pour les petits expéditeurs. Microsoft a retiré la règle antispam erronée et confirmé le rétablissement du flux de messagerie.

## Sources

1.  [Outlook.com Postmaster: Policies, Practices, and Guidelines](https://substrate.office.com/ip-domain-management-snds/postmaster/Policies) : Exigences officielles pour les expéditeurs ; mentionne le seuil de 5 000 messages par jour, l’erreur 5.7.515 et la recommandation destinée à tous les expéditeurs.

2.  [Microsoft Support: Fix NDR error 550 5.7.515 in Outlook.com](https://support.microsoft.com/en-us/outlook/fix-ndr-error-550-5-7-515-in-outlook-com) : Article de support sur l’erreur documentée pour les expéditeurs à fort volume.

3.  [Microsoft Q&A: SPF Validation Error](https://learn.microsoft.com/en-us/answers/questions/6063210/spf-validation-error) : Discussion de forum avec réponses de modérateurs sur l’incident et la règle antispam retirée ; renvoie au message de santé du service EX1545193.

4.  [MailRoute: Outlook.com Rejected Mail From Domains Without DMARC](https://mailroute.net/blog/outlook-rejecting-email-without-dmarc) : Analyse des journaux sortants d’un fournisseur de messagerie sur l’incident du 5 au 9 novembre 2026 et le retrait de la règle antispam.

5.  [Mythic Beasts: Microsoft are rejecting your mail](https://www.mythic-beasts.com/blog/2026/11/09/microsoft-are-rejecting-your-mail/) : Rapport d’hébergeur avec plus de 500 rejets le premier jour et résolution par `p=none`.

6.  [mailop: Microsoft requiring DMARC now or just us?](https://www.mail-archive.com/mailop@mailop.org/msg27569.html) : Fil de discussion de la liste de diffusion des opérateurs avec les mesures de MXroute, Fastmail et one.com, notamment la délimitation à `NXDOMAIN`.

7.  [EasyDMARC: Microsoft Briefly Rejected Mail From Domains Without DMARC](https://easydmarc.com/blog/microsoft-rejecting-emails-without-dmarc/) : Test reproduit avec SPF et DKIM valides et alignés, sans enregistrement DMARC, ainsi que des indications sur le retrait de la règle antispam.

8.  [heise online: Outlook.com: Die Mail ist echt und sie kommt trotzdem nicht an](https://www.heise.de/news/Outlook-com-Die-Mail-ist-echt-und-sie-kommt-trotzdem-nicht-an-11517776.html) : Résumé en langue allemande des rapports du 9 novembre 2026.

9.  [RFC 7489: Domain-based Message Authentication, Reporting, and Conformance (DMARC)](https://datatracker.ietf.org/doc/html/rfc7489) : Spécification, notamment concernant la détermination de l’enregistrement via le domaine organisationnel.

10.  [Indice de sécurité des e-mails Suisse : journal des modifications](https://dns-drift.com/aenderungen) : Modifications quotidiennes des enregistrements DNS de 3 364 organisations suisses ; source des chiffres concernant les communes.
