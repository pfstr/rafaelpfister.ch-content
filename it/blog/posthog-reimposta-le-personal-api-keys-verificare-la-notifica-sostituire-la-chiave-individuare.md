---
title: "PostHog reimposta le Personal API Key: header e-mail verificato, la notifica è autentica"
navTitle: "Reimpostazione delle key PostHog"
description: "PostHog informa i clienti via e-mail di un incidente di sicurezza e reimposta precauzionalmente le Personal API Key. Finora manca una comunicazione pubblica del produttore. La verifica dell'header dell'e-mail mostra: SPF, DKIM e DMARC sono validi per posthog.com, la notifica è autentica. L'articolo contiene il testo della notifica, l'analisi dell'header, le modifiche pubblicamente verificabili nel repository di PostHog e le misure necessarie."
date: "2026-12-09"
kategorie: "Vulnerabilità di sicurezza"
timeToRead: "7 min di lettura"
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
translationSourceHash: 7747bb6bb9e0c161f4ff7d429bee7eabae06ba4b8509f86c23899b43bd986bae
translationModel: gpt-5.6-terra
translatedAt: 2026-12-10T03:21:17.449Z
translationReview: automatic
url: https://rafaelpfister.ch/it/blog/posthog-reimposta-le-personal-api-keys-verificare-la-notifica-sostituire-la-chiave-individuare
---

# PostHog reimposta le Personal API Key: header e-mail verificato, la notifica è autentica

Dall'8 dicembre 2026 PostHog invia avvisi di sicurezza ai clienti e reimposta precauzionalmente le Personal API Key. Ho ricevuto una di queste notifiche e ne ho verificato l'header: l'e-mail proviene in modo dimostrabile dall'infrastruttura di invio di PostHog. Fino al 9 dicembre 2026 non ho trovato alcuna comunicazione pubblica del produttore sull'incidente. Le informazioni sull'incidente provengono quindi dalla notifica ai clienti e sono indicate come tali.

## In breve

| Caratteristica | Informazione |
|---|---|
| Fonte | Notifica ai clienti di PostHog via e-mail dell'8 dicembre 2026, identificativo interno INC-1107; nessun advisory pubblico (al 9 dicembre 2026) |
| Autenticità | SPF, DKIM e DMARC sono validi per `posthog.com`; invio tramite Amazon SES, indirizzo di risposta presso il team Security di PostHog |
| Incidente secondo PostHog | Il 16 novembre 2026 un aggressore ha potuto leggere piccole parti della memoria di lavoro dei server PostHog attraverso un errore in una libreria Open Source |
| Potenzialmente coinvolti | Personal API Key e altri dati provenienti da richieste elaborate in quel momento; sessioni di login ormai scadute |
| Corretto secondo PostHog | su tutti i servizi interessati entro il 6 dicembre 2026, 21:29 UTC |
| Indizi di esfiltrazione | secondo PostHog nessuno, né per le key né per eventi, session recordings o altri dati di prodotto |
| Conseguenza per i clienti | le Personal API Key reimpostate non sono valide; le integrazioni che le usano falliscono finché non viene configurata una nuova key |
| Non coinvolto | il Project API Key (`phc_…`); è pubblico e destinato esclusivamente all'invio di eventi |

## La notifica nel testo originale

![Avviso di sicurezza di PostHog via e-mail con il titolo «We're resetting your API key»: il 16 novembre un aggressore avrebbe letto piccole parti della memoria di lavoro del server attraverso un errore in una libreria di terze parti, la Personal API Key verrà reimpostata precauzionalmente, l'errore sarebbe stato corretto entro il 6 dicembre alle 21:29 UTC](../images/posthog-key-reset-mail.png)

## Cosa comunica PostHog

Secondo la notifica, PostHog utilizza una libreria Open Source per stabilire connessioni ai database dei clienti. Un errore in questa libreria consentiva a un database controllato dall'aggressore di leggere piccole parti della memoria di lavoro dei server PostHog. In questa memoria potevano trovarsi Personal API Key e altri dati provenienti da richieste elaborate contemporaneamente. PostHog afferma di aver bloccato gli account dell'aggressore e di reimpostare tutte le key utilizzate nel periodo in questione. Per ogni key reimpostata dovrebbe seguire un'e-mail separata.

PostHog raccomanda tre passaggi: sostituire le key reimpostate, modificare precauzionalmente password e key delle fonti dati connesse e controllare l'organizzazione nell'Activity Log per modifiche sconosciute.

La libreria, un numero CVE e il numero di clienti interessati non sono indicati nella notifica. L'incidente non è ancora elencato nella pagina dei Security Advisories del manuale di PostHog.

## L'e-mail è autentica? Verifica dell'header e-mail

Un'e-mail con il contenuto «incidente di sicurezza, rinnovare le API Key» è anche un diffuso modello di phishing. Finché il produttore non conferma pubblicamente l'incidente, l'autenticità può essere verificata solo nell'header e nell'applicazione stessa. Le righe rilevanti dell'header della notifica, con destinatario e persona mittente rimossi:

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

| Punto di verifica | Riscontro | Valutazione |
|---|---|---|
| DKIM | `dkim=pass` con `header.d=posthog.com`; la firma copre `From`, `Reply-To`, `Subject`, `Date` e `Message-ID` | Il messaggio è stato firmato con una chiave la cui parte pubblica è pubblicata nel DNS di `posthog.com`. Il dominio corrisponde al dominio del mittente (alignment). |
| Selettore DKIM | `ko7criftaufkxyak4pe4mulhgiqmgb6e._domainkey.posthog.com` è un CNAME verso `…dkim.amazonses.com` | Easy DKIM di Amazon SES: solo chi gestisce la zona DNS di `posthog.com` può impostare questa voce. |
| SPF | `spf=pass` per `feedback.posthog.com`; il record SPF è `v=spf1 include:amazonses.com -all` | Il mittente envelope è un sottodominio di `posthog.com`, sufficiente per l'alignment nella modalità `aspf=r`. |
| DMARC | `dmarc=pass`; la policy di `posthog.com` è `p=quarantine; sp=reject` | Un messaggio contraffatto con mittente `posthog.com` non avrebbe superato la verifica DMARC e sarebbe stato spostato in quarantena. |
| Server di consegna | `54.240.14.43`, PTR `a14-43.smtp-out.amazonses.com`, il nome risolve nuovamente allo stesso IP | Invio tramite Amazon SES, regione `us-east-1` (da `Message-ID` e `Feedback-ID`). |
| Timestamp | DKIM `t=1796764362` corrisponde all'8 dicembre 2026, 21:12:42 UTC, identico all'header `Date`; consegna un secondo dopo | nessuna anomalia |
| Indirizzo di risposta | `Reply-To: security@posthog.com` | Le risposte vengono inviate a PostHog e non a un dominio esterno. |
| Link | tutti i link puntano a `app.posthog.com` e `posthog.com` | nessun rimando a un dominio esterno |
| Exchange Online | `compauth=pass reason=100`, `SCL:1`, `SFV:NSPM` | classificata da Microsoft come autenticata e non come spam |

Il risultato: l'e-mail è stata inviata tramite l'infrastruttura di invio di PostHog e firmata con la chiave DKIM del dominio `posthog.com`. Non è phishing. La verifica dell'header dimostra l'origine del messaggio, ma non la dinamica descritta; per quest'ultima PostHog resta l'unica fonte.

## Cosa è verificabile pubblicamente

Nel repository pubblico `PostHog/posthog` sono visibili diverse modifiche alle fonti del data warehouse intorno al momento indicato per la correzione. Per tempistica e contenuto sono coerenti con la notifica. PostHog non stabilisce alcun collegamento; l'attribuzione è una mia valutazione.

| Ora (UTC) | Modifica |
|---|---|
| 3 dicembre 2026 | FreeTDS pubblica due advisory su errori di memoria nell'elaborazione delle risposte del server, corretti nella versione 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| 6 dicembre 2026, 18:26 | PR #148798: flag che consente di mettere in pausa tutte le sincronizzazioni di un tipo di fonte |
| 7 dicembre 2026, 10:08 | PR #148862: la fonte MSSQL usa ora `python-tds` invece di `pymssql` e FreeTDS |
| 7 dicembre 2026, 15:31 | PR #149029: gestione più rigorosa delle connessioni MSSQL |
| 8 dicembre 2026, 22:56 | PR #149766: il secret di una fonte deve ora essere reinserito quando cambiano URL o porta |

FreeTDS è la libreria C attraverso cui `pymssql` comunica con Microsoft SQL Server. L'advisory GHSA-p7hq-f8v8-57jp descrive una lettura fuori dai limiti del buffer che un server predisposto può attivare. Ciò corrisponde al modello descritto da PostHog. Non è confermato che si tratti esattamente di questo errore.

## Quali key sono coinvolte

PostHog distingue due tipi di key che vengono spesso confusi.

| Key | Prefisso | Scopo | Coinvolta dal reset |
|---|---|---|---|
| Project API Key | `phc_` | Inviare eventi; compare nello snippet del sito web o dell'app ed è visibile pubblicamente | no |
| Personal API Key | `phx_` | Accesso in lettura e scrittura all'API a nome di un utente, limitato dagli scope | sì, se è stata utilizzata nel periodo in questione |

Il possibile danno derivante da una Personal API Key esfiltrata dipende dai suoi scope. Una key con un singolo scope di lettura consente solo tali interrogazioni. Una key con accesso completo consente tutto ciò che l'utente stesso può fare, comprese modifiche a progetti, membri e feature flag.

## Misure

1. **Verificare le key in PostHog:** in Settings, Personal API keys è visibile quali key esistono e quando sono state utilizzate l'ultima volta. Eliminate le key che non riuscite più ad attribuire.
2. **Inventariare i luoghi di utilizzo:** cercate tutti i punti in cui è configurata una Personal API Key: CI secrets, archivi di secret delle piattaforme cloud, file `.env`, script sui server, strumenti BI e integrazioni di terze parti.
3. **Creare una nuova key con scope minimo:** limitate la nuova key agli scope e ai progetti di cui la rispettiva integrazione ha effettivamente bisogno. PostHog mostra il valore una sola volta. Memorizzatelo direttamente nell'archivio dei secret e non nel codice.
4. **Testare l'integrazione:** una key reimpostata viene rifiutata dall'API con stato 401. Dopo la sostituzione, verificate che ogni integrazione riceva nuovamente dati.
5. **Controllare l'Activity Log:** esaminate il periodo dal 16 novembre 2026 per rilevare modifiche che non riuscite ad attribuire: nuovi membri, nuove Personal API Key, destinazioni o esportazioni modificate.
6. **Modificare le credenziali delle fonti dati connesse:** se avete collegato fonti dati esterne nel Data Warehouse, modificate le relative password e key. Queste credenziali sono conservate presso PostHog e fanno parte dei dati elaborati nelle richieste.

## Riconoscere i malfunzionamenti silenziosi

Una key reimpostata non si nota necessariamente subito. Le integrazioni che generano una segnalazione solo in presenza di un determinato risultato non generano più alcuna segnalazione con una key non valida, e questo non si distingue da un periodo senza risultati. Verificate quindi, per ogni job pianificato che utilizza l'API di PostHog, che un errore di autenticazione (stato 401 o 403) attivi una notifica separata. Un fornitore può revocare una key in qualsiasi momento, a causa di un incidente, di un leak rilevato o di una data di scadenza.

## Valutazione ai sensi della normativa sulla protezione dei dati (Svizzera)

In questa configurazione PostHog è un responsabile del trattamento. Ai sensi dell'art. 24 cpv. 3 della legge sulla protezione dei dati (LPD), il responsabile del trattamento comunica al titolare del trattamento una violazione della sicurezza dei dati il più rapidamente possibile. Con la notifica, PostHog adempie a questo obbligo.

Il titolare del trattamento deve valutare autonomamente se sia necessaria una notifica all'IFPDT. L'art. 24 cpv. 1 LPD la richiede se la violazione comporta presumibilmente un rischio elevato per la personalità o i diritti fondamentali delle persone interessate. Sono determinanti i dati raggiungibili con la key e la presenza di indizi di accesso. Documentate per iscritto la valutazione con data e motivazione. Per i titolari del trattamento soggetti anche al GDPR si applica l'art. 33 GDPR, con termine di 72 ore e una soglia di notifica inferiore.

## Fonti

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): elenco degli advisory pubblicati; l'incidente non vi è riportato al 9 dicembre 2026.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personal API Key, scope e autenticazione.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): procedura con cui PostHog revoca le key rilevate e informa il proprietario.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): lettura e scrittura fuori dai limiti nell'elaborazione dei Compute Results, corrette nella versione 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): scrittura nello stack per valori NUMERIC con precisione da 75 a 77, corretta nella versione 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): flag per mettere in pausa tutte le sincronizzazioni di un tipo di fonte.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): migrazione della fonte MSSQL da pymssql e FreeTDS a python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): gestione più rigorosa delle connessioni MSSQL.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): reinserimento del secret quando cambiano URL o porta di una fonte.

10.  [Fedlex: legge sulla protezione dei dati (LPD), art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): notifica delle violazioni della sicurezza dei dati.
