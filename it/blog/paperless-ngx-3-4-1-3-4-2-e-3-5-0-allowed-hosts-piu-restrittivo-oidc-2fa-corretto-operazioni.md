---
title: "Paperless-ngx 3.4.1, 3.4.2 e 3.5.0: ALLOWED_HOSTS più restrittivo, 2FA OIDC corretta, operazioni bulk asincrone"
navTitle: "Paperless-ngx 3.5.0"
description: "Paperless-ngx 3.5.0 consente, quando PAPERLESS_URL è impostata, solo il relativo nome host e localhost, corregge il valore predefinito AMR inefficace della serie 3.4.x ed esegue le operazioni bulk in modo asincrono. Prima dell'aggiornamento, verificate tramite quali nomi host si raggiunge Paperless-ngx e aggiungeteli in PAPERLESS_ALLOWED_HOSTS."
date: "2026-11-17"
kategorie: "Paperless-ngx"
timeToRead: "7 min di lettura"
themen:
  - paperless-ngx
produkte:
  - "paperless-ngx"
protokolle:
  - "releases"
slug: "paperless-ngx-3-4-1-3-4-2-e-3-5-0-allowed-hosts-piu-restrittivo-oidc-2fa-corretto-operazioni"
translationId: article-4c816dd3cd08ff6e
translationOf: paperless-ngx-3-5-0
translationSourceHash: bb58253ab6df1b42e611b1dcfa085c9d3ba91539104850a0d491951ab9110f38
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:26:50.956Z
translationReview: automatic
url: https://rafaelpfister.ch/it/blog/paperless-ngx-3-4-1-3-4-2-e-3-5-0-allowed-hosts-piu-restrittivo-oidc-2fa-corretto-operazioni
---

# Paperless-ngx 3.4.1, 3.4.2 e 3.5.0: ALLOWED_HOSTS più restrittivo, 2FA OIDC corretta, operazioni bulk asincrone

Dalla 3.4.0, il progetto Paperless-ngx ha pubblicato tre versioni: le release correttive 3.4.1 il 31 ottobre 2026 e 3.4.2 il 3 novembre 2026, nonché la release con nuove funzionalità 3.5.0 il 17 novembre 2026. Le due versioni patch correggono soprattutto errori di visualizzazione dell'interfaccia web rinnovata e aggiornano Django e altre dipendenze. La 3.5.0 modifica il valore predefinito dei nomi host consentiti, risolve un errore per cui l'impostazione `PAPERLESS_SOCIAL_ACCOUNT_MFA_TRUSTED_AMR` introdotta nella 3.4.0 rimaneva inefficace, esegue tutte le operazioni bulk in modo asincrono, elimina automaticamente le sessioni scadute e introduce workflow attivabili manualmente. Nessuna delle tre release menziona un avviso di sicurezza con CVE o GHSA. Lo stato precedente è descritto nell'articolo [Paperless-ngx 3.4.0: accesso OIDC senza doppia 2FA, miniature senza ImageMagick](/blog/paperless-ngx-3-4-0). Gli aggiornamenti sono rivolti a tutti gli operatori di Paperless-ngx 3.x; sono particolarmente interessate le installazioni raggiunte tramite nomi host interni e quelle con accesso OIDC.

## Le versioni in sintesi

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| 3.4.1 | 31.10.2026 | Release correttiva | Correzioni allo schema API e all'interfaccia web, minore utilizzo di memoria in inattività |
| 3.4.2 | 03.11.2026 | Release correttiva | Task di modifica bulk nei worker Celery, installazione della lingua Tesseract prima della creazione dell'indice, filelock 4.2.6, aggiornamenti di Django e delle dipendenze frontend |
| 3.5.0 | 17.11.2026 | Release con nuove funzionalità | ALLOWED_HOSTS senza wildcard quando PAPERLESS_URL è impostata, valore predefinito AMR corretto, operazioni bulk asincrone, pulizia automatica delle sessioni, trigger manuale dei workflow, gerarchia dei tag senza django-treenode |

## 3.4.1 e 3.4.2: correzioni dopo la release con nuove funzionalità

La 3.4.1 corregge il posizionamento di una correzione dello schema per i campi `id` (PR #14604), rimuove i controlli di autorizzazione duplicati nel pulsante di apertura delle schede documento (PR #14601), nasconde in gran parte i nuovi controlli PDF (PR #14595), sposta il pulsante di anteprima nell'elenco dei documenti (PR #14594) e corregge la visualizzazione del checksum in modalità chiara nonché la posizione del menu a discesa dei campi personalizzati sui dispositivi mobili (PR #14590). Inoltre, Paperless-ngx carica più moduli solo quando necessario, riducendo l'utilizzo di memoria in inattività (PR #14599).

La 3.4.2 contiene undici correzioni di errori. Rilevanti per il funzionamento sono:

- Le attività di importazione da `bulk_edit` vengono eseguite in modo sicuro nei worker Celery (PR #14653).
- La creazione dell'indice di ricerca e dell'indice LLM attende che siano installati i pacchetti linguistici di Tesseract (PR #14670).
- filelock passa alla versione 4.2.6; le note di rilascio motivano l'aggiornamento con correzioni relative alle ACL (PR #14656).
- La cronologia del documento mostra i nomi dei tag anziché gli ID (PR #14625), i pulsanti di zoom non causano più l'invio di moduli (PR #14624) e il nome di una vista salvata viene mantenuto durante il salvataggio e la chiusura (PR #14667).

Per quanto riguarda le dipendenze, la 3.4.2 aggiorna Django, django-guardian, django-filter e drf-spectacular-sidecar (PR #14661), turbohtml alla 1.15.3 (PR #14662) e pdfjs-dist alla 6.4.299 (PR #14644). Il progetto sostituisce la libreria non più mantenuta ngx-bootstrap-icons con una soluzione propria (PR #14665). Nei file Compose di esempio, Gotenberg passa alla 8.38 (PR #14634) e nginx alla 1.31.7 (PR #14633). Le note di rilascio della 3.4.1 e della 3.4.2 non classificano nessuna di queste voci come aggiornamento di sicurezza.

## 3.5.0: ALLOWED_HOSTS senza wildcard

Le note di rilascio della 3.5.0 iniziano con l'avviso che alcuni utenti devono adattare la propria impostazione `PAPERLESS_ALLOWED_HOSTS` (PR #14735). Fino alla 3.4.2, il progetto documentava per `PAPERLESS_ALLOWED_HOSTS` il valore predefinito `*`, ovvero tutti gli host. Dalla 3.5.0, secondo la documentazione di configurazione:

- Se non sono impostati né `PAPERLESS_URL` né `PAPERLESS_ALLOWED_HOSTS`, Paperless-ngx continua ad accettare qualsiasi host.
- Se è impostato solo `PAPERLESS_URL`, Paperless-ngx accetta solo il nome host di questo URL e `localhost`.
- `PAPERLESS_ALLOWED_HOSTS` aggiunge altri host a `localhost` e al nome host di `PAPERLESS_URL`. `localhost` rimane sempre consentito perché il controllo di integrità di Docker ne ha bisogno.
- `PAPERLESS_ALLOWED_HOSTS=*` consente qualsiasi host, anche se `PAPERLESS_URL` è impostata.

Sono interessate le installazioni con `PAPERLESS_URL` impostata, raggiunte anche tramite altri nomi, ad esempio un nome host interno, un indirizzo IP o il nome del servizio in una rete di container, attraverso cui altri servizi chiamano l'API. Dopo l'aggiornamento, Django rifiuta tali richieste. Prima dell'aggiornamento, inserite tutti i nomi aggiuntivi in `PAPERLESS_ALLOWED_HOSTS`, per esempio:

```shell
PAPERLESS_URL=https://paperless.example.com
PAPERLESS_ALLOWED_HOSTS=paperless.intern.example.com
```

Dovreste impostare il valore wildcard `*` solo se Paperless-ngx è raggiungibile esclusivamente in una rete isolata; per le installazioni su Internet aperto, la documentazione consiglia espressamente di definire gli host consentiti.

## 3.5.0: accesso OIDC e sessioni

Con la 3.4.0 è stata introdotta l'impostazione `PAPERLESS_SOCIAL_ACCOUNT_MFA_TRUSTED_AMR`, con cui Paperless-ngx salta la richiesta del secondo fattore locale quando il provider OIDC segnala un secondo fattore attendibile nel claim `amr`. Secondo l'Issue #14692, nella serie 3.4.x l'elenco dei valori attendibili rimaneva sempre vuoto: il codice passava `mfa` come separatore anziché come valore predefinito. Senza variabile impostata e anche con `PAPERLESS_SOCIAL_ACCOUNT_MFA_TRUSTED_AMR=mfa`, Paperless-ngx continuava quindi a richiedere il secondo fattore locale. La PR #14693 risolve il problema nella 3.5.0. Il valore predefinito documentato è `mfa`; gli accessi con password continuano a richiedere il codice di Paperless-ngx.

Di conseguenza, il cambiamento di comportamento descritto nell'articolo sulla 3.4.0 avviene effettivamente solo con la 3.5.0: gli utenti con 2FA configurata localmente, il cui Identity Provider fornisce `mfa` nel claim `amr`, dopo l'aggiornamento non vedono più una seconda richiesta. Prima dell'aggiornamento, verificate quali valori AMR invia il vostro provider. La documentazione richiede di inserire solo valori che indichino che durante l'accesso è stato effettivamente utilizzato un secondo fattore. Contemporaneamente, django-allauth passa alla 65.21.1 (PR #14672).

Finora Paperless-ngx non eliminava mai le sessioni scadute dal database. La modifica è stata causata dall'Issue #14721: con `PAPERLESS_AUTO_LOGIN_USERNAME` veniva creata ogni 30 secondi una nuova sessione, mai eliminata. Dalla 3.5.0, un'attività pianificata rimuove le sessioni scadute (PR #14722). L'orario è controllato da `PAPERLESS_SESSION_CLEANUP_TASK_CRON`, il valore predefinito è `0 3 * * *`, ovvero ogni giorno alle 03:00.

## 3.5.0: operazioni bulk, workflow e tag

- **Operazioni bulk asincrone:** tutte le operazioni bulk sui documenti e la modifica bulk dei metadati passano attraverso la coda delle attività (PR #14773, #14711) e compaiono nell'elenco delle attività. Secondo la documentazione API, le operazioni bulk accodate rispondono con `{"result":"OK","task_id":"…"}`; potete interrogare l'esito tramite `/api/tasks/?task_id=<uuid>`. Quando l'attività bulk è completata, le attività successive, come la rielaborazione dei file, sono solo pianificate e non ancora completate. Gli script che elaborano il risultato direttamente dopo la chiamata dovrebbero essere adattati di conseguenza.
- **Trigger manuale dei workflow:** i workflow possono essere applicati manualmente a documenti selezionati tramite il nuovo tipo di trigger, nella modifica bulk e nei dettagli del documento (PR #14704).
- **Gerarchia dei tag:** Paperless-ngx salva ora la gerarchia dei tag come lista di adiacenza e rinuncia a django-treenode (PR #14612). L'aggiornamento include una migrazione del database. L'autore misura in un prototipo con 6000 tag su SQLite tempi notevolmente più brevi, circa 1,3 anziché 4409 millisecondi per la creazione di un tag; i valori non sono stati verificati indipendentemente. Quando elimina un tag, Paperless-ngx controlla inoltre le autorizzazioni sui tag subordinati (PR #14687).
- **Altre novità:** le note sui documenti vengono visualizzate come Markdown (PR #14626). Un modello di embedding Hugging Face memorizzato localmente viene caricato senza connessione all'hub (PR #14728) e la chat IA filtra anche su più di 32 700 documenti (PR #14754).

## 3.5.0: ulteriori correzioni di errori

- **Argomenti OCR:** l'API rifiuta gli argomenti che Paperless-ngx passa autonomamente a OCRmyPDF (`input_file_or_options`, `output_file` e `sidecar`); in `PAPERLESS_OCR_USER_ARGS` vengono ignorati (PR #14734). Verificate se la vostra configurazione contiene questi argomenti.
- **Workflow:** il filtro dei nomi file dei workflow pianificati usa un'espressione regolare compatibile con PostgreSQL (PR #14783).
- **Posta:** le e-mail salvate vengono scritte con terminatori di riga CRLF (PR #14745) e la conversione PDF/A degli archivi di posta viene eseguita una sola volta (PR #14698).
- **Miniature:** per le immagini senza versione archiviata, Paperless-ngx genera nuovamente miniature (PR #14741).
- **Autorizzazioni e account:** le autorizzazioni della vista di configurazione sono uniformate (PR #14709), durante la registrazione del primo utente Paperless-ngx blocca le righe del database interessate (PR #14688) e le password sono visualizzate con una maschera costante (PR #14784). L'autore della PR #14709 non classifica espressamente la modifica come vulnerabilità.

## Dipendenze e sicurezza

Non esiste alcun Security Advisory del progetto per la 3.4.1, la 3.4.2 o la 3.5.0 (situazione al 17 novembre 2026). Il più recente advisory, GHSA-c8f3-pqr2-rr24 del 16 ottobre 2026, riguarda workflow di classificazione IA su documenti senza proprietario ed è risolto dalla 3.3.2; i dettagli sono nell'articolo sulla 3.4.0. Anche i sistemi su una versione 3.x precedente chiudono questa lacuna con l'aggiornamento alla 3.5.0.

## Problemi noti

- **2FA locale con OIDC nonostante AMR `mfa` (dalla 3.4.0 alla 3.4.2):** risolto nella 3.5.0 (Issue #14692, PR #14693).
- **Problemi noti della 3.5.0:** le note di rilascio non ne menzionano alcuno (situazione al 17 novembre 2026). L'avviso relativo a `PAPERLESS_ALLOWED_HOSTS` è un cambiamento di comportamento intenzionale.

## Procedura consigliata

La versione di destinazione è la 3.5.0. Prima dell'aggiornamento, stabilite tramite quali nomi host si raggiunge Paperless-ngx e aggiungeteli in `PAPERLESS_ALLOWED_HOSTS`; controllate inoltre i valori in `PAPERLESS_SOCIAL_ACCOUNT_MFA_TRUSTED_AMR`. Interrompete le elaborazioni in corso, come l'acquisizione dei documenti, e create un backup, come richiesto dalla documentazione di amministrazione. Nelle installazioni Docker con immagine da Docker Hub, fermate lo stack con `docker compose down`, scaricate la nuova immagine con `docker compose pull` e avviate con `docker compose up`; le migrazioni del database, inclusa la nuova migrazione della gerarchia dei tag, vengono quindi eseguite automaticamente. Nelle installazioni bare metal, aggiornate i pacchetti Python con `pip install -r requirements.txt` ed eseguite le migrazioni nella directory `src` con `python3 manage.py migrate`; successivamente `python3 manage.py document_index reindex --if-needed` e `python3 manage.py document_llmindex migrate` aggiornano, se necessario, l'indice di ricerca e l'indice LLM. Per un aggiornamento diretto dalla 3.3.x valgono inoltre le indicazioni dell'articolo sulla 3.4.0, in particolare riguardo a `pdftoppm`. Un'installazione Docker con archiviazione dei documenti esternalizzata è descritta nell'articolo [Gestire Paperless-ngx con poco spazio di archiviazione](/blog/paperless-dokumente-clouddienst-auslagern).

## Fonti

1.  [GitHub: Paperless-ngx Release v3.5.0](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.5.0): note di rilascio con indicazioni su `PAPERLESS_ALLOWED_HOSTS`, nuove funzionalità e correzioni di errori.

2.  [GitHub: Paperless-ngx Release v3.4.2](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.4.2): correzioni di errori e dipendenze aggiornate.

3.  [GitHub: Paperless-ngx Release v3.4.1](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.4.1): correzioni di errori e minore utilizzo di memoria in inattività.

4.  [API GitHub: Paperless-ngx Releases](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases): date di pubblicazione della 3.4.1, della 3.4.2 e della 3.5.0.

5.  [Paperless-ngx: documentazione di configurazione 3.5.0](https://github.com/paperless-ngx/paperless-ngx/blob/v3.5.0/docs/configuration.md): nuovo comportamento di `PAPERLESS_ALLOWED_HOSTS`, valore predefinito di `PAPERLESS_SOCIAL_ACCOUNT_MFA_TRUSTED_AMR`, `PAPERLESS_SESSION_CLEANUP_TASK_CRON` e argomenti OCR ignorati.

6.  [Paperless-ngx: documentazione di configurazione 3.4.2](https://github.com/paperless-ngx/paperless-ngx/blob/v3.4.2/docs/configuration.md): precedente valore predefinito `*` per `PAPERLESS_ALLOWED_HOSTS`.

7.  [GitHub: Issue #14692, MFA trusted AMR sempre vuoto](https://github.com/paperless-ngx/paperless-ngx/issues/14692): causa e sintomi del valore predefinito AMR inefficace nella serie 3.4.x.

8.  [GitHub: PR #14722, pulizia automatica delle sessioni](https://github.com/paperless-ngx/paperless-ngx/pull/14722): contesto sulle sessioni mai eliminate con accesso automatico.

9.  [GitHub: PR #14612, gerarchia dei tag come lista di adiacenza](https://github.com/paperless-ngx/paperless-ngx/pull/14612): sostituzione di django-treenode, migrazione e valori misurati dall'autore.

10.  [Paperless-ngx: documentazione API 3.5.0](https://github.com/paperless-ngx/paperless-ngx/blob/v3.5.0/docs/api.md): operazioni bulk asincrone e interrogazione tramite `task_id`.

11.  [Paperless-ngx: documentazione di amministrazione 3.5.0](https://github.com/paperless-ngx/paperless-ngx/blob/v3.5.0/docs/administration.md): procedura di aggiornamento per Docker e bare metal.

12.  [GitHub: Paperless-ngx Security Advisories](https://github.com/paperless-ngx/paperless-ngx/security/advisories): panoramica degli advisory, nessuno relativo dalla 3.4.1 alla 3.5.0.
