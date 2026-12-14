---
title: "Messagerie vocale Teams par e-mail : nouvel expéditeur et nouvel objet dès mars 2027 (MC1511072)"
navTitle: "Expéditeur de la messagerie vocale"
description: "Microsoft modifie la remise des messages vocaux Teams par e-mail : l’expéditeur sera désormais « Microsoft Teams » depuis le domaine du tenant, et les données de l’appelant seront déplacées dans l’objet. Cet article indique qui est concerné, comment vérifier les règles de transport, les listes d’autorisation et les automatisations, ainsi que les adaptations à effectuer avant mars 2027."
date: "2026-11-02"
kategorie: "Microsoft Teams"
timeToRead: "4 min de lecture"
themen:
  - microsoft-teams
  - microsoft-365-exchange
produkte:
  - "teams"
  - "exchange-online"
protokolle:
  - "smtp"
  - "mail-auth"
  - "powershell"
hauptthema: "microsoft-teams"
slug: "messagerie-vocale-teams-par-e-mail-nouvel-expediteur-et-nouvel-objet-a-partir-de-mars-2027"
translationId: "article-b75c975f086dd0d5"
translationOf: teams-voicemail-mail-absender
translationSourceHash: ddbc06c9b49d9b2e00de62634a00742ce270f37f680a7519d25e575abbb6f8e4
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T03:22:18.935Z
translationReview: automatic
aktualisiert: 2026-12-13
url: https://rafaelpfister.ch/fr/blog/messagerie-vocale-teams-par-e-mail-nouvel-expediteur-et-nouvel-objet-a-partir-de-mars-2027
---

Avec le message du Centre de messages MC1511072 du 16 octobre 2026, Microsoft annonce une nouvelle méthode de remise des e-mails de messagerie vocale Teams. Selon le plan actuel, le déploiement débutera début mars 2027 et devrait être achevé d’ici fin juin 2027 ; Microsoft se réserve le droit de reporter ces dates et prévoit de communiquer les échéances définitives ainsi que les éventuelles actions requises de la part des clients dans un message ultérieur. L’objectif est de prendre en charge les domaines d’expéditeur personnalisés (Bring Your Own Domain), afin que les e-mails de messagerie vocale soient soumis aux stratégies SPF, DKIM et DMARC de l’organisation.

## Ce qui change

Le champ « De » ne contiendra désormais ni le nom, ni le numéro de téléphone, ni l’adresse e-mail de l’appelant. Ces informations figureront désormais dans l’objet et continueront d’apparaître dans le corps du message. L’affichage dans Teams reste inchangé.

| Caractéristique | Aujourd’hui | Après le déploiement |
|---|---|---|
| Expéditeur (messagerie vocale personnelle) | Nom ou numéro de l’appelant | `"Microsoft Teams" no-reply@<Standard-Tenant-Domain>` ou domaine personnalisé, s’il est configuré |
| Domaine de l’expéditeur | `skype.voicemail.microsoft.com` pour les appels PSTN, domaine du tenant pour les appels Teams à Teams | Domaine par défaut du tenant ou domaine personnalisé |
| Objet (messagerie vocale personnelle) | `Voice mail (22 seconds)` | `Identified: John Smith (+19371817273) - Voicemail (00:22)` ou `Unidentified: +19371817273 - Voicemail (00:22)` |
| File d’attente des appels (messagerie vocale partagée) | `Shared Voicemail (<CQ-Name>)` | Teams à Teams : `John Smith - Shared voicemail in <CQ-Name> (00:05)`; PSTN : avec contact Entra `John Smith (+37251223123) - Shared voicemail in <CQ-Name> (00:05)`, sans contact `+37251223123 - Shared voicemail in <CQ-Name> (00:05)` |
| Standard téléphonique automatique (messagerie vocale partagée) | `Shared Voicemail (<AA-Name>)` | Teams à Teams : `John Smith - Shared voicemail in <AA-Name> (00:11)`; PSTN : avec contact Entra `John Smith (+3725122312) - Shared voicemail in <AA-Name> (00:11)`, sans contact `+3725122312 - Shared voicemail in <AA-Name> (00:11)` |

Pour les utilisateurs, cela a deux conséquences visibles : toutes les messageries vocales apparaissent dans la boîte de réception avec le même expéditeur, « Microsoft Teams », et comme l’adresse est une adresse sans réponse, la fonction « Répondre » ne permet plus de joindre l’appelant.

## Qui est concerné

Toutes les organisations utilisant Teams Calling avec la messagerie vocale sont concernées, c’est-à-dire Teams Phone avec Calling Plan, Operator Connect ou Direct Routing, ainsi que les files d’attente des appels et les standards téléphoniques automatiques avec messagerie vocale partagée. Le message ne mentionne aucune restriction liée aux licences ou au cloud ; le déploiement est annoncé dans le monde entier.

Une action est nécessaire partout où un élément dépend de l’expéditeur ou de l’objet actuels :

- règles de transport Exchange qui vérifient `skype.voicemail.microsoft.com`, l’appelant comme expéditeur ou les objets `Voice mail` et `Shared Voicemail`
- entrées dans les listes d’autorisation : Tenant Allow/Block List, autorisations d’usurpation, `AllowedSenderDomains` dans les stratégies anti-spam
- règles de boîte de réception d’utilisateurs et de boîtes aux lettres partagées des files d’attente des appels, qui classent ou transfèrent les messages vocaux selon l’expéditeur ou l’objet
- flux Power Automate, systèmes de tickets et intégrations CRM qui lisent le numéro de téléphone de l’appelant dans l’expéditeur
- passerelles en amont ou en aval (par exemple avec un flux de messagerie centralisé dans un environnement hybride) contenant des règles ou exceptions pour le domaine de messagerie vocale

## Comment vérifier si vous êtes concerné

Les requêtes suivantes s’exécutent dans une session PowerShell Exchange Online (`Connect-ExchangeOnline`).

### Rechercher les règles de transport

```powershell
$muster = 'skype\.voicemail|voice ?mail|shared voicemail'
Get-TransportRule |
  Where-Object { ($_ | Format-List * | Out-String) -match $muster } |
  Select-Object Name, State, Priority
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `$muster` | Expression régulière pour le domaine d’expéditeur actuel et les textes d’objet actuels |
| `Format-List *` | Affiche toutes les propriétés de la règle afin de rechercher également dans les conditions et exceptions |
| `Out-String` | Convertit la sortie en texte auquel `-match` est appliqué |
| `Select-Object Name, State, Priority` | Affiche uniquement le nom, le statut et l’ordre des règles trouvées |

</details>

Pour chaque règle trouvée, vérifiez les conditions telles que `FromAddressContainsWords`, `SenderDomainIs` ou `SubjectContainsWords`.

### Listes d’autorisation et stratégies anti-spam

```powershell
Get-TenantAllowBlockListItems -ListType Sender |
  Where-Object Value -match 'voicemail'
Get-TenantAllowBlockListSpoofItems |
  Where-Object SpoofedUser -match 'voicemail'
Get-HostedContentFilterPolicy |
  Select-Object Name, AllowedSenderDomains, AllowedSenders
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-ListType Sender` | Lit les entrées d’expéditeur de la Tenant Allow/Block List |
| `Where-Object Value -match 'voicemail'` | Filtre les entrées dont la valeur contient le domaine de messagerie vocale |
| `Get-TenantAllowBlockListSpoofItems` | Liste les autorisations et blocages d’usurpation |
| `AllowedSenderDomains, AllowedSenders` | Autorisations directement dans les stratégies anti-spam |

</details>

### Déterminer le volume réel de messages

Le suivi des messages montre si et où les messages vocaux sont actuellement remis :

```powershell
Get-MessageTraceV2 -StartDate (Get-Date).AddDays(-10) -EndDate (Get-Date) -ResultSize 5000 |
  Where-Object { $_.SenderAddress -like '*@skype.voicemail.microsoft.com' -or $_.Subject -match 'voice ?mail' } |
  Group-Object RecipientAddress | Sort-Object Count -Descending |
  Select-Object Count, Name
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-StartDate` / `-EndDate` | Période de recherche ; Exchange Online fournit au maximum les 90 derniers jours, et au plus 10 jours par requête |
| `-ResultSize 5000` | Nombre maximal de résultats par requête |
| `Where-Object …` | Conserve les e-mails provenant du domaine de messagerie vocale PSTN ou avec un objet de messagerie vocale |
| `Group-Object RecipientAddress` | Compte les messages vocaux par destinataire |

</details>

La liste des destinataires indique quelles boîtes aux lettres et boîtes aux lettres partagées reçoivent des messages vocaux. Il est utile d’y examiner les règles de boîte de réception (`Get-InboxRule -Mailbox <Adresse>`) et les flux connectés.

## Ce qu’il faut faire

1.  Adapter les règles pour utiliser l’objet plutôt que l’expéditeur : orientez les nouvelles conditions vers les futurs modèles d’objet `- Voicemail (` et `- Shared voicemail in `. Jusqu’à ce que le déploiement atteigne votre tenant, conservez en parallèle l’ancienne et la nouvelle condition.

2.  Supprimer les autorisations pour `skype.voicemail.microsoft.com` après le déploiement. Les e-mails provenant du domaine de votre propre tenant n’ont besoin d’aucune exception ; une autorisation pour votre propre domaine constituerait un risque de sécurité, car elle faciliterait l’usurpation.

3.  Adapter les automatisations qui lisent le numéro de l’appelant dans l’expéditeur. Le numéro figurera désormais entre parenthèses dans l’objet ou, pour les appelants inconnus, directement après `Unidentified:`.

4.  Préparer votre propre domaine d’expéditeur : Microsoft annonce qu’il fournira les instructions de configuration pour l’envoi depuis un domaine personnalisé dans le message de suivi. Si DMARC est défini sur `p=reject` pour ce domaine, SPF et DKIM doivent couvrir l’envoi depuis Exchange Online, faute de quoi les messages vocaux seront placés en quarantaine.

5.  Informer les utilisateurs et le service desk : expéditeur « Microsoft Teams », données de l’appelant dans l’objet, et impossibilité de répondre à l’appelant par e-mail.

## Historique des modifications

- **13 décembre 2026 :** Correction : les nouveaux modèles d’objet pour la messagerie vocale partagée diffèrent selon qu’il s’agit d’un appel Teams à Teams ou PSTN, ainsi que selon qu’un contact Entra est trouvé.

## Sources

1.  [MC1511072: Microsoft Teams: Upcoming change to voicemail message delivery by email](https://mc.merill.net/message/MC1511072): texte archivé du message du Centre de messages avec le calendrier et la comparaison entre l’expéditeur et l’objet actuels et futurs.

2.  [Microsoft Learn: Get-MessageTraceV2](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/get-messagetracev2): paramètres et limites du suivi des messages dans Exchange Online.

3.  [Microsoft Learn: Get-TenantAllowBlockListItems](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/get-tenantallowblocklistitems): lecture de la Tenant Allow/Block List.

4.  [Microsoft Learn: Set up voicemail for Teams](https://learn.microsoft.com/en-us/microsoftteams/set-up-phone-system-voicemail): principes de base de la messagerie vocale Teams et de sa remise par e-mail.
