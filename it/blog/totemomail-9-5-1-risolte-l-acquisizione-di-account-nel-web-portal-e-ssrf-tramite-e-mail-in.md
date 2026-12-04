---
title: "totemomail 9.5.1: chiuse l'acquisizione di account nel Web Portal e l'SSRF tramite e-mail in arrivo"
navTitle: "totemomail 9.5.1"
description: "totemomail 9.5.1 chiude otto vulnerabilità di sicurezza e porta totemomail al livello a cui fanno riferimento gli advisory Kiteworks pubblicati a fine settembre per l'Email Protection Gateway. Due vulnerabilità sono sfruttabili senza autenticazione: un errore nel reimpostazione della password del Web Portal, che consente l'acquisizione di account amministratore, e richieste lato server a URL presenti nei messaggi in arrivo. Sono inoltre inclusi fix per path traversal nell'Admin API e nella Mail API, nonché librerie Tomcat e Batik aggiornate."
date: "2026-10-31"
kategorie: "Totemomail"
timeToRead: "5 min di lettura"
themen:
  - totemomail
  - sicherheitsluecken
produkte:
  - "totemomail"
  - "sicherheitsluecken"
protokolle:
  - "releases"
  - "haertung"
slug: "totemomail-9-5-1-risolte-l-acquisizione-di-account-nel-web-portal-e-ssrf-tramite-e-mail-in"
translationId: "article-2bd15f63632ab728"
draft: false
translationOf: totemomail-9-5-1-sicherheitsupdate
translationSourceHash: f7c2b4531254f593f30960f9b13b990fe0b505b9aa0cd41fbea2cccd677ddc04
translationModel: gpt-5.6-terra
translatedAt: 2026-12-04T03:28:42.350Z
translationReview: automatic
url: https://rafaelpfister.ch/it/blog/totemomail-9-5-1-risolte-l-acquisizione-di-account-nel-web-portal-e-ssrf-tramite-e-mail-in
---

# totemomail 9.5.1: chiuse l'acquisizione di account nel Web Portal e l'SSRF tramite e-mail in arrivo

totemo ha rilasciato totemomail 9.5.1 (Build 101). La patch contiene otto fix di sicurezza, un miglioramento e tre correzioni di bug. Due vulnerabilità sono sfruttabili senza autenticazione: un errore nella reimpostazione della password del Web Portal, che consente anche l'acquisizione di account amministratore, e richieste lato server a URL presenti nei messaggi in arrivo. Entrambe riguardano componenti che nella maggior parte delle installazioni sono raggiungibili da Internet. Pianificate pertanto l'aggiornamento tempestivamente.

## Dalla 9.2.1 direttamente alla 9.5.1

Le note di rilascio elencano la 9.5.1 immediatamente dopo la 9.2.1; le versioni 9.3 e 9.4 non compaiono nella cronologia di totemomail. Una voce della 9.5.1 rimanda comunque a un «security hardening introduced in 9.3.1». Le versioni intermedie provengono da Kiteworks Email Protection Gateway (EPG), basato sulla stessa base di codice: gli avvisi di sicurezza Kiteworks indicano come versioni con il fix EPG 9.3.1, 9.4.0, 9.4.1, 9.5.0 e 9.5.1. Per le installazioni totemomail con 9.2.1, la 9.5.1 è il prossimo aggiornamento; le note di rilascio non riportano altre patch intermedie.

## Vulnerabilità senza autenticazione

**Server-Side Request Forgery tramite il contenuto dei messaggi.** totemomail recuperava lato server URL presenti nei messaggi elaborati, senza limitare sufficientemente la destinazione. Un mittente non autenticato poteva creare un messaggio in modo da indurre il gateway a inviare richieste a servizi interni o a endpoint di metadati di istanze cloud e restituirne le risposte. A tale scopo è sufficiente un'e-mail elaborata dal gateway; con un gateway nel flusso di posta in arrivo, può farlo qualsiasi mittente esterno. Ciò è particolarmente delicato nelle installazioni in Azure, AWS o altri cloud, dove l'endpoint di metadati `169.254.169.254` fornisce dati di configurazione e, a seconda della piattaforma, token di accesso dell'istanza. Le note di rilascio non indicano un numero CVE per questa vulnerabilità. Kiteworks elenca per l'EPG cinque advisory relativi all'accesso a risorse di rete interne (CVE-2026-102095, CVE-2026-102102 fino a CVE-2026-102105, tutti con CVSS 9.1, risolti in EPG 9.5.0); dai testi sintetici degli advisory non risulta quale di essi corrisponda alla voce di totemomail.

**Reimpostazione della password nel Web Portal (CVE-2026-85066).** Un errore nel processo di reimpostazione della password consentiva di saltare le verifiche e impostare una nuova password per un account esistente. Le note di rilascio includono esplicitamente gli account amministratore. Kiteworks valuta la vulnerabilità nell'advisory associato GHSA-rwpq-5xfv-54pv con CVSS 9.8 (critica) e indica EPG 9.5.0 come versione con il fix. Il Web Portal è destinato ai destinatari esterni di messaggi cifrati ed è pertanto generalmente accessibile pubblicamente.

## Vulnerabilità con diritti di amministratore

Altri tre fix richiedono l'autenticazione con diritti di amministratore. In combinazione con l'acquisizione dell'account nel Web Portal, tuttavia, tali prerequisiti perdono importanza.

- **Admin API, gestione della coda (CVE-2026-34843):** tramite upload di file protetti in modo insufficiente era possibile scrivere file in posizioni arbitrarie del file system. Secondo le note di rilascio, ciò permetteva l'esecuzione remota di codice. L'advisory GHSA-mhc9-4pph-2r9x valuta la vulnerabilità con CVSS 7.2; nell'EPG è risolta dalla versione 9.4.0.
- **Rule Designer:** durante l'importazione di una configurazione di regole, la pipeline di elaborazione poteva caricare ed eseguire codice al di fuori dei componenti autorizzati per l'elaborazione delle e-mail. Sono necessari diritti per configurare le regole di posta.
- **Mail API:** durante l'estrazione di file ZIP caricati era presente una vulnerabilità di path traversal. Ora i file vengono estratti solo nella directory temporanea.

Il quarto fix riguarda la proprietà `security.login.requestingKeysAvailable`. Finora, nel Web Portal nascondeva solo il link per richiedere chiavi pubbliche; la funzione stessa restava raggiungibile tramite una richiesta diretta. Dalla 9.5.1 la proprietà disattiva la funzione. Se avete impostato la proprietà per impedire richieste di chiavi, avrà l'effetto previsto solo con questo aggiornamento.

## Cosa elenca in più il registro Kiteworks

Il 30 settembre 2026 Kiteworks ha pubblicato in blocco 125 avvisi di sicurezza nel proprio registro di advisory su GitHub, di cui 28 riguardano l'Email Protection Gateway. Le note di rilascio di totemomail 9.5.1 menzionano molti meno punti. Il registro non distingue tra EPG e totemomail; non è quindi possibile dedurre se ogni vulnerabilità EPG riguardi anche totemomail. Le voci critiche dell'EPG sono:

| CVE | CVSS | Impatto secondo l'advisory | Risolto da EPG |
|---|---|---|---|
| CVE-2026-54154 | 10.0 | Esecuzione di codice con privilegi root senza autenticazione | 9.4.1 |
| CVE-2026-85066 | 9.8 | Acquisizione di account utente (reimpostazione password) | 9.5.0 |
| CVE-2026-85065 | 9.8 | Acquisizione di account utente | 9.5.0 |
| CVE-2026-102149 | 9.4 | Acquisizione di account utente | 9.5.1 |
| CVE-2026-102106 | 9.1 | Modifica della configurazione di amministrazione | 9.5.0 |
| CVE-2026-102095, CVE-2026-102102 fino a 102105 | 9.1 | Accesso a risorse di rete interne | 9.5.0 |

Si aggiungono 13 voci classificate come elevate, la maggior parte delle quali riguarda l'esecuzione di codice con diritti di amministratore (CVSS 7.2). La versione con fix più alta indicata è la 9.5.1; Kiteworks ha definito la 9.5.1, a fine settembre, come la versione corrente in cui sono considerate tutte le vulnerabilità note. Portando totemomail alla 9.5.1 si raggiunge quindi il livello a cui fanno riferimento tutti gli advisory EPG del registro.

## Librerie aggiornate

Le librerie incluse di Apache Tomcat e Apache XML Graphics Batik sono state aggiornate. Le note di rilascio citano CVE-2026-50229, CVE-2026-53404, CVE-2026-53434, CVE-2026-55276, CVE-2026-55955, CVE-2026-55956 e CVE-2026-59083, senza attribuirle singolarmente alle due librerie. Inoltre, woodstox-core-asl è stata aggiornata a causa di una vulnerabilità; non viene indicato alcun numero CVE.

## Miglioramento e correzioni di bug

- **Migrazione EPG:** durante la migrazione da un database Oracle, totemomail supporta ora Oracle Wallet. Se non è configurata una password del database, la migrazione si connette tramite il wallet.
- **RMS:** i messaggi potevano rimanere bloccati nell'elaborazione perché le azioni RMS attendevano l'autenticazione senza limite di tempo. L'attesa è ora limitata a un minuto. Ciò riguarda le installazioni con Microsoft Purview Information Protection (RMS).
- **TRE:** la funzione «Open Online» per Registered Envelopes funziona di nuovo. Non funzionava dalla citata protezione rafforzata della 9.3.1.
- **Rapporto sulle licenze:** con le licenze cloud, il rapporto conteggia nuovamente correttamente gli utenti interni con tipi di funzionalità predefiniti. L'articolo sul [limite di licenza e la pulizia tramite LDAP](/blog/totemomail-licensed-user-limit-ldap-cleanup) descrive come gli account orfani incidono sul conteggio delle licenze.

## Installazione

La patch può essere installata su sistemi con totemomail 7 b985 o versioni successive, su Windows, Linux, Solaris e FreeBSD. Accedete alla console di amministrazione, caricate il file TPF fornito in dotazione in `[Instanzname]` > «Update» e avviate l'aggiornamento. In presenza di più istanze, l'operazione è necessaria singolarmente per ciascuna istanza. Se possibile, totemomail si riavvia autonomamente in seguito; pianificate una finestra di manutenzione e create prima un backup o uno snapshot.

Finché l'aggiornamento non è installato, due misure riducono il rischio: rendere la console di amministrazione e l'Admin API raggiungibili solo dalla rete di gestione e limitare le connessioni in uscita del gateway alle destinazioni effettivamente necessarie. Nelle installazioni cloud, l'endpoint di metadati `169.254.169.254` rientra tra le destinazioni che il gateway non deve poter raggiungere. Nessuna delle due misure sostituisce la patch; solo l'aggiornamento chiude la vulnerabilità nella reimpostazione della password del Web Portal.

## Fonti

1.  Note di rilascio totemomail 9.5.1 (Build 101), totemo ag: guida di installazione e note di rilascio in PDF, disponibili per i clienti tramite il supporto del produttore; fonte di tutte le informazioni contenute in questo articolo.

2.  [Kiteworks Security Advisories su GitHub](https://github.com/kiteworks/security-advisories/security/advisories): Registro ufficiale con valori CVSS e versioni con fix per Email Protection Gateway, Core, MFT e Advanced Forms.

3.  [GHSA-rwpq-5xfv-54pv: acquisizione di account (CVE-2026-85066)](https://github.com/kiteworks/security-advisories/security/advisories/GHSA-rwpq-5xfv-54pv): Advisory relativo all'errore di reimpostazione della password, CVSS 9.8, risolto in EPG 9.5.0.

4.  [GHSA-5xhq-9wq3-rvj6: esecuzione arbitraria di codice (CVE-2026-54154)](https://github.com/kiteworks/security-advisories/security/advisories/GHSA-5xhq-9wq3-rvj6): Vulnerabilità EPG più critica con CVSS 10.0, risolta in EPG 9.4.1.

5.  [P.K. Sharma: Kiteworks ha pubblicato 125 advisory](https://www.pk-sharma.com/briefing/kiteworks-125-advisories-which-is-the-shutdown-flaw): Analisi della pubblicazione del 30 settembre 2026 con conteggio per prodotto e gravità e dichiarazioni di Kiteworks sulla 9.5.1.

6.  [Comprendere il routing della posta tra totemomail ed Exchange Online](/blog/totemomail-m365): Come totemomail elabora i messaggi in arrivo; rilevante per stabilire quali e-mail possono attivare la vulnerabilità SSRF.

7.  [Raggiunto il limite di licenza Totemomail: pulire gli utenti orfani tramite LDAP](/blog/totemomail-licensed-user-limit-ldap-cleanup): Contesto sul conteggio delle licenze interessato dal fix del rapporto sulle licenze.
