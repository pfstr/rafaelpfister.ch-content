---
title: "Restauration d’une EDB Exchange avec Ontrack PowerControls"
navTitle: "Restauration EDB avec PowerControls"
description: "Restaurer des e-mails individuels, des dossiers ou des boîtes aux lettres entières depuis une EDB Exchange sans monter la base de données : fournir les fichiers, ouvrir l’EDB, connecter la cible (Exchange, Exchange Online, PST), restaurer et exporter."
date: "2026-11-27"
kategorie: "Exchange OnPrem / Hybride"
timeToRead: "12 min de lecture"
themen:
  - exchange-onprem-hybrid
  - microsoft-365-exchange
hauptthema: "exchange-onprem-hybrid"
produkte:
  - "exchange-on-premises"
  - "exchange-online"
protokolle:
  - "backup-dr"
  - "powershell"
slug: "restauration-d-une-edb-exchange-avec-ontrack-powercontrols"
translationId: "article-ed21bfa955fa52d2"
draft: false
translationOf: ontrack-powercontrols-exchange-edb-restore
url: https://rafaelpfister.ch/fr/blog/restauration-d-une-edb-exchange-avec-ontrack-powercontrols
translationSourceHash: 6ba235adbad255372d3dcc4f02c8e1fbee0ae03f6cd2ce4bb749cec5fa35261e
translationModel: gpt-5.6-terra
translatedAt: 2026-11-27T14:58:58.659Z
translationReview: required
---

En bref : Ontrack PowerControls ouvre directement une base de données Exchange (`.edb`) sous forme de fichier, sans serveur Exchange ni montage. Les boîtes aux lettres, dossiers et éléments individuels peuvent être parcourus et recopiés par copier-coller vers une boîte aux lettres Exchange, une boîte aux lettres Exchange Online ou un fichier PST. Ce guide concerne PowerControls 9.6.4 (octobre 2025), la première version prenant en charge Exchange Server SE, Outlook 2024 et Windows Server 2025.

## Quand utiliser PowerControls plutôt qu’une Recovery Database

Exchange propose sa propre méthode avec la Recovery Database (RDB) : restaurer la base de données depuis la sauvegarde, la monter en tant que RDB et la copier dans une boîte aux lettres de production avec `New-MailboxRestoreRequest`. Cela nécessite un serveur Exchange de version adaptée, suffisamment d’espace de stockage sur le serveur de boîtes aux lettres et une base de données cohérente.

PowerControls est le meilleur choix dans les cas suivants :

- **Plus aucun Exchange adapté disponible :** La base de données provient d’une version retirée, par exemple d’une sauvegarde d’archive Exchange 2010, et l’environnement fonctionne désormais avec Exchange Server SE ou Exchange Online.
- **Recherche granulaire :** Un e-mail précis doit être retrouvé dans plusieurs boîtes aux lettres ou plusieurs états de sauvegarde, avec filtrage par objet, contenu, pièce jointe et date.
- **Export plutôt que restauration :** Les résultats doivent être transmis sous forme de PST ou MSG à des juristes, à l’audit ou à l’utilisateur, et non être replacés dans la boîte aux lettres.
- **Restauration vers Exchange Online :** L’EDB n’existe plus que depuis la période On-Premises, la boîte aux lettres a déjà été migrée.

PowerControls ne modifie pas `.edb` ni les fichiers journaux associés. Lors de la première ouverture, il crée uniquement des fichiers d’index (`.idx`, `.dat`) dans le chemin temporaire.

## Prérequis

| Élément | Exigence |
|---|---|
| Version | PowerControls 9.6.4 pour Exchange Server SE comme source ou cible |
| Ordinateur de restauration | Client Windows ou Windows Server avec Outlook (Outlook 2016 et versions ultérieures se connectent uniquement via Autodiscover) |
| Licence | La version d’essai fonctionne 30 jours. Elle ouvre les sources et les cibles, recherche, vérifie et crée des rapports, mais ne copie ni n’exporte |
| Droits Exchange On-Premises | Full Access sur chaque boîte aux lettres cible dans laquelle la restauration est effectuée |
| Droits de création de boîtes aux lettres | Droits AD pour créer des boîtes aux lettres et les Exchange Management Tools dans la même version et le même CU que le serveur cible |
| Droits Exchange Online | Inscription d’application dans Entra ID avec `full_access_as_app` (EWS), voir la section Exchange Online |
| Espace de stockage | Espace pour la copie de l’EDB, plus les fichiers d’index temporaires d’un volume comparable à celui des fichiers journaux |

La liste complète des systèmes d’exploitation, versions d’Outlook et versions d’Exchange pris en charge figure dans le fichier Readme du paquet d’installation.

### Vérifier la version avant l’ouverture

Sous **Help > About**, vérifiez la version installée de PowerControls et comparez-la au build des serveurs Exchange dont provient la base de données :

```powershell
Get-ExchangeServer | Format-Table Name, AdminDisplayVersion -AutoSize
```

| Build | Version | PowerControls |
|---|---|---|
| `15.2.1544` et inférieur | Exchange 2019 CU14 et versions antérieures | à partir de 9.2 |
| `15.2.1748` | Exchange 2019 CU15 (février 2025) | plus récent que 9.6.2 |
| `15.2.2562` et supérieur | Exchange Server SE | 9.6.4 |

Si PowerControls affiche la structure des dossiers après l’ouverture, mais aucun élément dans aucun dossier, une version trop ancienne de PowerControls est la première cause à exclure.

### Installer une mise à jour

PowerControls ne dispose pas de fonction de mise à jour intégrée. Une nouvelle version s’installe par-dessus l’existante :

1. Demandez le paquet d’installation au support Ontrack à l’aide du numéro de licence figurant dans **Help > About > License Info**. Il peut également être reçu par e-mail via le formulaire d’essai sur le site Ontrack. Les versions d’essai et complète utilisent le même paquet ; seul le fichier de licence fait la différence.
2. Fermez les sources et cibles ouvertes avec **Close Store**, puis quittez PowerControls. Sauvegardez le fichier de licence.
3. Exécutez le programme d’installation en tant qu’administrateur.
4. Vérifiez la version et la licence sous **Help > About**. Si PowerControls fonctionne ensuite en tant que Free Trial, réinstallez le fichier de licence.
5. Supprimez les anciens fichiers `.idx` et `.dat` du chemin temporaire afin que la nouvelle version recrée l’index.

Si vous utilisez l’Ontrack Administrative Server (OAS) pour la gestion des droits ou l’audit, l’OAS doit d’abord être mis à jour vers 9.6.3 avant la mise à jour vers 9.6.4.

## Mettre les fichiers de base de données à disposition

Les fichiers de base de données doivent d’abord être disponibles sous forme de fichiers. Avec une sauvegarde d’image ou VSS (Veeam, Rubrik, Windows Server Backup, Datto), restaurez les fichiers via une restauration au niveau fichier vers un répertoire de travail, ou montez le snapshot comme volume sur l’ordinateur de restauration. Un snapshot monté est généralement en lecture seule. Cela suffit, car PowerControls ne modifie ni l’EDB ni les journaux ; le chemin temporaire doit alors se trouver sur un lecteur accessible en écriture. Avec les sauvegardes classiques sur bande et par agent (Backup Exec, NetBackup, Commvault, Data Protector, NetWorker, IBM TSM, Arcserve), Ontrack ExtractWizard, sous licence distincte, extrait l’EDB directement du jeu de sauvegarde.

Organisez les fichiers comme suit :

```text
D:\Restore\DB01\DB01.edb
D:\Restore\DB01\Logs\E00.chk
D:\Restore\DB01\Logs\E00*.log
D:\Restore\Temp\
```

- `.edb` dans un répertoire, `.log` et `.chk` dans un second répertoire. Les deux répertoires peuvent être différents.
- Les fichiers journaux ne sont pas obligatoires, mais sans eux, les transactions qui n’avaient pas encore été écrites dans l’EDB au moment de la sauvegarde manquent. Selon l’état de la base de données, PowerControls signale alors des erreurs de corruption.
- Placez le chemin temporaire sur un volume disposant de suffisamment d’espace libre, et non sur le lecteur système. Depuis Exchange 2007, chaque fichier journal fait 1 Mo ; 3 000 journaux nécessitent donc environ 3 Go dans le chemin temporaire.

Si la base de données provient d’un DAG, le répertoire des journaux contient des sous-dossiers supplémentaires en plus des journaux actuels. Pour PowerControls, seul le dossier principal contenant `E00.chk` et les fichiers `E00*.log` compte :

| Contenu | Signification | Pour PowerControls |
|---|---|---|
| `E00.chk`, `E00*.log` dans le dossier principal | Fichiers de point de contrôle et journaux actuels | Sélectionner ce dossier |
| `*.jrs` dans le dossier principal | Journaux de réserve du moteur de base de données | Non nécessaires, mais ne gênent pas |
| `IgnoredLogs` | Journaux d’une copie passive rejetés par le service de réplication | Ne pas sélectionner |
| `<Zeitstempel>E00OutOfDate` | Anciens journaux après un reseed ou un flux de journaux divergent | Ne pas sélectionner |
| `incseedInspect` | Répertoire de travail du reseed incrémentiel | Ne pas sélectionner |

Un comptage par extension de fichier permet de vérifier si le dossier principal contient les fichiers attendus :

```powershell
Get-ChildItem "D:\Restore\DB01\Logs" -File |
  Group-Object Extension | Select-Object Name, Count
```

Vous pouvez vérifier au préalable l’état de la base de données avec `eseutil`. `eseutil.exe` se trouve dans le répertoire `Bin` de chaque installation Exchange :

```powershell
eseutil /mh "D:\Restore\DB01\DB01.edb"
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `/m` | Mode de vidage de fichier : lit les métadonnées du fichier sans le modifier |
| `h` | Affiche l’en-tête de la base de données, notamment `State` et `Log Required` |
| `"D:\…\DB01.edb"` | Chemin vers le fichier de base de données |

</details>

`State: Clean Shutdown` signifie que la base de données est cohérente sans fichiers journaux. Avec `Dirty Shutdown`, `Log Required` indique la plage des fichiers journaux qui doivent encore être appliqués. Ces journaux doivent alors être placés dans le répertoire des journaux. PowerControls les applique lui-même à l’ouverture. Un `eseutil /r` ou `eseutil /p` sur la base de données n’est pas nécessaire. N’exécutez jamais `eseutil /p` sur l’unique copie : la réparation matérielle supprime définitivement les pages endommagées.

## Ouvrir l’EDB comme source

Au démarrage, PowerControls ouvre le Data Wizard. Vous pouvez également le lancer via **File > Use Wizard** ou ouvrir directement la source via **File > Open Source**.

1. Sur la page **Source Selection**, sous **Select Source**, sélectionnez **EDB File (\*.edb)**.
2. Sous **EDB Path (\*.edb)**, sélectionnez le fichier de base de données.
3. Sous **Log File Path (\*.log, \*.pat, \*.chk)**, indiquez le répertoire des journaux. Après la sélection de l’EDB, PowerControls renseigne automatiquement ce champ avec le répertoire de l’EDB, même si les journaux se trouvent ailleurs. Remplissez donc ce champ après celui de l’EDB et vérifiez-le avant de cliquer sur **Next**. La boîte de dialogue **Browse For Folder** n’affiche que des dossiers, pas de fichiers `.chk` ou `.log` ; sélectionnez le dossier qui les contient. Vous pouvez aussi coller directement le chemin dans le champ.
4. Sous **Temporary File Path (\*.idx, \*.dat, \*.lkp)**, indiquez le répertoire temporaire préparé.
5. Limitez éventuellement l’affichage sous **Mailbox Criteria** à certaines boîtes aux lettres. Pour les bases contenant beaucoup de boîtes aux lettres, cela accélère la suite du travail.
6. Sélectionnez **Next**.

Sur la page **Now Processing Data File**, PowerControls traite la base de données en trois étapes :

1. Pré-analyse des fichiers journaux (contrôle d’intégrité)
2. Application des fichiers journaux
3. Hachage de l’EDB (création de la hiérarchie des dossiers)

Si le message **No log files found** apparaît, le champ **Log File Path** contient généralement encore le dossier de l’EDB. Dans ce cas, interrompez avec **Cancel** et corrigez le chemin. Avec **OK**, PowerControls ouvre la base de données sans journaux ; pour une base de données à l’état `Dirty Shutdown`, les dernières transactions précédant la sauvegarde manqueront alors. Avec `Clean Shutdown`, **OK** ne présente aucun risque.

Si des fichiers journaux sont endommagés ou manquants, PowerControls propose également de continuer sans journaux. Cela convient pour un premier examen. Pour une restauration complète, procurez-vous plutôt les journaux manquants depuis la sauvegarde. Lors de la prochaine ouverture de la même EDB, PowerControls utilise les fichiers d’index déjà créés, ce qui accélère nettement le processus.

## Connecter la cible

Après la source, le Wizard demande la cible sur la page **Target Selection**. Plus tard, ajoutez des cibles via **File > Open\Create Target**. Les zones source et cible peuvent contenir simultanément plusieurs bases de données, fichiers PST et boîtes aux lettres.

| Cible | Utilisation |
|---|---|
| **Outlook Data File (\*.pst)** | Export pour l’utilisateur, l’audit ou l’importation dans Exchange Online |
| **Single Mailbox (on-premise)** | Restauration dans une seule boîte aux lettres Exchange On-Premises |
| **All Mailboxes (on-premise)** | Restauration de plusieurs ou de toutes les boîtes aux lettres d’une organisation, éventuellement avec création de boîtes aux lettres |
| **Specified Mailboxes (on-premise)** | Comme ci-dessus, filtré par Hosted Organization ou Address Book Policy |
| **Single Mailbox (Office 365)** | Restauration dans une boîte aux lettres Exchange Online via EWS avec Modern Authentication |

### Exchange On-Premises

Pour **Single Mailbox (on-premise)**, saisissez l’adresse e-mail complète de la boîte aux lettres cible et laissez **Connect using Autodiscover** activé. Depuis Exchange 2013, l’accès RPC direct n’est plus possible : PowerControls se connecte via Outlook Anywhere ou MAPI over HTTP avec les paramètres fournis par Autodiscover. Si l’ordinateur de restauration n’est pas membre du domaine, PowerControls demande le nom d’utilisateur, le mot de passe et le domaine d’un compte disposant d’un accès complet à la boîte aux lettres cible.

Pour **All Mailboxes (on-premise)**, indiquez un contrôleur de domaine et n’importe quel serveur Exchange à partir de la version 2013, ou laissez le nom du serveur vide. PowerControls ouvre toutes les boîtes aux lettres présentes dans l’AD du contrôleur de domaine indiqué et accessibles au compte connecté.

Le compte de restauration nécessite Full Access sur chaque boîte aux lettres cible. Pour une restauration limitée dans le temps, vous pouvez attribuer cette autorisation de manière ciblée, puis la supprimer :

```powershell
$recht = @{
  Identity     = "anna.muster@example.com"
  User         = "EXAMPLE\svc-restore"
  AccessRights = "FullAccess"
  AutoMapping  = $false
}
Add-MailboxPermission @recht
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-Identity` | Boîte aux lettres cible dans laquelle la restauration est effectuée |
| `-User` | Compte sous lequel PowerControls s’exécute |
| `-AccessRights FullAccess` | Accès complet à la boîte aux lettres, requis par PowerControls pour les opérations de copie |
| `-AutoMapping $false` | Empêche Outlook d’ajouter automatiquement la boîte aux lettres au compte de restauration |

</details>

Après la restauration, supprimez l’autorisation avec `Remove-MailboxPermission` et les mêmes valeurs pour `Identity`, `User` et `AccessRights`.

### Exchange Online

Pour **Single Mailbox (Office 365)**, PowerControls se connecte à Exchange Web Services (EWS) avec OAuth. Une inscription d’application dans Entra ID est nécessaire :

1. Dans l’Entra Admin Center, créez une inscription sous **App registrations**, par exemple `PowerControls-Restore`.
2. Sous **Authentication**, ajoutez la plateforme **Mobile and desktop applications** avec l’URI de redirection `https://login.microsoftonline.com/common/oauth2/nativeclient`.
3. Sous **API permissions**, ajoutez l’autorisation d’application **Office 365 Exchange Online > full_access_as_app** et accordez l’Admin Consent.
4. Sous **Certificates & secrets**, créez un Client Secret à courte durée de validité.
5. Saisissez l’**Application (client) ID**, la **Directory (tenant) ID** et la valeur du secret dans PowerControls sous **Client ID**, **Tenant ID** et **Client Secret**.

`full_access_as_app` permet à l’application d’accéder à toutes les boîtes aux lettres du tenant. Limitez l’accès avec une Application Access Policy à un groupe de sécurité à extension messagerie contenant uniquement les boîtes aux lettres cibles :

```powershell
$policy = @{
  AppId              = "<Application-ID>"
  PolicyScopeGroupId = "restore-ziele@example.com"
  AccessRight        = "RestrictAccess"
  Description        = "PowerControls Restore"
}
New-ApplicationAccessPolicy @policy
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-AppId` | Application (client) ID de l’inscription d’application |
| `-PolicyScopeGroupId` | Groupe de sécurité à extension messagerie avec les boîtes aux lettres cibles autorisées |
| `-AccessRight RestrictAccess` | L’application peut uniquement accéder aux boîtes aux lettres de ce groupe |
| `-Description` | Texte libre pour la documentation |

</details>

Utilisez `Test-ApplicationAccessPolicy -AppId "<Application-ID>" -Identity "anna.muster@example.com"` pour vérifier que la stratégie s’applique. Une fois la restauration terminée, supprimez le Client Secret ou l’ensemble de l’inscription d’application.

#### Tenir compte de l’arrêt d’EWS dans Exchange Online

Microsoft désactive progressivement EWS dans Exchange Online. Depuis le 10 octobre 2026, la règle suivante s’applique dans les tenants avec `EWSEnabled = True` : seules les applications dont l’App ID figure dans `EwsAllowedAppIDs` peuvent utiliser EWS. Si l’App ID de PowerControls ne figure pas dans cette liste, la connexion à la cible Office 365 échoue. La modification peut prendre jusqu’à 24 heures avant de prendre effet.

La liste ne peut pas être complétée de manière incrémentielle. `Set-OrganizationConfig` écrase la valeur entière. Lisez donc d’abord la liste existante, puis réécrivez-la en y ajoutant l’entrée :

```powershell
$aktuell = Get-OrganizationConfig -RetrieveEwsOperationAccessPolicy |
  Select-Object -ExpandProperty EwsAllowedAppIDs
$neu = "<Application-ID>"
$liste = @($aktuell, $neu) | Where-Object { $_ }
Set-OrganizationConfig -EwsAllowedAppIDs ($liste -join ",")
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-RetrieveEwsOperationAccessPolicy` | Lit les paramètres d’accès EWS, y compris `EwsAllowedAppIDs` |
| `-ExpandProperty EwsAllowedAppIDs` | Renvoie la liste existante sous forme de valeur plutôt que d’objet |
| `Where-Object { $_ }` | Supprime une entrée vide si aucune liste n’existe encore |
| `-EwsAllowedAppIDs` | Définit la liste complète des App ID autorisées, séparées par des virgules |

</details>

Selon le Message Center MC1485116, l’arrêt devrait être achevé début juillet 2027. Après cela, la restauration directe vers Exchange Online via EWS ne sera plus possible, à moins qu’Ontrack ne fournisse d’ici là une connexion basée sur Graph. L’alternative reste le passage par PST : exporter vers un PST dans PowerControls, puis importer le PST dans la boîte aux lettres via l’importation Purview ou Outlook.

## Rechercher des éléments

Pour des e-mails individuels, la recherche est plus rapide que la navigation dans les dossiers. Dans la zone source, sélectionnez la base de données, une boîte aux lettres ou un dossier, puis ouvrez la recherche via **Search** dans la barre d’outils. La fenêtre **Find in Source** propose :

- **Search for words** et **Exclude words** pour les termes de recherche et les exclusions
- **Search In** avec **Message Subject**, **Message Body**, **Attachment File Name(s)** et **Attachment Text**
- Des filtres de date sur **Received**, **Sent** ou **Due**, avec **After** et **Before**

Copiez directement les éléments trouvés depuis la liste de résultats. Sous **Edit > Preferences > General**, **Check for duplicate messages during search** supprime les résultats en double provenant de plusieurs sources. Cette option ralentit la recherche.

## Restaurer

La restauration elle-même consiste en un copier-coller de la zone source vers la zone cible. Le choix entre **Paste** et **Paste Special** est déterminant :

| Copie de | Coller avec | Résultat |
|---|---|---|
| E-mails individuels | **Paste** (`Ctrl+V`) | Les e-mails sont insérés sans sous-dossiers dans le dossier cible sélectionné |
| E-mails individuels | **Paste Special** (`Ctrl+Y`) | La structure de dossiers d’origine est recréée dans la cible |
| Dossier, boîte aux lettres, EDB complète | **Paste** ou glisser-déposer | La structure de dossiers est toujours conservée |

Pour les résultats de **Find in Source**, utilisez toujours **Paste Special** : les résultats proviennent généralement de dossiers différents et, sans Paste Special, l’affectation est perdue.

Scénarios typiques :

- **Récupérer le dossier supprimé d’un utilisateur :** Copiez le dossier dans la zone source et collez-le dans la zone cible sur la boîte aux lettres ou dans un sous-dossier tel que `Restore 2026-11-27`.
- **Restaurer une boîte aux lettres complète :** Copiez la boîte aux lettres dans la zone source et collez-la sur la boîte aux lettres cible. PowerControls crée un dossier portant le nom de la boîte aux lettres s’il n’existe pas.
- **Réécrire toute la base de données :** Faites glisser l’EDB sur le nœud racine Exchange de la cible. PowerControls associe les boîtes aux lettres selon leurs noms. Avec **Allow mailbox creation during copy** sous **Edit > Preferences > Target Options**, il crée les boîtes aux lettres manquantes ; sans cette option, il les ignore.

Un dossier de restauration dédié dans la boîte aux lettres cible est recommandé : l’utilisateur voit clairement quels éléments proviennent de la sauvegarde et les doublons dans la boîte de réception sont évités. Si le dossier `Recoverable Items` est copié, PowerControls le renomme avec la date, par exemple `Recoverable Items (27.11.2026)`.

Après chaque opération de copie, la fenêtre **Copy Progress** s’ouvre avec le nombre d’éléments, les erreurs et les boîtes aux lettres auxquelles la connexion a réussi ou échoué. Lors d’une restauration sur le nœud racine du serveur, PowerControls traite une boîte aux lettres après l’autre. Seule cette fenêtre indique si toutes les boîtes aux lettres ont été transférées. Enregistrez le rapport avec **Save** pour la documentation.

Avec **Check for duplicate messages during copy and export** dans les paramètres généraux, PowerControls ignore les e-mails déjà présents dans le dossier cible. C’est utile pour les restaurations répétées dans le même dossier, mais ralentit la copie.

## Exporter vers PST

Pour les remises en dehors d’Exchange, l’export est la fonction appropriée. Faites un clic droit sur la boîte aux lettres ou le dossier, puis sélectionnez **Export**. Dans la fenêtre **Export Mailbox** ou **Export Folder**, sélectionnez PST, MSG ou TXT sous **Format**, avec **Export Subfolders** si nécessaire.

- Activez l’option **Create Unicode PSTs** sous **Edit > Preferences > Target Options**. Les anciens PST au format ANSI sont limités à 2 Go.
- **Limit maximum PST file size** divise automatiquement les gros exports en plusieurs fichiers (`_001.pst`, `_002.pst` et ainsi de suite). C’est utile pour l’importation ultérieure dans Exchange Online.
- Pour les PST ANSI, PowerControls crée automatiquement des dossiers suivants tels que `Inbox (1)` à partir de 16 383 éléments par dossier.

Si Outlook signale « File access is denied » à l’ouverture du PST exporté, Outlook ne dispose pas d’un accès en écriture au fichier. Outlook en a besoin même pour une simple lecture. Causes fréquentes :

- **Le PST est encore ouvert dans PowerControls.** PowerControls conserve les PST cible ouverts via MAPI jusqu’à leur fermeture avec **Close Store** ou jusqu’à la fermeture du programme.
- **PowerControls s’exécutait sous un autre compte.** Le fichier appartient alors à ce compte. Vérifiez avec `icacls` et accordez des droits de modification à l’utilisateur Outlook.
- **Attribut lecture seule.** Supprimez-le avec `attrib -R <Datei>`.

```powershell
icacls "D:\Restore\anna.pst"
icacls "D:\Restore" /grant "EXAMPLE\anna.muster:(OI)(CI)M" /T
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `icacls <Datei>` | Affiche les autorisations du fichier |
| `/grant "<Konto>:…"` | Accorde des droits supplémentaires au compte |
| `(OI)(CI)` | Héritage sur les fichiers (Object Inherit) et les sous-dossiers (Container Inherit) |
| `M` | Modifier (Modify) : lire, écrire, supprimer |
| `/T` | Appliquer à tous les fichiers et sous-dossiers existants |

</details>

Si la cible est de toute façon une boîte aux lettres, évitez le détour par le PST : copiez directement les dossiers de la source vers la boîte aux lettres cible, comme décrit dans la section Restaurer.

## Ligne de commande

Les exports récurrents ou volumineux peuvent être exécutés via la ligne de commande. L’exemple suivant copie la boîte de réception d’une boîte aux lettres, y compris les sous-dossiers, vers un PST et écrit un rapport :

```powershell
$argumente = @(
  "-copy", "-r", "-o", "D:\Restore\report.txt"
  "D:\Restore\DB01\DB01.edb"
  "-l", "D:\Restore\DB01\Logs"
  "-t", "D:\Restore\Temp"
  "anna.muster\Inbox"
  "D:\Restore\anna.pst", '$ROOT'
)
powercontrols @argumente
```

<details class="options-details">
<summary>Options expliquées</summary>

| Option | Effet |
|---|---|
| `-copy` | Opération de copie (alternatives : `-export`, `-list`, `-integ`) |
| `-r` | Inclure les sous-dossiers |
| `-o D:\Restore\report.txt` | Fichier de rapport ; s’il existe, PowerControls ajoute les informations à la suite |
| `D:\Restore\DB01\DB01.edb` | Base de données source |
| `-l D:\Restore\DB01\Logs` | Répertoire des fichiers journaux |
| `-t D:\Restore\Temp` | Chemin temporaire pour les fichiers d’index |
| `"anna.muster\Inbox"` | Chemin source : boîte aux lettres (nom d’affichage ou UPN) et dossier |
| `D:\Restore\anna.pst` | Cible : fichier PST ou `Server;Postfach` |
| `$ROOT` | Dossier cible : racine de la cible |

</details>

Avec `-d:received -a:<mm/dd/yyyy> -b:<mm/dd/yyyy>`, limitez l’opération à une période donnée ; avec `-list`, affichez au préalable les boîtes aux lettres de la base de données. La syntaxe complète est affichée par `powercontrols -h`.

## Après la restauration

- Archivez le rapport de **Copy Progress** ou de la ligne de commande.
- Supprimez les autorisations Full Access et l’Application Access Policy, puis supprimez le Client Secret.
- Supprimez les fichiers d’index temporaires et la copie de travail EDB. La copie contient tous les e-mails de toutes les boîtes aux lettres de la base de données.
- Dans Exchange Online, supprimez de nouveau l’App ID de `EwsAllowedAppIDs` si PowerControls n’est pas utilisé régulièrement.

## Sources

1.  [Ontrack PowerControls for Exchange User Guide (PDF)](https://download.ontrack.com/downloads/OPCEX_Manual.pdf): Manuel avec Data Wizard, types de cibles, règles de copier-coller, limites PST, ligne de commande et configuration EWS pour Office 365.

2.  [Ontrack: PowerControls Current Version](https://ontrack.com/en-us/powercontrols/versions): Version actuelle avec accès au paquet d’installation via le formulaire d’essai.

3.  [Ontrack ExtractWizard Readme (PDF)](https://download.ontrack.com/downloads/OPCEW_Readme.pdf): Formats de sauvegarde pris en charge et ordre de mise à jour avec Ontrack Administrative Server.

4.  [Ontrack: PowerControls Version Documentation](https://www.ontrack.com/en-us/blog/powercontrols-version): Historique des versions ; 9.6.4 du 9 octobre 2025 avec Exchange Server SE, Outlook 2024 et Windows Server 2025.

5.  [Ontrack: PowerControls for Exchange](https://www.ontrack.com/en-us/powercontrols/exchange): Page produit avec les formats de sauvegarde pris en charge pour ExtractWizard et les PowerPacks.

6.  [Microsoft Learn: Recovery databases in Exchange Server](https://learn.microsoft.com/en-us/exchange/high-availability/disaster-recovery/recovery-databases): La méthode Microsoft avec Recovery Database et `New-MailboxRestoreRequest`.

7.  [Microsoft Learn: Eseutil (Technical Reference)](https://learn.microsoft.com/en-us/previous-versions/tn-archive/bb123872(v=exchg.65)): Référence archivée à `eseutil /mh`, `/r` et `/p` ; les commutateurs restent inchangés pour les versions actuelles.

8.  [Microsoft Learn: Limiting application permissions to specific Exchange Online mailboxes](https://learn.microsoft.com/en-us/graph/auth-limit-mailbox-access): Application Access Policy pour Graph et EWS.

9.  [Exchange Team Blog: Introducing EWSAllowedAppIDs](https://techcommunity.microsoft.com/blog/exchange/introducing-ewsallowedappids-preparing-final-phase-ews-retirement/4529471): Liste d’autorisation pour les applications EWS, syntaxe pour ajouter des entrées existantes.

10.  [MC1485116: EWS enforcement update for EWSAllowedAppIDs](https://mc.merill.net/message/MC1485116): Obligation de la liste d’autorisation à partir du 10 octobre 2026 et calendrier jusqu’en juillet 2027.
