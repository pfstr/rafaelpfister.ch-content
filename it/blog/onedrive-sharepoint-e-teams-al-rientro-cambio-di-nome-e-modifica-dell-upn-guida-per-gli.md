---
title: "OneDrive, SharePoint e Teams al rientro, cambio di nome e modifica dell'UPN: guida per gli amministratori"
navTitle: "Rientro e cambio di nome"
description: "Perché OneDrive, SharePoint e Teams mostrano errori di accesso, duplicati e link non validi dopo un rientro o un cambio di nome, come risolvere i casi e come eseguire un offboarding che prevenga questi problemi."
date: "2026-12-04"
kategorie: "OneDrive"
timeToRead: "12 min di lettura"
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
slug: "onedrive-sharepoint-e-teams-al-rientro-cambio-di-nome-e-modifica-dell-upn-guida-per-gli"
translationId: "article-66982eba9dc63ce2"
translationOf: onedrive-wiedereintritt-namenswechsel
url: https://rafaelpfister.ch/it/blog/onedrive-sharepoint-e-teams-al-rientro-cambio-di-nome-e-modifica-dell-upn-guida-per-gli
translationSourceHash: fa8142060489982b100b00830c82d51dd04b94c2bc9b647873a13b7a8071f8bf
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T09:51:32.966Z
translationReview: automatic
---

# OneDrive, SharePoint e Teams al rientro, cambio di nome e modifica dell'UPN: guida per gli amministratori

In breve: internamente OneDrive e SharePoint utilizzano l'ID di un account, non il suo nome. Se un account viene eliminato e ricreato con lo stesso nome utente, Microsoft 365 lo considera una nuova persona. Se cambia il nome utente, cambia l'URL di OneDrive. Entrambi i casi causano errori di accesso, duplicati e link non validi. La misura più efficace è un offboarding che blocchi gli account anziché eliminarli e una modifica dell'UPN solo dove necessaria.

Nella pratica, queste domande si presentano regolarmente: una collaboratrice rientra dopo un anno e non ha più accesso ad alcun file di Teams. Dopo un matrimonio, l'app OneDrive nella barra laterale di Teams apre ancora OneDrive con il vecchio nome, mentre OneDrive nel browser e in Esplora file usa già il nuovo indirizzo. Questa guida descrive le cause, la risoluzione e la prevenzione dei casi più comuni.

## Quali identificatori ha un account

| Identificatore | Dove si trova | Cambia in caso di |
|---|---|---|
| Object ID | Microsoft Entra | Creazione di un nuovo account |
| PUID (NameId) | Elenco UserInfo di ogni sito SharePoint e OneDrive | Creazione di un nuovo account |
| `userPrincipalName` (UPN) | Entra, nome di accesso | Cambio di nome, cambio di dominio |
| URL di OneDrive | deriva dall'UPN, ad es. `/personal/anna_meier_example_com` | qualsiasi modifica dell'UPN |
| `ImmutableId` / `sourceAnchor` | Entra, da `mS-DS-ConsistencyGuid` o `objectGUID` in AD | Creazione di un nuovo account AD (ibrido) |

Ne derivano due categorie di errori. In caso di nuova creazione, il nome rimane uguale ma gli ID cambiano. SharePoint continua a conoscere il vecchio PUID nei propri elenchi UserInfo e nega l'accesso al nuovo account. In caso di modifica dell'UPN, gli ID rimangono uguali, ma cambia l'URL di OneDrive. Le autorizzazioni rimangono, i link e i collegamenti salvati no.

## Scenario 1: uscita e rientro

Flusso tipico: al momento dell'uscita, l'account viene eliminato. Mesi dopo, la persona rientra e riceve un nuovo account con lo stesso UPN.

Sintomi:

- «Accesso negato» su siti SharePoint e canali Teams, anche se la persona si trova nel gruppo corretto.
- Un nuovo OneDrive con un suffisso nell'URL, ad es. `/personal/anna_meier_example_com1`, finché il vecchio OneDrive è ancora in conservazione.
- Nei siti compare un secondo vecchio account con lo stesso indirizzo e-mail.
- Le condivisioni assegnate alla persona prima dell'uscita valgono per il vecchio oggetto.

Microsoft definisce questa situazione **Site User ID Mismatch**: l'elenco UserInfo del sito contiene il vecchio ID, mentre il nuovo account ne ha uno diverso.

### Prevenzione

Non eliminate subito gli account quando una persona lascia l'azienda. Bloccate l'accesso, revocate le sessioni e rimuovete la licenza. Se la persona rientra, riattivate e assegnate nuovamente la licenza allo stesso account. Object ID, PUID, OneDrive e autorizzazioni rimangono così invariati.

Occorre tuttavia rispettare le regole per i OneDrive senza licenza: dopo 60 giorni senza licenza, Microsoft imposta OneDrive in sola lettura; dopo 93 giorni viene archiviato. Con la fatturazione attivata, rimane a pagamento nell'archivio; senza fatturazione, inizia l'eliminazione. Per rientri prevedibili (maternità, anno sabbatico, impieghi stagionali), vale comunque la pena mantenere l'account. Per tutti gli altri, trasferire i dati al superiore prima dell'eliminazione è la soluzione più ordinata.

### Ripristinare un account eliminato invece di crearne uno nuovo

Gli utenti eliminati rimangono per 30 giorni nello stato «soft-deleted» e possono essere ripristinati con tutte le proprietà. In seguito inizia l'eliminazione definitiva; nessuno può ripristinare un account eliminato definitivamente, nemmeno il supporto Microsoft. Se l'uscita risale a meno di 30 giorni fa, ripristinate l'account invece di crearne uno nuovo:

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All"
Get-MgDirectoryDeletedItemAsUser -All |
    Where-Object UserPrincipalName -like "*anna.meier*" |
    Select-Object Id, DisplayName, UserPrincipalName, DeletedDateTime
Restore-MgDirectoryDeletedItem -DirectoryObjectId "<Id>"
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `-Scopes "User.ReadWrite.All"` | Autorizzazione per leggere e ripristinare gli utenti eliminati |
| `-All` | Legge tutti gli utenti eliminati, non solo la prima pagina |
| `Where-Object UserPrincipalName -like` | Filtra l'account interessato; gli UPN eliminati spesso hanno l'Object ID come prefisso |
| `-DirectoryObjectId` | Object ID dell'account eliminato dalla query precedente |

</details>

Il ripristino ripristina anche le licenze assegnate al momento dell'eliminazione, anche se non sono disponibili licenze libere. Verificate quindi il conteggio delle licenze. Se nel frattempo è già stato creato un nuovo account con lo stesso UPN, eliminatelo prima; altrimenti il ripristino non riesce a causa dell'UPN duplicato.

### Recuperare il vecchio OneDrive

Se è già stato creato un nuovo account, il vecchio OneDrive rimane in conservazione per gli utenti eliminati, per impostazione predefinita 30 giorni. Con SharePoint Online Management Shell è possibile trovarlo e ripristinarlo:

```powershell
Get-SPODeletedSite -IncludeOnlyPersonalSite |
    Where-Object Url -like "*anna_meier*"
$alt = "https://example-my.sharepoint.com/personal/anna_meier_example_com"
Restore-SPODeletedSite -Identity $alt
Set-SPOUser -Site $alt -LoginName "admin@example.com" -IsSiteCollectionAdmin $true
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `-IncludeOnlyPersonalSite` | Elenca solo i OneDrive eliminati, non i siti dei team |
| `Restore-SPODeletedSite -Identity` | Ripristina il sito all'URL originale |
| `Set-SPOUser -Site` | Sito su cui viene impostata l'autorizzazione |
| `-LoginName` | Account che riceve l'accesso, qui un account amministratore |
| `-IsSiteCollectionAdmin $true` | Rende l'account amministratore della raccolta siti |

</details>

Copiate quindi i dati necessari nel nuovo OneDrive, ad esempio con SharePoint Migration Tool o Migration Manager. Microsoft vieta esplicitamente agli amministratori di associare a un nuovo account un OneDrive precedentemente posseduto da un altro account. Rimane quindi solo la copia dei dati.

### Risolvere Site User ID Mismatch

Microsoft mette a disposizione la diagnostica **Site User Mismatch** nel Microsoft 365 Admin Center. Si avvia con un account amministratore SharePoint tramite «Run Tests» e richiede l'UPN dell'account e l'URL del sito interessato. Se rileva un ID diverso nell'elenco UserInfo, offre la possibilità di rimuovere la vecchia voce. Assegnate quindi nuovamente le autorizzazioni al nuovo account. La modifica può richiedere fino a 24 ore. Per i siti OneDrive, secondo Microsoft la diagnostica è l'unico metodo consigliato; modificare manualmente il proprietario o le proprietà del profilo non aiuta.

Per singoli siti SharePoint, la vecchia voce può essere rimossa anche tramite PowerShell:

```powershell
$site = "https://example.sharepoint.com/sites/Projekte"
Remove-SPOUser -Site $site -LoginName "anna.meier@example.com"
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `-Site` | URL del sito il cui elenco UserInfo viene ripulito |
| `-LoginName` | UPN dell'account; rimuove la voce con il vecchio ID |

</details>

Al successivo accesso, SharePoint crea la voce con il nuovo ID. In Teams, questo riguarda il sito SharePoint associato a ogni team di cui la persona era membro. Con molti siti, la diagnostica per sito è più veloce di una ricerca di tutte le voci.

## Scenario 2: cambio di nome (modifica dell'UPN)

Se cambia il cognome, spesso viene aggiornato anche l'UPN, ad esempio da `anna.meier@` a `anna.keller@`. Object ID e PUID rimangono uguali e quindi anche le autorizzazioni. Tuttavia, cambia l'URL di OneDrive. Secondo Microsoft, la modifica richiede diverse ore prima di essere propagata ovunque.

Conseguenze del nuovo URL di OneDrive:

| Area | Effetto | Misura |
|---|---|---|
| File OneDrive condivisi | I link al vecchio URL non sono validi | Condividere di nuovo i file |
| App OneDrive in Teams (barra laterale sinistra) | Continua a puntare al vecchio URL di OneDrive e mostra «404 Files not found» oppure OneDrive con il vecchio nome | Soluzione alternativa sotto |
| Client di sincronizzazione | Passa automaticamente al nuovo URL; temporaneamente errore «You don't have permission to sync this library» | Riavviare l'app di sincronizzazione |
| OneNote | I blocchi appunti in OneDrive non sono raggiungibili | Chiudere e riaprire i blocchi appunti |
| Preferiti, collegamenti e «Usati di recente» in Office | Puntano al vecchio URL | Aprire di nuovo i file tramite OneDrive |
| Office Backstage | Mostra ancora il vecchio UPN | Disconnettersi e accedere di nuovo a Office |
| Power Automate, Power Apps, flussi di lavoro | I riferimenti all'URL di OneDrive non sono validi | Adattare l'URL |
| Ricerca, Delve | Usano ancora per qualche tempo il vecchio URL | Attendere |

Microsoft descrive come non validi i link al vecchio URL e prevede che la persona condivida nuovamente i file interessati. Per i vecchi messaggi di chat non esiste un modo per riscrivere i link in blocco.

L'app OneDrive nella barra laterale sinistra di Teams (scorciatoia Ctrl+8) è spesso l'unico punto che continua a puntare al vecchio URL dopo la modifica. Microsoft documenta la seguente soluzione alternativa: la persona interessata apre una chat 1:1, allega un file tramite «Carica da questo dispositivo», lo invia e quindi apre l'app OneDrive in Teams. In questo modo viene nuovamente determinato il percorso di archiviazione di OneDrive. Se l'app continua a usare il vecchio URL, è utile svuotare la cache di Teams. Chiudete completamente Teams ed eliminate il contenuto di questa cartella:

```powershell
$cache = "$env:LOCALAPPDATA\Packages\MSTeams_8wekyb3d8bbwe\LocalCache\Microsoft\MSTeams"
Remove-Item -Path "$cache\*" -Recurse -Force
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `-Path "$cache\*"` | Elimina il contenuto della cartella cache del nuovo client Teams, non la cartella stessa |
| `-Recurse` | Include le sottocartelle |
| `-Force` | Elimina anche i file nascosti e di sola lettura |

</details>

Microsoft sconsiglia di svuotare la cache in caso di problemi con chat o canali (messaggi mancanti, contatori errati), poiché si perdono i log diagnostici. Tuttavia, è adatto al caso di un URL OneDrive obsoleto.

### Modificare l'UPN solo se necessario

In caso di cambio di nome, spesso è sufficiente modificare il nome visualizzato e l'indirizzo SMTP primario. Il vecchio indirizzo rimane come indirizzo proxy aggiuntivo e le e-mail inviate a tale indirizzo continuano a essere recapitate. L'UPN e quindi l'URL di OneDrive restano invariati e nessun link diventa non valido. Lo svantaggio è che la persona continua ad accedere con il vecchio nome. È preferibile chiarire in anticipo con la persona se questo sia accettabile.

Se l'UPN viene modificato, informate prima la persona, pianificate la modifica per un venerdì sera o un altro momento tranquillo e pianificate la nuova condivisione dei file più importanti. In ambienti ibridi, modificate l'UPN in AD, non in Entra; Entra Connect lo applica alla sincronizzazione successiva.

## Scenario 3: cambio di dominio per molti account

Un nuovo nome aziendale o una fusione modifica contemporaneamente il suffisso UPN di molti account, ad esempio da `@alt.example` a `@neu.example`. Tecnicamente è la stessa modifica dell'UPN dello scenario 2, ma per tutti gli account contemporaneamente. Microsoft consiglia di eseguire le modifiche in gruppi e di avviarle prima di un fine settimana o al di fuori dell'orario lavorativo.

Oltre ai punti dello scenario 2, vale quanto segue:

- Rilevate prima tutti i flussi Power Automate, le Power Apps e gli script che contengono URL OneDrive.
- Informate gli utenti che i preferiti e i collegamenti ai file OneDrive diventeranno non validi.
- Mantenete il vecchio dominio come dominio accettato e come indirizzo proxy, affinché le e-mail agli indirizzi precedenti vengano recapitate.

## Scenario 4: ibrido: account ricreato in AD o spostato fuori dall'ambito di sincronizzazione

Negli ambienti con Entra Connect, il problema dello scenario 1 si verifica anche senza eliminazione nell'Admin Center:

- **Account eliminato e ricreato in AD:** il nuovo account AD ha un nuovo `objectGUID` e quindi un nuovo `sourceAnchor`. Entra Connect crea un nuovo oggetto Entra, quello precedente viene eliminato.
- **Account spostato in un'OU non sincronizzata:** Entra Connect elimina l'oggetto Entra. Se l'account viene spostato nuovamente entro 30 giorni, la sincronizzazione ripristina il vecchio oggetto perché il `sourceAnchor` rimane uguale. Dopo 30 giorni viene creato un nuovo oggetto.

Per questo motivo, all'uscita disattivate gli account in AD invece di eliminarli o spostarli fuori dall'ambito di sincronizzazione.

Se un account AD è già stato ricreato e il vecchio oggetto Entra è ancora nello stato «soft-deleted», è possibile collegare il nuovo account AD al vecchio oggetto tramite Hard Match. A tale scopo, impostate `mS-DS-ConsistencyGuid` del nuovo account AD al valore del vecchio `ImmutableId`. Prima ripristinate il vecchio oggetto Entra e rimuovete un eventuale nuovo oggetto Entra già sincronizzato.

```powershell
$alt = Get-MgDirectoryDeletedItemAsUser -All -Property "Id,UserPrincipalName,OnPremisesImmutableId" |
    Where-Object UserPrincipalName -like "*anna.meier*"
$guid = [Convert]::FromBase64String($alt.OnPremisesImmutableId)
Set-ADUser -Identity "anna.meier" -Replace @{ "mS-DS-ConsistencyGuid" = $guid }
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `-Property "…OnPremisesImmutableId"` | Legge anche l'ImmutableId dell'oggetto eliminato; altrimenti non viene restituito |
| `[Convert]::FromBase64String()` | L'ImmutableId è Base64, l'attributo AD richiede i byte |
| `Set-ADUser -Identity` | `sAMAccountName` del nuovo account AD |
| `-Replace @{ … }` | Sovrascrive `mS-DS-ConsistencyGuid` con il vecchio valore |

</details>

Alla sincronizzazione successiva, Entra Connect trova il valore `ImmutableId` corrispondente e adotta il vecchio oggetto. I valori di AD sovrascrivono quelli nel cloud. Questo approccio presuppone che Entra Connect utilizzi `mS-DS-ConsistencyGuid` come `sourceAnchor`, che da anni è l'impostazione standard. Da luglio 2026, Entra blocca un Hard Match in determinati casi, tra cui account con un ruolo privilegiato assegnato o idoneo e account per cui `onPremisesObjectIdentifier` è già impostato. Se la sincronizzazione segnala poi un errore, verificate queste condizioni nella documentazione Microsoft su Entra Connect.

## Scenario 5: assegnare l'UPN di una persona uscita a un'altra persona

Se una nuova collaboratrice con lo stesso nome riceve l'UPN di una collaboratrice precedente, si applicano i problemi dello scenario 1, con in più una questione di protezione dei dati: condivisioni, appartenenze a gruppi e riferimenti nei siti erano destinati a un'altra persona.

- Non assegnate l'UPN di una persona uscita a qualcun altro finché il vecchio OneDrive rimane in conservazione o nell'archivio.
- In caso di omonimia, usate una distinzione nell'UPN, ad esempio `anna.meier2@` o un secondo nome.
- Se l'UPN è già stato assegnato, ripulite le vecchie voci tramite la diagnostica Site User Mismatch in tutti i siti a cui la persona precedente aveva accesso.

## Ripulire il client di sincronizzazione sul dispositivo

Dopo la creazione di un nuovo account, il client OneDrive sul dispositivo è ancora collegato al vecchio account. Le conseguenze tipiche sono duplicati con il nome del dispositivo come suffisso, errori di sincronizzazione e una cartella locale appartenente al vecchio OneDrive.

1. In OneDrive, in Impostazioni > Account, selezionate l'opzione «Disconnetti questo PC».
2. Rinominare la cartella locale `OneDrive - <Firma>`, ad esempio in `OneDrive - <Firma>_alt`.
3. In Gestione credenziali di Windows, eliminate le voci `OneDrive Cached Credential`.
4. Accedete con il nuovo account e attendete la sincronizzazione.
5. Copiate nella nuova cartella solo i file assenti dal nuovo OneDrive dalla cartella `_alt`, quindi eliminate la cartella.

Se il client rimane in uno stato errato, questo comando lo reimposta senza eliminare file:

```powershell
& "$env:LOCALAPPDATA\Microsoft\OneDrive\OneDrive.exe" /reset
```

In caso di modifica dell'UPN, questo passaggio generalmente non è necessario; il client passa autonomamente al nuovo URL. Di solito è sufficiente riavviare l'app di sincronizzazione.

## Estendere la conservazione dei OneDrive eliminati

La conservazione standard di 30 giorni è generalmente troppo breve per i rientri. Può essere estesa fino a 3650 giorni, nel SharePoint Admin Center in Impostazioni > Conservazione OneDrive oppure tramite PowerShell:

```powershell
Set-SPOTenant -OrphanedPersonalSitesRetentionPeriod 365
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `-OrphanedPersonalSitesRetentionPeriod` | Giorni per cui un OneDrive viene mantenuto dopo l'eliminazione dell'account; da 30 a 3650 |

</details>

L'impostazione si applica anche agli account già eliminati e ancora in conservazione. I criteri di conservazione e i Legal Hold di Microsoft Purview hanno la precedenza su questa impostazione.

## Checklist per offboarding e rientro

| Passaggio | Offboarding | Rientro |
|---|---|---|
| Account | Bloccare l'accesso, revocare le sessioni, non eliminare | Riattivare lo stesso account |
| Ibrido | Disattivare l'account AD, lasciarlo nell'OU sincronizzata | Riattivare l'account AD |
| Licenza | Rimuoverla o mantenerla per un rientro prevedibile | Assegnarla |
| OneDrive | Configurare l'accesso per il superiore, trasferire i dati importanti | Verificare che l'URL sia raggiungibile senza suffisso |
| Cassetta postale | Convertire in cassetta postale condivisa o inoltrare | Riconvertire |
| Account eliminato | | Ripristinare entro 30 giorni, non ricreare |
| Nuovo account inevitabile | | Ripristinare e copiare il vecchio OneDrive, diagnostica Site User Mismatch, ripulire il client di sincronizzazione |
| Cambio di nome | | Modificare nome visualizzato e SMTP; UPN solo se necessario, quindi condividere nuovamente i link |

## Fonti

1.  [Microsoft Learn: How UPN changes affect the OneDrive URL and OneDrive features](https://learn.microsoft.com/en-us/sharepoint/upn-changes): Effetti di una modifica dell'UPN su URL OneDrive, client di sincronizzazione, OneNote, Teams e condivisioni, con soluzione alternativa per l'app OneDrive in Teams.

2.  [Microsoft Learn: Fix site user ID mismatch in SharePoint or OneDrive](https://learn.microsoft.com/en-us/troubleshoot/sharepoint/sharing-and-permissions/fix-site-user-id-mismatch): Causa e sintomi dell'ID mismatch dopo la creazione di un nuovo account, esecuzione della diagnostica Site User Mismatch.

3.  [Microsoft Learn: Restore or remove a recently deleted user](https://learn.microsoft.com/en-us/entra/fundamentals/users-restore): Periodo di soft-delete di 30 giorni e ripristino degli utenti eliminati in Microsoft Entra.

4.  [Microsoft Learn: Restore a deleted OneDrive](https://learn.microsoft.com/en-us/sharepoint/restore-deleted-onedrive): Ripristino di OneDrive eliminati con `Get-SPODeletedSite` e `Restore-SPODeletedSite`.

5.  [Microsoft Learn: Set the OneDrive retention for deleted users](https://learn.microsoft.com/en-us/sharepoint/set-retention): Conservazione dei OneDrive eliminati, standard di 30 giorni, configurabile fino a 3650 giorni.

6.  [Microsoft Learn: Manage unlicensed OneDrive user accounts](https://learn.microsoft.com/en-us/sharepoint/unlicensed-onedrive-accounts): Sola lettura dopo 60 giorni e archiviazione dopo 93 giorni senza licenza, comportamento con e senza fatturazione.

7.  [Microsoft Learn: Microsoft Entra Connect: When you have an existing tenant](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-existing-tenant): Soft Match e Hard Match tramite `sourceAnchor` e `mS-DS-ConsistencyGuid`, limitazioni dal luglio 2026.

8.  [Microsoft Learn: Clear the Teams client cache](https://learn.microsoft.com/en-us/microsoftteams/troubleshoot/teams-administration/clear-teams-cache): Percorso della cache del nuovo client Teams e indicazioni su quando svuotarla non è opportuno.
