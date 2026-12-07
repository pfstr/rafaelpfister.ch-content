---
title: "Eseguire un aggiornamento del BIOS in sicurezza: guida con l’esempio di ASRock AM5, inclusa la preparazione di BitLocker"
navTitle: "Aggiornamento BIOS"
description: "La procedura completa per un aggiornamento del BIOS con l’esempio di una scheda ASRock AM5: identificare la versione, verificare il download tramite hash, sospendere correttamente BitLocker, avviare UEFI (anche se F2 non funziona), aggiornare con Instant Flash e configurare opportunamente le impostazioni dopo l’aggiornamento."
date: "2026-08-26"
kategorie: "PC e hardware"
timeToRead: "8 min di lettura"
themen:
  - pc-hardware
produkte:
  - "windows-client"
protokolle:
  - "troubleshooting"
  - "releases"
slug: "eseguire-un-aggiornamento-del-bios-in-sicurezza-guida-con-l-esempio-di-asrock-am5-inclusa-la"
translationId: "article-82840b2d159b9367"
translationOf: bios-update-asrock-am5-sicher-durchfuehren
translationSourceHash: 693d7d55af58fea2ae7ba9895836705e3410320ba2712113d29ab25ae6c1a213
translationModel: gpt-5.6-terra
translatedAt: 2026-12-05T03:39:31.549Z
translationReview: automatic
url: https://rafaelpfister.ch/it/blog/eseguire-un-aggiornamento-del-bios-in-sicurezza-guida-con-l-esempio-di-asrock-am5-inclusa-la
---

Un aggiornamento del BIOS rientra tra le operazioni di manutenzione che si eseguono raramente e che quindi sollevano ogni volta le stesse domande: quale versione è quella giusta, come trasferirla in sicurezza sulla scheda e cosa bisogna considerare prima e dopo? Questa guida documenta l’intera procedura usando come esempio una ASRock A620I Lightning WiFi (socket AM5) con il metodo proprietario Instant Flash. I passaggi sono applicabili a qualsiasi scheda madre moderna; i punti critici (BitLocker, Fast Boot, ripristino delle impostazioni) sono indipendenti dal produttore.

## Quando è opportuno aggiornare il BIOS

Tre ragioni giustificano l’intervento. La prima sono le correzioni di sicurezza: le vulnerabilità del firmware possono essere risolte solo con un aggiornamento del BIOS e i changelog dei produttori di solito le menzionano solo brevemente. La seconda è la compatibilità: il supporto per nuove generazioni di CPU e una migliore compatibilità della memoria arrivano esclusivamente tramite nuove versioni del firmware; su AM5, tramite il firmware di riferimento AGESA di AMD, che i produttori di schede integrano nelle proprie versioni del BIOS. La terza è la stabilità: se un sistema si riavvia spontaneamente e il registro eventi riporta soltanto Kernel-Power 41 con `BugcheckCode=0`, l’arresto si è verificato a livello hardware o firmware, senza il coinvolgimento di Windows; cause tipiche sono tensioni instabili e il memory training, proprio il livello su cui intervengono le versioni AGESA. Voci come "Improve memory compatibility and system stability" oppure una gestione EXPO rivista nei changelog indicano che un aggiornamento affronta tali problemi. Se invece il sistema è stabile e non è interessato dalle vulnerabilità corrette, attendere è legittimo; un aggiornamento del BIOS senza motivo è un rischio senza vantaggi.

## Passaggio 1: rilevare lo stato attuale

Prima di scaricare qualsiasi cosa, servono due informazioni: il modello esatto della scheda e la versione del BIOS installata. PowerShell fornisce entrambe senza riavviare:

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Manufacturer, Model
Get-CimInstance Win32_BIOS | Select-Object SMBIOSBIOSVersion, ReleaseDate
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `Win32_ComputerSystem` | Argomento posizionale ClassName: classe CIM con produttore e modello del sistema |
| `Win32_BIOS` | Classe CIM con le informazioni sul firmware, incluse versione e data |
| `Select-Object <eigenschaften>` | Riduce l’output alle proprietà indicate |

</details>

Annotate la versione. Vi servirà in seguito per verificare il risultato e, leggendo i changelog, per sapere quali versioni state saltando.

## Passaggio 2: scaricare il BIOS e verificare il checksum

Scaricate il BIOS esclusivamente dalla pagina del prodotto del produttore, mai da portali di terze parti. ASRock pubblica il checksum SHA256 per ogni versione; dopo il download, confrontatelo prima ancora che il file si avvicini a una chiavetta USB:

```powershell
Get-FileHash .\A620I_Lightning_WiFi_4.43.zip -Algorithm SHA256
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `.\A620I_…_4.43.zip` | Argomento posizionale Path: il file da verificare |
| `-Algorithm SHA256` | Algoritmo hash; deve corrispondere al tipo di checksum pubblicato dal produttore |

</details>

Se il valore non corrisponde a quello indicato dal produttore, il download è danneggiato o manomesso: non eseguite il flash. Dopo l’estrazione rimane un singolo file ROM, nell’esempio `A62IRW_4.43.ROM` da 32 MB.

## Passaggio 3: preparare la chiavetta USB

Il meccanismo di flash in UEFI ("Instant Flash" su ASRock, Q-Flash, EZ Flash o M-Flash presso altri produttori) legge la chiavetta direttamente dal firmware. Ciò significa che viene riconosciuto in modo affidabile solo FAT32, non NTFS ed exFAT. Quasi tutte le chiavette acquistate già pronte sono formattate in FAT32; potete verificarlo così:

```powershell
Get-CimInstance Win32_LogicalDisk -Filter "DriveType=2" |
  Select-Object DeviceID, FileSystem, VolumeName
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `Win32_LogicalDisk` | Classe CIM delle unità logiche |
| `-Filter "DriveType=2"` | Filtro WQL per supporti rimovibili; esclude dischi rigidi e unità CD |
| `Select-Object DeviceID, FileSystem, VolumeName` | Mostra lettera dell’unità, file system e nome del volume |

</details>

Copiate il file ROM nella directory radice della chiavetta. Una nuova formattazione è necessaria solo se il file system non è corretto. La capacità della chiavetta non è rilevante: il file è più piccolo di qualsiasi capacità comune oggi.

Una nota sulla scelta del metodo: molte schede offrono inoltre un pulsante BIOS Flashback, che esegue il flash senza CPU e senza un sistema funzionante. È la soluzione di recupero per una scheda che non si avvia più. Per un sistema funzionante, Instant Flash in UEFI è la strada corretta e più semplice. Gli strumenti di flash basati su Windows non sono né necessari né consigliabili sulle piattaforme attuali.

## Passaggio 4: sospendere BitLocker, altrimenti si rischia la richiesta della chiave

Questo è il punto che manca in molte guide. Se il disco di sistema è crittografato con BitLocker (spesso attivato automaticamente in Windows 11 con un account Microsoft), BitLocker associa la chiave ai valori misurati dal TPM. Un aggiornamento del BIOS modifica questi valori e, al riavvio successivo, Windows richiede la chiave di ripristino di 48 cifre. Chi non l’ha a portata di mano si ritrova con un sistema inaccessibile.

BitLocker include un meccanismo specifico per questo scenario. In una PowerShell con diritti di amministratore:

```powershell
Suspend-BitLocker -MountPoint C: -RebootCount 2
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `-MountPoint C:` | Il volume interessato, qui il disco di sistema |
| `-RebootCount 2` | Numero di riavvii per i quali la protezione resta sospesa (da 0 a 15; 0 = fino alla riattivazione manuale) |

</details>

Il valore 2 copre entrambi i riavvii previsti (uno verso UEFI, uno dopo il flash); in seguito la protezione si riattiva automaticamente e associa la chiave ai nuovi valori misurati. Indipendentemente da ciò, verificate prima che la chiave di ripristino sia reperibile, ad esempio nell’account Microsoft all’indirizzo aka.ms/myrecoverykey oppure tramite `manage-bde -protectors -get C:`.

## Passaggio 5: accedere a UEFI, anche se F2 non risponde

Il metodo classico, premendo F2 o Canc all’accensione, spesso fallisce sui sistemi moderni: con Fast Boot attivato, il firmware inizializza la tastiera USB solo dopo il POST e la pressione del tasto non viene rilevata. Ma non dovete fare affidamento sul tasto: Windows può indirizzare direttamente il riavvio successivo alla configurazione UEFI. In una PowerShell con diritti di amministratore:

```powershell
shutdown /r /fw /t 5
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `/r` | Riavvia anziché arrestare il sistema |
| `/fw` | Imposta la variabile firmware che indirizza il successivo avvio direttamente alla configurazione UEFI; funziona solo insieme a un’opzione di spegnimento come `/r` e richiede diritti di amministratore |
| `/t 5` | Tempo di attesa in secondi prima dell’esecuzione |

</details>

Se il comando segnala l’errore 203 ("The system could not find the environment option that was entered"), quasi sempre mancano i diritti di amministratore: senza elevazione, il processo non può impostare la variabile firmware necessaria e il messaggio di errore non indica questa causa. Una seconda strada, senza variabile firmware, passa dall’ambiente di ripristino: `shutdown /r /o`, quindi Risoluzione dei problemi, Opzioni avanzate, Impostazioni firmware UEFI.

## Passaggio 6: eseguire il flash con Instant Flash

In UEFI trovate Instant Flash nel menu Tool. Lo strumento elenca tutti i file ROM presenti sulla chiavetta; dopo la selezione controlla il file, esegue il flash e riavvia automaticamente. Durante quei pochi minuti vale l’unica regola inderogabile dell’intera procedura: non interrompere l’alimentazione e non spegnere il computer. Un flash interrotto è l’unico passaggio di questa guida che può effettivamente rendere la scheda non avviabile (richiedendo quindi la procedura di recupero Flashback menzionata).

## Passaggio 7: completare le operazioni, perché l’aggiornamento ripristina tutto

Dopo il flash, tutte le impostazioni del BIOS tornano ai valori di fabbrica. È previsto e offre un’opportunità diagnostica: ora la RAM funziona senza profilo EXPO alla velocità base JEDEC. Se avete eseguito il flash per problemi di stabilità, lasciatela intenzionalmente così per una o due settimane. Se gli arresti anomali scompaiono, il profilo di memoria era coinvolto e potrete testare di nuovo EXPO in modo mirato con il nuovo firmware. Nell’uso quotidiano, la differenza tra 4800 e 6000 MT/s è appena percepibile al di fuori dei benchmark; un computer stabile vale ogni punto di benchmark.

Vale comunque la pena visitare due impostazioni in UEFI: chi ha avuto riavvii in inattività può impostare l’opzione "Power Supply Idle Control" su "Typical Current Idle" in Advanced, AMD CBS; questo attenua una nota incompatibilità di alcuni alimentatori con gli stati di inattività profondi delle CPU Ryzen. Chi invece vuole tornare a entrare nel setup tramite F2 può disattivare Fast Boot.

La verifica del risultato, di nuovo in Windows:

```powershell
Get-CimInstance Win32_BIOS | Select-Object SMBIOSBIOSVersion
Get-CimInstance Win32_PhysicalMemory |
  Select-Object PartNumber, ConfiguredClockSpeed
manage-bde -status C:
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `Win32_BIOS` | Classe CIM con la versione del firmware; `SMBIOSBIOSVersion` deve ora mostrare la nuova versione |
| `Win32_PhysicalMemory` | Classe CIM dei moduli di memoria; `ConfiguredClockSpeed` mostra la frequenza effettivamente applicata in MT/s |
| `-status` | manage-bde: mostra lo stato della crittografia e della protezione del volume |
| `C:` | Argomento posizionale: il volume da verificare |

</details>

La prima riga deve mostrare la nuova versione, la seconda la frequenza di memoria prevista e BitLocker deve segnalare di nuovo "Protezione attivata". Con questo, l’aggiornamento è completato e documentato. Se il flash è stato eseguito per problemi di stabilità, solo l’osservazione nelle settimane successive dirà se sono stati risolti, nel modo più semplice controllando la presenza di nuove voci Kernel-Power 41 nel registro eventi di sistema.

## Fonti

1.  [ASRock A620I Lightning WiFi, download del BIOS](https://pg.asrock.com/mb/AMD/A620I%20Lightning%20WiFi/index.asp#BIOS): elenco delle versioni con changelog, checksum SHA256 e metodi di aggiornamento supportati dalla scheda dell’esempio.

2.  [Microsoft Learn: Suspend-BitLocker](https://learn.microsoft.com/en-us/powershell/module/bitlocker/suspend-bitlocker): riferimento per sospendere la protezione BitLocker, incluso il parametro RebootCount.

3.  [Microsoft Learn: Advanced troubleshooting for Event ID 41](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/event-id-41-restart): classificazione di Kernel-Power 41 e significato di BugcheckCode 0.

4.  [Microsoft Learn: comando shutdown](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/shutdown): documentazione dei parametri /fw e /o per il riavvio rispettivamente in UEFI e nell’ambiente di ripristino.
