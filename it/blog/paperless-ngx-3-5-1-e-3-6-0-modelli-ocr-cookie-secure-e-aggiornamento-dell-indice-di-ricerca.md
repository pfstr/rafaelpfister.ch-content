---
title: "Paperless-ngx 3.5.1 e 3.6.0: modelli OCR, cookie Secure e aggiornamento dell’indice di ricerca"
navTitle: "Paperless-ngx 3.6.0"
description: "Paperless-ngx 3.6.0 introduce i modelli OCR e l’opzione PAPERLESS_COOKIE_SECURE, ricostruisce l’indice di ricerca con tantivy 0.27 e corregge errori relativi a blocchi, upload e chiamate API. Aggiornate alla versione 3.6.0, verificate l’opzione dei cookie in caso di accesso esclusivamente HTTPS e pianificate il reindex necessario."
date: "2026-12-11"
kategorie: "Paperless-ngx"
timeToRead: "6 min di lettura"
themen:
  - paperless-ngx
produkte:
  - "paperless-ngx"
protokolle:
  - "releases"
slug: "paperless-ngx-3-5-1-e-3-6-0-modelli-ocr-cookie-secure-e-aggiornamento-dell-indice-di-ricerca"
translationId: article-5e7eaf764beff600
translationOf: paperless-ngx-3-6-0
url: https://rafaelpfister.ch/it/blog/paperless-ngx-3-5-1-e-3-6-0-modelli-ocr-cookie-secure-e-aggiornamento-dell-indice-di-ricerca
translationSourceHash: b699c993611ae85066c1e2627f38aa26c8a9f29863f4c31028e69eb04092d88e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-12T03:19:32.941Z
translationReview: automatic
---

# Paperless-ngx 3.5.1 e 3.6.0: modelli OCR, cookie Secure e aggiornamento dell’indice di ricerca

Paperless-ngx 3.5.1 è stato rilasciato il 18 novembre 2026, mentre la versione 3.6.0 l’11 dicembre 2026. La patch corregge errori nella chat AI, nelle attività senza audit log e nell’elaborazione in massa. La versione 3.6.0 aggiunge i modelli OCR, può contrassegnare come Secure i cookie di sessione, CSRF e lingua e include un reindex forzato dopo l’aggiornamento di tantivy. Inoltre, la versione corregge tra l’altro deadlock durante la modifica e l’elaborazione simultanea dei documenti. Gli aggiornamenti sono rivolti agli amministratori di Paperless-ngx 3.x. Lo stato precedente è descritto nell’articolo [Paperless-ngx 3.4.1, 3.4.2 e 3.5.0: ALLOWED_HOSTS più restrittivi, OIDC-2FA corretto, operazioni bulk asincrone](/blog/paperless-ngx-3-5-0).

## Panoramica delle versioni

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| 3.5.1 | 18.11.2026 | Release di correzione | Adeguamento dello streaming della chat, correzione per attività senza audit log, la selezione nell’elaborazione bulk in coda viene mantenuta |
| 3.6.0 | 11.12.2026 | Release di funzionalità | Modelli OCR, `PAPERLESS_COOKIE_SECURE`, tantivy 0.27 con reindex, correzioni per blocchi, upload, cache Redis e API |

## 3.5.1: chat ed elaborazione bulk

La versione 3.5.1 adatta la tempistica dello streaming della chat e corregge lo streaming delle risposte della chat AI con ASGI. Un’ulteriore correzione impedisce che le attività utilizzino `set_actor` quando l’audit log è disattivato. Dopo aver messo in coda un’operazione bulk, la selezione nell’elaborazione bulk viene mantenuta. Le note di rilascio non indicano avvisi di sicurezza né problemi noti.

## 3.6.0: modelli OCR per documenti omogenei

I modelli OCR leggono testo da aree definite di un documento e scrivono il risultato in un campo personalizzato, nel titolo, nel numero di serie dell’archivio o nella data di creazione. Ogni modello dispone di un meccanismo di corrispondenza che decide, in base al contenuto del documento, se applicarlo automaticamente. Per un utilizzo esclusivamente manuale è previsto `None` come corrispondenza.

Le aree si riferiscono alla pagina del documento di esempio. I modelli sono quindi particolarmente adatti a documenti con layout identico. Se corrispondono più modelli, il primo in ordine alfabetico compila un valore; i modelli successivi non lo sovrascrivono. L’OCR delle aree avviato manualmente o in massa sovrascrive i campi che compila. Se un’area non restituisce alcun valore, il campo rimane invariato. Per la gestione sono necessarie le autorizzazioni per i modelli OCR; per l’esecuzione, un utente necessita dell’autorizzazione a modificare i rispettivi documenti e a visualizzare il modello.

## 3.6.0: cookie Secure e configurazione del proxy

Con `PAPERLESS_COOKIE_SECURE=<bool>` è possibile attribuire congiuntamente l’attributo Secure ai cookie di sessione, CSRF e lingua. I browser inviano quindi questi cookie solo tramite HTTPS. Paperless-ngx raccomanda l’impostazione quando l’accesso avviene esclusivamente tramite HTTPS, ad esempio dietro un reverse proxy con terminazione TLS. Non attivate l’opzione finché Paperless-ngx deve rimanere accessibile anche tramite HTTP, poiché i browser non inviano lì i cookie contrassegnati in questo modo.

La documentazione di configurazione precisa inoltre `PAPERLESS_ALLAUTH_TRUSTED_PROXY_COUNT`: il valore indica il numero di hop proxy attendibili in ciascun header `X-Forwarded-For`, non il numero di indirizzi IP. Un header `X-Forwarded-For` può essere considerato solo se client non attendibili non possono raggiungere direttamente Paperless-ngx. Il valore influenza anche quale indirizzo Django REST Framework utilizza per il throttling dei token API.

Con `PAPERLESS_URL` impostato, Paperless-ngx ora accetta, oltre ai relativi nomi host, gli host loopback `localhost`, `127.0.0.1` e `[::1]`. È ancora possibile aggiungere altri host con `PAPERLESS_ALLOWED_HOSTS`. Il valore `*` consente qualsiasi host.

## 3.6.0: indice di ricerca, blocchi e altre correzioni

Paperless-ngx aggiorna tantivy alla versione 0.27 e ricostruisce l’indice di ricerca. Il nuovo stemmer produce radici diverse per singole parole. Per questo il progetto aumenta la versione dello schema, rendendo necessario un reindex al prossimo avvio. Dopo l’aggiornamento, verificate lo stato dell’indice ed eseguite, se necessario, il reindex documentato.

Una correzione evita deadlock tra i blocchi del database e il blocco globale del file system. Potevano verificarsi con un numero sufficiente di modifiche o acquisizioni simultanee di documenti in database con row lock. In questo stato, le successive operazioni di salvataggio rimanevano in attesa dietro il blocco del file system fino al riavvio. La modifica sposta i trasferimenti di file dopo la fine della transazione del database.

Altre correzioni rilevanti per il funzionamento sono:

- Gli upload vengono trasferiti in streaming nella directory scratch anziché essere letti interamente in memoria.
- Le voci della cache vengono firmate affinché i valori inseriti in Redis non vengano deserializzati.
- URL API non corrispondenti e ID documento non numerici restituiscono risposte JSON 404; l’attivazione TOTP senza segreto o codice restituisce HTTP 400.
- Il limite dell’autocompletamento viene limitato affinché un valore molto elevato non interrompa il processo.
- L’elenco delle password viene ora separato solo tramite interruzioni di riga. Questo risolve problemi nella rimozione di password PDF contenenti virgole.
- La correzione per il throttling dei token dietro proxy attendibili integra la configurazione proxy descritta sopra.

Le note di rilascio indicano inoltre dipendenze aggiornate con security advisory aperti. Non associano a tali aggiornamenti numeri CVE, valori CVSS o versioni interessate. Una valutazione della sicurezza di questi singoli aggiornamenti delle dipendenze rimane quindi aperta all’11 dicembre 2026.

## Problemi noti

- **2FA locale con OIDC nonostante AMR `mfa` (da 3.4.0 a 3.4.2):** L’errore documentato nell’articolo precedente è risolto dalla versione 3.5.0.
- **Problemi noti:** Le note di rilascio di 3.5.1 e 3.6.0 non indicano problemi noti (situazione all’11 dicembre 2026).
- **GHSA-c8f3-pqr2-rr24:** L’advisory riguarda le versioni dalla 3.0 alla 3.3.2 ed è risolto a partire dalla 3.3.2. Non dispone di una voce CVE e ha un valore CVSS di 4.3 (Moderato). La versione 3.6.0 non è interessata.

## Procedura consigliata

Aggiornate alla versione 3.6.0. Prima create un backup con Document Exporter; i token API non sono inclusi e devono essere ricreati dopo un’importazione. In un’installazione Docker, arrestate lo stack, scaricate l’immagine con `docker compose pull` e riavviatelo. `docker compose up` esegue le nuove migrazioni del database. Per un’installazione bare metal, la documentazione richiede, prima di estrarre una nuova versione, la rimozione dell’attuale source tree, a eccezione delle directory persistenti e della configurazione; successivamente aggiornate le dipendenze Python. Se necessario, eseguite il reindex con `python3 manage.py document_index reindex --if-needed` nella directory `src`. Prima del riavvio, verificate che `PAPERLESS_COOKIE_SECURE` sia adatto all’accesso HTTPS e che il numero di hop proxy attendibili sia impostato correttamente.

## Fonti

1.  [GitHub: Paperless-ngx Release v3.5.1](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.5.1): note di rilascio su streaming della chat, audit log ed elaborazione bulk.

2.  [GitHub: Paperless-ngx Release v3.6.0](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.6.0): funzionalità, correzioni di errori e aggiornamenti delle dipendenze.

3.  [GitHub API: Release v3.5.1](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases/tags/v3.5.1): data di pubblicazione e testo completo della release.

4.  [GitHub API: Release v3.6.0](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases/tags/v3.6.0): data di pubblicazione e testo della release.

5.  [Paperless-ngx: documentazione di configurazione 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/configuration.md): `PAPERLESS_COOKIE_SECURE`, host consentiti e hop proxy.

6.  [Paperless-ngx: documentazione d’uso 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/usage.md): funzionamento, corrispondenza e autorizzazioni dei modelli OCR.

7.  [GitHub: Pull Request #14989](https://github.com/paperless-ngx/paperless-ngx/pull/14989): tantivy 0.27, radici delle parole modificate e reindex forzato.

8.  [GitHub: Pull Request #14765](https://github.com/paperless-ngx/paperless-ngx/pull/14765): causa e correzione dei deadlock durante modifica ed elaborazione simultanee.

9.  [Paperless-ngx: documentazione di amministrazione 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/administration.md): backup, aggiornamento Docker, aggiornamento bare metal e reindex.

10.  [GitHub Security Advisory GHSA-c8f3-pqr2-rr24](https://github.com/paperless-ngx/paperless-ngx/security/advisories/GHSA-c8f3-pqr2-rr24): versioni interessate e corrette, nonché valore CVSS.
