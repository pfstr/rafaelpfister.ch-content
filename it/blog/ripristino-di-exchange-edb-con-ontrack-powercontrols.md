---
title: "Ripristino di Exchange EDB con Ontrack PowerControls"
navTitle: "Ripristino EDB con PowerControls"
description: "Ripristinare singole e-mail, cartelle o intere cassette postali da un file EDB di Exchange senza montare il database: fornire i file, aprire l’EDB, connettere la destinazione (Exchange, Exchange Online, PST), ripristinare ed esportare."
date: "2026-11-27"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "12 min di lettura"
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
slug: "ripristino-di-exchange-edb-con-ontrack-powercontrols"
translationId: "article-ed21bfa955fa52d2"
draft: false
translationOf: ontrack-powercontrols-exchange-edb-restore
url: https://rafaelpfister.ch/it/blog/ripristino-di-exchange-edb-con-ontrack-powercontrols
translationSourceHash: 6ba235adbad255372d3dcc4f02c8e1fbee0ae03f6cd2ce4bb749cec5fa35261e
translationModel: gpt-5.6-terra
translatedAt: 2026-11-27T14:59:54.351Z
translationReview: automatic
---

In breve: Ontrack PowerControls apre un database Exchange (`.edb`) direttamente come file, senza server Exchange e senza montaggio. È possibile cercare cassette postali, cartelle e singoli elementi e ripristinarli tramite copia e incolla in una cassetta postale Exchange, una cassetta postale Exchange Online o un file PST. La guida si riferisce a PowerControls 9.6.4 (ottobre 2025), la prima versione con supporto per Exchange Server SE, Outlook 2024 e Windows Server 2025.

## Quando usare PowerControls invece di Recovery Database

Exchange offre una propria procedura con il Recovery Database (RDB): ripristinare il database dal backup, montarlo come RDB e copiarlo in una cassetta postale di produzione con `New-MailboxRestoreRequest`. Ciò richiede un server Exchange con una versione adeguata, spazio sufficiente sul server delle cassette postali e un database coerente.

PowerControls è la scelta migliore nei seguenti casi:

- **Non è più disponibile un Exchange adeguato:** il database proviene da una versione dismessa, ad esempio da un backup di archivio di Exchange 2010, mentre l’ambiente ora usa Exchange Server SE o Exchange Online.
- **Ricerca granulare:** occorre trovare un’e-mail specifica tra più cassette postali o più stati di backup, con filtri per oggetto, contenuto, allegato e data.
- **Esportazione anziché ripristino:** i risultati devono essere consegnati come PST o MSG a legali, revisori o all’utente, non ripristinati nella cassetta postale.
- **Ripristino in Exchange Online:** l’EDB è disponibile solo dall’epoca on-premises, mentre la cassetta postale è già stata migrata.

PowerControls non modifica il file `.edb` né i file di log associati. Al primo accesso crea soltanto file indice (`.idx`, `.dat`) nel percorso temporaneo.

## Requisiti

| Voce | Requisito |
|---|---|
| Versione | PowerControls 9.6.4 per Exchange Server SE come origine o destinazione |
| Computer di ripristino | Client Windows o Windows Server con Outlook (Outlook 2016 e versioni successive si connettono solo tramite Autodiscover) |
| Licenza | La versione di prova dura 30 giorni. Apre origini e destinazioni, esegue ricerche, verifiche e report, ma non copia né esporta |
| Autorizzazioni Exchange On-Premises | Full Access su ogni cassetta postale di destinazione in cui viene eseguito il ripristino |
| Autorizzazioni per la creazione delle cassette postali | Diritti AD per creare cassette postali e gli Exchange Management Tools nella stessa versione e CU del server di destinazione |
| Autorizzazioni Exchange Online | Registrazione di app in Entra ID con `full_access_as_app` (EWS), vedere la sezione Exchange Online |
| Spazio su disco | Spazio per la copia dell’EDB più file indice temporanei approssimativamente delle dimensioni dei file di log |

L’elenco completo dei sistemi operativi, delle versioni di Outlook e delle versioni di Exchange supportati è disponibile nel readme del pacchetto di installazione.

### Verificare la versione prima dell’apertura

In **Help > About**, verificare quale versione di PowerControls è installata e confrontarla con la build dei server Exchange da cui proviene il database:

```powershell
Get-ExchangeServer | Format-Table Name, AdminDisplayVersion -AutoSize
```

| Build | Versione | PowerControls |
|---|---|---|
| `15.2.1544` e precedenti | Exchange 2019 CU14 e precedenti | dalla 9.2 |
| `15.2.1748` | Exchange 2019 CU15 (febbraio 2025) | successiva alla 9.6.2 |
| `15.2.2562` e successive | Exchange Server SE | 9.6.4 |

Se PowerControls, dopo l’apertura, mostra la struttura delle cartelle ma nessun elemento in alcuna cartella, la prima causa da escludere è una versione troppo vecchia di PowerControls.

### Installare un aggiornamento

PowerControls non dispone di una funzione di aggiornamento integrata. Una nuova versione viene installata sopra quella esistente:

1. Richiedere il pacchetto di installazione al supporto Ontrack usando il numero di licenza da **Help > About > License Info**. In alternativa, viene inviato via e-mail tramite il modulo trial sul sito web di Ontrack. La versione trial e quella completa sono lo stesso pacchetto; la differenza è data dal file di licenza.
2. Chiudere le origini e le destinazioni aperte con **Close Store** e chiudere PowerControls. Eseguire il backup del file di licenza.
3. Eseguire il setup come amministratore.
4. In **Help > About**, verificare versione e licenza. Se PowerControls viene eseguito come Free Trial, importare nuovamente il file di licenza.
5. Eliminare i vecchi file `.idx` e `.dat` nel percorso temporaneo, in modo che la nuova versione ricrei l’indice.

Se si utilizza Ontrack Administrative Server (OAS) per la gestione dei diritti o l’auditing, prima dell’aggiornamento alla 9.6.4 l’OAS deve essere aggiornato alla 9.6.3.

## Fornire i file del database

Innanzitutto i file del database devono essere disponibili come file. Con un backup di immagine o VSS (Veeam, Rubrik, Windows Server Backup, Datto), ripristinare i file in una directory di lavoro tramite file-level restore oppure collegare lo snapshot come volume al computer di ripristino. Uno snapshot collegato è generalmente di sola lettura. È sufficiente, perché PowerControls non modifica l’EDB né i log; il percorso temporaneo deve quindi trovarsi su un’unità scrivibile. Con backup classici su nastro e backup agent-based (Backup Exec, NetBackup, Commvault, Data Protector, NetWorker, IBM TSM, Arcserve), Ontrack ExtractWizard, con licenza separata, estrae l’EDB direttamente dal set di backup.

Disporre i file come segue:

```text
D:\Restore\DB01\DB01.edb
D:\Restore\DB01\Logs\E00.chk
D:\Restore\DB01\Logs\E00*.log
D:\Restore\Temp\
```

- `.edb` in una directory, `.log` e `.chk` in una seconda directory. Le due directory possono essere diverse.
- I file di log non sono obbligatori, ma senza di essi mancano le transazioni che al momento del backup non erano ancora state scritte nell’EDB. A seconda dello stato del database, PowerControls segnala quindi errori di corruzione.
- Collocare il percorso temporaneo su un volume con spazio libero sufficiente, non sull’unità di sistema. Da Exchange 2007 ogni file di log occupa 1 MB; 3000 log richiedono quindi circa 3 GB nel percorso temporaneo.

Se il database proviene da una DAG, la directory dei log contiene ulteriori sottodirectory oltre ai log correnti. Per PowerControls conta solo la cartella principale con `E00.chk` e i file `E00*.log`:

| Contenuto | Significato | Per PowerControls |
|---|---|---|
| `E00.chk`, `E00*.log` nella cartella principale | File checkpoint e log correnti | Selezionare questa cartella |
| `*.jrs` nella cartella principale | Log di riserva del motore di database | Non necessari, ma non causano problemi |
| `IgnoredLogs` | Log di una copia passiva scartati dal servizio di replica | Non selezionare |
| `<Zeitstempel>E00OutOfDate` | Vecchi log dopo un reseed o un flusso di log divergente | Non selezionare |
| `incseedInspect` | Cartella di lavoro del reseed incrementale | Non selezionare |

Un conteggio per estensione di file indica se la cartella principale contiene i file previsti:

```powershell
Get-ChildItem "D:\Restore\DB01\Logs" -File |
  Group-Object Extension | Select-Object Name, Count
```

È possibile verificare preventivamente lo stato del database con `eseutil`. `eseutil.exe` si trova nella directory `Bin` di ogni installazione Exchange:

```powershell
eseutil /mh "D:\Restore\DB01\DB01.edb"
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `/m` | Modalità file dump: legge i metadati dal file senza modificarlo |
| `h` | Restituisce l’header del database, inclusi `State` e `Log Required` |
| `"D:\…\DB01.edb"` | Percorso del file di database |

</details>

`State: Clean Shutdown` indica che il database è coerente senza file di log. Con `Dirty Shutdown`, `Log Required` indica l’intervallo dei file di log che devono ancora essere riprodotti. Questi log devono quindi trovarsi nella directory dei log. PowerControls li riproduce autonomamente all’apertura. Non è necessario eseguire `eseutil /r` o `eseutil /p` sul database. Non eseguire mai `eseutil /p` sull’unica copia: l’hard repair rimuove definitivamente le pagine danneggiate.

## Aprire l’EDB come origine

All’avvio, PowerControls apre Data Wizard. In alternativa, avviarlo tramite **File > Use Wizard** oppure aprire direttamente l’origine tramite **File > Open Source**.

1. Nella pagina **Source Selection**, in **Select Source**, selezionare **EDB File (\*.edb)**.
2. In **EDB Path (\*.edb)** selezionare il file di database.
3. In **Log File Path (\*.log, \*.pat, \*.chk)** immettere la directory dei log. Dopo la selezione dell’EDB, PowerControls imposta automaticamente questo campo sulla directory dell’EDB, anche se i log si trovano altrove. Compilare quindi il campo solo dopo l’EDB e verificarlo prima di selezionare **Next**. La finestra **Browse For Folder** mostra solo cartelle, non file `.chk` o `.log`; va selezionata la cartella in cui si trovano. È inoltre possibile incollare direttamente il percorso nel campo.
4. In **Temporary File Path (\*.idx, \*.dat, \*.lkp)** immettere la directory Temp preparata.
5. Facoltativamente, in **Mailbox Criteria** limitare la visualizzazione a cassette postali specifiche. Nei database con molte cassette postali ciò velocizza il lavoro successivo.
6. Selezionare **Next**.

Nella pagina **Now Processing Data File**, PowerControls elabora il database in tre passaggi:

1. Pre-scan dei file di log (controllo di integrità)
2. Riproduzione dei file di log
3. Hashing dell’EDB (creazione della gerarchia delle cartelle)

Se viene visualizzato il messaggio **No log files found**, il campo **Log File Path** contiene generalmente ancora la cartella EDB. In questo caso, annullare con **Cancel** e correggere il percorso. Con **OK**, PowerControls apre il database senza log; per un database nello stato `Dirty Shutdown` mancano quindi le ultime transazioni prima del backup. Per `Clean Shutdown`, **OK** non comporta rischi.

Se i file di log sono danneggiati o mancanti, PowerControls propone ugualmente di proseguire senza log. Ciò è utile per una prima analisi. Per un ripristino completo, è preferibile recuperare i log mancanti dal backup. Alla successiva apertura dello stesso EDB, PowerControls usa i file indice già creati e l’operazione risulta quindi molto più rapida.

## Connettere la destinazione

Dopo l’origine, il wizard richiede la destinazione nella pagina **Target Selection**. In seguito, aggiungere destinazioni tramite **File > Open\Create Target**. Le aree di origine e destinazione possono contenere contemporaneamente più database, file PST e cassette postali.

| Destinazione | Utilizzo |
|---|---|
| **Outlook Data File (\*.pst)** | Esportazione per utenti, revisione o importazione in Exchange Online |
| **Single Mailbox (on-premise)** | Ripristino in una singola cassetta postale su Exchange On-Premises |
| **All Mailboxes (on-premise)** | Ripristino di più o di tutte le cassette postali di un’organizzazione, facoltativamente con creazione di cassette postali |
| **Specified Mailboxes (on-premise)** | Come sopra, filtrato per Hosted Organization o Address Book Policy |
| **Single Mailbox (Office 365)** | Ripristino in una cassetta postale Exchange Online tramite EWS con Modern Authentication |

### Exchange On-Premises

Per **Single Mailbox (on-premise)**, immettere l’indirizzo e-mail completo della cassetta postale di destinazione e lasciare attivato **Connect using Autodiscover**. Da Exchange 2013 non è più possibile l’accesso RPC diretto: PowerControls si connette tramite Outlook Anywhere o MAPI over HTTP con le impostazioni di Autodiscover. Se il computer di ripristino non è membro del dominio, PowerControls richiede nome utente, password e dominio di un account con accesso completo alla cassetta postale di destinazione.

Per **All Mailboxes (on-premise)**, specificare un Domain Controller e un qualsiasi server Exchange dalla versione 2013, oppure lasciare vuoto il nome del server. PowerControls apre tutte le cassette postali presenti nell’AD del DC specificato e accessibili all’account connesso.

L’account di ripristino richiede Full Access su ogni cassetta postale di destinazione. Per un ripristino limitato nel tempo, è possibile assegnare l’autorizzazione in modo mirato e rimuoverla in seguito:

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
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `-Identity` | Cassetta postale di destinazione in cui viene eseguito il ripristino |
| `-User` | Account con cui viene eseguito PowerControls |
| `-AccessRights FullAccess` | Accesso completo alla cassetta postale, richiesto da PowerControls per le operazioni di copia |
| `-AutoMapping $false` | Impedisce a Outlook di aggiungere automaticamente la cassetta postale all’account di ripristino |

</details>

Dopo il ripristino, rimuovere l’autorizzazione con `Remove-MailboxPermission` e gli stessi valori per `Identity`, `User` e `AccessRights`.

### Exchange Online

Per **Single Mailbox (Office 365)**, PowerControls si connette a Exchange Web Services (EWS) tramite OAuth. A questo scopo è necessaria una registrazione di app in Entra ID:

1. In Entra Admin Center, in **App registrations**, creare una nuova registrazione, ad esempio `PowerControls-Restore`.
2. In **Authentication**, aggiungere la piattaforma **Mobile and desktop applications** con l’URI di reindirizzamento `https://login.microsoftonline.com/common/oauth2/nativeclient`.
3. In **API permissions**, aggiungere l’Application Permission **Office 365 Exchange Online > full_access_as_app** e concedere l’Admin Consent.
4. In **Certificates & secrets**, creare un Client Secret con una durata breve.
5. Immettere **Application (client) ID**, **Directory (tenant) ID** e il valore del segreto in PowerControls nei campi **Client ID**, **Tenant ID** e **Client Secret**.

`full_access_as_app` consente all’app di accedere a ogni cassetta postale del tenant. Limitare l’accesso con una Application Access Policy a un gruppo di sicurezza abilitato alla posta elettronica che contiene solo le cassette postali di destinazione:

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
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `-AppId` | Application (client) ID della registrazione dell’app |
| `-PolicyScopeGroupId` | Gruppo di sicurezza abilitato alla posta elettronica con le cassette postali di destinazione consentite |
| `-AccessRight RestrictAccess` | L’app può accedere solo alle cassette postali di questo gruppo |
| `-Description` | Testo libero per la documentazione |

</details>

Con `Test-ApplicationAccessPolicy -AppId "<Application-ID>" -Identity "anna.muster@example.com"` verificare che la policy venga applicata. Al termine del ripristino, eliminare il Client Secret o l’intera registrazione dell’app.

#### Considerare la disattivazione di EWS in Exchange Online

Microsoft sta disattivando EWS in Exchange Online gradualmente. Dal 10 ottobre 2026, nei tenant con `EWSEnabled = True` si applica quanto segue: solo le app il cui App-ID è presente in `EwsAllowedAppIDs` possono usare EWS. Se l’App-ID di PowerControls manca da questo elenco, la connessione alla destinazione Office 365 non riesce. La modifica ha effetto solo dopo un massimo di 24 ore.

L’elenco non può essere integrato in modo incrementale. `Set-OrganizationConfig` sovrascrive l’intero valore. Leggere quindi prima l’elenco esistente e riscriverlo con l’aggiunta:

```powershell
$aktuell = Get-OrganizationConfig -RetrieveEwsOperationAccessPolicy |
  Select-Object -ExpandProperty EwsAllowedAppIDs
$neu = "<Application-ID>"
$liste = @($aktuell, $neu) | Where-Object { $_ }
Set-OrganizationConfig -EwsAllowedAppIDs ($liste -join ",")
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `-RetrieveEwsOperationAccessPolicy` | Legge le impostazioni di accesso EWS, incluso `EwsAllowedAppIDs` |
| `-ExpandProperty EwsAllowedAppIDs` | Restituisce l’elenco esistente come valore anziché come oggetto |
| `Where-Object { $_ }` | Rimuove una voce vuota se non esiste ancora alcun elenco |
| `-EwsAllowedAppIDs` | Imposta l’elenco completo, separato da virgole, degli App-ID consentiti |

</details>

Secondo Message Center MC1485116, la disattivazione dovrebbe essere completata entro l’inizio di luglio 2027. Successivamente, il ripristino diretto in Exchange Online tramite EWS non sarà più possibile, a meno che Ontrack non fornisca entro allora una connessione basata su Graph. Resta disponibile l’alternativa tramite PST: esportare in un PST con PowerControls e importare il PST nella cassetta postale tramite Purview Import o Outlook.

## Cercare elementi

Per singole e-mail, la ricerca è più rapida della navigazione tra le cartelle. Nell’area di origine selezionare il database, una cassetta postale o una cartella e aprire la ricerca tramite **Search** nella barra degli strumenti. La finestra **Find in Source** offre:

- **Search for words** e **Exclude words** per termini di ricerca ed esclusioni
- **Search In** con **Message Subject**, **Message Body**, **Attachment File Name(s)** e **Attachment Text**
- Filtri per data su **Received**, **Sent** o **Due** con **After** e **Before**

Copiare gli elementi trovati direttamente dall’elenco dei risultati. In **Edit > Preferences > General**, **Check for duplicate messages during search** elimina i risultati duplicati provenienti da più origini. L’opzione rallenta la ricerca.

## Ripristinare

Il ripristino stesso consiste in un copia e incolla dall’area di origine a quella di destinazione. La scelta tra **Paste** e **Paste Special** è decisiva:

| Elemento copiato | Incolla con | Risultato |
|---|---|---|
| Singole e-mail | **Paste** (`Ctrl+V`) | Le e-mail vengono inserite senza sottocartelle nella cartella di destinazione selezionata |
| Singole e-mail | **Paste Special** (`Ctrl+Y`) | La struttura originaria delle cartelle viene ricreata nella destinazione |
| Cartella, cassetta postale, intero EDB | **Paste** o drag-and-drop | La struttura delle cartelle viene sempre mantenuta |

Per i risultati di **Find in Source**, usare sempre **Paste Special**: i risultati provengono generalmente da cartelle diverse e senza Paste Special l’associazione viene persa.

Scenari tipici:

- **Recuperare una cartella eliminata di un utente:** copiare la cartella nell’area di origine e incollarla nella cassetta postale di destinazione o in una sottocartella come `Restore 2026-11-27`.
- **Ripristinare un’intera cassetta postale:** copiare la cassetta postale nell’area di origine e incollarla nella cassetta postale di destinazione. PowerControls crea una cartella con il nome della cassetta postale se non esiste.
- **Ripristinare l’intero database:** trascinare l’EDB sul nodo radice di Exchange della destinazione. PowerControls associa le cassette postali in base ai nomi. Con **Allow mailbox creation during copy** in **Edit > Preferences > Target Options**, crea le cassette postali mancanti; senza questa opzione le ignora.

Si consiglia di usare una cartella di ripristino dedicata nella cassetta postale di destinazione: l’utente vede chiaramente quali elementi provengono dal backup e si evitano duplicati nella posta in arrivo. Se viene copiata la cartella `Recoverable Items`, PowerControls la rinomina con la data, ad esempio `Recoverable Items (27.11.2026)`.

Dopo ogni operazione di copia si apre la finestra **Copy Progress**, con il numero di elementi, gli errori e le cassette postali alle quali la connessione è riuscita o non è riuscita. In caso di ripristino sul nodo radice del server, PowerControls elabora una cassetta postale alla volta. Solo questa finestra mostra se tutte le cassette postali sono state trasferite. Salvare il report tramite **Save** per la documentazione.

Con **Check for duplicate messages during copy and export** nelle impostazioni generali, PowerControls ignora le e-mail già presenti nella cartella di destinazione. È utile per ripristini ripetuti nella stessa cartella, ma rallenta l’operazione di copia.

## Esportare in PST

Per le consegne al di fuori di Exchange, l’esportazione è la funzione adatta. Fare clic con il pulsante destro del mouse sulla cassetta postale o sulla cartella, quindi selezionare **Export**. Nella finestra **Export Mailbox** o **Export Folder**, in **Format** selezionare PST, MSG o TXT e, se necessario, **Export Subfolders**.

- In **Edit > Preferences > Target Options**, attivare l’opzione **Create Unicode PSTs**. I vecchi PST in formato ANSI sono limitati a 2 GB.
- **Limit maximum PST file size** divide automaticamente le esportazioni di grandi dimensioni in più file (`_001.pst`, `_002.pst` e così via). Ciò è utile per l’importazione successiva in Exchange Online.
- Per i PST ANSI, PowerControls crea automaticamente cartelle successive come `Inbox (1)` dopo 16 383 elementi per cartella.

Se Outlook segnala «File access is denied» all’apertura del PST esportato, Outlook non dispone dell’accesso in scrittura al file. Outlook ne ha bisogno anche per la sola lettura. Cause frequenti:

- **Il PST è ancora aperto in PowerControls.** PowerControls mantiene aperti i PST di destinazione tramite MAPI finché non vengono chiusi con **Close Store** o finché il programma non viene terminato.
- **PowerControls è stato eseguito con un altro account.** Il file appartiene quindi a quell’account. Verificare con `icacls` e concedere all’utente Outlook diritti di modifica.
- **Attributo di sola lettura.** Rimuoverlo con `attrib -R <Datei>`.

```powershell
icacls "D:\Restore\anna.pst"
icacls "D:\Restore" /grant "EXAMPLE\anna.muster:(OI)(CI)M" /T
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `icacls <Datei>` | Mostra le autorizzazioni del file |
| `/grant "<Konto>:…"` | Concede all’account autorizzazioni aggiuntive |
| `(OI)(CI)` | Ereditarietà su file (Object Inherit) e sottocartelle (Container Inherit) |
| `M` | Modifica (Modify): lettura, scrittura, eliminazione |
| `/T` | Applica a tutti i file e alle sottocartelle esistenti |

</details>

Se la destinazione è già una cassetta postale, evitare il passaggio tramite PST: copiare direttamente le cartelle dall’origine alla cassetta postale di destinazione, come descritto nella sezione Ripristinare.

## Riga di comando

Le esportazioni ricorrenti o di grandi dimensioni possono essere eseguite tramite riga di comando. L’esempio seguente copia la posta in arrivo di una cassetta postale, incluse le sottocartelle, in un PST e scrive un report:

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
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `-copy` | Operazione di copia (alternative: `-export`, `-list`, `-integ`) |
| `-r` | Include le sottocartelle |
| `-o D:\Restore\report.txt` | File di report; se esiste, PowerControls aggiunge i dati |
| `D:\Restore\DB01\DB01.edb` | Database di origine |
| `-l D:\Restore\DB01\Logs` | Directory dei file di log |
| `-t D:\Restore\Temp` | Percorso temporaneo per i file indice |
| `"anna.muster\Inbox"` | Percorso di origine: cassetta postale (nome visualizzato o UPN) e cartella |
| `D:\Restore\anna.pst` | Destinazione: file PST o `Server;Postfach` |
| `$ROOT` | Cartella di destinazione: radice della destinazione |

</details>

Con `-d:received -a:<mm/dd/yyyy> -b:<mm/dd/yyyy>` limitare l’operazione a un intervallo di tempo; con `-list` visualizzare preventivamente le cassette postali del database. La sintassi completa è mostrata da `powercontrols -h`.

## Dopo il ripristino

- Archiviare il report di **Copy Progress** o della riga di comando.
- Rimuovere le autorizzazioni Full Access e la Application Access Policy, eliminare il Client Secret.
- Eliminare i file indice temporanei e la copia di lavoro dell’EDB. La copia contiene tutte le e-mail di tutte le cassette postali del database.
- In Exchange Online, rimuovere nuovamente l’App-ID da `EwsAllowedAppIDs` se PowerControls non viene usato regolarmente.

## Fonti

1.  [Ontrack PowerControls for Exchange User Guide (PDF)](https://download.ontrack.com/downloads/OPCEX_Manual.pdf): Manuale con Data Wizard, tipi di destinazione, regole di copia e incolla, limiti PST, riga di comando e configurazione EWS per Office 365.

2.  [Ontrack: PowerControls Current Version](https://ontrack.com/en-us/powercontrols/versions): Versione attuale con accesso al pacchetto di installazione tramite il modulo trial.

3.  [Ontrack ExtractWizard Readme (PDF)](https://download.ontrack.com/downloads/OPCEW_Readme.pdf): Formati di backup supportati e sequenza di aggiornamento con Ontrack Administrative Server.

4.  [Ontrack: PowerControls Version Documentation](https://www.ontrack.com/en-us/blog/powercontrols-version): Cronologia delle versioni; 9.6.4 del 9 ottobre 2025 con Exchange Server SE, Outlook 2024 e Windows Server 2025.

5.  [Ontrack: PowerControls for Exchange](https://www.ontrack.com/en-us/powercontrols/exchange): Pagina del prodotto con formati di backup supportati per ExtractWizard e PowerPacks.

6.  [Microsoft Learn: Recovery databases in Exchange Server](https://learn.microsoft.com/en-us/exchange/high-availability/disaster-recovery/recovery-databases): Procedura Microsoft con Recovery Database e `New-MailboxRestoreRequest`.

7.  [Microsoft Learn: Eseutil (Technical Reference)](https://learn.microsoft.com/en-us/previous-versions/tn-archive/bb123872(v=exchg.65)): Riferimento archiviato a `eseutil /mh`, `/r` e `/p`; gli switch rimangono invariati per le versioni correnti.

8.  [Microsoft Learn: Limiting application permissions to specific Exchange Online mailboxes](https://learn.microsoft.com/en-us/graph/auth-limit-mailbox-access): Application Access Policy per Graph ed EWS.

9.  [Exchange Team Blog: Introducing EWSAllowedAppIDs](https://techcommunity.microsoft.com/blog/exchange/introducing-ewsallowedappids-preparing-final-phase-ews-retirement/4529471): Elenco allow per app EWS, sintassi per aggiungere voci esistenti.

10.  [MC1485116: EWS enforcement update for EWSAllowedAppIDs](https://mc.merill.net/message/MC1485116): Obbligo dell’elenco allow dal 10 ottobre 2026 e calendario fino a luglio 2027.
