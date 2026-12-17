---
title: "Proofpoint Essentials dicembre 2026: limite per Archive Import e cinque correzioni"
navTitle: "Proofpoint Essentials 14.12.2026"
description: "La release di Proofpoint Essentials del 14 dicembre 2026 limita i singoli file EML in Archive Import a 375 MB e corregge cinque errori, tra cui quelli relativi a Release & Approve e alla data di scadenza dell’Azure Client Secret. Non è richiesta alcuna azione per la release stessa; l’autorizzazione Graph Mail-Advanced.ReadWrite.All della release di novembre deve comunque essere aggiunta prima della fine dell’anno."
date: "2026-12-14"
kategorie: "Proofpoint"
timeToRead: "3 min di lettura"
themen:
  - proofpoint
  - microsoft-365-exchange
produkte:
  - "proofpoint-essentials"
  - "proofpoint-releases"
  - "exchange-online"
  - "entra"
protokolle:
  - "releases"
  - "apis"
slug: "proofpoint-essentials-dicembre-2026-limite-per-archive-import-e-cinque-correzioni"
translationId: article-4ca94bfdde66871d
translationOf: proofpoint-essentials-dezember-2026
url: https://rafaelpfister.ch/it/blog/proofpoint-essentials-dicembre-2026-limite-per-archive-import-e-cinque-correzioni
translationSourceHash: 131f5ca6acce0b589447f742fe8c1e59fe21038eb0f3a889142e8217b52af995
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T13:26:29.886Z
translationReview: automatic
---

# Proofpoint Essentials dicembre 2026: limite per Archive Import e cinque correzioni

Il 14 dicembre 2026, Proofpoint ha pubblicato le note di rilascio per Proofpoint Essentials, il servizio cloud per la sicurezza e-mail nelle piccole e medie imprese. Secondo Proofpoint, la release sarà disponibile per tutti i clienti entro il 18 dicembre 2026 e non richiede alcuna azione. Introduce un limite di dimensione di 375 MB per file EML in Archive Import e corregge cinque errori, tra cui uno per cui le azioni di massa con Release & Approve potevano aggiungere erroneamente alla Safe Senders List indirizzi del proprio dominio. Le note di rilascio non citano correzioni di sicurezza con CVE. La release è destinata ad amministratori e partner che gestiscono Proofpoint Essentials; non riguarda gli operatori di Proofpoint Protection Server (PPS, on-premises). Resta aperta la modifica della release del 12 novembre 2026, descritta nell’articolo su [Proofpoint Essentials novembre 2026](/blog/proofpoint-essentials-november-2026): One-Click Message Pull e Automatic Remediation richiederanno dal 1° gennaio 2027 l’autorizzazione Microsoft Graph `Mail-Advanced.ReadWrite.All`.

## Panoramica delle versioni

| Versione | Data | Tipo | Punti principali |
|---|---|---|---|
| Release del 14 dicembre 2026 | 14.12.2026 (distribuzione entro il 18.12.2026) | Miglioramenti e correzioni | File EML in Archive Import fino a 375 MB, cinque correzioni (Safe Senders List, importazione CSV, dettagli dei log, banner di errore, data di scadenza di Azure Client Secret) |

## Archive Import: massimo 375 MB per file EML

Secondo le note di rilascio, Archive Import prevede ora un limite per i singoli file EML: ciascun file può avere una dimensione massima di 375 MB. Le note di rilascio non indicano come Proofpoint Essentials gestisca file più grandi (al 14 dicembre 2026). Se pianificate un’importazione di dati storici, verificate prima se singoli file EML superano i 375 MB e gestiteli separatamente.

## Correzioni

Secondo Proofpoint, la release corregge i seguenti errori:

- **Release & Approve come azione di massa:** gli indirizzi del proprio dominio potevano essere aggiunti erroneamente alla Safe Senders List. Dopo la distribuzione della release, verificate se la Safe Senders List della vostra organizzazione contiene voci con indirizzi del proprio dominio create tramite questa azione di massa e, se necessario, rimuovetele. Le note di rilascio non indicano un passaggio specifico e non menzionano le voci esistenti.
- **Importazione CSV:** l’indirizzo principale di un utente veniva ripetuto nelle colonne degli alias.
- **Dettagli dei log:** per i messaggi con allegato, nei dettagli dei log compariva “Attachment: none”.
- **Integrazioni:** in caso di integrazione riuscita, compariva un banner di errore.
- **Azure Client Secret:** la data di scadenza dell’Azure Client Secret nella tabella dei clienti e nelle impostazioni di Azure ora corrisponde al segreto effettivamente utilizzato da Proofpoint Essentials. Utilizzate la data di scadenza visualizzata dopo la distribuzione per pianificare il rinnovo del segreto nell’app Entra.

## Problemi noti

Le note di rilascio del 14 dicembre 2026 non indicano problemi noti. Rimane aperto un punto dell’articolo precedente:

- **Autorizzazione Graph `Mail-Advanced.ReadWrite.All` (aperta):** secondo la release del 12 novembre 2026, One-Click Message Pull e Automatic Remediation richiederanno questa Application Permission dopo il 1° gennaio 2027. Secondo Microsoft 365 Developer Blog, Microsoft applicherà dal 31 dicembre 2026 la limitazione alla modifica di proprietà sensibili dei messaggi inviati o ricevuti tramite l’API Graph; la pagina non menziona alcun rinvio (al 14 dicembre 2026). La release di dicembre non modifica questa situazione. I passaggi per Microsoft Integration App e per le applicazioni Entra create manualmente sono disponibili nell’articolo su [Proofpoint Essentials novembre 2026](/blog/proofpoint-essentials-november-2026).

## Procedura consigliata

Per la release del 14 dicembre 2026 non è richiesta alcuna azione; Proofpoint la distribuirà a tutti i clienti entro il 18 dicembre 2026. Se non l’avete ancora fatto, aggiungete l’autorizzazione `Mail-Advanced.ReadWrite.All` nell’app Entra per Proofpoint Essentials entro il 31 dicembre 2026 e fate concedere il consenso dell’amministratore. Dopo la distribuzione, verificate la data di scadenza ora visualizzata correttamente dell’Azure Client Secret e la Safe Senders List per eventuali voci con indirizzi del proprio dominio. Prima di un Archive Import, verificate se singoli file EML superano il limite di 375 MB.

## Fonti

1.  [Proofpoint Essentials: Release Notes](https://help.proofpoint.com/Essentials/Additional_Resources/Release_Notes): voci del 14 dicembre 2026 (distribuzione entro il 18 dicembre 2026, limite in Archive Import, cinque correzioni) e del 12 novembre 2026 (autorizzazione `Mail-Advanced.ReadWrite.All` dal 1° gennaio 2027).

2.  [Microsoft 365 Developer Blog: Graph API updates to sensitive email properties](https://devblogs.microsoft.com/microsoft365dev/graph-api-updates-to-sensitive-email-properties/): applicazione dal 31 dicembre 2026, autorizzazioni Mail-Advanced con consenso dell’amministratore, nessun rinvio indicato.
