---
title: "PostHog reimposta le Personal API Keys: verificare la notifica, sostituire la chiave, individuare le interruzioni"
navTitle: "Reimpostazione chiave PostHog"
description: "PostHog informa i clienti di un incidente di sicurezza e reimposta preventivamente le Personal API Keys. Finora manca una comunicazione pubblica del produttore. L’articolo distingue le informazioni della notifica da ciò che può essere verificato pubblicamente e descrive i passaggi: verificare la notifica, inventariare le chiavi, crearne di nuove con scope minimo e rendere visibili le interruzioni silenziose nelle automazioni."
date: "2026-12-09"
kategorie: "Cloudflare"
timeToRead: "7 min di lettura"
themen:
  - cloudflare-workers
produkte:
  - "cloudflare-workers"
protokolle:
  - "haertung"
  - "apis"
hauptthema: "cloudflare-workers"
slug: "posthog-reimposta-le-personal-api-keys-verificare-la-notifica-sostituire-la-chiave-individuare"
translationId: article-23be33056892c527
translationOf: posthog-api-key-reset
url: https://rafaelpfister.ch/it/blog/posthog-reimposta-le-personal-api-keys-verificare-la-notifica-sostituire-la-chiave-individuare
translationSourceHash: 37db4b8741ad1d1e3fb57c615c1c9c481b53eb911c0b083c0e5dbf3fbef32135
translationModel: gpt-5.6-terra
translatedAt: 2026-12-09T09:43:11.154Z
translationReview: automatic
---

# PostHog reimposta le Personal API Keys: verificare la notifica, sostituire la chiave, individuare le interruzioni

Dall’inizio di dicembre 2026, PostHog invia avvisi di sicurezza ai clienti e reimposta preventivamente le Personal API Keys. Ho ricevuto anch’io la notifica: nel mio caso, un Cloudflare Worker legge una volta al giorno i dati di web analytics tramite la Query API, ed è proprio questa chiave a essere interessata. Non ho trovato alcuna comunicazione pubblica di PostHog sull’incidente fino al 9 dicembre 2026. Le informazioni seguenti provengono pertanto dalla notifica ai clienti e sono indicate come tali.

## In breve

| Caratteristica | Informazione |
|---|---|
| Fonte | Notifica ai clienti di PostHog via e-mail, identificativo interno INC-1107; nessun advisory pubblico (al 9 dicembre 2026) |
| Incidente secondo PostHog | Il 16 novembre 2026 un aggressore ha potuto leggere piccole parti della memoria di lavoro dei server PostHog attraverso un errore in una libreria open source |
| Potenzialmente interessati | Personal API Keys e altri dati provenienti da richieste elaborate in quel momento; sessioni di login nel frattempo scadute |
| Corretto secondo PostHog | su tutti i servizi interessati entro il 6 dicembre 2026, 21:29 UTC |
| Indizi di esfiltrazione | secondo PostHog nessuno, né per le chiavi né per eventi o altri dati di prodotto |
| Conseguenza per i clienti | le Personal API Keys reimpostate non sono valide; le automazioni che le utilizzano falliscono finché non viene configurata una nuova chiave |
| Non interessato | la Project API Key (`phc_…`) nello snippet di tracking; è pubblica ed è destinata solo all’invio di eventi |

## Cosa comunica PostHog

Secondo la notifica, PostHog utilizza una libreria open source per stabilire connessioni ai database dei clienti. Un errore in questa libreria ha consentito a un database controllato dall’aggressore di leggere piccole parti della memoria di lavoro dei server PostHog. In questa memoria potevano trovarsi Personal API Keys e altri dati di richieste elaborate contemporaneamente. Secondo quanto dichiarato, PostHog ha bloccato gli account dell’aggressore e sta reimpostando tutte le chiavi utilizzate nel periodo in questione. Per ogni chiave reimpostata dovrebbe seguire un’e-mail separata.

PostHog raccomanda tre passaggi: sostituire le chiavi reimpostate, cambiare preventivamente password e chiavi delle fonti di dati collegate e controllare nell’Activity Log dell’organizzazione eventuali modifiche sconosciute.

La notifica non indica la libreria, un numero CVE né il numero di clienti interessati. L’incidente non è finora elencato nella pagina degli Security Advisories del manuale PostHog.

## Cosa si può verificare pubblicamente

Nel repository pubblico `PostHog/posthog` sono visibili diverse modifiche alle fonti del Data Warehouse attorno al momento indicato per la correzione. Per tempistica e contenuto sono coerenti con la notifica. PostHog non stabilisce alcun collegamento; l’attribuzione è una mia valutazione.

| Ora (UTC) | Modifica |
|---|---|
| 3 dicembre 2026 | FreeTDS pubblica due advisory su errori di memoria nell’elaborazione delle risposte del server, corretti nella versione 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| 6 dicembre 2026, 18:26 | PR #148798: flag che consente di mettere in pausa tutte le sincronizzazioni di un tipo di fonte |
| 7 dicembre 2026, 10:08 | PR #148862: la fonte MSSQL utilizza ora `python-tds` invece di `pymssql` e FreeTDS |
| 7 dicembre 2026, 15:31 | PR #149029: gestione più rigorosa delle connessioni MSSQL |
| 8 dicembre 2026, 22:56 | PR #149766: il segreto di una fonte deve essere reinserito se cambiano URL o porta |

FreeTDS è la libreria C attraverso cui `pymssql` comunica con Microsoft SQL Server. L’advisory GHSA-p7hq-f8v8-57jp descrive una lettura oltre il buffer che può essere innescata da un server predisposto. Ciò corrisponde al modello descritto da PostHog. Non è confermato che si tratti esattamente di questo errore.

## Verificare la notifica prima di agire

Un’e-mail con il contenuto «incidente di sicurezza, rinnovare le API Keys» è anche un modello di phishing diffuso. Finché il produttore non conferma pubblicamente l’incidente, l’autenticità può essere verificata solo sull’e-mail stessa e nell’applicazione.

- **Controllare gli header:** il dominio del mittente deve essere `posthog.com`, DKIM e DMARC devono risultare validi (`dkim=pass`, `dmarc=pass` nell’header `Authentication-Results`).
- **Non usare link dell’e-mail:** aprire PostHog dal proprio segnalibro (`eu.posthog.com` o `us.posthog.com`) e accedere da lì.
- **Verificare lo stato nell’applicazione:** in Settings, Personal API keys è possibile vedere quali chiavi esistono e quando sono state utilizzate l’ultima volta. Una chiave reimpostata non è più valida.

Non inserire mai una chiave o una password in un modulo raggiunto tramite un link contenuto in un’e-mail. Una nuova chiave viene generata esclusivamente nell’applicazione PostHog.

## Quali chiavi sono interessate

PostHog distingue due tipi di chiavi che vengono spesso confusi.

| Chiave | Prefisso | Scopo | Interessata dal reset |
|---|---|---|---|
| Project API Key | `phc_` | Inviare eventi; è presente nello snippet di tracking ed è visibile nel browser | no |
| Personal API Key | `phx_` | Accesso in lettura e scrittura all’API a nome di un utente, limitato da scope | sì, se è stata utilizzata nel periodo in questione |

Il danno possibile con una Personal API Key esfiltrata dipende dai suoi scope. Una chiave con il solo scope `query:read` consente query sui dati dei progetti autorizzati, ma non modifiche a progetti, utenti o Feature Flags. Una chiave con accesso completo permette tutto ciò che l’utente stesso può fare.

## Misure

### 1. Inventariare le chiavi

Cercare tutti i punti in cui è memorizzata una Personal API Key: secrets dei Cloudflare Workers, GitHub Actions Secrets, variabili CI, file `.env`, script sui server, strumenti BI. Nel codice è possibile cercare il nome della variabile; il valore stesso dovrebbe trovarsi solo nell’archivio dei segreti.

```powershell
npx wrangler secret list
```

```powershell
gh secret list --repo <owner>/<repo>
```

Nel mio caso c’era esattamente un punto: un secret su un Worker.

### 2. Creare una nuova chiave con scope minimo

In PostHog, in Settings, Personal API keys, creare una nuova chiave. Limitarla agli scope di cui l’automazione ha effettivamente bisogno e ai progetti che legge. Per una semplice analisi tramite Query API è sufficiente `query:read`. PostHog mostra il valore una sola volta.

Eliminare poi tutte le vecchie chiavi che non si riesce più ad attribuire.

### 3. Sostituire il secret e testare

In un Cloudflare Worker, il secret viene sovrascritto senza richiedere un nuovo deployment del codice. Wrangler richiede il valore in modo interattivo, quindi non compare nella cronologia della shell.

```powershell
npx wrangler secret put POSTHOG_PERSONAL_API_KEY
```

Una query minima contro la Query API mostra se la nuova chiave funziona:

```powershell
$params = @{
  Method      = "Post"
  Uri         = "https://eu.posthog.com/api/projects/<Projekt-ID>/query/"
  Headers     = @{ Authorization = "Bearer $env:POSTHOG_PERSONAL_API_KEY" }
  ContentType = "application/json"
  Body        = '{"query":{"kind":"HogQLQuery","query":"select 1"}}'
}
Invoke-RestMethod @params
```

<details class="options-details">
<summary>Spiegazione delle opzioni</summary>

| Opzione | Effetto |
|---|---|
| `Method` | Metodo HTTP; la Query API richiede `POST` |
| `Uri` | Endpoint della Query API; `eu.posthog.com` per il cloud UE, `us.posthog.com` per il cloud USA, più l’ID numerico del progetto |
| `Headers` | La Personal API Key come bearer token; qui letta da una variabile d’ambiente affinché non compaia nello script |
| `ContentType` | L’API richiede JSON |
| `Body` | Una query HogQL senza accesso ai dati (`select 1`), che verifica soltanto autenticazione e scope |

</details>

Una chiave valida restituisce un risultato con il valore `1`. Una chiave reimpostata restituisce lo stato 401, una chiave senza lo scope appropriato 403.

### 4. Controllare Activity Log e fonti di dati

Controllare nell’Activity Log dell’organizzazione il periodo dal 16 novembre 2026 alla ricerca di modifiche che non si riesce ad attribuire: nuovi membri, nuove Personal API Keys, destinazioni o esportazioni modificate. Se nel Data Warehouse sono collegate fonti di dati esterne, cambiare le relative password e chiavi. Queste credenziali sono conservate presso PostHog e fanno parte dei dati elaborati nelle richieste.

## Rendere visibili le interruzioni silenziose

Il reset mi ha fatto notare una debolezza nella mia automazione. Il Worker invia un’e-mail soltanto quando l’analisi contiene qualcosa di rilevante da segnalare. Un errore nella query veniva scritto solo nel log. Con una chiave non valida, il Worker non avrebbe quindi più inviato e-mail, e ciò non sarebbe stato distinguibile da un giorno senza risultati.

La modifica è piccola: se l’esecuzione pianificata fallisce, il Worker invia una breve e-mail con il messaggio di errore. Con stato 401 o 403, l’oggetto indica che la chiave non è valida.

```ts
ctx.waitUntil(
  runDigest(env).catch(async (err) => {
    console.error("digest failed:", err);
    await reportFailure(env, err).catch((e) =>
      console.error("failure mail failed:", e),
    );
  }),
);
```

Questo vale per ogni automazione che normalmente non segnala nulla: un errore di autenticazione richiede una notifica separata. Un fornitore può revocare una chiave in qualsiasi momento, a causa di un incidente, di una fuga rilevata o di una data di scadenza.

## Valutazione ai sensi della protezione dei dati (Svizzera)

In questa configurazione, PostHog è un responsabile del trattamento su incarico. Ai sensi dell’art. 24 cpv. 3 della legge federale sulla protezione dei dati (LPD), il responsabile del trattamento su incarico comunica al titolare una violazione della sicurezza dei dati il più rapidamente possibile. Con la notifica, PostHog adempie a questo obbligo.

Il titolare, ossia il gestore del sito web o dell’applicazione, deve valutare autonomamente se sia necessaria una notifica all’IFPDT. L’art. 24 cpv. 1 LPD la richiede se la violazione comporta presumibilmente un rischio elevato per la personalità o i diritti fondamentali delle persone interessate. Sono determinanti i dati accessibili con la chiave e l’eventuale presenza di indizi di un accesso. Per dati di web analytics pseudonimizzati senza indizi di esfiltrazione, in genere non sussiste un rischio elevato. Documentare per iscritto la valutazione con data e motivazione. Per i titolari soggetti anche al GDPR si applica l’art. 33 GDPR, con un termine di 72 ore e una soglia di notifica più bassa.

## Fonti

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): elenco degli advisory pubblicati; l’incidente non vi è riportato al 9 dicembre 2026.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personal API Keys, scope e autenticazione.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): procedura con cui PostHog revoca le chiavi rilevate e informa il proprietario.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): lettura e scrittura fuori dai limiti nell’elaborazione di Compute Results, corrette in 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): scrittura nello stack per valori NUMERIC con precisione da 75 a 77, corretta in 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): flag per mettere in pausa tutte le sincronizzazioni di un tipo di fonte.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): migrazione della fonte MSSQL da pymssql e FreeTDS a python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): gestione più rigorosa delle connessioni MSSQL.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): reinserimento del secret in caso di modifica dell’URL o della porta di una fonte.

10.  [Cloudflare Docs: Secrets](https://developers.cloudflare.com/workers/configuration/secrets/): impostare ed elencare i secrets nei Workers.

11.  [Fedlex: legge sulla protezione dei dati (LPD), art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): notifica delle violazioni della sicurezza dei dati.
