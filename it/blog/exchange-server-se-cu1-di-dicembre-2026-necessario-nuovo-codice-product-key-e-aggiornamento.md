---
title: "Exchange Server SE CU1 di dicembre 2026: necessario nuovo codice Product Key e aggiornamento della sicurezza"
navTitle: "Exchange SE CU1"
description: "Exchange Server SE CU1 e l'aggiornamento della sicurezza KB5133456 sono stati rilasciati il 10 dicembre 2026. CU1 introduce, tra l'altro, un nuovo codice Product Key; successivamente è necessario installare l'SU, che risolve 13 vulnerabilità indicate nella Security Update Guide."
date: "2026-12-10"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "8 min di lettura"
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
url: https://rafaelpfister.ch/it/blog/exchange-server-se-cu1-di-dicembre-2026-necessario-nuovo-codice-product-key-e-aggiornamento
translationSourceHash: 2849aa1bae1a84493018d14e2b46df96b8195ac5bcb90fedee01e7b2101c9d5b
translationModel: gpt-5.6-terra
translatedAt: 2026-12-11T03:20:30.712Z
translationReview: automatic
---

# Exchange Server SE CU1 di dicembre 2026: necessario nuovo codice Product Key e aggiornamento della sicurezza

Microsoft ha rilasciato il 10 dicembre 2026 il Cumulative Update 1 (CU1) per Exchange Server SE e l'aggiornamento della sicurezza KB5133456. La Security Update Guide indica 13 vulnerabilità risolte per questa versione; nessuna era nota pubblicamente in anticipo né viene sfruttata attivamente. La particolarità di questa data: CU1 da solo non protegge da queste vulnerabilità; dopo l'aggiornamento a CU1 è inoltre necessario l'aggiornamento della sicurezza.

## Per quali versioni di Exchange è disponibile l'aggiornamento

Il 10 dicembre 2026 sono disponibili le seguenti build per Exchange Server SE:

- **Exchange Server SE, Exchange Server SE CU1 Dec26SU**: KB5133456, build 15.02.2956.6 (15.02.2956.006).
- **Exchange Server SE, Exchange Server SE CU1**: KB5086984, build 15.02.2956.4 (15.02.2956.004).

È possibile confrontare la propria versione con la panoramica dei [numeri di build di Exchange](/tools/exchange-builds).

Exchange Server 2016 ed Exchange Server 2019 non ricevono più aggiornamenti; il programma ESU del periodo 2 è terminato. Microsoft considera entrambe le versioni permanentemente vulnerabili e raccomanda Exchange Server SE per le installazioni on-premises.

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

[CVE-2026-118158](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) e [CVE-2026-132575](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) sono vulnerabilità critiche di Remote Code Execution con CVSS 9.8. Microsoft indica per entrambe un errore use-after-free (CWE-416), attraverso il quale un aggressore non autenticato può eseguire codice tramite la rete.

Per [CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569) Microsoft valuta come più probabile lo sfruttamento nella versione software corrente. La vulnerabilità ha un CVSS di 8.1 e si basa su un buffer overflow basato sull'heap (CWE-122). Secondo le FAQ, un aggressore non autenticato può inviare un allegato e-mail appositamente predisposto a un server interessato ed eseguire codice sul server senza interazione dell'utente.

[CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) è una vulnerabilità di Elevation of Privilege con CVSS 8.8. Microsoft descrive un'autorizzazione errata (CWE-863), attraverso la quale un aggressore autenticato può elevare i propri privilegi tramite la rete. Per tutti i 13 CVE, Microsoft non segnala né divulgazione pubblica né sfruttamento attivo.

## Installare CU1 e l'aggiornamento della sicurezza nell'ordine corretto

CU1 introduce correzioni per problemi non correlati alla sicurezza e nuove funzionalità. Microsoft cita, tra l'altro, correzioni per risultati di ricerca eDiscovery errati, la decrittografia di messaggi IRM dopo l'attivazione di UseMSIPC, la configurazione dei certificati di POP e IMAP dopo un aggiornamento, nonché un problema di replica di Active Directory durante Exchange SE PrepareSchema su un master dello schema Windows Server 2025.

Con CU1 cambiano anche i requisiti e la licenza. CU1 richiede .NET Framework, Visual C++ 14 Redistributable e IIS URL Rewrite; UCMA e i Visual C++ Redistributables 2012 e 2013 non sono più necessari. Per l'aggiornamento da Exchange Server 2019 o da Exchange SE RTM a CU1 è generalmente necessario un nuovo codice Product Key di Exchange SE. Microsoft indica un'eccezione per i server utilizzati esclusivamente per la gestione ibrida. Per una nuova installazione destinata alla gestione ibrida, durante il setup è possibile selezionare la modalità di valutazione di 180 giorni ed eseguire successivamente Hybrid Configuration Wizard.

La Security Update Guide risponde esplicitamente alla questione della protezione: CU1 senza l'SU di dicembre non protegge dalle vulnerabilità indicate. Dopo KB5086984 installare pertanto KB5133456. L'SU risolve inoltre un problema relativo a informazioni libero/occupato errate di Microsoft Graph in un ambiente ibrido Exchange SE.

CU1 supporta TLS 1.3 per SMTP. SMTP in ingresso è abilitato per impostazione predefinita; per SMTP in uscita e Edge Transport è necessaria ulteriore configurazione. I certificati ECC sono abilitati per impostazione predefinita a partire da CU1. Per Federation Trust, il certificato OAuth di Exchange e l'autenticazione basata su attestazioni AD FS, se configurata, Microsoft continua a indicare i certificati RSA come requisito.

## Problemi noti

Alla data del 10 dicembre 2026, gli articoli KB relativi a CU1 e all'SU non contengono una sezione sui problemi noti. L'annuncio del team Exchange dell'8 dicembre riguarda soltanto l'SU per Exchange SE RTM; a questa data non era documentato un annuncio primario separato per CU1 e KB5133456.

La vulnerabilità OWA aperta CVE-2026-145693 non è interessata dal nuovo SU. La correzione permanente dovrebbe essere disponibile in un futuro aggiornamento di Exchange SE. La mitigazione M2.1.0 resta pertanto necessaria, come descritto nell'[articolo sugli aggiornamenti della sicurezza di dicembre](/blog/exchange-security-updates-dezember-2026). I server con la mitigazione per CVE-2026-42897 sono già mitigati per CVE-2026-145693. La protezione non si applica agli accessi OWA con Internet Explorer o Microsoft Edge in modalità Internet Explorer. M2.1.0 deve comparire sotto `MitigationsApplied` e non deve essere presente sotto `MitigationsBlocked`.

## Installazione e operazioni successive

Prima e dopo l'installazione, verificare con l'[Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker) lo stato degli aggiornamenti e ulteriori passaggi necessari. Microsoft raccomanda di riavviare il server prima di installare un aggiornamento. Installare CU1, se il server non è ancora a questo livello, e successivamente KB5133456. Dopo il completamento del setup, riavviare il server e verificare che tutti i servizi Exchange siano avviati. Secondo Microsoft, i servizi disabilitati indicano un'installazione interrotta. In caso di errori durante o dopo l'installazione, Microsoft indica lo [script SetupAssist](https://aka.ms/ExSetupAssist).

Secondo Microsoft, Exchange Online è già protetto contro le vulnerabilità risolte dall'SU. L'SU deve comunque essere installato sui server Exchange nonché sui server e sulle workstation con Exchange Management Tools. Dopo un'installazione SU, se si modifica il certificato Auth, eseguire nuovamente Hybrid Configuration Wizard. Gli aggiornamenti della sicurezza sono cumulativi; Microsoft ne sconsiglia la disinstallazione.

## Procedura consigliata

Pianificare l'aggiornamento a CU1 con il codice Product Key richiesto e i nuovi requisiti. Installare quindi KB5133456 su tutti i server Exchange SE e sui sistemi con Exchange Management Tools, verificare la build 15.02.2956.6 e i servizi, e mantenere attiva la mitigazione M2.1.0. Per Exchange Server 2016 e 2019 è necessaria la migrazione a Exchange Server SE, poiché queste versioni non ricevono più aggiornamenti della sicurezza.

## Fonti

1.  [Cumulative Update 1 for Exchange Server Subscription Edition: December 10, 2026 (KB5086984)](https://support.microsoft.com/help/5086984): CU1, problemi non correlati alla sicurezza risolti e pacchetto di download.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition CU1: December 10, 2026 (KB5133456)](https://support.microsoft.com/help/5133456): aggiornamento della sicurezza, elenco CVE, correzione ibrida e indicazione sull'Health Checker.

3.  [December 2026 Security Updates](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec): CVSS, tipi di vulnerabilità, valutazioni dello sfruttamento, CWE e FAQ sui 13 CVE.

4.  [Exchange Server build numbers and release dates](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): build di CU1 e CU1 Dec26SU nonché stato del supporto delle versioni precedenti.

5.  [Release notes for Exchange Server Subscription Edition (SE)](https://learn.microsoft.com/en-us/exchange/release-notes): nuovi requisiti, licenze, TLS 1.3 e certificati ECC in CU1.

6.  [Upgrade to Exchange Server SE CU1 Product Key](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1): requisito del codice Product Key ed eccezione per i server di gestione ibrida.

7.  [Released: December 2026 Exchange Server Security Updates](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442): indicazioni di installazione, Health Checker, Exchange Management Tools e correzione in sospeso per CVE-2026-145693.

8.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server](https://cert.europa.eu/publications/security-advisories/2026-023/): persistente mitigazione OWA M2.1.0 e limitazione con i client Internet Explorer.
