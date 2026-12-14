---
title: "Exchange Server SE CU1 di dicembre 2026: nuovo codice Product Key e aggiornamento di sicurezza richiesto"
navTitle: "Exchange SE CU1"
description: "Exchange Server SE CU1 e l'aggiornamento di sicurezza KB5133456 sono stati rilasciati il 10 dicembre 2026. CU1 introduce, tra l'altro, un nuovo codice Product Key; successivamente deve essere installato l'SU, che risolve 13 vulnerabilità indicate nella Security Update Guide."
date: "2026-12-10"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "10 min di lettura"
themen:
  - exchange-updates
  - exchange-onprem-hybrid
  - sicherheitsluecken
produkte:
  - "exchange-updates"
protokolle:
  - "releases"
  - "powershell"
  - "haertung"
slug: "exchange-server-se-cu1-di-dicembre-2026-necessario-nuovo-codice-product-key-e-aggiornamento"
translationId: article-08b353519fc8cb25
translationOf: exchange-se-cu1-dezember-2026
translationSourceHash: 13ff91998db8479dea6ee8f2a8b7e384149e1ca23198861147e0418850c63b7e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-11T10:54:19.680Z
translationReview: automatic
aktualisiert: 2026-12-11
url: https://rafaelpfister.ch/it/blog/exchange-server-se-cu1-di-dicembre-2026-necessario-nuovo-codice-product-key-e-aggiornamento
---

# Exchange Server SE CU1 di dicembre 2026: nuovo codice Product Key e aggiornamento di sicurezza richiesto

Microsoft ha rilasciato il 10 dicembre 2026 il Cumulative Update 1 (CU1) per Exchange Server SE e l'aggiornamento di sicurezza KB5133456. La Security Update Guide indica 13 vulnerabilità risolte per questa release; nessuna era stata resa pubblica in precedenza o è sfruttata attivamente. Particolarità di questa data: CU1 da solo non protegge da queste vulnerabilità, pertanto dopo l'aggiornamento a CU1 è necessario anche l'aggiornamento di sicurezza.

## Per quali versioni di Exchange è disponibile l'aggiornamento

Al 10 dicembre 2026 sono disponibili le seguenti build per Exchange Server SE:

- **Exchange Server SE, Exchange Server SE CU1 Dec26SU**: KB5133456, build 15.02.2956.6 (15.02.2956.006).
- **Exchange Server SE, Exchange Server SE CU1**: KB5086984, build 15.02.2956.4 (15.02.2956.004).

Potete confrontare la vostra versione con la panoramica dei [numeri di build di Exchange](/tools/exchange-builds).

Exchange Server 2016 ed Exchange Server 2019 non ricevono più aggiornamenti; il programma ESU Period 2 è terminato. Microsoft considera entrambe le versioni permanentemente vulnerabili e raccomanda Exchange Server SE per le installazioni on-premises.

## Panoramica delle vulnerabilità

| CVE | Tipo | CVSS |
| --- | --- | --- |
| CVE-2026-118155 | Elevation of Privilege | 8.8 |
| CVE-2026-118158 | Remote Code Execution | 9.8 |
| CVE-2026-132569 | Remote Code Execution | 8.1 |
| CVE-2026-132570 | Elevation of Privilege | 6.5 |
| CVE-2026-132571 | Information Disclosure | 5.9 |
| CVE-2026-132572 | Remote Code Execution | 8.1 |
| CVE-2026-132573 | Spoofing | 9.3 |
| CVE-2026-132575 | Remote Code Execution | 9.8 |
| CVE-2026-132576 | Elevation of Privilege | 6.5 |
| CVE-2026-132577 | Denial of Service | 7.5 |
| CVE-2026-132578 | Spoofing | 7.4 |
| CVE-2026-139917 | Elevation of Privilege | 7.4 |
| CVE-2026-139921 | Elevation of Privilege | 5.4 |

[CVE-2026-118158](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) e [CVE-2026-132575](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) sono vulnerabilità critiche di esecuzione remota di codice con CVSS 9.8. Microsoft indica per entrambe un errore use-after-free (CWE-416), tramite il quale un aggressore non autenticato può eseguire codice attraverso la rete.

Per [CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569) Microsoft valuta come più probabile lo sfruttamento nella versione software corrente. La vulnerabilità ha CVSS 8.1 e si basa su un buffer overflow basato sull'heap (CWE-122). Secondo le FAQ, un aggressore non autenticato può inviare un allegato e-mail predisposto a un server interessato ed eseguire codice sul server senza interazione dell'utente.

[CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) è una vulnerabilità di elevazione dei privilegi con CVSS 8.8. Microsoft descrive un'autorizzazione errata (CWE-863), tramite la quale un aggressore autenticato può elevare i propri privilegi attraverso la rete. Per tutte le 13 CVE, Microsoft non segnala né divulgazione pubblica né sfruttamento attivo.

## Installare CU1 e l'aggiornamento di sicurezza nell'ordine corretto

CU1 apporta correzioni per problemi non legati alla sicurezza e nuove funzionalità. Microsoft indica, tra l'altro, correzioni per risultati di ricerca eDiscovery errati, la decrittografia dei messaggi IRM dopo l'attivazione di UseMSIPC, la configurazione dei certificati di POP e IMAP dopo un aggiornamento e un problema di replica di Active Directory con Exchange SE PrepareSchema su un master dello schema Windows Server 2025.

Con CU1 cambiano anche i prerequisiti e le licenze. CU1 richiede .NET Framework, Visual C++ 14 Redistributable e IIS URL Rewrite; UCMA e i Visual C++ Redistributable 2012 e 2013 non sono più necessari. Secondo l'annuncio del team di Exchange, dopo l'aggiornamento potete rimuovere i Redistributable meno recenti, a condizione che nessun altro software sul server li utilizzi.

### Nuovo codice Product Key

Exchange SE RTM accettava ancora il codice di Exchange 2019. A partire da CU1 è richiesto un codice Product Key specifico per Exchange SE, per ogni aggiornamento in-place da Exchange Server 2019 o Exchange SE RTM con codice Standard o Enterprise, nonché per ogni nuova installazione di CU1. Senza il nuovo codice, il server funziona in modalità di valutazione con funzionalità limitate. Secondo Microsoft, il codice di licenza multilicenza si trova nel Microsoft 365 Admin Center in **Billing > Your products > View downloads and keys** (interfaccia tedesca: Abrechnung > Ihre Produkte).

Dopo aver verificato correttamente i prerequisiti, Setup richiede il codice. Per un aggiornamento non assistito, passatelo come parametro:

```powershell
.\Setup.exe /m:Upgrade /IAcceptExchangeServerLicenseTerms_DiagnosticDataON /ProductKey:"<Produktkey>"
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `.\Setup.exe` | Avvia Setup dalla directory corrente. Microsoft richiede il percorso completo o il prefisso `.\`, vedere [Installazione e attività successive](#installation-und-nachbereitung). |
| `/m:Upgrade` | Aggiorna l'installazione Exchange esistente a CU1. |
| `/IAcceptExchangeServerLicenseTerms_DiagnosticDataON` | Accetta le condizioni di licenza e abilita l'invio di dati diagnostici; con `_DiagnosticDataOFF` rimane disabilitato. Il vecchio interruttore senza aggiunta non funziona più dai CU di settembre 2021. |
| `/ProductKey:"<Produktkey>"` | Imposta il nuovo codice Exchange SE. Con `0000-0000-0000-0000-0000` il server continua a funzionare in modalità di valutazione. |

</details>

Secondo Microsoft, il passaggio avviene una sola volta: quando un server è su CU1 o successivo, non dovete inserire nuovamente il codice con i CU successivi. Microsoft indica un'eccezione per i server utilizzati solo per la gestione ibrida: l'aggiornamento in-place non richiede un nuovo codice e, per una nuova installazione, durante Setup è possibile scegliere la modalità di valutazione di 180 giorni e poi eseguire Hybrid Configuration Wizard.

### Aggiornamento di sicurezza dopo CU1

La Security Update Guide risponde esplicitamente alla questione della protezione: CU1 senza l'SU di dicembre non protegge dalle vulnerabilità indicate. Dopo KB5086984, installate quindi KB5133456. L'SU risolve inoltre un problema con informazioni di disponibilità errate di Microsoft Graph in un ambiente ibrido Exchange SE.

### TLS 1.3, certificati e ActiveSync

CU1 supporta TLS 1.3 su Windows Server 2022 e 2025 per tutti i protocolli, ora anche per SMTP; Windows Server 2019 non dispone di TLS 1.3. In una nuova installazione di CU1 su questi sistemi operativi, TLS 1.3 è attivo per impostazione predefinita. Secondo il team di Exchange, un aggiornamento a CU1 non modifica le impostazioni TLS esistenti. Per SMTP, solo TLS 1.3 in ingresso sul frontend del server Mailbox è automaticamente attivo. Per le connessioni in uscita, impostate sul connettore di invio `FrontendProxyEnabled`; per i server Edge Transport è necessario un valore del Registro di sistema:

```powershell
# Server Mailbox: SMTP in uscita tramite TLS 1.3
Set-SendConnector "Name des Connectors" -FrontendProxyEnabled $true

# Server Edge Transport: SMTP tramite TLS 1.3
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\ExchangeServer\v15\Diagnostics" -Name "Tls13AdditionalProcesses" -Value "EdgeTransport" -Type String
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `-FrontendProxyEnabled $true` | Instrada le e-mail in uscita del connettore attraverso il servizio di trasporto frontend, che supporta TLS 1.3. Ciò modifica il flusso di posta; verificate quindi la consegna. |
| `Tls13AdditionalProcesses` = `EdgeTransport` | Abilita inoltre TLS 1.3 per il processo di trasporto del server Edge. |

</details>

I certificati ECC sono abilitati per impostazione predefinita da CU1; la chiave del Registro di sistema precedentemente richiesta da ECC non è più necessaria. Per Federation Trust, il certificato Exchange OAuth e in caso di autenticazione basata su attestazioni AD FS configurata, Microsoft continua a indicare i certificati RSA come prerequisito.

L'annuncio del team di Exchange menziona inoltre due novità minori. La durata dei certificati autofirmati era finora fissata a cinque anni; con CU1, `New-ExchangeCertificate` riceve i parametri `-NotBefore` e `-NotAfter`, con cui potete impostare autonomamente l'inizio e la fine della validità. Inoltre, i client Exchange ActiveSync molto vecchi o non supportati possono ora essere bloccati tramite Setting Override in base alla loro versione client. La documentazione per entrambe le funzioni non era ancora disponibile l'11 dicembre 2026: il riferimento del cmdlet non elenca ancora i due parametri e le istruzioni collegate per il blocco EAS non sono ancora accessibili. Microsoft stessa avverte nell'annuncio che la documentazione può essere incompleta al momento del rilascio.

## Problemi noti

Gli articoli KB relativi a CU1 e all'SU, al 10 dicembre 2026, non contengono una sezione dedicata ai problemi noti. L'annuncio del team di Exchange dell'8 dicembre tratta solo l'SU per Exchange SE RTM; a quella data non era documentato un annuncio primario separato per CU1 e KB5133456.

La vulnerabilità OWA aperta CVE-2026-145693 non è interessata dal nuovo SU. La correzione permanente dovrebbe essere rilasciata in un futuro aggiornamento di Exchange SE. La mitigazione M2.1.0 resta pertanto necessaria, come descritto nell'[articolo sugli aggiornamenti di sicurezza di dicembre](/blog/exchange-security-updates-dezember-2026). I server con la mitigazione per CVE-2026-42897 sono già mitigati per CVE-2026-145693. La protezione non si applica agli accessi OWA con Internet Explorer o Microsoft Edge in modalità Internet Explorer. M2.1.0 deve comparire in `MitigationsApplied` e non deve essere presente in `MitigationsBlocked`.

## Installazione e attività successive

Prima e dopo l'installazione, verificate con [Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker) lo stato dell'aggiornamento e ulteriori passaggi necessari. Microsoft raccomanda di riavviare il server prima di installare un aggiornamento, affinché gli aggiornamenti Windows in sospeso siano completati integralmente. Se possibile, testate prima CU1 in un ambiente di laboratorio. Per un'installazione non assistita, avviate Setup con il percorso completo a `Setup.exe` o, dalla directory del CU, con il prefisso `.\`. In caso contrario, secondo il team di Exchange, Setup può segnalare un esito positivo anche se l'installazione non è stata eseguita. Installate CU1, se il server non è ancora a questo livello, quindi KB5133456. Riavviate il server dopo il completamento di Setup e verificate che tutti i servizi Exchange siano avviati. Secondo Microsoft, i servizi disabilitati indicano un'installazione interrotta. In caso di errori durante o dopo l'installazione, Microsoft indica lo script [SetupAssist](https://aka.ms/ExSetupAssist).

Secondo Microsoft, Exchange Online è già protetto dalle vulnerabilità risolte dall'SU. L'SU deve tuttavia essere installato sui server Exchange nonché sui server e sulle workstation con Exchange Management Tools. Se dopo l'installazione di un SU modificate il certificato Auth, eseguite nuovamente Hybrid Configuration Wizard. Gli aggiornamenti di sicurezza sono cumulativi; Microsoft sconsiglia di disinstallarli.

## Procedura consigliata

Pianificate l'aggiornamento a CU1 con il codice Product Key richiesto e i nuovi prerequisiti; su Windows Server 2022 e 2025 verificate inoltre se desiderate abilitare TLS 1.3 per SMTP in uscita e sui server Edge. Installate poi KB5133456 su tutti i server Exchange SE e i sistemi con Exchange Management Tools, verificate la build 15.02.2956.6 e i servizi, e lasciate attiva la mitigazione M2.1.0. Per Exchange Server 2016 e 2019 è necessaria la migrazione a Exchange Server SE, poiché queste versioni non ricevono più aggiornamenti di sicurezza. Exchange SE RTM resta supportato secondo la regola N-1 e, secondo il team di Exchange, riceve aggiornamenti di sicurezza fino alla pubblicazione del CU successivo. Gli ambienti ibridi e gli archivi cloud per le cassette postali locali richiedono invece sempre il CU più recente.

## Fonti

1.  [Cumulative Update 1 for Exchange Server Subscription Edition: December 10, 2026 (KB5086984)](https://support.microsoft.com/help/5086984): CU1, problemi non legati alla sicurezza risolti e pacchetto di download.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition CU1: December 10, 2026 (KB5133456)](https://support.microsoft.com/help/5133456): aggiornamento di sicurezza, elenco CVE, correzione ibrida e indicazione su Health Checker.

3.  [December 2026 Security Updates](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec): CVSS, tipi di vulnerabilità, valutazioni sullo sfruttamento, CWE e FAQ sulle 13 CVE.

4.  [Exchange Server build numbers and release dates](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): build di CU1 e CU1 Dec26SU nonché stato del supporto delle versioni precedenti.

5.  [Release notes for Exchange Server Subscription Edition (SE)](https://learn.microsoft.com/en-us/exchange/release-notes): nuovi prerequisiti, licenze, TLS 1.3 e certificati ECC in CU1.

6.  [Upgrade to Exchange Server SE CU1 Product Key](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1): requisito del codice Product Key ed eccezione per i server di gestione ibrida.

7.  [Released: December 2026 Exchange Server Security Updates](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442): indicazioni per l'installazione, Health Checker, Exchange Management Tools e correzione ancora in sospeso per CVE-2026-145693.

8.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server](https://cert.europa.eu/publications/security-advisories/2026-023/): mitigazione OWA M2.1.0 ancora necessaria e limitazione per i client Internet Explorer.

9.  [Released: Exchange Subscription Edition (SE) Cumulative Update 1 – Microsoft Community Hub](https://techcommunity.microsoft.com/blog/exchange/released-exchange-subscription-edition-se-cumulative-update-1/4581076): annuncio del 10 dicembre 2026 con codice Product Key, prerequisiti, TLS 1.3, durata dei certificati, blocco dei client EAS, indicazioni per l'installazione e regole di supporto.

10. [Exchange Server TLS configuration best practices – Microsoft Learn](https://learn.microsoft.com/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-tls-configuration): supporto TLS 1.3 per sistema operativo e comandi per SMTP in uscita ed Edge Transport.

11. [Upgrade Exchange to the latest Cumulative Update – Microsoft Learn](https://learn.microsoft.com/exchange/plan-and-deploy/install-cumulative-updates): sintassi per gli aggiornamenti non assistiti e opzioni di licenza.
