---
title: "OneDrive, SharePoint et Teams lors d’un retour, d’un changement de nom et d’une modification de l’UPN : guide pour les administrateurs"
navTitle: "Retour et changement de nom"
description: "Pourquoi OneDrive, SharePoint et Teams affichent des erreurs d’accès, des doublons et des liens non valides après un retour ou un changement de nom, comment résoudre ces cas et comment mettre en place un offboarding qui évite ces problèmes."
date: "2026-12-04"
kategorie: "OneDrive"
timeToRead: "12 min de lecture"
themen:
  - onedrive
  - microsoft-entra
  - microsoft-teams
produkte:
  - "onedrive"
protokolle:
  - "troubleshooting"
  - "powershell"
hauptthema: "onedrive"
startseiteAb: "2026-12-25"
slug: "onedrive-sharepoint-et-teams-lors-d-un-retour-d-un-changement-de-nom-et-d-une-modification-de-l"
translationId: "article-66982eba9dc63ce2"
translationOf: onedrive-wiedereintritt-namenswechsel
url: https://rafaelpfister.ch/fr/blog/onedrive-sharepoint-et-teams-lors-d-un-retour-d-un-changement-de-nom-et-d-une-modification-de-l
translationSourceHash: fa8142060489982b100b00830c82d51dd04b94c2bc9b647873a13b7a8071f8bf
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T09:50:38.438Z
translationReview: automatic
---

# OneDrive, SharePoint et Teams lors d’un retour, d’un changement de nom et d’une modification de l’UPN : guide pour les administrateurs

En bref : OneDrive et SharePoint utilisent en interne l’ID d’un compte, et non son nom. Si un compte est supprimé puis recréé avec le même nom d’utilisateur, Microsoft 365 y voit une nouvelle personne. Si le nom d’utilisateur change, l’URL OneDrive change. Ces deux cas entraînent des erreurs d’accès, des doublons et des liens non valides. La mesure la plus efficace consiste à mettre en place un offboarding qui bloque les comptes au lieu de les supprimer, et à ne modifier l’UPN que lorsque c’est nécessaire.

Ces questions reviennent régulièrement dans la pratique : une collaboratrice revient après un an et n’a plus accès à aucun fichier Teams. Après un mariage, l’application OneDrive dans la barre latérale gauche de Teams ouvre encore le OneDrive sous l’ancien nom, alors que OneDrive dans le navigateur et dans l’Explorateur utilise déjà la nouvelle adresse. Ce guide décrit les causes, les solutions et les mesures préventives pour les cas les plus fréquents.

## Identifiants d’un compte

| Identifiant | Emplacement | Change lors de |
|---|---|---|
| Object ID | Microsoft Entra | Recréation du compte |
| PUID (NameId) | Liste UserInfo de chaque site SharePoint et OneDrive | Recréation du compte |
| `userPrincipalName` (UPN) | Entra, nom de connexion | Changement de nom, changement de domaine |
| URL OneDrive | dérivée de l’UPN, p. ex. `/personal/anna_meier_example_com` | toute modification de l’UPN |
| `ImmutableId` / `sourceAnchor` | Entra, issus de `mS-DS-ConsistencyGuid` ou `objectGUID` dans AD | Recréation du compte AD (hybride) |

Il en résulte deux catégories d’erreurs. Lors d’une recréation, le nom reste identique, mais les ID changent. SharePoint conserve l’ancienne PUID dans ses listes UserInfo et refuse l’accès au nouveau compte. Lors d’une modification de l’UPN, les ID restent identiques, mais l’URL OneDrive change. Les autorisations sont conservées, mais pas les liens et raccourcis enregistrés.

## Scénario 1 : départ et retour

Déroulement typique : le compte est supprimé au départ. Des mois plus tard, la personne revient et reçoit un nouveau compte avec le même UPN.

Symptômes :

- « Accès refusé » sur des sites SharePoint et dans des canaux Teams, bien que la personne appartienne au bon groupe.
- Un nouveau OneDrive avec un suffixe dans l’URL, p. ex. `/personal/anna_meier_example_com1`, tant que l’ancien OneDrive est encore conservé.
- Un second ancien compte avec la même adresse e-mail apparaît sur les sites.
- Les partages accordés à la personne avant son départ s’appliquent à l’ancien objet.

Microsoft désigne cet état comme **Site User ID Mismatch** : la liste UserInfo du site contient l’ancien ID, tandis que le nouveau compte en possède un autre.

### Prévention

Ne supprimez pas immédiatement les comptes lors du départ. Bloquez la connexion, révoquez les sessions et retirez la licence. Si la personne revient, réactivez et attribuez à nouveau une licence au même compte. L’Object ID, la PUID, le OneDrive et les autorisations restent alors inchangés.

Il faut toutefois respecter les règles applicables aux OneDrive sans licence : après 60 jours sans licence, Microsoft met le OneDrive en lecture seule ; après 93 jours, il est archivé. Si la facturation est activée, il reste archivé moyennant des frais ; sans facturation, la suppression commence. Pour les personnes dont le retour est prévisible (maternité, congé sabbatique, emploi saisonnier), il reste néanmoins judicieux de conserver le compte. Pour toutes les autres, transférer les données à la personne responsable avant la suppression est la solution la plus propre.

### Restaurer un compte supprimé plutôt que d’en créer un nouveau

Les utilisateurs supprimés restent 30 jours à l’état « soft-deleted » et peuvent être restaurés avec toutes leurs propriétés. Ensuite, la suppression définitive commence ; personne ne peut restaurer un compte définitivement supprimé, pas même le support Microsoft. Si le départ remonte à moins de 30 jours, restaurez le compte au lieu d’en créer un nouveau :

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All"
Get-MgDirectoryDeletedItemAsUser -All |
    Where-Object UserPrincipalName -like "*anna.meier*" |
    Select-Object Id, DisplayName, UserPrincipalName, DeletedDateTime
Restore-MgDirectoryDeletedItem -DirectoryObjectId "<Id>"
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-Scopes "User.ReadWrite.All"` | Autorisation permettant de lire et de restaurer les utilisateurs supprimés |
| `-All` | lit tous les utilisateurs supprimés, et pas uniquement la première page |
| `Where-Object UserPrincipalName -like` | filtre le compte concerné ; les UPN supprimés portent souvent l’Object ID comme préfixe |
| `-DirectoryObjectId` | Object ID du compte supprimé issu de la requête précédente |

</details>

La restauration rétablit également les licences attribuées au moment de la suppression, même s’il n’y a plus de licences disponibles. Vérifiez ensuite le nombre de licences. Si un nouveau compte portant le même UPN a déjà été créé, supprimez-le d’abord ; sinon, la restauration échouera en raison du doublon d’UPN.

### Récupérer l’ancien OneDrive

Si un nouveau compte a déjà été créé, l’ancien OneDrive est conservé pour les utilisateurs supprimés, pendant 30 jours par défaut. Vous pouvez le trouver et le restaurer avec le SharePoint Online Management Shell :

```powershell
Get-SPODeletedSite -IncludeOnlyPersonalSite |
    Where-Object Url -like "*anna_meier*"
$alt = "https://example-my.sharepoint.com/personal/anna_meier_example_com"
Restore-SPODeletedSite -Identity $alt
Set-SPOUser -Site $alt -LoginName "admin@example.com" -IsSiteCollectionAdmin $true
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-IncludeOnlyPersonalSite` | répertorie uniquement les OneDrive supprimés, pas les sites d’équipe |
| `Restore-SPODeletedSite -Identity` | restaure le site à son URL d’origine |
| `Set-SPOUser -Site` | site sur lequel l’autorisation est définie |
| `-LoginName` | compte qui obtient l’accès, ici un compte administrateur |
| `-IsSiteCollectionAdmin $true` | fait du compte un administrateur de collection de sites |

</details>

Copiez ensuite les données nécessaires vers le nouveau OneDrive, par exemple avec le SharePoint Migration Tool ou Migration Manager. Microsoft interdit explicitement aux administrateurs d’associer à un nouveau compte un OneDrive précédemment détenu par un autre compte. Il ne reste donc que la copie des données.

### Corriger un Site User ID Mismatch

Microsoft propose pour cela le diagnostic **Site User Mismatch** dans le Centre d’administration Microsoft 365. Il est lancé via « Run Tests » avec un compte administrateur SharePoint et requiert l’UPN du compte ainsi que l’URL du site concerné. S’il détecte un ID différent dans la liste UserInfo, il propose de supprimer l’ancienne entrée. Attribuez ensuite à nouveau les autorisations au nouveau compte. La modification peut prendre jusqu’à 24 heures. Pour les sites OneDrive, ce diagnostic est selon Microsoft la seule méthode recommandée ; modifier manuellement le propriétaire ou les propriétés du profil ne sert à rien.

Pour des sites SharePoint individuels, l’ancienne entrée peut aussi être supprimée via PowerShell :

```powershell
$site = "https://example.sharepoint.com/sites/Projekte"
Remove-SPOUser -Site $site -LoginName "anna.meier@example.com"
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-Site` | URL du site dont la liste UserInfo est nettoyée |
| `-LoginName` | UPN du compte ; supprime l’entrée portant l’ancien ID |

</details>

Lors du prochain accès, SharePoint crée l’entrée avec le nouvel ID. Dans Teams, cela concerne le site SharePoint associé à chaque équipe dont la personne était membre. Lorsqu’il y a beaucoup de sites, le diagnostic par site est plus rapide qu’une recherche de toutes les entrées.

## Scénario 2 : changement de nom (modification de l’UPN)

Lorsqu’un nom de famille change, l’UPN est souvent également adapté, par exemple de `anna.meier@` à `anna.keller@`. L’Object ID et la PUID restent identiques, tout comme les autorisations. L’URL OneDrive change toutefois. Selon Microsoft, la modification nécessite plusieurs heures avant d’être propagée partout.

Conséquences de la nouvelle URL OneDrive :

| Domaine | Conséquence | Mesure |
|---|---|---|
| Fichiers OneDrive partagés | Les liens vers l’ancienne URL ne sont pas valides | Partager à nouveau les fichiers |
| Application OneDrive dans Teams (barre latérale gauche) | continue de pointer vers l’ancienne URL OneDrive et affiche « 404 Files not found » ou le OneDrive sous l’ancien nom | Solution de contournement ci-dessous |
| Client de synchronisation | bascule automatiquement vers la nouvelle URL ; erreur temporaire « You don't have permission to sync this library » | Redémarrer l’application de synchronisation |
| OneNote | Les blocs-notes dans OneDrive ne sont pas accessibles | Fermer et rouvrir les blocs-notes |
| Favoris, raccourcis et « Récemment utilisés » dans Office | pointent vers l’ancienne URL | Ouvrir à nouveau les fichiers via OneDrive |
| Office Backstage | affiche encore l’ancien UPN | Se déconnecter puis se reconnecter à Office |
| Power Automate, Power Apps, workflows | Les références à l’URL OneDrive ne sont pas valides | Adapter l’URL |
| Recherche, Delve | utilisent encore l’ancienne URL pendant quelque temps | Attendre |

Microsoft décrit les liens vers l’ancienne URL comme non valides et prévoit que la personne partage à nouveau les fichiers concernés. Il n’existe aucune possibilité de réécrire en masse les liens dans les anciens messages de chat.

L’application OneDrive dans la barre latérale gauche de Teams (raccourci Ctrl+8) est souvent le seul endroit qui continue de pointer vers l’ancienne URL après la modification. Microsoft documente la solution de contournement suivante : la personne concernée ouvre un chat 1:1, joint un fichier via « Charger depuis cet appareil », l’envoie, puis ouvre l’application OneDrive dans Teams. L’emplacement de stockage OneDrive est alors redéterminé. Si l’application reste sur l’ancienne URL, vider le cache de Teams peut aider. Quittez complètement Teams et supprimez le contenu de ce dossier :

```powershell
$cache = "$env:LOCALAPPDATA\Packages\MSTeams_8wekyb3d8bbwe\LocalCache\Microsoft\MSTeams"
Remove-Item -Path "$cache\*" -Recurse -Force
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-Path "$cache\*"` | supprime le contenu du dossier de cache du nouveau client Teams, mais pas le dossier lui-même |
| `-Recurse` | inclut les sous-dossiers |
| `-Force` | supprime également les fichiers cachés et en lecture seule |

</details>

Microsoft déconseille de vider le cache pour les problèmes de chats ou de canaux (messages manquants, compteurs erronés), car les journaux de diagnostic seraient alors perdus. Cela convient toutefois au cas d’une URL OneDrive obsolète.

### Modifier l’UPN uniquement si nécessaire

Lors d’un changement de nom, il suffit souvent de modifier le nom d’affichage et l’adresse SMTP principale. L’ancienne adresse reste comme adresse proxy supplémentaire et les e-mails qui lui sont adressés continuent d’être distribués. L’UPN, et donc l’URL OneDrive, restent inchangés, et aucun lien ne devient invalide. Inconvénient : la personne continue de se connecter avec l’ancien nom. Il est préférable de clarifier au préalable avec elle si cela est acceptable.

Si l’UPN est modifié, informez la personne à l’avance, planifiez la modification un vendredi soir ou à un autre moment calme, et prévoyez de repartager les fichiers les plus importants. Dans les environnements hybrides, modifiez l’UPN dans AD, et non dans Entra ; Entra Connect le reprend lors de la synchronisation suivante.

## Scénario 3 : changement de domaine pour de nombreux comptes

Un nouveau nom d’entreprise ou une fusion modifie simultanément le suffixe UPN de nombreux comptes, par exemple de `@alt.example` à `@neu.example`. Techniquement, il s’agit de la même modification d’UPN que dans le scénario 2, mais appliquée à tous les comptes en même temps. Microsoft recommande d’effectuer les modifications par groupes et de les lancer avant un week-end ou en dehors des heures de travail.

En plus des points du scénario 2, les éléments suivants s’appliquent :

- Inventoriez au préalable tous les flux Power Automate, Power Apps et scripts qui contiennent des URL OneDrive.
- Informez les utilisatrices et utilisateurs que les favoris et raccourcis vers les fichiers OneDrive deviendront non valides.
- Conservez l’ancien domaine comme domaine accepté et comme adresse proxy afin que les e-mails envoyés aux anciennes adresses soient distribués.

## Scénario 4 : hybride : compte recréé dans AD ou déplacé hors de la zone de synchronisation

Dans les environnements utilisant Entra Connect, le problème du scénario 1 survient aussi sans suppression dans le Centre d’administration :

- **Compte supprimé et recréé dans AD :** le nouveau compte AD possède un nouveau `objectGUID` et donc un nouveau `sourceAnchor`. Entra Connect crée un nouvel objet Entra et l’ancien est supprimé.
- **Compte déplacé vers une OU non synchronisée :** Entra Connect supprime l’objet Entra. Si le compte est déplacé à nouveau dans les 30 jours, la synchronisation restaure l’ancien objet, car le `sourceAnchor` reste identique. Après 30 jours, un nouvel objet est créé.

Désactivez donc les comptes dans AD lors du départ, au lieu de les supprimer ou de les déplacer hors de la zone de synchronisation.

Si un compte AD a déjà été recréé et que l’ancien objet Entra est encore à l’état « soft-deleted », le nouveau compte AD peut être associé à l’ancien objet via un Hard Match. Pour cela, définissez le `mS-DS-ConsistencyGuid` du nouveau compte AD sur la valeur de l’ancien `ImmutableId`. Restaurez d’abord l’ancien objet Entra et supprimez un éventuel nouvel objet Entra déjà synchronisé.

```powershell
$alt = Get-MgDirectoryDeletedItemAsUser -All -Property "Id,UserPrincipalName,OnPremisesImmutableId" |
    Where-Object UserPrincipalName -like "*anna.meier*"
$guid = [Convert]::FromBase64String($alt.OnPremisesImmutableId)
Set-ADUser -Identity "anna.meier" -Replace @{ "mS-DS-ConsistencyGuid" = $guid }
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-Property "…OnPremisesImmutableId"` | lit également l’ImmutableId de l’objet supprimé ; elle n’est autrement pas renvoyée |
| `[Convert]::FromBase64String()` | l’ImmutableId est en Base64, tandis que l’attribut AD attend les octets |
| `Set-ADUser -Identity` | `sAMAccountName` du nouveau compte AD |
| `-Replace @{ … }` | remplace `mS-DS-ConsistencyGuid` par l’ancienne valeur |

</details>

Lors de la synchronisation suivante, Entra Connect trouve le `ImmutableId` correspondant et reprend l’ancien objet. Les valeurs provenant de l’AD remplacent alors les valeurs dans le cloud. Cette méthode suppose qu’Entra Connect utilise `mS-DS-ConsistencyGuid` comme `sourceAnchor`, ce qui est la norme depuis des années. Depuis juillet 2026, Entra bloque un Hard Match dans certains cas, notamment pour les comptes ayant un rôle privilégié attribué ou éligible et pour les comptes sur lesquels `onPremisesObjectIdentifier` est déjà défini. Si la synchronisation signale ensuite une erreur, vérifiez ces conditions dans la documentation Microsoft relative à Entra Connect.

## Scénario 5 : attribuer l’UPN d’une ancienne personne à une autre personne

Si une nouvelle collaboratrice portant le même nom reçoit l’UPN d’une ancienne collaboratrice, les problèmes du scénario 1 s’appliquent, avec en plus une question de protection des données : les partages, appartenances à des groupes et références dans les sites étaient destinés à une autre personne.

- N’attribuez pas l’UPN d’une personne ayant quitté l’entreprise à quelqu’un d’autre tant que l’ancien OneDrive est conservé ou archivé.
- En cas d’homonymie, utilisez une distinction dans l’UPN, p. ex. `anna.meier2@` ou un deuxième prénom.
- Si l’UPN est déjà attribué, nettoyez les anciennes entrées avec le diagnostic Site User Mismatch sur tous les sites auxquels l’ancienne personne avait accès.

## Nettoyer le client de synchronisation sur l’appareil

Après la recréation du compte, le client OneDrive sur l’appareil est encore lié à l’ancien compte. Les conséquences typiques sont des doublons avec le nom de l’appareil comme suffixe, des erreurs de synchronisation et un dossier local appartenant à l’ancien OneDrive.

1. Dans OneDrive, sous Paramètres > Compte, choisissez l’option « Dissocier ce PC ».
2. Renommez le dossier local `OneDrive - <Firma>`, par exemple en `OneDrive - <Firma>_alt`.
3. Dans le Gestionnaire d’informations d’identification Windows, supprimez les entrées `OneDrive Cached Credential`.
4. Connectez-vous avec le nouveau compte et attendez la fin de la synchronisation.
5. Ne recopiez depuis le dossier `_alt` que les fichiers absents du nouveau OneDrive, puis supprimez le dossier.

Si le client reste dans un état défectueux, cette commande le réinitialise sans supprimer de fichiers :

```powershell
& "$env:LOCALAPPDATA\Microsoft\OneDrive\OneDrive.exe" /reset
```

En cas de modification de l’UPN, cette étape n’est généralement pas nécessaire ; le client bascule lui-même vers la nouvelle URL. Un redémarrage de l’application de synchronisation suffit le plus souvent.

## Prolonger la conservation des OneDrive supprimés

La conservation standard de 30 jours est généralement trop courte pour les retours. Elle peut être prolongée jusqu’à 3650 jours, dans le Centre d’administration SharePoint sous Paramètres > Conservation OneDrive ou via PowerShell :

```powershell
Set-SPOTenant -OrphanedPersonalSitesRetentionPeriod 365
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-OrphanedPersonalSitesRetentionPeriod` | nombre de jours pendant lesquels un OneDrive est conservé après la suppression du compte ; de 30 à 3650 |

</details>

Le paramètre s’applique également aux comptes déjà supprimés et encore conservés. Les stratégies de rétention et les Legal Holds de Microsoft Purview prévalent sur ce paramètre.

## Checklist pour l’offboarding et le retour

| Étape | Offboarding | Retour |
|---|---|---|
| Compte | Bloquer la connexion, révoquer les sessions, ne pas supprimer | Activer le même compte |
| Hybride | Désactiver le compte AD, le laisser dans l’OU synchronisée | Activer le compte AD |
| Licence | Retirer la licence ou la conserver si le retour est prévisible | Attribuer une licence |
| OneDrive | Configurer l’accès pour la personne responsable, transférer les données importantes | Vérifier que l’URL est accessible sans suffixe |
| Boîte aux lettres | Convertir en boîte aux lettres partagée ou transférer | Reconvertir |
| Compte supprimé | | Restaurer dans les 30 jours, ne pas recréer |
| Nouveau compte inévitable | | Restaurer et copier l’ancien OneDrive, diagnostic Site User Mismatch, nettoyer le client de synchronisation |
| Changement de nom | | Modifier le nom d’affichage et SMTP ; l’UPN uniquement si nécessaire, puis repartager les liens |

## Sources

1.  [Microsoft Learn: How UPN changes affect the OneDrive URL and OneDrive features](https://learn.microsoft.com/en-us/sharepoint/upn-changes): effets d’une modification de l’UPN sur l’URL OneDrive, le client de synchronisation, OneNote, Teams et les partages, avec une solution de contournement pour l’application OneDrive dans Teams.

2.  [Microsoft Learn: Fix site user ID mismatch in SharePoint or OneDrive](https://learn.microsoft.com/en-us/troubleshoot/sharepoint/sharing-and-permissions/fix-site-user-id-mismatch): cause et symptômes de l’ID mismatch après la recréation d’un compte, exécution du diagnostic Site User Mismatch.

3.  [Microsoft Learn: Restore or remove a recently deleted user](https://learn.microsoft.com/en-us/entra/fundamentals/users-restore): période de soft-delete de 30 jours et restauration des utilisateurs supprimés dans Microsoft Entra.

4.  [Microsoft Learn: Restore a deleted OneDrive](https://learn.microsoft.com/en-us/sharepoint/restore-deleted-onedrive): restauration des OneDrive supprimés avec `Get-SPODeletedSite` et `Restore-SPODeletedSite`.

5.  [Microsoft Learn: Set the OneDrive retention for deleted users](https://learn.microsoft.com/en-us/sharepoint/set-retention): conservation des OneDrive supprimés, 30 jours par défaut, réglable jusqu’à 3650 jours.

6.  [Microsoft Learn: Manage unlicensed OneDrive user accounts](https://learn.microsoft.com/en-us/sharepoint/unlicensed-onedrive-accounts): lecture seule après 60 jours et archivage après 93 jours sans licence, comportement avec et sans facturation.

7.  [Microsoft Learn: Microsoft Entra Connect: When you have an existing tenant](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-existing-tenant): Soft Match et Hard Match via `sourceAnchor` et `mS-DS-ConsistencyGuid`, restrictions depuis juillet 2026.

8.  [Microsoft Learn: Clear the Teams client cache](https://learn.microsoft.com/en-us/microsoftteams/troubleshoot/teams-administration/clear-teams-cache): chemin du cache du nouveau client Teams et indications sur les cas où il n’est pas judicieux de le vider.
