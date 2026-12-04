---
title: "Microsoft Entra Connect Sync 2.6.91.0 e 2.6.92.0: correzioni di sicurezza, migrazione a Cloud Sync e aggiornamento obbligatorio entro aprile 2027"
navTitle: "Microsoft Entra Connect Sync 2.6.92.0"
description: "La versione 2.6.91.0 introduce correzioni di sicurezza, il passaggio guidato a Cloud Sync e risolve i problemi noti della 2.6.84.0; l'hotfix 2.6.92.0 corregge la configurazione dell'autenticazione pass-through. Entro il 7 aprile 2027 tutti i server devono eseguire almeno la versione 2.6.84.0 con l'autenticazione basata su applicazione."
date: "2026-10-26"
kategorie: "Microsoft Entra"
timeToRead: "8 min di lettura"
themen:
  - microsoft-entra
  - active-directory-entra
produkte:
  - "entra"
  - "entra-connect-releases"
protokolle:
  - "releases"
slug: "microsoft-entra-connect-sync-2-6-91-0-e-2-6-92-0-correzioni-di-sicurezza-migrazione-a-cloud"
translationId: article-59a51ef69f2e3538
translationOf: entra-connect-2-6-92-0
translationSourceHash: 7be23e35ebf92c032f8624f4ef44445d081374872fec8cc4381c8c73ccbf8af0
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:36:22.046Z
translationReview: automatic
url: https://rafaelpfister.ch/it/blog/microsoft-entra-connect-sync-2-6-91-0-e-2-6-92-0-correzioni-di-sicurezza-migrazione-a-cloud
---

# Microsoft Entra Connect Sync 2.6.91.0 e 2.6.92.0: correzioni di sicurezza, migrazione a Cloud Sync e aggiornamento obbligatorio entro aprile 2027

Microsoft ha rilasciato Entra Connect Sync 2.6.91.0 il 16 settembre 2026 e l'hotfix 2.6.92.0 il 23 settembre 2026, entrambi disponibili solo come download tramite il Microsoft Entra Admin Center. La versione 2.6.91.0 risolve vulnerabilità di sicurezza in componenti di terze parti inclusi, rende generalmente disponibile l'accesso resistente al phishing nella procedura guidata di configurazione, introduce un processo di migrazione guidata a Microsoft Entra Cloud Sync e corregge i tre problemi noti della versione 2.6.84.0. La versione 2.6.92.0 risolve un errore della 2.6.91.0 durante la configurazione dell'autenticazione pass-through. Microsoft indica inoltre una scadenza fissa: entro il 7 aprile 2027 tutti i server devono eseguire almeno la versione 2.6.84.0 e utilizzare l'autenticazione basata su applicazione, altrimenti la sincronizzazione si interromperà. L'articolo è rivolto agli amministratori che gestiscono Entra Connect Sync. La situazione precedente è descritta nell'articolo su [Entra Connect Sync 2.6.84.0](/blog/entra-connect-2-6-84-0).

## Panoramica delle versioni

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| 2.6.91.0 | 16.09.2026 | Rilascio di funzionalità e sicurezza (download) | Correzioni di sicurezza in componenti di terze parti, assistente di migrazione a Cloud Sync, disponibilità generale dell'accesso con passkey nella procedura guidata, nuove autorizzazioni Microsoft Graph, correzioni per i problemi noti della 2.6.84.0 |
| 2.6.92.0 | 23.09.2026 | Hotfix con correzioni di sicurezza (download) | Risolve la registrazione non riuscita dell'Authentication Agent durante l'attivazione dell'autenticazione pass-through |

Nelle note sulla versione Microsoft classifica la 2.6.92.0 come rilascio con correzioni di sicurezza e consiglia di aggiornare «il prima possibile». Per nessuna delle due versioni è previsto un rollout di aggiornamento automatico (al 26 ottobre 2026). Anche la 2.6.84.0 continua a essere disponibile solo come download.

## Aggiornamento obbligatorio entro il 7 aprile 2027

La cronologia delle versioni e la guida all'aggiornamento riportano ora un avviso identico: Entra Connect Sync deve essere aggiornato alla versione 2.6.84.0 o successiva ed essere convertito all'autenticazione basata su applicazione (ABA) entro il 7 aprile 2027. Microsoft dismetterà l'autenticazione legacy tramite il Directory Synchronization Account; i server che non soddisfano questi requisiti non sincronizzeranno più dopo questa data. Se la sincronizzazione si interrompe, secondo Microsoft un aggiornamento alla versione corrente seguito dalla configurazione ABA ripristina il funzionamento.

Per la pianificazione è determinante una modifica del comportamento introdotta con la 2.6.84.0: da questa versione Entra Connect non converte più autonomamente i server esistenti ad ABA. Solo le nuove installazioni configurano ABA automaticamente. Pertanto, il solo aggiornamento non soddisfa la scadenza. I server esistenti devono essere convertiti nella procedura guidata tramite **Additional tasks** > **Configure application-based authentication to Microsoft Entra ID**.

La procedura guidata mostra il metodo attualmente utilizzato da un server in **View or export current configuration**. Microsoft indica inoltre questo cmdlet:

```powershell
Get-ADSyncEntraConnectorCredential
```

Il valore restituito `ConnectorIdentityType` è `ServiceAccount` (account legacy) oppure `Application` (ABA). Se compare `ServiceAccount`, la conversione è necessaria prima del 7 aprile 2027. Dopo una conversione riuscita, Microsoft consiglia di rimuovere il vecchio Directory Synchronization Account da Entra ID.

## Versione 2.6.91.0

### Correzioni di sicurezza

Le note sulla versione indicano vulnerabilità di sicurezza risolte in componenti di terze parti inclusi, autorizzazioni rafforzate per i file temporanei locali e download protetti delle immagini del profilo nel connettore SharePoint. Microsoft non indica numeri CVE, valori CVSS o componenti interessati. Non è quindi possibile classificare la gravità sulla base delle fonti pubbliche.

### Nuove autorizzazioni Microsoft Graph e Conditional Access

Entra Connect ottiene ulteriori autorizzazioni Microsoft Graph. Microsoft avvisa espressamente che chi utilizza criteri di Conditional Access basati su app dovrebbe verificare i criteri che riguardano `Microsoft.Azure.SyncFabric` o il Microsoft 365 Reporting Service. Verificate questi criteri prima dell'aggiornamento, affinché i nuovi accessi non vengano bloccati.

### Migrazione guidata a Cloud Sync

È nuovo un processo guidato per il passaggio da Entra Connect Sync a Microsoft Entra Cloud Sync. Include una valutazione della configurazione esistente, l'installazione del Provisioning Agent, un'attivazione graduale e una convalida. La funzionalità è disponibile solo in Azure Public Cloud. La guida all'aggiornamento Microsoft raccomanda comunque di verificare prima di un aggiornamento se Cloud Sync è adatto al proprio ambiente.

### Accesso resistente al phishing nella procedura guidata generalmente disponibile

L'accesso tramite Windows Web Account Manager, introdotto come anteprima nella 2.6.84.0, è ora generalmente disponibile e attivo per impostazione predefinita. La finestra di dialogo supporta passkey, chiavi di sicurezza FIDO2 e password, riutilizza una sessione di accesso esistente per ulteriori servizi Entra e mantiene la rotazione delle chiavi Kerberos per Seamless Single Sign-On.

### Cmdlet PowerShell modificati

La versione 2.6.84.0 aveva reso obbligatorio il parametro `-AADUsername` per `Set-ADSyncAADCompanyFeature` e `Set-ADSyncAADPasswordSyncState`. Con la 2.6.91.0 il parametro torna facoltativo: se manca, Entra Connect deduce un suggerimento di accesso dalla configurazione del connettore e apre un accesso interattivo. Ciò vale per `Set-ADSyncAADCompanyFeature`, `Set-ADSyncAADPasswordSyncState`, `Enable-ADSyncExportDeletionThreshold`, `Set-ADSyncScheduler` e `Set-ADSyncDirSyncConfiguration`. L'accesso interattivo rimane quindi parte di questi cmdlet; dopo l'aggiornamento dovreste testare gli script che li richiamano senza supervisione.

Chi configura Seamless Single Sign-On con il modulo PowerShell autonomo deve importare `ADSync.psd1` prima di `AzureADSSO.psd1`.

### Ulteriori modifiche

- La finestra di dialogo **Select Containers** nel Synchronization Service Manager è ora di sola lettura. Le modifiche alla selezione dei contenitori avvengono tramite **Customize synchronization options** nella procedura guidata.
- Supporto per un ulteriore ambiente Sovereign Cloud, inclusi autenticazione pass-through, Seamless Single Sign-On, Password Writeback e monitoraggio dell'Health Agent. Le note sulla versione non indicano di quale ambiente si tratti.
- SQL Server 2022 LocalDB incluso è stato aggiornato dalla versione 16.0.4250.1 alla 16.0.4262.2.

### Correzioni di bug

- L'installazione o l'aggiornamento con un database ADSync esistente poteva non riuscire con l'errore `0xE0474352` (problema noto della 2.6.84.0).
- Un aggiornamento non aggiornava una Visual C++ 2015–2022 Redistributable installata precedente alla 14.41.
- La procedura guidata poteva chiudersi all'avvio se il criterio per Windows PowerShell Transcription conteneva una directory di output non valida.
- La rotazione del certificato dell'autenticazione basata su applicazione poteva rimuovere l'ultima Application Key utilizzabile in caso di ritardi di replica nella directory.
- Il Synchronization Service Manager poteva chiudersi durante l'elencazione delle partizioni della directory in **Connector Properties** (problema noto della 2.6.84.0).
- **Change Credentials** non si apriva per le righe del connettore al di fuori dell'area visibile quando sono configurati molti connettori Active Directory.
- Espandendo un dominio precedentemente deselezionato nella pagina **Domain and OU filtering**, la procedura guidata poteva selezionare nuovamente il dominio e attivare la sincronizzazione per l'intero dominio al termine (problema noto della 2.6.84.0).

L'ultimo punto merita attenzione: chi utilizza la 2.6.84.0 e ha eseguito nuovamente la procedura guidata dopo l'aggiornamento dovrebbe controllare il filtro di domini e OU. Un dominio attivato involontariamente comporta oggetti aggiuntivi in Entra ID.

## Versione 2.6.92.0

L'hotfix risolve un errore della 2.6.91.0: l'attivazione dell'autenticazione pass-through tramite la procedura guidata poteva non riuscire durante la registrazione del Microsoft Entra Connect Authentication Agent installato localmente. Le note sulla versione non indicano ulteriori modifiche. Microsoft contrassegna la 2.6.92.0 come rilascio con correzioni di sicurezza; le singole vulnerabilità non sono elencate.

## Problemi noti

| Problema | Versione interessata | Stato |
|---|---|---|
| L'installazione o l'aggiornamento con database ADSync esistente non riesce con `0xE0474352` | 2.6.84.0 | Risolto nella 2.6.91.0 |
| Il Synchronization Service Manager si chiude in **Connector Properties** | 2.6.84.0 | Risolto nella 2.6.91.0 |
| La procedura guidata seleziona nuovamente un dominio deselezionato | 2.6.84.0 | Risolto nella 2.6.91.0 |
| L'attivazione PTA nella procedura guidata non riesce durante la registrazione dell'agente | 2.6.91.0 | Risolto nella 2.6.92.0 |
| La sincronizzazione non riesce dopo l'aggiornamento (`System.IO.FileLoadException`) se `miiserver.exe.config` è stato precedentemente modificato | 2.5.190.0, 2.6.1.0 | Ancora elencato nella cronologia delle versioni; soluzione alternativa mediante bindingRedirect manuale, vedi [articolo sulla 2.6.84.0](/blog/entra-connect-2-6-84-0) |

La versione ritirata 2.6.79.0 continua a non essere disponibile. Microsoft rimanda ora gli interessati alla 2.6.92.0: disinstallare e installare la versione corrente.

## Scadenze del supporto

Ogni versione 2.x esce dal supporto dodici mesi dopo la pubblicazione della versione successiva. Con le due nuove versioni risultano le seguenti scadenze:

| Versione | Pubblicata | Fine del supporto |
|---|---|---|
| 2.5.79.0 | 1 settembre 2025 | 23 ottobre 2026 (scaduto) |
| 2.5.190.0 | 19 novembre 2025 | 2 febbraio 2027 |
| 2.6.1.0 | 2 febbraio 2026 | 10 marzo 2027 |
| 2.6.3.0 | 10 marzo 2026 | 7 luglio 2027 |
| 2.6.84.0 | 7 luglio 2026 | 16 settembre 2027 |
| 2.6.91.0 | 16 settembre 2026 | 23 settembre 2027 |
| 2.6.92.0 | 23 settembre 2026 | ancora da definire |

Per le versioni dalla 2.5.190.0 alla 2.6.3.0 si applica inoltre la scadenza del 7 aprile 2027: sono inferiori alla versione minima richiesta 2.6.84.0 e dopo tale data non sincronizzeranno più, sebbene la fine del supporto regolare della 2.6.3.0 sia solo a luglio 2027. La versione 2.5.79.0 è priva di supporto dal 23 ottobre 2026; secondo Microsoft, le versioni non più supportate possono smettere di funzionare inaspettatamente.

## Procedura consigliata

La versione di destinazione è la 2.6.92.0. Include le correzioni di sicurezza di entrambe le versioni, risolve tutti i problemi noti della 2.6.84.0 e della 2.6.91.0 e soddisfa la versione minima richiesta per la scadenza del 7 aprile 2027. Il programma di installazione è disponibile solo nel Microsoft Entra Admin Center in **Microsoft Entra Connect | Get started**, scheda **Manage**; i requisiti sono .NET Framework 4.7.2 e TLS 1.2. Prima dell'aggiornamento verificate i criteri di Conditional Access basati su app per `Microsoft.Azure.SyncFabric` e il Microsoft 365 Reporting Service, nonché gli script che richiamano i cmdlet di configurazione cloud indicati. Per aggiornamenti a basso rischio Microsoft raccomanda la Swing Migration: aggiornare prima il server di staging, verificare la configurazione dopo Full Import e Full Synchronization, quindi scambiare i ruoli e aggiornare il server attivo precedente. Secondo Microsoft, chi non aggiorna da 12 a 18 mesi dovrebbe seguire questa procedura. Dopo l'aggiornamento, convertite ad autenticazione basata su applicazione i server esistenti che segnalano ancora `ServiceAccount`, e controllate il filtro di domini e OU sui server che in precedenza eseguivano la 2.6.84.0.

## Fonti

1.  [Microsoft Entra Connect: Version release history](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/reference-connect-version-history): note sulla versione per 2.6.91.0 e 2.6.92.0, problemi noti della 2.6.84.0, tabella di ritiro e scadenza del 7 aprile 2027.

2.  [Microsoft Entra Connect: Upgrade from a previous version](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-upgrade-previous-version): metodi di aggiornamento, Swing Migration tramite un server di staging e avviso sull'aggiornamento obbligatorio.

3.  [Authenticate to Microsoft Entra ID by using application identity](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/authenticate-application-id): conversione manuale dei server esistenti ad ABA, `Get-ADSyncEntraConnectorCredential` e rimozione dell'account legacy.
