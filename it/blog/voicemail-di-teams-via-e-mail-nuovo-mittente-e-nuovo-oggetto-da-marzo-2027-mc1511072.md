---
title: "Voicemail di Teams via e-mail: nuovo mittente e nuovo oggetto da marzo 2027 (MC1511072)"
navTitle: "Mittente voicemail"
description: "Microsoft modifica la consegna via e-mail delle voicemail di Teams: in futuro il mittente sarà «Microsoft Teams» dal dominio del tenant, mentre i dati del chiamante passeranno nell’oggetto. L’articolo mostra chi è coinvolto, come verificare regole di trasporto, elenchi di autorizzazione e automazioni e cosa adeguare prima di marzo 2027."
date: "2026-11-02"
kategorie: "Microsoft Teams"
timeToRead: "4 min di lettura"
themen:
  - microsoft-teams
  - microsoft-365-exchange
produkte:
  - "teams"
  - "exchange-online"
protokolle:
  - "smtp"
  - "mail-auth"
  - "powershell"
hauptthema: "microsoft-teams"
slug: "voicemail-di-teams-via-e-mail-nuovo-mittente-e-nuovo-oggetto-da-marzo-2027-mc1511072"
translationId: "article-b75c975f086dd0d5"
translationOf: teams-voicemail-mail-absender
translationSourceHash: ddbc06c9b49d9b2e00de62634a00742ce270f37f680a7519d25e575abbb6f8e4
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T03:22:38.360Z
translationReview: automatic
aktualisiert: 2026-12-13
url: https://rafaelpfister.ch/it/blog/voicemail-di-teams-via-e-mail-nuovo-mittente-e-nuovo-oggetto-da-marzo-2027-mc1511072
---

Con il messaggio del Centro messaggi MC1511072 del 16 ottobre 2026, Microsoft annuncia una nuova modalità di consegna delle e-mail di voicemail di Teams. Secondo il piano attuale, la distribuzione inizierà all’inizio di marzo 2027 e dovrebbe concludersi entro la fine di giugno 2027; Microsoft si riserva la facoltà di modificare le date e intende comunicare le scadenze vincolanti e le eventuali azioni richieste ai clienti in un ulteriore messaggio. Lo scopo è supportare domini mittente propri (Bring Your Own Domain), affinché le e-mail di voicemail siano soggette ai criteri SPF, DKIM e DMARC dell’organizzazione.

## Cosa cambia

Il campo «Da» non conterrà più né il nome né il numero di telefono o l’indirizzo e-mail del chiamante. Queste informazioni saranno riportate nell’oggetto e continueranno a essere presenti nel corpo del messaggio. In Teams, la visualizzazione rimarrà invariata.

| Caratteristica | Oggi | Dopo la distribuzione |
|---|---|---|
| Mittente (voicemail personale) | Nome o numero del chiamante | `"Microsoft Teams" no-reply@<Standard-Tenant-Domain>` oppure dominio proprio, se configurato |
| Dominio del mittente | `skype.voicemail.microsoft.com` per chiamate PSTN, dominio del tenant per chiamate Teams-to-Teams | Dominio predefinito del tenant oppure dominio proprio |
| Oggetto (voicemail personale) | `Voice mail (22 seconds)` | `Identified: John Smith (+19371817273) - Voicemail (00:22)` oppure `Unidentified: +19371817273 - Voicemail (00:22)` |
| Coda di chiamata (voicemail condivisa) | `Shared Voicemail (<CQ-Name>)` | Teams-to-Teams: `John Smith - Shared voicemail in <CQ-Name> (00:05)`; PSTN: con contatto Entra `John Smith (+37251223123) - Shared voicemail in <CQ-Name> (00:05)`, senza contatto `+37251223123 - Shared voicemail in <CQ-Name> (00:05)` |
| Centralino automatico (voicemail condivisa) | `Shared Voicemail (<AA-Name>)` | Teams-to-Teams: `John Smith - Shared voicemail in <AA-Name> (00:11)`; PSTN: con contatto Entra `John Smith (+3725122312) - Shared voicemail in <AA-Name> (00:11)`, senza contatto `+3725122312 - Shared voicemail in <AA-Name> (00:11)` |

Per gli utenti ciò comporta due conseguenze visibili: nella posta in arrivo tutte le voicemail appariranno con lo stesso mittente, «Microsoft Teams», e poiché l’indirizzo è un indirizzo no-reply, la funzione «Rispondi» non raggiungerà più il chiamante.

## Chi è interessato

Sono interessate tutte le organizzazioni che utilizzano Teams Calling con voicemail, ovvero Teams Phone con Calling Plan, Operator Connect o Direct Routing, nonché code di chiamata e centralini automatici con voicemail condivisa. Il messaggio non indica limitazioni di licenza o cloud; la distribuzione è annunciata a livello mondiale.

È necessario intervenire laddove qualcosa dipenda dall’attuale mittente o oggetto:

- Regole di trasporto di Exchange che verificano `skype.voicemail.microsoft.com`, il chiamante come mittente oppure l’oggetto `Voice mail` o `Shared Voicemail`
- Voci negli elenchi di autorizzazione: Tenant Allow/Block List, autorizzazioni spoofing, `AllowedSenderDomains` nei criteri anti-spam
- Regole della posta in arrivo degli utenti e delle cassette postali di gruppo delle code di chiamata che classificano o inoltrano le voicemail in base al mittente o all’oggetto
- Flussi Power Automate, sistemi di ticketing e integrazioni CRM che ricavano il numero di telefono del chiamante dal mittente
- Gateway a monte o a valle, ad esempio con flusso di posta centralizzato in ambiente ibrido, che contengono regole o eccezioni per il dominio della voicemail

## Come verificare se siete interessati

Le query seguenti vengono eseguite in una sessione PowerShell di Exchange Online (`Connect-ExchangeOnline`).

### Cercare le regole di trasporto

```powershell
$muster = 'skype\.voicemail|voice ?mail|shared voicemail'
Get-TransportRule |
  Where-Object { ($_ | Format-List * | Out-String) -match $muster } |
  Select-Object Name, State, Priority
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `$muster` | Espressione regolare per l’attuale dominio del mittente e gli attuali testi dell’oggetto |
| `Format-List *` | Restituisce tutte le proprietà della regola, affinché vengano analizzate anche condizioni ed eccezioni |
| `Out-String` | Converte l’output in testo, al quale viene applicato `-match` |
| `Select-Object Name, State, Priority` | Mostra solo nome, stato e ordine delle regole trovate |

</details>

Verificate ogni regola trovata per condizioni quali `FromAddressContainsWords`, `SenderDomainIs` o `SubjectContainsWords`.

### Elenchi di autorizzazione e criteri anti-spam

```powershell
Get-TenantAllowBlockListItems -ListType Sender |
  Where-Object Value -match 'voicemail'
Get-TenantAllowBlockListSpoofItems |
  Where-Object SpoofedUser -match 'voicemail'
Get-HostedContentFilterPolicy |
  Select-Object Name, AllowedSenderDomains, AllowedSenders
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `-ListType Sender` | Legge le voci dei mittenti della Tenant Allow/Block List |
| `Where-Object Value -match 'voicemail'` | Filtra le voci il cui valore contiene il dominio della voicemail |
| `Get-TenantAllowBlockListSpoofItems` | Elenca le autorizzazioni e i blocchi di spoofing |
| `AllowedSenderDomains, AllowedSenders` | Autorizzazioni direttamente nei criteri anti-spam |

</details>

### Determinare il volume effettivo di e-mail

Il tracciamento dei messaggi mostra se e dove le voicemail vengono attualmente recapitate:

```powershell
Get-MessageTraceV2 -StartDate (Get-Date).AddDays(-10) -EndDate (Get-Date) -ResultSize 5000 |
  Where-Object { $_.SenderAddress -like '*@skype.voicemail.microsoft.com' -or $_.Subject -match 'voice ?mail' } |
  Group-Object RecipientAddress | Sort-Object Count -Descending |
  Select-Object Count, Name
```

<details class="options-details">
<summary>Opzioni spiegate</summary>

| Opzione | Effetto |
|---|---|
| `-StartDate` / `-EndDate` | Periodo di ricerca; Exchange Online fornisce al massimo gli ultimi 90 giorni e non oltre 10 giorni per query |
| `-ResultSize 5000` | Numero massimo di risultati per query |
| `Where-Object …` | Mantiene le e-mail dal dominio PSTN della voicemail o con oggetto voicemail |
| `Group-Object RecipientAddress` | Conta le voicemail per destinatario |

</details>

L’elenco dei destinatari mostra quali cassette postali e cassette postali di gruppo ricevono voicemail. Qui conviene verificare le regole della posta in arrivo (`Get-InboxRule -Mailbox <Adresse>`) e i flussi connessi.

## Cosa fare

1.  Modificare le regole affinché usino l’oggetto anziché il mittente: impostare le nuove condizioni sui futuri modelli di oggetto `- Voicemail (` e `- Shared voicemail in `. Finché la distribuzione non avrà raggiunto il proprio tenant, mantenere in parallelo la condizione vecchia e quella nuova.

2.  Rimuovere dopo la distribuzione le autorizzazioni per `skype.voicemail.microsoft.com`. Le e-mail dal dominio del proprio tenant non necessitano di eccezioni; autorizzare il proprio dominio sarebbe un rischio per la sicurezza, poiché agevolerebbe lo spoofing.

3.  Adeguare le automazioni che leggono il numero del chiamante dal mittente. In futuro il numero sarà nell’oggetto tra parentesi oppure, per i chiamanti sconosciuti, direttamente dopo `Unidentified:`.

4.  Preparare un dominio mittente proprio: Microsoft annuncerà nel messaggio successivo la guida alla configurazione per l’invio da un dominio proprio. Se il DMARC di tale dominio è impostato su `p=reject`, SPF e DKIM devono coprire l’invio da Exchange Online, altrimenti le voicemail finiranno in quarantena.

5.  Informare utenti e service desk: mittente «Microsoft Teams», dati del chiamante nell’oggetto, non sarà più possibile rispondere al chiamante via e-mail.

## Cronologia delle modifiche

- **13 dicembre 2026:** Corretto: i nuovi modelli di oggetto per la voicemail condivisa variano in base alla chiamata Teams-to-Teams o PSTN e al fatto che venga trovato o meno un contatto Entra.

## Fonti

1.  [MC1511072: Microsoft Teams: Upcoming change to voicemail message delivery by email](https://mc.merill.net/message/MC1511072): testo archiviato del messaggio del Centro messaggi con calendario e confronto tra mittente e oggetto attuali e futuri.

2.  [Microsoft Learn: Get-MessageTraceV2](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/get-messagetracev2): parametri e limiti del tracciamento dei messaggi in Exchange Online.

3.  [Microsoft Learn: Get-TenantAllowBlockListItems](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/get-tenantallowblocklistitems): lettura della Tenant Allow/Block List.

4.  [Microsoft Learn: Set up voicemail for Teams](https://learn.microsoft.com/en-us/microsoftteams/set-up-phone-system-voicemail): nozioni di base sulla voicemail di Teams e sulla relativa consegna via e-mail.
