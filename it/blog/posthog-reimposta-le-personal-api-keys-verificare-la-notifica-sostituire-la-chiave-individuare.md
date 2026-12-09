---
title: "PostHog reimposta le Personal API Key: header e-mail verificato, la notifica è autentica"
navTitle: "Reimpostazione chiave PostHog"
description: "PostHog informa i clienti via e-mail di un incidente di sicurezza e reimposta per precauzione le Personal API Key. Finora manca una comunicazione pubblica del produttore. L’analisi dell’header e-mail mostra che SPF, DKIM e DMARC superano i controlli per posthog.com: la notifica è autentica. L’articolo contiene il testo della notifica, l’analisi dell’header, le modifiche pubblicamente verificabili nel repository PostHog e le misure necessarie."
date: "2026-12-09"
kategorie: "Vulnerabilità di sicurezza"
timeToRead: "8 min di lettura"
themen:
  - sicherheitsluecken
produkte:
  - "sicherheitsluecken"
  - "mail-header-analyzer"
protokolle:
  - "mail-auth"
  - "haertung"
  - "apis"
hauptthema: "sicherheitsluecken"
slug: "posthog-reimposta-le-personal-api-keys-verificare-la-notifica-sostituire-la-chiave-individuare"
translationId: article-23be33056892c527
translationOf: posthog-api-key-reset
translationSourceHash: d2a0cfe4c08a7c7dfeee7ea42087beb7b3df8c9feab1f26629edc07d0fe1a074
translationModel: gpt-5.6-terra
translatedAt: 2026-12-09T10:35:13.762Z
translationReview: automatic
url: https://rafaelpfister.ch/it/blog/posthog-reimposta-le-personal-api-keys-verificare-la-notifica-sostituire-la-chiave-individuare
---

# PostHog reimposta le Personal API Key: header e-mail verificato, la notifica è autentica

Dall’8 dicembre 2026 PostHog invia avvisi di sicurezza ai clienti e reimposta per precauzione le Personal API Key. Ho ricevuto una di queste notifiche e ne ho verificato l’header: l’e-mail proviene in modo dimostrabile dall’infrastruttura di invio di PostHog. Fino al 9 dicembre 2026 non ho trovato una comunicazione pubblica del produttore sull’incidente. Le informazioni sull’incidente provengono quindi dalla notifica ai clienti e sono indicate come tali.

## I punti principali in breve

| Caratteristica | Informazione |
|---|---|
| Fonte | Notifica ai clienti di PostHog via e-mail dell’8 dicembre 2026, identificativo interno INC-1107; nessun advisory pubblico (al 9 dicembre 2026) |
| Autenticità | SPF, DKIM e DMARC superano i controlli per `posthog.com`; invio tramite Amazon SES, indirizzo di risposta presso il team Security di PostHog |
| Incidente secondo PostHog | Il 16 novembre 2026 un aggressore ha potuto leggere piccole porzioni della memoria dei server PostHog tramite un difetto in una libreria open source |
| Potenzialmente interessati | Personal API Key e altri dati provenienti da richieste elaborate in quel momento; sessioni di accesso nel frattempo scadute |
| Risolto secondo PostHog | su tutti i servizi interessati entro il 6 dicembre 2026, 21:29 UTC |
| Indizi di esfiltrazione | secondo PostHog nessuno, né per le chiavi né per eventi, registrazioni delle sessioni o altri dati di prodotto |
| Conseguenza per i clienti | le Personal API Key reimpostate non sono valide; le integrazioni che le usano falliscono finché non viene configurata una nuova chiave |
| Non interessata | la Project API Key (`phc_…`); è pubblica ed è destinata esclusivamente all’invio di eventi |

## Il testo integrale della notifica

![Avviso di sicurezza di PostHog via e-mail con il titolo «We're resetting your API key»: il 16 novembre un aggressore avrebbe letto piccole porzioni della memoria del server tramite un difetto in una libreria di terze parti, la Personal API Key verrebbe reimpostata per precauzione e il difetto sarebbe stato risolto entro il 6 dicembre alle 21:29 UTC](../images/posthog-key-reset-mail.png)

## Cosa comunica PostHog

Secondo la notifica, PostHog utilizza una libreria open source per stabilire connessioni ai database dei clienti. Un difetto in questa libreria consentiva a un database controllato dall’aggressore di leggere piccole porzioni della memoria dei server PostHog. In questa memoria potevano trovarsi Personal API Key e altri dati di richieste elaborate contemporaneamente. Secondo quanto dichiarato da PostHog, ha bloccato gli account dell’aggressore e sta reimpostando tutte le chiavi utilizzate nel periodo in questione. Per ogni chiave reimpostata dovrebbe seguire un’e-mail separata.

PostHog raccomanda tre passaggi: sostituire le chiavi reimpostate, modificare per precauzione le password e le chiavi delle fonti di dati collegate e verificare nell’Activity Log dell’organizzazione la presenza di modifiche sconosciute.

Nella notifica non sono indicati la libreria, un numero CVE né il numero di clienti interessati. L’incidente non è ancora elencato nella pagina degli Security Advisories del manuale PostHog.

## L’e-mail è autentica? Verifica dell’header e-mail

Un’e-mail dal contenuto «incidente di sicurezza, rinnovare le API Key» è anche un comune modello di phishing. Finché il produttore non conferma pubblicamente l’incidente, l’autenticità può essere verificata solo dall’header e nell’applicazione stessa. Le righe rilevanti dell’header della notifica, con destinatario e persona mittente rimossi:

```text
Authentication-Results: mx.microsoft.com 1; spf=pass (sender IP is
 54.240.14.43) smtp.mailfrom=feedback.posthog.com; dkim=pass (signature was
 verified) header.d=posthog.com;dkim=pass (signature was verified)
 header.d=amazonses.com;dmarc=pass action=none
 header.from=posthog.com;compauth=pass reason=100
Received: from a14-43.smtp-out.amazonses.com (54.240.14.43) by
 ...mail.protection.outlook.com with Microsoft SMTP Server
 (version=TLS1_3, cipher=TLS_AES_256_GCM_SHA384);
 Tue, 8 Dec 2026 21:12:43 +0000
DKIM-Signature: v=1; a=rsa-sha256; q=dns/txt; c=relaxed/simple;
	s=ko7criftaufkxyak4pe4mulhgiqmgb6e; d=posthog.com; t=1796764362;
	h=From:Reply-To:To:Subject:MIME-Version:Content-Type:Message-ID:Date;
From: ... <...@posthog.com>
Reply-To: security@posthog.com
Return-Path: ...@feedback.posthog.com
```

| Punto di verifica | Risultato | Valutazione |
|---|---|---|
| DKIM | `dkim=pass` con `header.d=posthog.com`; la firma copre `From`, `Reply-To`, `Subject`, `Date` e `Message-ID` | Il messaggio è stato firmato con una chiave la cui parte pubblica è pubblicata nel DNS di `posthog.com`. Il dominio coincide con il dominio del mittente (alignment). |
| Selettore DKIM | `ko7criftaufkxyak4pe4mulhgiqmgb6e._domainkey.posthog.com` è un CNAME verso `…dkim.amazonses.com` | Easy DKIM di Amazon SES: solo chi gestisce la zona DNS `posthog.com` può impostare questa voce. |
| SPF | `spf=pass` per `feedback.posthog.com`; il record SPF è `v=spf1 include:amazonses.com -all` | Il mittente dell’envelope è un sottodominio di `posthog.com`, sufficiente per l’alignment nella modalità `aspf=r`. |
| DMARC | `dmarc=pass`; la policy di `posthog.com` è `p=quarantine; sp=reject` | Un messaggio contraffatto con mittente `posthog.com` non avrebbe superato il controllo DMARC e sarebbe stato spostato in quarantena. |
| Server di invio | `54.240.14.43`, PTR `a14-43.smtp-out.amazonses.com`, il nome risolve nuovamente allo stesso IP | Invio tramite Amazon SES, regione `us-east-1` (da `Message-ID` e `Feedback-ID`). |
| Timestamp | DKIM `t=1796764362` corrisponde all’8 dicembre 2026, 21:12:42 UTC, identico all’header `Date`; consegna un secondo dopo | nessuna anomalia |
| Indirizzo di risposta | `Reply-To: security@posthog.com` | Le risposte arrivano a PostHog e non a un dominio esterno. |
| Link | tutti i link puntano a `app.posthog.com` e `posthog.com` | nessun rimando a un dominio esterno |
| Exchange Online | `compauth=pass reason=100`, `SCL:1`, `SFV:NSPM` | classificata da Microsoft come autenticata e non come spam |

Il risultato: l’e-mail è stata inviata tramite l’infrastruttura di invio di PostHog e firmata con la chiave DKIM del dominio `posthog.com`. Non è phishing. La verifica dell’header dimostra l’origine del messaggio, ma non la dinamica descritta; per questa PostHog rimane l’unica fonte.

### Verificare personalmente il controllo

Copiate l’header completo della notifica (in Outlook tramite File, Proprietà, Intestazioni Internet) e analizzatelo, ad esempio con il [Mail Header Analyzer](/tools/header-analyzer) su questo sito, che elabora l’header esclusivamente nel browser. I record DNS possono essere interrogati indipendentemente:

```powershell
Resolve-DnsName -Type TXT _dmarc.posthog.com
```

```powershell
Resolve-DnsName -Type TXT feedback.posthog.com
```

```powershell
$selector = "ko7criftaufkxyak4pe4mulhgiqmgb6e"
Resolve-DnsName -Type CNAME "$selector._domainkey.posthog.com"
```

Indipendentemente dal risultato: non utilizzate i link nell’e-mail. Aprite PostHog tramite il vostro segnalibro (`eu.posthog.com` oppure `us.posthog.com`) e verificate lì lo stato delle vostre chiavi.

## Cosa è verificabile pubblicamente

Nel repository pubblico `PostHog/posthog` sono visibili diverse modifiche alle fonti del Data Warehouse intorno al momento della correzione indicato. Corrispondono alla notifica sia temporalmente sia nel contenuto. PostHog non stabilisce alcun collegamento; l’attribuzione è una mia valutazione.

| Ora (UTC) | Modifica |
|---|---|
| 3 dicembre 2026 | FreeTDS pubblica due advisory relativi a errori di memoria nell’elaborazione delle risposte del server, risolti nella versione 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| 6 dicembre 2026, 18:26 | PR #148798: flag che consente di sospendere tutte le sincronizzazioni di un tipo di fonte |
| 7 dicembre 2026, 10:08 | PR #148862: la fonte MSSQL utilizza ora `python-tds` invece di `pymssql` e FreeTDS |
| 7 dicembre 2026, 15:31 | PR #149029: gestione più rigorosa delle connessioni MSSQL |
| 8 dicembre 2026, 22:56 | PR #149766: il segreto di una fonte deve ora essere inserito nuovamente se cambiano URL o porta |

FreeTDS è la libreria C tramite cui `pymssql` comunica con Microsoft SQL Server. L’advisory GHSA-p7hq-f8v8-57jp descrive una lettura oltre il buffer che può essere attivata da un server predisposto ad hoc. Ciò corrisponde al modello descritto da PostHog. Non è confermato che si tratti esattamente di questo difetto.

## Quali chiavi sono interessate

PostHog distingue due tipi di chiavi che vengono spesso confusi.

| Chiave | Prefisso | Scopo | Interessata dal reset |
|---|---|---|---|
| Project API Key | `phc_` | Inviare eventi; è presente nello snippet del sito web o dell’app ed è visibile pubblicamente | no |
| Personal API Key | `phx_` | Accesso in lettura e scrittura all’API a nome di un utente, limitato dagli scope | sì, se è stata utilizzata nel periodo in questione |

Il danno possibile con una Personal API Key esfiltrata dipende dai suoi scope. Una chiave con un singolo scope in lettura consente solo tali interrogazioni. Una chiave con accesso completo consente tutto ciò che l’utente stesso può fare, comprese le modifiche a progetti, membri e Feature Flags.

## Misure

1. **Verificare le chiavi in PostHog:** in Settings, Personal API keys potete vedere quali chiavi esistono e quando sono state utilizzate l’ultima volta. Eliminate le chiavi che non riuscite più ad attribuire.
2. **Inventariare i punti di utilizzo:** cercate tutti i punti in cui è memorizzata una Personal API Key: CI secrets, archivi di segreti delle piattaforme cloud, file `.env`, script sui server, strumenti BI e integrazioni di terze parti.
3. **Creare una nuova chiave con scope minimo:** limitate la nuova chiave agli scope e ai progetti di cui la rispettiva integrazione ha effettivamente bisogno. PostHog mostra il valore una sola volta. Salvatelo direttamente nell’archivio dei segreti e non nel codice.
4. **Testare l’integrazione:** una chiave reimpostata viene rifiutata dall’API con stato 401. Dopo la sostituzione, verificate che ogni integrazione riceva nuovamente dati.
5. **Verificare l’Activity Log:** esaminate il periodo dal 16 novembre 2026 alla ricerca di modifiche che non riuscite ad attribuire: nuovi membri, nuove Personal API Key, Destinations modificate o esportazioni.
6. **Modificare le credenziali delle fonti di dati collegate:** se avete collegato fonti di dati esterne nel Data Warehouse, modificatene password e chiavi. Queste credenziali sono conservate presso PostHog e rientrano nei dati elaborati nelle richieste.

## Riconoscere i malfunzionamenti silenziosi

Una chiave reimpostata non si nota necessariamente subito. Le integrazioni che generano una notifica solo in presenza di un risultato specifico non producono più alcuna notifica con una chiave non valida, e ciò non è distinguibile da un periodo senza risultati. Per ogni job pianificato che utilizza l’API PostHog, verificate quindi che un errore di autenticazione (stato 401 o 403) attivi una notifica separata. Un fornitore può revocare una chiave in qualsiasi momento, a causa di un incidente, di una fuga di dati rilevata o di una data di scadenza.

## Inquadramento giuridico in materia di protezione dei dati (Svizzera)

In questa configurazione PostHog è un responsabile del trattamento. Ai sensi dell’art. 24 cpv. 3 della legge federale sulla protezione dei dati (LPD), il responsabile del trattamento notifica al titolare una violazione della sicurezza dei dati il più rapidamente possibile. Con la notifica, PostHog adempie a questo obbligo.

Il titolare deve valutare autonomamente se sia necessaria una notifica all’IFPDT. L’art. 24 cpv. 1 LPD la richiede quando la violazione comporta verosimilmente un rischio elevato per la personalità o i diritti fondamentali delle persone interessate. Sono determinanti i dati accessibili con la chiave e la presenza di indizi di accesso. Documentate per iscritto la valutazione, con data e motivazione. Per i titolari soggetti anche al GDPR si applica l’art. 33 GDPR, con un termine di 72 ore e una soglia di notifica più bassa.

## Fonti

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): elenco degli advisory pubblicati; l’incidente non vi è riportato al 9 dicembre 2026.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personal API Key, scope e autenticazione.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): procedura con cui PostHog revoca le chiavi rilevate e informa il proprietario.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): lettura e scrittura fuori dai limiti nell’elaborazione dei Compute Results, risolte nella versione 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): scrittura nello stack per valori NUMERIC con precisione da 75 a 77, risolta nella versione 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): flag per sospendere tutte le sincronizzazioni di un tipo di fonte.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): migrazione della fonte MSSQL da pymssql e FreeTDS a python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): gestione più rigorosa delle connessioni MSSQL.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): nuovo inserimento del segreto in caso di modifica dell’URL o della porta di una fonte.

10.  [Fedlex: legge federale sulla protezione dei dati (LPD), art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): notifica di violazioni della sicurezza dei dati.
