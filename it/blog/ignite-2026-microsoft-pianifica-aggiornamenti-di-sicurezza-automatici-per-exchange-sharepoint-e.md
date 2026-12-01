---
title: "Ignite 2026: Microsoft pianifica aggiornamenti di sicurezza automatici per Exchange, SharePoint e Skype for Business on-premises"
navTitle: "Ignite: proteggere l’on-premises"
description: "Nella sessione Ignite BRK215, Microsoft annuncia aggiornamenti di sicurezza automatici per i server on-premises a partire da dicembre 2026, una modalità di configurazione standard e l’Emergency Mitigation Service 2.0 per il primo trimestre del 2027. L’articolo riassume la sessione e mostra cosa possono verificare oggi gli amministratori di Exchange."
date: "2026-12-01"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "7 min di lettura"
themen:
  - exchange-onprem-hybrid
produkte:
  - "exchange-on-premises"
protokolle:
  - "haertung"
  - "migration"
slug: "ignite-2026-microsoft-pianifica-aggiornamenti-di-sicurezza-automatici-per-exchange-sharepoint-e"
translationId: article-d5b203708c04632f
translationOf: ignite-2026-on-prem-absichern
url: https://rafaelpfister.ch/it/blog/ignite-2026-microsoft-pianifica-aggiornamenti-di-sicurezza-automatici-per-exchange-sharepoint-e
translationSourceHash: 8d6c752efe035133b4717f52ba06a4766d4f10fa1baaa8f5e9654134f859ade9
translationModel: gpt-5.6-terra
translatedAt: 2026-12-01T13:23:25.380Z
translationReview: automatic
---

# Ignite 2026: Microsoft pianifica aggiornamenti di sicurezza automatici per Exchange, SharePoint e Skype for Business on-premises

Alla Microsoft Ignite 2026, Microsoft ha illustrato nella sessione BRK215 «Your On-prem estate: Act now. Reduce risk.» come intende proteggere dagli attacchi i server on-premises di Exchange, SharePoint e Skype for Business. La sessione si è svolta il 19 novembre 2026 ed è disponibile come registrazione con le slide. Sono intervenuti Matt Swann (VP e Distinguished Engineer, responsabile di Application Security, Intrusion Detection e Incident Response per OneDrive e SharePoint) e John Bergin (Director, responsabile di Exchange Server e Skype for Business Server). Per gli amministratori sono rilevanti tre novità previste: aggiornamenti di sicurezza automatici da dicembre 2026, una modalità di configurazione standard e l’Emergency Mitigation Service 2.0, entrambi annunciati per il primo trimestre del 2027.

## Situazione iniziale: attacchi a server raggiungibili e senza patch

Microsoft cita tre gruppi controllati da stati che attaccano l’infrastruttura on-premises:

| Gruppo | Approccio secondo Microsoft |
|---|---|
| Linen Typhoon | Sfrutta vulnerabilità nei server SharePoint raggiungibili da Internet e stabilisce un accesso persistente. |
| Violet Typhoon | Esegue scansioni dell’infrastruttura web esposta e, dopo lo sfruttamento riuscito, installa web shell. |
| Volt Typhoon | Attacca dispositivi edge pubblicamente raggiungibili, utilizza strumenti di sistema esistenti (Living off the Land) e prepara accessi successivi. |

Secondo le slide, l’obiettivo comune è un’infrastruttura privilegiata raggiungibile da Internet che riceve gli aggiornamenti di sicurezza in ritardo. Linen Typhoon e Violet Typhoon sono i gruppi che Microsoft ha osservato nello sfruttamento delle vulnerabilità di SharePoint (ToolShell) nel luglio 2025.

Come secondo fattore, Microsoft cita l’impiego dell’IA da parte degli attaccanti. Le slide rimandano al rapporto di Anthropic sull’operazione GTG-1002, nella quale un gruppo sostenuto da uno Stato ha usato l’IA per ricognizione, ricerca di vulnerabilità, sfruttamento e attività successive alla compromissione, nonché alle osservazioni di Google sull’uso dell’IA lungo l’intera catena di attacco. Nella sessione, i relatori riferiscono inoltre che Microsoft riceve molte più segnalazioni duplicate nel programma bug bounty. Microsoft lo interpreta come un’indicazione che molti ricercatori indipendenti trovano le stesse vulnerabilità con il supporto dell’IA.

Microsoft definisce la combinazione di raggiungibilità da Internet, vulnerabilità note e applicazione ritardata delle patch come il rischio centrale. Secondo una slide, le vulnerabilità vengono sempre più spesso sfruttate entro poche ore dalla pubblicazione della patch, perché gli attaccanti analizzano gli aggiornamenti e ricostruiscono l’errore corretto.

## Il divario delle patch e la ripartizione dei compiti

Microsoft suddivide il ciclo di vita di una vulnerabilità in quattro fasi: scoperta, sviluppo della patch, pubblicazione, installazione. Fino alla pubblicazione, il rischio principale è che gli attaccanti trovino autonomamente la vulnerabilità. Dalla pubblicazione in poi, il rischio di sfruttamento aumenta finché la patch non è installata su tutti i server.

| Responsabilità | Compito |
|---|---|
| Microsoft | Analizzare la vulnerabilità, sviluppare la correzione, testarla, pubblicarla; in caso di rischio elevato più rapidamente che nel ciclo regolare |
| Cliente | Installare la correzione su tutti i propri server; fino ad allora applicare le mitigazioni disponibili |

Nella sessione, i relatori citano tre lacune che riscontrano più frequentemente negli ambienti dei clienti:

1.  **Versioni non più supportate**: il supporto standard e gli aggiornamenti di sicurezza sono terminati. Secondo i relatori, Microsoft incontra talvolta ancora Exchange 2007 in esercizio produttivo negli ambienti dei clienti. Dal SU di novembre, anche Exchange 2016 e 2019 non ricevono più aggiornamenti (vedere [aggiornamenti di sicurezza di Exchange di novembre 2026](/blog/exchange-security-updates-november-2026)).
2.  **Aggiornamenti mancanti**: vulnerabilità note rimangono aperte perché gli aggiornamenti non vengono installati o vengono installati tardi.
3.  **Raggiungibilità diretta da Internet e impostazioni deboli**: server senza un reverse proxy a monte con pre-authentication e con funzioni di protezione disattivate. I server interni devono inoltre essere protetti dal movimento laterale.

## Cosa pianifica Microsoft: Configure, Protect, Patch

Con il nome «On-Premises Baseline Security Mode», Microsoft riunisce tre aree di lavoro. Si applicano alle versioni supportate di SharePoint Server, Exchange Server e Skype for Business Server.

| Area | Disponibile oggi | Previsto |
|---|---|---|
| Configure | Valutazione della configurazione | Modalità di configurazione standard con le impostazioni di sicurezza consigliate da Microsoft e rilevamento delle deviazioni nel tempo (Configuration Drift) |
| Protect | Mitigazioni provvisorie, per Exchange tramite Emergency Mitigation Service (EM-Service) | Emergency Mitigation Service 2.0, attivato per impostazione predefinita e con opzioni di controllo ampliate |
| Patch | Rilasci di sicurezza più rapidi in caso di rischio elevato, se necessario al di fuori del ciclo regolare (Out of Band) | Installazione automatica degli aggiornamenti di sicurezza quando l’installazione viene ritardata |

Le slide indicano le seguenti date:

| Data | Novità | Prodotti |
|---|---|---|
| Dicembre 2026 | Aggiornamenti di sicurezza automatici | Installazioni connesse («connected») di SharePoint Server, Exchange Server e Skype for Business Server |
| Q1 2027 | Modalità di configurazione standard | Workload on-premises supportati |
| Q1 2027 | Emergency Mitigation Service 2.0 | Exchange Server e Skype for Business Server; SharePoint Server da gennaio 2027 |

Microsoft scrive nella slide stessa che disponibilità e portata seguiranno le indicazioni dei team di prodotto. Si tratta di funzioni previste. Microsoft non ha spiegato in dettaglio durante la sessione quali requisiti tecnici comporti «connected» e come gli aggiornamenti automatici possano conciliarsi con finestre di manutenzione e processi di change. Per gli ambienti con finestre di manutenzione fisse, questa è la principale questione aperta. L’articolo sarà integrato non appena Microsoft pubblicherà la documentazione in merito.

I relatori sottolineano che Microsoft continua a investire nei prodotti on-premises. Al contempo, raccomandano di migrare i workload a Microsoft 365, ove possibile. La motivazione è che Microsoft può distribuire più rapidamente le mitigazioni nel cloud e dispone lì di telemetria centralizzata.

## Cosa potete verificare oggi

Microsoft raccomanda una sequenza in quattro passaggi: creare un inventario, migrare ciò che può essere migrato, aggiornare i server rimanenti a versioni supportate, attivare aggiornamenti e funzioni di protezione.

### Gestire un inventario

Per ogni server, Microsoft raccomanda di rilevare i seguenti dati: prodotto e build, livello di aggiornamento installato, fine del supporto, diritto agli aggiornamenti di sicurezza, raggiungibilità da Internet e persona responsabile, prossima misura con data. Hanno priorità i server raggiungibili da Internet o il cui supporto è terminato.

Per Exchange, Exchange Health Checker fornisce la maggior parte di queste informazioni, tra cui build, aggiornamenti mancanti, Extended Protection, AMSI e impostazioni TLS:

```powershell
.\HealthChecker.ps1 -Server EX01
.\HealthChecker.ps1 -BuildHtmlServersReport
```

<details class="options-details">
<summary>Spiegazione delle opzioni</summary>

| Opzione | Effetto |
|---|---|
| `-Server EX01` | Verifica il server Exchange specificato. Senza indicazione, lo script verifica il server locale. |
| `-BuildHtmlServersReport` | Crea un rapporto HTML su tutti i server verificati dai risultati XML delle esecuzioni precedenti. |

</details>

Per SharePoint, Microsoft rimanda a SharePoint Health Analyzer.

### Verificare l’Emergency Mitigation Service

L’EM-Service di Exchange scarica da Microsoft le mitigazioni per vulnerabilità note e le applica finché non viene installato l’aggiornamento di sicurezza. Questi comandi nella Exchange Management Shell mostrano se è attivo e quali mitigazioni sono state applicate:

```powershell
Get-OrganizationConfig | Format-List MitigationsEnabled
Get-ExchangeServer |
    Format-Table Name, MitigationsEnabled, MitigationsApplied, MitigationsBlocked
```

<details class="options-details">
<summary>Spiegazione delle opzioni</summary>

| Opzione | Effetto |
|---|---|
| `MitigationsEnabled` (organizzazione) | Mostra se l’EM-Service è attivato per l’intera organizzazione. |
| `MitigationsEnabled` (server) | Mostra se l’EM-Service è attivato sul singolo server. |
| `MitigationsApplied` | Elenca le mitigazioni applicate sul server. |
| `MitigationsBlocked` | Elenca le mitigazioni bloccate per il server. |

</details>

L’EM-Service richiede una connessione in uscita all’Office Config Service (OCS). Se il server viene utilizzato senza accesso a Internet, non può recuperare le mitigazioni.

### Ridurre la raggiungibilità da Internet

Microsoft raccomanda di non rendere OWA e SharePoint direttamente raggiungibili da Internet, ma di pubblicarli tramite un reverse proxy supportato con pre-authentication. Per i singoli prodotti, le slide indicano le seguenti misure di hardening:

| Prodotto | Misure |
|---|---|
| Exchange | Extended Protection, Download Domains, configurazione TLS |
| SharePoint | Amministrazione con privilegi minimi, integrazione AMSI, TLS e gestione dei certificati |
| Skype for Business | Accesso basato sui ruoli, TLS e Mutual TLS, gestione dei certificati |

### AMSI e Defender Antivirus

Exchange e SharePoint trasferiscono le richieste HTTP tramite AMSI (Antimalware Scan Interface) alla soluzione antivirus installata. Microsoft raccomanda di verificare il controllo AMSI del corpo delle richieste per entrambi i prodotti e di mantenere aggiornati il motore e le firme di Defender Antivirus. Secondo Microsoft, mitigazioni e AMSI fanno guadagnare tempo; non sostituiscono l’installazione degli aggiornamenti di sicurezza.

### Pianificare la migrazione

Per i workload che possono essere migrati, Microsoft indica come primo passo Mail Migration Advisor per Exchange e una scansione per SharePoint. I clienti idonei ricevono supporto tramite FastTrack per la pianificazione e l’esecuzione. Dopo la migrazione, i vecchi server devono essere dismessi e i relativi accessi rimossi.

## Valutazione

La novità principale sono gli aggiornamenti di sicurezza automatici. Finora l’installazione era interamente a carico dell’operatore. Se in futuro Microsoft installerà automaticamente gli aggiornamenti non appena un operatore attende troppo a lungo, il controllo sulla tempistica si sposterà. Ciò è rilevante per gli ambienti con dipendenze da prodotti di terze parti (gateway di crittografia, soluzioni di archiviazione, transport agent), poiché gli aggiornamenti hanno ripetutamente avuto effetti collaterali in passato. Non appena sarà disponibile la documentazione, chiarite quindi come l’installazione automatica possa essere controllata o ritardata e cosa qualifichi un’installazione come «connected».

Indipendentemente da ciò, rimangono valide le raccomandazioni della sessione che non richiedono nuove funzioni: utilizzare solo versioni supportate, installare gli aggiornamenti di sicurezza entro pochi giorni e non rendere i server direttamente raggiungibili da Internet.

## Fonti

1.  [Microsoft Ignite 2026, sessione BRK215: Your On-prem estate: Act now. Reduce risk.](https://ignite.microsoft.com/en-US/sessions/1787856605632001EFai-1791588269349001CPgM): Pagina della sessione con registrazione, slide e trascrizione; base per le date e le raccomandazioni di questo articolo.

2.  [Microsoft Learn: Exchange Emergency Mitigation Service](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service): Funzionamento, requisiti e configurazione dell’attuale EM-Service.

3.  [Microsoft Learn: Configure Windows Extended Protection in Exchange Server](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-extended-protection): Requisiti e configurazione di Extended Protection.

4.  [CSS-Exchange: Exchange Health Checker](https://microsoft.github.io/CSS-Exchange/Diagnostics/HealthChecker/): Documentazione e download dello script, inclusi tutti i parametri.

5.  [Microsoft Security Blog: Disrupting active exploitation of on-premises SharePoint vulnerabilities](https://www.microsoft.com/en-us/security/blog/2025/07/22/disrupting-active-exploitation-of-on-premises-sharepoint-vulnerabilities/): Analisi del luglio 2025 su Linen Typhoon e Violet Typhoon.

6.  [Anthropic: Disrupting the first reported AI-orchestrated cyber espionage campaign](https://www.anthropic.com/news/disrupting-AI-espionage): Rapporto sull’operazione GTG-1002 a cui rimandano le slide.
