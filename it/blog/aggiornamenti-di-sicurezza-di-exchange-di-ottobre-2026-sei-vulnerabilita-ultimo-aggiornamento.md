---
title: "Aggiornamenti di sicurezza Exchange di ottobre 2026: sei vulnerabilità, ultimo aggiornamento per Exchange 2016 e 2019"
navTitle: "Exchange SU 10/2026"
description: "La SU di ottobre corregge sei vulnerabilità, tra cui un'esecuzione di codice remoto critica tramite un'e-mail predisposta, e risolve l'errore .ics nonché il deadlock di WordBreaker. Per Exchange 2016 e 2019 è l'ultimo aggiornamento, anche nel programma ESU."
date: "2026-10-14"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "7 min di lettura"
themen:
  - exchange-updates
  - exchange-onprem-hybrid
produkte:
  - "exchange-updates"
protokolle:
  - "releases"
  - "powershell"
slug: "aggiornamenti-di-sicurezza-di-exchange-di-ottobre-2026-sei-vulnerabilita-ultimo-aggiornamento"
translationId: article-173db9431239a95f
translationOf: exchange-security-updates-oktober-2026
translationSourceHash: 86ed92193d030a030ac177c079dc7a0c383249defbb011604120c230ded799aa
translationModel: gpt-5.6-terra
translatedAt: 2026-12-05T03:25:45.004Z
translationReview: automatic
url: https://rafaelpfister.ch/it/blog/aggiornamenti-di-sicurezza-di-exchange-di-ottobre-2026-sei-vulnerabilita-ultimo-aggiornamento
---

# Aggiornamenti di sicurezza Exchange di ottobre 2026: sei vulnerabilità, ultimo aggiornamento per Exchange 2016 e 2019

Il 13 ottobre 2026 Microsoft ha pubblicato aggiornamenti di sicurezza (SU) per Exchange Server SE, Exchange 2019 ed Exchange 2016. Secondo gli articoli KB, correggono sei vulnerabilità. Nessuna era nota pubblicamente in anticipo e, secondo la Security Update Guide, nessuna viene sfruttata attivamente. Microsoft classifica tuttavia due di esse come «Exploitation More Likely», inclusa una vulnerabilità di esecuzione di codice remoto valutata *Critical*, che un aggressore non autenticato può attivare con un'e-mail predisposta. Questo mese è particolare per due motivi: la SU risolve i due Known Issues aperti degli aggiornamenti di settembre (HTTP 500 per i calendari pubblicati e il deadlock di ContentEngine in Exchange SE) e, secondo Microsoft, per Exchange 2016 e 2019 è l'ultimo aggiornamento di sicurezza in assoluto, anche per i clienti nel programma ESU Period 2.

## Per quali versioni di Exchange è disponibile l'aggiornamento

Le SU del 13 ottobre 2026 sono disponibili per le seguenti versioni:

- **Exchange Server Subscription Edition (SE) RTM**: KB5128895, build 15.2.2562.56; disponibile pubblicamente.
- **Exchange Server 2019 CU15**: KB5128896, build 15.2.1748.55; solo tramite il **programma ESU Period 2**.
- **Exchange Server 2019 CU14**: KB5128897, build 15.2.1544.50; solo tramite ESU Period 2.
- **Exchange Server 2016 CU23**: KB5128898, build 15.1.2507.77; solo tramite ESU Period 2.

È possibile confrontare la propria versione con la panoramica dei [numeri di build di Exchange](/tools/exchange-builds).

Exchange 2016 e 2019 sono fuori supporto. Secondo gli articoli KB, le organizzazioni nel programma ESU Period 2 ricevono aggiornamenti di sicurezza fino alla fine di ottobre 2026; tutte le altre devono migrare a Exchange SE. Secondo l'annuncio, Exchange Online è già protetto; negli ambienti ibridi, tuttavia, ogni server Exchange richiede comunque la SU, compresi i server solo di gestione e le macchine con gli Exchange Management Tools. Il significato concreto della fine dell'ESU è illustrato nella sezione [Ultimo aggiornamento per Exchange 2016 e 2019](#letztes-update-für-exchange-2016-und-2019).

## Panoramica delle vulnerabilità

| CVE | Tipo | CVSS |
| --- | --- | --- |
| CVE-2026-70279 | Spoofing (Cross-Site-Scripting) | 9.3 |
| CVE-2026-77910 | Elevation of Privilege | 8.8 |
| CVE-2026-70571 | Remote Code Execution | 8.1 |
| CVE-2026-87692 | Elevation of Privilege | 7.8 |
| CVE-2026-87695 | Elevation of Privilege | 7.8 |
| CVE-2026-87696 | Elevation of Privilege | 7.5 |

Tutti e quattro gli articoli KB riportano le stesse sei CVE. Nella Security Update Guide, tuttavia, per CVE-2026-87692 manca Exchange 2019 CU15; vi sono indicati come interessati solo Exchange SE, 2019 CU14 e 2016 CU23 (situazione al 14 ottobre 2026). Frankys Web interpreta ciò nel senso che 2019 CU15 non è interessato da questa vulnerabilità. Per l'installazione la differenza non ha importanza, poiché la SU su CU15 corregge comunque tutte le altre vulnerabilità.

**[CVE-2026-70571](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-70571)** è l'unica vulnerabilità del mese che Microsoft classifica come *Critical* (Remote Code Execution, CVSS 8.1). La causa è un overflow del buffer basato sullo stack. Secondo le FAQ nella Security Update Guide, un aggressore non autenticato può inviare un'e-mail predisposta a un server Exchange interessato, attivando così un processo di conversione interno; non è necessaria alcuna interazione dell'utente. Secondo il vettore CVSS, la complessità dell'attacco è elevata (AC:H); Microsoft precisa che lo sfruttamento riuscito non è garantito e richiede una conoscenza approfondita dell'ambiente di destinazione. Ciononostante, Microsoft valuta lo sfruttamento come «Exploitation More Likely». L'aggressore non necessita di un account nell'organizzazione: è sufficiente che il server accetti e-mail.

**[CVE-2026-70279](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-70279)** ha il valore più alto con CVSS 9.3 ed è anch'essa classificata come «Exploitation More Likely». Si tratta di un Cross-Site-Scripting: un aggressore non autenticato invia un link predisposto; se un amministratore lo apre, l'aggressore può eseguire azioni con i suoi diritti e accedere così ai dati dell'organizzazione o modificarli. Secondo le FAQ, ciò richiede l'interazione dell'utente, tipicamente tramite social engineering. Il livello di gravità è *Important*.

**[CVE-2026-77910](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-77910)** (Elevation of Privilege, CVSS 8.8) richiede solo un account con privilegi ridotti. Secondo le FAQ, un aggressore può manipolare una cache condivisa dell'Exchange Control Panel e fare così installare un componente aggiuntivo di posta dannoso nella cassetta postale di un altro utente, senza che quest'ultimo debba fare nulla. Microsoft descrive lo stesso vettore d'attacco per [CVE-2026-87696](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-87696) (CVSS 7.5), in quel caso come conseguenza di una verifica insufficiente delle firme crittografiche e con complessità di attacco elevata.

Le altre due vulnerabilità, [CVE-2026-87692](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-87692) (deserializzazione di dati non attendibili) e [CVE-2026-87695](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-87695), sono escalation locali dei privilegi con CVSS 7.8: secondo Microsoft, un aggressore autenticato con privilegi ridotti può ottenere privilegi SYSTEM. Entrambe sono classificate come «Exploitation Less Likely», così come CVE-2026-77910 e CVE-2026-87696.

Riguardo a **CVE-2026-96940** della versione September-v2: l'annuncio di ottobre non menziona la v2. Secondo le FAQ dell'annuncio, le SU sono cumulative; chi utilizza una CU supportata installa solo la SU più recente. Frankys Web conferma che la SU di ottobre contiene la correzione della v2. I server che eseguono ancora la prima SU di settembre dell'8 settembre possono quindi installare direttamente la SU di ottobre; i dettagli sulla v2 sono disponibili nell'[articolo sulla September-v2](/blog/exchange-security-updates-september-2026-v2).

## Ultimo aggiornamento per Exchange 2016 e 2019

L'annuncio è chiaro su questo punto: ottobre 2026 è l'ultimo mese in cui i clienti nel programma ESU Period 2 ricevono nuovi aggiornamenti di sicurezza per Exchange 2016 e 2019. Dalla prossima release, gli aggiornamenti saranno pubblicati solo per Exchange SE. I futuri annunci e le segnalazioni CVE non menzioneranno più il 2016 e il 2019, e Microsoft scrive esplicitamente: «We will stop testing Exchange 2016 and 2019 for vulnerabilities.» Il fatto che una CVE non menzioni queste versioni non significa quindi che non siano interessate; Microsoft sottolinea nell'annuncio che le vecchie versioni non diventano sicure per questo motivo. Frankys Web segnala inoltre che Exchange SE e 2019 CU15 sono tecnicamente molto simili, pertanto le future vulnerabilità di SE interesseranno con elevata probabilità anche il 2019.

Secondo l'annuncio, ESU Period 2 può ancora essere acquistato per un periodo limitato. Tuttavia, ciò porta un'organizzazione solo al livello dell'aggiornamento di ottobre 2026: non seguiranno ulteriori aggiornamenti. Chi ha già acquistato un ESU e ha domande sull'accesso può, secondo gli articoli KB, rivolgersi a `ExchangeandSfBServerESUInquiry@service.microsoft.com`.

Per l'esercizio ciò significa:

1. **Exchange 2016 e 2019 con ESU**: installate la SU di ottobre. Dopodiché, lo stato rimane congelato e ogni vulnerabilità resa nota successivamente resta aperta.

2. **Exchange 2016 e 2019 senza ESU**: questi server non ricevono più aggiornamenti di sicurezza da maggio 2026. Microsoft raccomanda di migrare a Exchange SE il prima possibile.

3. **Ambienti ibridi**: oltre all'assenza di patch, Exchange Online limita e blocca il flusso di posta dai server On-Premises obsoleti; le regole sono riportate nell'[articolo sul Transport Enforcement](/blog/exchange-online-transport-enforcement-hybrid-server).

## Problemi risolti e operazioni necessarie successivamente

**I calendari pubblicati (.ics) restituiscono HTTP 500 alle applicazioni calendario** (tutte le versioni). Il problema esistente dalla SU di agosto è risolto con la SU di ottobre; [KB5126672](https://support.microsoft.com/en-us/servicing/exchange/server/update/2026/5126672) indica ora come soluzione l'installazione dei quattro aggiornamenti di ottobre o di versioni successive. L'articolo di supporto non descrive più la precedente soluzione alternativa di URL rewrite sul sito «Exchange Back End» e Microsoft non fornisce istruzioni per rimuovere la regola (situazione al 14 ottobre 2026). Se avete configurato la regola, documentate su quali server è attiva e testate una sottoscrizione a un calendario prima di rimuoverla.

**Deadlock di ContentEngine dovuto a file WordBreaker coreani mancanti** (solo Exchange SE). Secondo [KB5130098](https://support.microsoft.com/en-us/servicing/exchange/server/update/2026/5130098), il problema è risolto con KB5128895 o un aggiornamento successivo e, dopo l'installazione dell'aggiornamento di ottobre, non è necessaria alcuna azione aggiuntiva. Ciò vale anche per i server sui quali avete applicato la soluzione alternativa manuale dall'[articolo di settembre](/blog/exchange-security-updates-september-2026#workaround-für-den-wordbreaker-deadlock): Microsoft non richiede di annullare la copia dei file delle regole. I server senza workaround non devono più aggiungere manualmente i file.

**Free/Busy per cassette postali delegate in ambienti ibridi con configurazione solo Graph API** (solo Exchange SE). Questo problema non viene corretto dalla SU di ottobre: [KB5127092](https://support.microsoft.com/en-us/servicing/exchange/server/update/2026/5127092) riporta ora «The issue has been fixed in the service». La contraddizione con l'[articolo v2](/blog/exchange-security-updates-september-2026-v2) è quindi risolta. Se avete impostato il workaround, rimuovetelo secondo KB5127092:

```powershell
Get-SettingOverride -Identity EnableRouteThroughMSGraphFeature
Set-SettingOverride -Identity EnableRouteThroughMSGraphFeature -Parameters "Enabled=True"
Get-ExchangeDiagnosticInfo -Process Microsoft.Exchange.Directory.TopologyService -Component VariantConfiguration -Argument Refresh
```

<details class="options-details">
<summary>Spiegazione delle opzioni</summary>

| Opzione | Effetto |
|---|---|
| `Get-SettingOverride -Identity EnableRouteThroughMSGraphFeature` | Mostra il valore corrente dell'override; il comando successivo è necessario solo con `Enabled=False`. |
| `-Parameters "Enabled=True"` | Riattiva l'inoltro delle richieste di disponibilità tramite Microsoft Graph. |
| `-Process Microsoft.Exchange.Directory.TopologyService` | Indirizza la chiamata diagnostica al servizio di topologia. |
| `-Component VariantConfiguration -Argument Refresh` | Ricarica la Variant Configuration affinché la modifica abbia effetto immediatamente. |

</details>

Verificate quindi la richiesta Free/Busy di una cassetta postale delegata di Exchange Online da Outlook o OWA.

## Problemi noti

Né l'annuncio né i quattro articoli KB menzionano Known Issues per la SU di ottobre (situazione al 14 ottobre 2026). Il 15 ottobre 2026 Microsoft ha integrato l'annuncio: gli aggiornamenti di Windows Server di ottobre 2026 possono causare l'arresto dei server Exchange dopo circa un giorno con `MapiExceptionMdbOffline` (ec=1142), anche senza una SU di Exchange installata. Sintomi e procedura sono descritti nell'[articolo sui guasti di Exchange dopo gli aggiornamenti Windows](/blog/exchange-windows-updates-oktober-2026). I tre problemi aperti degli aggiornamenti di settembre sono quindi risolti: due dalla SU di ottobre, uno da una correzione in Exchange Online (vedi sopra). Il problema del wrapper nelle cassette postali condivise era già stato risolto con la SU di settembre.

## Installazione e attività successive

Nell'annuncio Microsoft indica la procedura nota: eseguire l'inventario con l'[Exchange Health Checker](https://aka.ms/ExchangeHealthChecker), determinare il percorso con l'[Exchange Update Wizard](https://aka.ms/ExchangeUpdateWizard) in caso di versione CU obsoleta, installare la SU, riavviare il server e verificare che tutti i servizi Exchange siano in esecuzione. In caso di errori, Microsoft rimanda allo [script SetupAssist](https://aka.ms/ExSetupAssist). Dopo l'installazione, secondo KB5128895 l'Health Checker mostra se la SU è installata correttamente e se sono necessari ulteriori passaggi. La Security Update Guide non indica un riavvio obbligatorio per le build di ottobre; l'annuncio lo raccomanda comunque dopo l'installazione.

Secondo KB5128895, il file di installazione per Exchange SE si chiama `ExchangeSubscriptionEdition-KB5128895-x64-en.exe` (Download Center: «SU11»), per Exchange 2019 CU15 `Exchange2019-KB5128896-x64-en.exe`, per CU14 `Exchange2019-KB5128897-x64-en.exe` e per Exchange 2016 `Exchange2016-KB5128898-x64-en.exe`. I pacchetti sono specifici per CU.

Per gli ambienti ibridi, secondo le FAQ vale quanto segue: se dopo l'installazione di una SU viene cambiato il certificato Auth, occorre eseguire nuovamente Hybrid Configuration Wizard. In Windows Server 2025 le SU di Exchange installate non vengono visualizzate nel Pannello di controllo; Microsoft sconsiglia di disinstallare le SU.

Dai mesi precedenti restano aperte queste attività successive, se non sono ancora state eseguite: rimuovere il SettingOverride del wrapper `DisableBlockSharedAndUserMailboxHeaders` (vedere l'[articolo di settembre](/blog/exchange-security-updates-september-2026)) e verificare se la mitigazione CVE-2026-42897 (M2.1.0) è ancora attiva (vedere l'[articolo sulla SU di luglio](/blog/exchange-security-updates-juli-2026)).

## Procedura consigliata

Installate tempestivamente la SU di ottobre su tutti i server Exchange e sulle macchine con Management Tools: la Remote Code Execution critica CVE-2026-70571 può essere attivata tramite un'e-mail senza account, e Microsoft ritiene più probabile il suo sfruttamento quanto quello del Cross-Site-Scripting CVE-2026-70279. I server con la prima SU di settembre ricevono così anche la correzione per CVE-2026-96940. Successivamente, rimuovete l'override Free/Busy, se impostato, e verificate i calendari pubblicati. Per Exchange 2016 e 2019 questo è l'ultimo aggiornamento; pianificate ora la migrazione a Exchange SE, poiché da novembre questi server non riceveranno più aggiornamenti di sicurezza.

## Fonti

1.  [Released: October 2026 Exchange Server Security Updates – Microsoft Community Hub](https://techcommunity.microsoft.com/t5/exchange-team-blog/released-october-2026-exchange-server-security-updates/ba-p/4563014): Annuncio del 13 ottobre 2026 con versioni supportate, problemi risolti, fine degli aggiornamenti per Exchange 2016/2019 e FAQ (consultato tramite il feed RSS dell'Exchange Team Blog; nessun commento del team Exchange, situazione al 14 ottobre 2026).

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition RTM October 13, 2026 (KB5128895) – Microsoft Support](https://support.microsoft.com/help/5128895): Elenco CVE, problemi risolti, file di installazione e riferimento all'Health Checker.

3.  [Description of the security update for Microsoft Exchange Server 2019 CU15 October 13, 2026 (KB5128896) – Microsoft Support](https://support.microsoft.com/help/5128896): Articolo KB per Exchange 2019 CU15 con nota ESU.

4.  [Description of the security update for Microsoft Exchange Server 2019 CU14 October 13, 2026 (KB5128897) – Microsoft Support](https://support.microsoft.com/help/5128897): Articolo KB per Exchange 2019 CU14 con indirizzo di contatto ESU.

5.  [Description of the security update for Microsoft Exchange Server 2016 CU23 October 13, 2026 (KB5128898) – Microsoft Support](https://support.microsoft.com/help/5128898): Articolo KB per Exchange 2016 CU23.

6.  [Security Update Guide – Microsoft Security Response Center](https://msrc.microsoft.com/update-guide/): Tipo, CVSS, gravità, valutazione dello sfruttamento, FAQ e build interessate delle sei CVE di ottobre nonché di CVE-2026-96940.

7.  [Exchange Server build numbers and release dates – Microsoft Learn](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): Numeri di build delle SU di ottobre e degli aggiornamenti precedenti.

8.  [Published calendar (.ics) returns HTTP 500 for calendar applications – Microsoft Support](https://support.microsoft.com/en-us/servicing/exchange/server/update/2026/5126672): Correzione con gli aggiornamenti di ottobre.

9.  [ContentEngine deadlock because of missing Korean WordBreaker rule files – Microsoft Support](https://support.microsoft.com/en-us/servicing/exchange/server/update/2026/5130098): Correzione con KB5128895, non sono necessari ulteriori passaggi.

10. [Availability (free/busy) fails for delegated mailboxes in Exchange hybrid deployments using Graph API only – Microsoft Support](https://support.microsoft.com/en-us/servicing/exchange/server/update/2026/5127092): Correzione nel servizio e comandi per reimpostare il SettingOverride.

11. [Nuovi aggiornamenti di sicurezza per Exchange Server (ottobre 2026) – Frankys Web](https://www.frankysweb.de/neue-sicherheitsupdates-fuer-exchange-server-oktober-2026/): Analisi in lingua tedesca delle sei CVE, nota sulla correzione v2 inclusa e inquadramento della fine dell'ESU.

12. [Exchange Server Health Checker – Microsoft CSS-Exchange](https://aka.ms/ExchangeHealthChecker): Inventario delle versioni CU/SU prima e dopo l'installazione.
