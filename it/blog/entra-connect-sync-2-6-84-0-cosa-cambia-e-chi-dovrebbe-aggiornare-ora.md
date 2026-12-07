---
slug: "entra-connect-sync-2-6-84-0-cosa-cambia-e-chi-dovrebbe-aggiornare-ora"
title: "Entra Connect Sync 2.6.84.0: cosa cambia e chi dovrebbe aggiornare ora"
navTitle: "Entra Connect 2.6.84"
description: "La release di sicurezza introduce il supporto per le passkey e modifiche all'autenticazione delle applicazioni, a PowerShell e alla sincronizzazione degli hash delle password. La versione precedente è stata ritirata; l'aggiornamento richiede quindi una decisione ponderata."
date: "2026-07-17"
kategorie: "Microsoft Entra"
timeToRead: "11 min di lettura"
themen:
  - microsoft-entra
  - active-directory-entra
draft: false
translationOf: "entra-connect-2-6-84-0"
translationId: article-85bd27acb917e406
translationReview: required
translationSourceHash: 4e86004e407daebf40b699b8d68db7ba6deace4a27e31e29e727635342d2dfd0
translatedAt: 2026-12-07T03:28:49.853Z
translationModel: gpt-5.6-terra
url: https://rafaelpfister.ch/it/blog/entra-connect-sync-2-6-84-0-cosa-cambia-e-chi-dovrebbe-aggiornare-ora
---

# Entra Connect Sync 2.6.84.0: cosa cambia e chi dovrebbe aggiornare ora

Microsoft ha rilasciato Entra Connect Sync 2.6.84.0 il 7 luglio 2026 come release di sicurezza e raccomanda un aggiornamento rapido. Allo stesso tempo, il predecessore diretto 2.6.79.0 è stato ritirato a causa di un problema con il programma di installazione scoperto successivamente. La conseguenza non è né «installare subito ovunque» né «aspettare e ignorare»: i sistemi interessati e quelli che stanno per uscire dal supporto dovrebbero passare rapidamente alla nuova versione, mentre tutti gli altri possono prima testare l'aggiornamento in modo controllato.

## Perché questa release richiede particolare cautela

La linea 2.6 di Entra Connect Sync ha avuto un avvio travagliato. Un breve riepilogo, poiché è rilevante per la decisione sull'aggiornamento:

- **2.6.1.0** (febbraio 2026) ha corretto, tra l'altro, un errore per cui la modifica della configurazione del connettore Entra ID in Synchronization Service Manager cancellava i parametri dell'Application-Based Authentication, causando il fallimento della procedura guidata e della rotazione dei certificati. Per tutte le versioni 2.5 valeva quindi la notevole raccomandazione di non utilizzare affatto l'interfaccia di gestione del prodotto.
- **2.6.3.0** (marzo 2026) era un hotfix per un problema per cui l'aggiornamento automatico poteva arrestare inaspettatamente il server Entra Connect. La soluzione temporanea di allora: l'aggiornamento automatico rileva i file di configurazione modificati manualmente e semplicemente ignora tali server.
- **2.6.79.0** (giugno 2026) è stata completamente ritirata dopo la pubblicazione. Il programma di installazione non è più disponibile; secondo Microsoft, chi ha installato questa versione deve disinstallarla e installare la 2.6.84.0. Microsoft non documenta quale fosse esattamente il problema.

Alla data odierna, la versione 2.6.84.0 è disponibile solo per il download tramite il Microsoft Entra Admin Center («Released for download»). Non è stato ancora annunciato un rollout dell'aggiornamento automatico. Anche questo è un segnale: Microsoft stessa non sta ancora distribuendo la versione su larga scala alle installazioni esistenti.

## Nuove funzionalità

### Accesso resistente al phishing nella procedura guidata di configurazione (anteprima)

La procedura guidata di configurazione supporta ora l'accesso con passkey e chiavi di sicurezza FIDO2 tramite Windows Web Account Manager (WAM). Il contesto: dal 2024/2025 Microsoft impone gradualmente l'MFA per gli accessi alle interfacce di gestione Azure ed Entra, e molte organizzazioni hanno limitato i propri account amministrativi, tramite Conditional Access, a metodi resistenti al phishing (FIDO2, passkey, autenticazione basata su certificati). Proprio questi account adeguatamente protetti finora non potevano accedere alla procedura guidata di Entra Connect, perché la finestra di accesso incorporata non supportava tali metodi. Nella pratica ciò portava a workaround poco eleganti: ad esempio account di configurazione dedicati con requisiti di autenticazione più deboli, solo per completare la procedura guidata. Questo divario viene ora colmato, seppur per il momento come anteprima.

### Supporto per il Sovereign Cloud francese

La versione 2.6.84.0 introduce il supporto per l'ambiente Sovereign Cloud francese, inclusi Pass-through Authentication, Seamless Single Sign-On, Password Writeback e il monitoraggio tramite Health Agent. In linea con ciò, è stato corretto un errore per cui il nome del cloud Application Proxy nella France Cloud non veniva risolto correttamente e la registrazione PTA falliva con «EnvironmentName attribute is invalid».

## Modifiche del comportamento nel dettaglio

La parte più interessante della release non sono le nuove funzionalità, bensì i comportamenti modificati. Molti di essi correggono decisioni progettuali che nella pratica hanno causato sorprese.

### L'aggiornamento automatico non distrugge più i file di configurazione personalizzati

Questa è la modifica con la storia più lunga. Finora, l'aggiornamento automatico sovrascriveva completamente il file `miiserver.exe.config` durante l'aggiornamento. Le modifiche manuali andavano perse. Sembra un caso marginale, ma non lo era: Microsoft stessa aveva istruito gli amministratori in ambienti FIPS a modificare proprio questo file affinché Password Hash Synchronization funzionasse con la modalità FIPS abilitata. Chi aveva seguito le istruzioni ufficiali disponeva dunque di un file di configurazione «modificato».

Le conseguenze si sono manifestate come problema noto durante l'aggiornamento alla 2.5.190.0 e alla 2.6.1.0: se il programma di installazione rileva una `miiserver.exe.config` modificata, lascia il file intatto; tuttavia manca il nuovo assembly binding e il servizio di sincronizzazione fallisce dopo l'aggiornamento con `System.IO.FileLoadException: Could not load file or assembly 'System.Diagnostics.DiagnosticSource, Version=6.0.0.1'`. Il workaround documentato: aggiungere manualmente un bindingRedirect nella sezione `assemblyBinding` di `miiserver.exe.config` (in `%programfiles%\Microsoft Azure AD Sync\Bin`):

```xml
<dependentAssembly>
  <assemblyIdentity name="System.Diagnostics.DiagnosticSource" publicKeyToken="cc7b13ffcd2ddd51" culture="neutral" />
  <bindingRedirect oldVersion="0.0.0.0-8.0.0.0" newVersion="8.0.0.0" />
</dependentAssembly>
```

Successivamente, riavviare il servizio ADSync. L'hotfix 2.6.3.0 ha attenuato il problema solo per l'aggiornamento automatico: i server interessati venivano semplicemente ignorati e restavano alla versione precedente. Con la 2.6.84.0 arriva la vera soluzione: il processo di aggiornamento unisce le personalizzazioni del cliente alla nuova configurazione e convalida il risultato prima di applicarlo. Chi effettua un aggiornamento manuale da una versione interessata dovrebbe comunque verificare prima lo stato della propria `miiserver.exe.config` ed eseguire un backup del file: il meccanismo di unione è nuovo e quindi non ancora collaudato nella pratica.

### Application-Based Authentication: fine del fallback silenzioso e della conversione silenziosa

Per ricordare: dalla versione 2.5.76.0, Application-Based Authentication (ABA) è generally available ed è lo standard. Anziché utilizzare il precedente Directory Synchronization Account, un account cloud con password memorizzata, il server di sincronizzazione si autentica come applicazione Entra ID con un certificato, idealmente protetto dal TPM. Si tratta di un'architettura decisamente più robusta: nessuna password che possa essere sottratta e una credenziale legata alla macchina.

La 2.6.84.0 interviene su due comportamenti che avevano indebolito questo vantaggio in termini di sicurezza:

**Niente più fallback silenzioso.** Se la configurazione ABA nella procedura guidata falliva, finora il setup tornava senza avviso all'account legacy. Il risultato: l'amministratore riteneva di avere un accesso basato su certificato, mentre in realtà il server utilizzava il vecchio account con password. Un classico schema fail-open. Ora la procedura guidata si interrompe con un messaggio di errore chiaro («Microsoft Entra Connect could not configure application-based authentication for this server. Setup cannot continue.»), affinché venga risolta la causa effettiva invece di nasconderla.

**Nessuna conversione automatica in background.** Finora Entra Connect convertiva autonomamente i server esistenti dall'account legacy ad ABA durante il funzionamento della sincronizzazione. Benintenzionato dal punto di vista della sicurezza, ma un rischio considerevole dal punto di vista operativo: un metodo di autenticazione cambia senza preavviso, senza una finestra di change e senza che nessuno ne sia informato. E se qualcosa va storto (problemi TPM, conflitti di Conditional Access, firewall), la sincronizzazione si interrompe. Ora vale quanto segue: solo le nuove installazioni configurano ABA automaticamente; i server esistenti effettuano il passaggio solo quando un amministratore avvia la procedura guidata e seleziona esplicitamente **Configure application-based authentication to Microsoft Entra ID**. Il cambiamento torna quindi dove deve essere: in un change pianificato.

Inoltre, è stata migliorata la gestione del TPM: il setup ora verifica preventivamente la capacità di firma di un certificato e gestisce correttamente la verifica della firma TPM. Sui server con firmware TPM difettoso, incapace di generare una firma valida, il setup passa in modo controllato a un certificato basato su software. Anche questo ha una storia: i fallimenti ABA legati al TPM si sono trascinati attraverso diverse release precedenti (2.5.79.0, 2.5.190.0), tra l'altro a causa di incompatibilità tra implementazioni TPM e la procedura di firma standard della libreria MSAL.

### I cmdlet PowerShell richiedono ora un accesso amministrativo esplicito

Una modifica che gli operatori di script devono conoscere: i cmdlet `Set-ADSyncAADCompanyFeature` e `Set-ADSyncAADPasswordSyncState`, che modificano la configurazione cloud, richiedono ora il parametro `-AADUsername` per un'autenticazione amministrativa interattiva. Anche la procedura guidata stessa non esegue più modifiche cloud con credenziali di servizio memorizzate, ma tramite un accesso MSAL interattivo. E la procedura guidata di disinstallazione richiede credenziali amministrative per ripulire la configurazione cloud; se si salta questo passaggio, viene effettuata solo la pulizia locale.

Il contesto segue lo stesso filo conduttore di ABA: le azioni sul tenant devono poter essere attribuite a una vera identità amministrativa verificabile, anziché a un account di servizio anonimo. Ciò si allinea a una correzione di bug nella stessa release: finora, il logging di audit amministrativo registrava l'identità dell'account di servizio anziché dell'amministratore che agiva effettivamente durante le modifiche alle regole di sincronizzazione: una traccia di audit che non adempie al proprio scopo. Solo insieme le due modifiche rendono possibile un auditing utile. La conseguenza pratica: chi finora richiamava questi cmdlet senza supervisione negli script deve ristrutturare tali processi: autenticazione interattiva e automazione non sono compatibili.

### Rimosso l'auto-ripristino di PHS

La modifica meno appariscente, ma concettualmente interessante: Password Hash Synchronization non riattiva più autonomamente in background il proprio feature flag cloud. Se il flag è disattivato, un amministratore deve riattivarlo esplicitamente.

Finora valeva quanto segue: se PHS veniva disattivato a livello di tenant, deliberatamente o accidentalmente, la funzionalità si «ripristinava» da sola e si riattivava. Per gli ambienti che avevano disattivato PHS intenzionalmente, ad esempio per motivi di conformità perché gli hash delle password non possono essere inviati al cloud, o durante una fase di migrazione, era una funzione che prevaleva su una decisione documentata dell'amministratore. Era difficile giustificare il fatto che proprio un meccanismo che sincronizza hash di password si riattivasse autonomamente.

Tuttavia, non si deve tacere il rovescio della medaglia: l'auto-ripristino ha anche salvato ambienti in cui il flag era stato disattivato da un errore o da uno script non riuscito, senza che nessuno se ne accorgesse. Questa protezione ora viene meno. Chi utilizza PHS in produzione, anche solo come fallback per l'accesso di emergenza, dovrebbe quindi monitorarne attivamente lo stato in futuro, ad esempio tramite Entra Connect Health o controllando i valori heartbeat della sincronizzazione.

### Componenti aggiornati: SQL LocalDB 2022, MSAL, runtime VC++

Meno spettacolare, ma necessario da tempo, è l'ammodernamento dei componenti inclusi:

- **SQL Server LocalDB 2019 → 2022.** Il database interno di Entra Connect si basava finora su SQL Server 2019 Express LocalDB, una versione il cui supporto mainstream è terminato nel febbraio 2025. Con SQL Server 2022, l'installazione torna a utilizzare una versione ancora supportata.
- **MSAL 4.64.1 → 4.83.3.** Microsoft Authentication Library è il componente centrale per l'ottenimento di tutti i token (ABA, accesso alla procedura guidata, PowerShell). Il salto di circa venti versioni minori incorpora le correzioni e i miglioramenti accumulati della libreria.
- **Visual C++ Redistributable 2013 → 2015–2022 (14.42).** Qui è degno di nota meno l'aggiornamento che l'eredità del passato: fino a questa release, Entra Connect richiedeva un ambiente runtime il cui supporto è terminato nell'aprile 2024. La dipendenza da VC++ 2013 è ora completamente rimossa.

A ciò si aggiunge l'indicazione generica nelle note sulla versione secondo cui sono state corrette «multiple security vulnerabilities in bundled third-party dependencies». Questo è probabilmente il motivo principale della classificazione come release di sicurezza: componenti inclusi obsoleti non sono un problema cosmetico in un prodotto che opera con privilegi vicini a quelli di Domain Admin al centro dell'infrastruttura delle identità.

## Le altre correzioni di bug

Per completezza, le restanti correzioni:

- **Ricerca nel metaverse in Synchronization Service Manager** riparata. Dopo l'avviso di non utilizzare affatto l'interfaccia nelle versioni precedenti, ora sembra essere nuovamente manutenuta.
- **Report diagnostico PowerShell (HTML)** viene nuovamente renderizzato correttamente; rilevante per chi utilizza `Invoke-ADSyncDiagnostics` nei casi di supporto.
- **Connettore Generic SQL:** la creazione del profilo falliva perché i parametri obbligatori non venivano compilati durante la configurazione. Riguarda gli ambienti che collegano directory aggiuntive tramite connettore GSQL.
- **China Cloud:** il nome dell'istanza non veniva risolto correttamente dall'API dell'endpoint di individuazione, il che poteva causare il fallimento del rilevamento dell'istanza cloud.
- **Logging di audit amministrativo** ora registra l'amministratore effettivo anziché l'account di servizio per le modifiche alle regole di sincronizzazione (vedi sopra).

## Scadenze di supporto: chi deve comunque agire ora

Dal marzo 2023, per Entra Connect Sync 2.x vige una rigorosa politica di ritiro: ogni versione esce dal supporto dodici mesi dopo la pubblicazione della versione successiva. Le scadenze attuali:

| Versione | Fine del supporto |
| --- | --- |
| 2.5.3.0 | **31 luglio 2026** |
| 2.5.76.0 | 1 settembre 2026 |
| 2.5.79.0 | 23 ottobre 2026 |
| 2.5.190.0 | 2 febbraio 2027 |
| 2.6.1.0 | 10 marzo 2027 |
| 2.6.3.0 | 7 luglio 2027 |

Chi utilizza ancora la 2.5.3.0 ha dunque solo altre due settimane di supporto. Qui la domanda non è se aggiornare, ma solo a quale versione. Microsoft sottolinea inoltre che le versioni fuori supporto possono smettere di funzionare «unexpectedly»; per le versioni 1.x ritirate, la sincronizzazione è stata effettivamente disattivata lato server. I requisiti minimi rimangono .NET Framework 4.7.2 e TLS 1.2; il programma di installazione è disponibile esclusivamente nell'Entra Admin Center (Entra ID → Entra Connect → Get started), non più nel Download Center.

## Raccomandazione in base alla versione di partenza

Microsoft raccomanda di aggiornare «il prima possibile». Tuttavia, la stessa raccomandazione figurava testualmente anche per la versione 2.6.79.0, quella successivamente ritirata. La storia recente delle release, con programma di installazione ritirato, hotfix dovuto a server arrestati e avvisi sull'interfaccia per più versioni, giustifica una valutazione sobria anziché una reazione istintiva.

La mia valutazione per gli ambienti tipici:

**Aspettare alcune settimane è giustificabile**, se si utilizza una versione ancora supportata (2.5.190.0 o successiva), nessuno dei problemi corretti vi interessa in modo urgente e non serve alcuna delle nuove funzionalità. In base alle note sulla versione, le vulnerabilità di sicurezza corrette riguardano componenti di terze parti inclusi; un server Entra Connect dovrebbe in ogni caso essere isolato in modo tale, senza accesso a Internet salvo agli endpoint Microsoft, senza accessi interattivi e con trattamento Tier 0, da rendere responsabile questa finestra temporale. Se la versione rimane senza ritiro per alcune settimane e Microsoft avvia il rollout dell'aggiornamento automatico, questo è un segnale di qualità decisamente migliore di qualsiasi annuncio.

**Dovreste agire rapidamente** se si applica uno di questi punti:

- **Avete installato la 2.6.79.0.** In tal caso l'istruzione è chiara: disinstallare e installare la 2.6.84.0, non aspettare.
- **Utilizzate la 2.5.3.0** (fine del supporto il 31 luglio 2026) o una versione ancora più vecchia già scaduta.
- **Uno dei problemi corretti vi riguarda concretamente**, ad esempio la configurazione ABA su server TPM, il connettore GSQL o il requisito di audit secondo cui le modifiche alle regole devono essere attribuite all'amministratore corretto.

Per l'aggiornamento stesso vale la procedura abituale, particolarmente raccomandabile con questa cronologia delle release: esportare prima la configurazione, la procedura guidata offre **View or export current configuration**, applicare l'aggiornamento prima su un server in modalità staging e verificare lì cicli di sincronizzazione, procedura guidata e rotazione dei certificati, quindi procedere con il server attivo. Chi dispone di una `miiserver.exe.config` personalizzata ne esegue il backup prima dell'aggiornamento e controlla poi se il nuovo meccanismo di unione ha recepito correttamente le personalizzazioni. E chi utilizza script con `Set-ADSyncAADCompanyFeature` o `Set-ADSyncAADPasswordSyncState` li testa prima del rollout in produzione; altrimenti falliranno per il nuovo parametro obbligatorio.

## Fonti

1. [Microsoft Entra Connect: Version release history – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/reference-connect-version-history): Note ufficiali sulla versione 2.6.84.0, incluso l'avviso di ritiro della 2.6.79.0, la tabella di ritiro e il problema noto relativo a miiserver.exe.config modificato.
1. [Microsoft Entra Connect: Upgrade from a previous version to the latest – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-upgrade-previous-version): Procedura di aggiornamento, inclusa la migrazione swing tramite un server in modalità staging.
1. [Authenticate to Microsoft Entra ID by using application identity – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/authenticate-application-id): Funzionamento dell'Application-Based Authentication, che sostituisce l'account di servizio legacy.
1. [Microsoft Entra Connect: Phishing-resistant authentication – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-passwordless-authentication): Il nuovo accesso con passkey/FIDO2 nella procedura guidata di configurazione tramite Windows Web Account Manager.
1. [Microsoft Entra Connect: Automatic upgrade – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-automatic-upgrade): Meccanismo e requisiti dell'aggiornamento automatico, il cui rollout per la 2.6.84.0 è ancora in sospeso.
1. [Auditing administrator events in Microsoft Entra Connect Sync – Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/admin-audit-logging): Il logging di audit amministrativo, la cui attribuzione dell'identità per le regole di sincronizzazione è stata corretta in questa release.
1. [SQL Server 2019 – Microsoft Lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/sql-server-2019): Date di supporto della base LocalDB precedentemente inclusa, il cui supporto mainstream è terminato nel febbraio 2025.
