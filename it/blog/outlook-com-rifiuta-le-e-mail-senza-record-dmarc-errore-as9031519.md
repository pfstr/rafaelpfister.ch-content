---
title: "Outlook.com ha rifiutato email senza record DMARC: errore AS9031519"
navTitle: "Outlook.com: AS9031519"
description: "Dal 5 al 9 novembre 2026, Outlook.com, Hotmail e Live hanno rifiutato messaggi provenienti da domini senza record DMARC con 550 5.7.1 e l'aggiunta AS9031519, anche con bassi volumi di invio. Microsoft ha ritirato la regola antispam errata. Cosa hanno misurato gli operatori, come verificare il proprio dominio e cosa mostra l'indice di sicurezza email per i comuni svizzeri."
date: "2026-11-10"
kategorie: "SMTP e flusso di posta"
timeToRead: "8 min di lettura"
themen:
  - smtp-mailflow
  - microsoft-365-exchange
hauptthema: "smtp-mailflow"
produkte:
  - "exchange-online"
protokolle:
  - "mail-auth"
  - "dns"
  - "smtp"
  - "troubleshooting"
related:
  - dns-records-e-mail-stolpersteine
  - microsoft-365-compauth-reason-codes
slug: "outlook-com-rifiuta-le-e-mail-senza-record-dmarc-errore-as9031519"
translationId: "article-84656f0bf3da2006"
translationOf: outlook-com-dmarc-ablehnung-as9031519
translationSourceHash: 7eb25d0198524295a5139024e4b3a8f0c4d749e29bd94b14d1e8f03abb6ebf1e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-21T03:23:27.903Z
translationReview: automatic
aktualisiert: 2026-12-20
url: https://rafaelpfister.ch/it/blog/outlook-com-rifiuta-le-e-mail-senza-record-dmarc-errore-as9031519
---

# Outlook.com ha rifiutato email senza record DMARC: errore AS9031519

Dal 5 al 9 novembre 2026, Outlook.com, Hotmail, Live e MSN hanno rifiutato una parte dei messaggi provenienti da domini senza record DMARC con il seguente errore:

```text
550 5.7.1 Message rejected: Message lacks SPF/DKIM/DMARC Auth Records
(AS9031519)
```

Microsoft ha ritirato la modifica alle regole antispam e ha confermato il ripristino del flusso di posta.

## Cosa documenta Microsoft

Le linee guida per i postmaster di Outlook.com continuano a contenere solo la regola del 5 maggio 2025: i domini che inviano più di 5000 messaggi al giorno agli account Outlook.com devono superare SPF e DKIM e pubblicare un record DMARC con almeno `p=none`, allineato tramite SPF o DKIM. I messaggi che non soddisfano questi requisiti finiscono inizialmente nella cartella Posta indesiderata e possono in seguito essere rifiutati con il seguente errore:

```text
550; 5.7.515 Access denied, sending domain [SendingDomain] does not meet
the required authentication level.
```

Per tutti gli altri mittenti, la stessa pagina formula soltanto una raccomandazione. L'aggiunta `AS9031519` e il testo dell'errore `Message lacks SPF/DKIM/DMARC Auth Records` non compaiono né nelle linee guida per i postmaster né nell'articolo di supporto relativo a 5.7.515.

In Microsoft Q&A, un moderatore contrassegnato come «Microsoft External Staff» ha confermato, dopo la conclusione del disservizio, che una modifica alle regole antispam aveva erroneamente classificato messaggi legittimi come violazioni SPF. Microsoft ha ritirato la modifica; lo stato era «Service Restored». La linea guida pubblica per i postmaster continua a non indicare alcun obbligo generale di DMARC per i mittenti con basso volume di invio.

## Cosa hanno misurato gli operatori

I dati più affidabili provengono da provider di posta che hanno analizzato i propri log e li hanno pubblicati nella mailing list mailop e in post sui loro blog (MailRoute, Mythic Beasts, MXroute, Fastmail, one.com, EasyDMARC). Per il periodo del disservizio, le osservazioni coincidono:

- **Causa scatenante:** il dominio mittente non disponeva di un record DMARC. Nei casi documentati, SPF e DKIM erano validi e allineati. Sebbene il testo dell'errore menzioni tutti e tre i meccanismi, i rifiuti hanno colpito domini senza record DMARC.
- **Volume:** sono stati coinvolti anche domini con pochi messaggi alla settimana, ben al di sotto della soglia di 5000 al giorno.
- **Destinatari:** erano coinvolte solo le caselle consumer (outlook.com, hotmail.com, live.com, msn.com e varianti nazionali come hotmail.de o outlook.be). Secondo i rapporti disponibili, i tenant di Exchange Online come destinatari non hanno rifiutato messaggi con questo errore.
- **Irregolarità:** veniva rifiutata solo una parte dei messaggi. Un nuovo invio dello stesso messaggio poteva andare a buon fine.
- **Risoluzione:** nei casi documentati era sufficiente un record con `v=DMARC1; p=none`. Dopo la pubblicazione, Outlook.com riprendeva ad accettare i messaggi in un periodo compreso tra pochi minuti e circa un'ora e mezza.

Due analisi delimitano ulteriormente la causa scatenante: presso one.com venivano rifiutati solo i domini la cui query di `_dmarc.<domain>` terminava con `NXDOMAIN`. I domini per i quali il nome esisteva ma non era presente alcun record TXT (`NOERROR` senza risposta) non erano invece coinvolti. In un log, MXroute ha rilevato 367 domini mittenti rifiutati, 286 dei quali con `NXDOMAIN` su `_dmarc`. Questa delimitazione si basa sui dati di singoli operatori e non è stata chiarita in modo definitivo.

Microsoft ha poi confermato che una modifica alle regole antispam aveva causato i rifiuti, l'ha ritirata e ha ripristinato il flusso di posta.

## Caso particolare: Microsoft 365 come mittente

I tenant in Microsoft 365 sono stati colpiti in misura superiore alla media come mittenti. Per un dominio proprio, Microsoft 365 non crea alcun record DMARC e, finché DKIM non è attivato per il dominio, Exchange Online firma con il dominio `onmicrosoft.com` del tenant. Il rapporto di mancato recapito racchiudeva inoltre il rifiuto in un secondo codice di stato riferito a SPF:

```text
550 5.7.23 The message was rejected because of Sender Policy Framework
violation -> 550 5.7.1 Message rejected: Message lacks SPF/DKIM/DMARC
Auth Records (AS9031519)
```

In questi casi il record SPF era di norma corretto. Determinante era l'errore interno dopo la freccia.

## Verificare il proprio dominio

Viene interrogato il record TXT sotto `_dmarc.<domain>`:

```bash
dig +short TXT _dmarc.example.com
```

```powershell
Resolve-DnsName -Type TXT -Name _dmarc.example.com
```

<details class="options-details">
<summary>Spiegazione delle opzioni</summary>

| Opzione | Effetto |
|---|---|
| `+short` | `dig` restituisce solo il contenuto del record |
| `TXT` oppure `-Type TXT` | tipo di record della query |
| `_dmarc.example.com` oppure `-Name` | nome interrogato: l'etichetta `_dmarc` prima del dominio mittente |

</details>

Un output vuoto con `dig +short` o l'errore `DNS name does not exist` con `Resolve-DnsName` significa che non esiste alcun record DMARC. Per i sottodomini vale quanto segue: se invia `news.example.com` e non dispone di un proprio record, secondo RFC 7489 conta il record del dominio organizzativo `example.com`.

Il [Mail-DNS-Check](https://rafaelpfister.ch/tools/mail-check) in questa pagina verifica DMARC insieme a SPF, DKIM e all'allineamento in un solo passaggio.

## Misura immediata e passi successivi

Durante il disservizio, nei casi documentati questa voce ha ripristinato la consegna a Outlook.com:

```text
_dmarc.example.com.  3600  IN  TXT  "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com"
```

`p=none` non modifica il trattamento delle vostre email presso altri destinatari e può quindi essere pubblicato senza preparativi. Il tag `rua` non era necessario per l'accettazione da parte di Outlook.com durante il disservizio. Senza `rua`, tuttavia, non vengono richiesti rapporti aggregati e senza tali rapporti manca la base per ogni ulteriore passo. L'indirizzo deve raggiungere una casella di posta o un servizio di analisi che elabori i rapporti XML.

`p=none` non protegge il dominio dagli abusi. Durante il disservizio, il record soddisfaceva soltanto la condizione di accettazione applicata erroneamente. Per una protezione efficace, seguite questi passaggi:

1. Censire tutti i sistemi che inviano con il dominio (server di posta, servizio newsletter, ERP, webshop, scanner).
2. Mantenere SPF completo e valido per questi sistemi, con al massimo dieci lookup DNS.
3. Attivare DKIM con il proprio dominio, in Microsoft 365 per ogni dominio nel portale Defender.
4. Analizzare i rapporti aggregati per alcune settimane e correggere le fonti non allineate.
5. Elevare la policy a `p=quarantine` e successivamente a `p=reject`.

Gli errori tipici nella pubblicazione di questi record (record SPF duplicati, chiavi DKIM troppo lunghe, nome di zona aggiunto automaticamente) sono descritti nella [Guida per amministratori DNS](https://rafaelpfister.ch/blog/dns-records-e-mail-stolpersteine).

## L'impatto in Svizzera: 152 comuni in cinque giorni

L'[indice di sicurezza email Svizzera](https://dns-drift.com/) verifica ogni notte i record DNS di 3364 organizzazioni svizzere, tra cui 2078 comuni. Il [registro delle modifiche](https://dns-drift.com/aenderungen) mostra dal 6 novembre un'ondata di record DMARC appena pubblicati. La data corrisponde ogni volta a quella del confronto notturno.

| Confronto | Organizzazioni con nuovo record DMARC | di cui comuni |
|---|---|---|
| Dal 19 ottobre al 5 novembre | al massimo 5 al giorno | al massimo 4 al giorno |
| 6 novembre | 4 | 4 |
| 7 novembre | 22 | 21 |
| 8 novembre | 1 | 1 |
| 9 novembre | 2 | 2 |
| 10 novembre | 140 | 124 |

In cinque giorni, 169 organizzazioni hanno pubblicato per la prima volta un record DMARC, 152 delle quali sono comuni. Il numero di organizzazioni senza DMARC nell'indice è sceso da 817 a 650. Il momento coincide con i rifiuti presso Outlook.com. Non ho chiesto direttamente ai comuni le ragioni.

I record presentano le seguenti caratteristiche:

- **Policy:** 139 dei 152 comuni hanno impostato `p=none`, cinque `p=quarantine`, tre `p=reject`. Per cinque, il record consiste soltanto di `v=DMARC1` senza tag `p=` ed è quindi non valido.
- **Rapporti:** 114 record contengono esclusivamente `v=DMARC1; p=none`. Complessivamente, 124 dei 152 comuni non hanno inserito un indirizzo `rua` e non ricevono quindi rapporti.
- **Modifiche centralizzate:** le modifiche si presentano raggruppate. Il 10 novembre si sono aggiunti 32 comuni ginevrini, i cui server di posta operano tutti sotto `acg-geneve.ch`, oltre a 26 comuni zurighesi e 19 friburghesi. Il 7 novembre erano otto comuni nidvaldesi e sette ticinesi. Il raggruppamento per server di posta e cantone suggerisce che i fornitori di servizi informatici abbiano impostato i record per tutti i comuni assistiti in un unico passaggio.

Durante il disservizio, nei casi documentati questi record erano sufficienti per la consegna a Outlook.com. Non proteggono ancora i domini comunali da mittenti falsificati: senza `rua` non vengono richiesti rapporti aggregati, necessari per preparare un successivo innalzamento della policy. A quel momento, 537 dei 2078 comuni nell'indice non disponevano ancora di un record DMARC.

## Inquadramento

Microsoft ha ritirato la regola antispam errata. I requisiti pubblicati per i mittenti ad alto volume restano invariati: dal maggio 2025 Microsoft richiede SPF, DKIM e DMARC ai domini con più di 5000 messaggi giornalieri verso Outlook.com e raccomanda queste procedure a tutti i mittenti. L'incidente mostra che un record DMARC con `p=none` e `rua` rappresenta una base sensata anche per i mittenti più piccoli. Consente di analizzare le fonti di invio prima di elevare la policy a `quarantine` o `reject`.

## Cronologia delle modifiche

- **20 dicembre 2026:** Corretto: AS9031519 non era un nuovo obbligo DMARC generale per i piccoli mittenti. Microsoft ha ritirato la regola antispam errata e confermato il ripristino del flusso di posta.

## Fonti

1.  [Outlook.com Postmaster: Policies, Practices, and Guidelines](https://substrate.office.com/ip-domain-management-snds/postmaster/Policies): Requisiti ufficiali per i mittenti; indica la soglia di 5000 messaggi al giorno, l'errore 5.7.515 e la raccomandazione rivolta a tutti i mittenti.

2.  [Microsoft Support: Fix NDR error 550 5.7.515 in Outlook.com](https://support.microsoft.com/en-us/outlook/fix-ndr-error-550-5-7-515-in-outlook-com): Articolo di supporto sull'errore documentato per mittenti ad alto volume.

3.  [Microsoft Q&A: SPF Validation Error](https://learn.microsoft.com/en-us/answers/questions/6063210/spf-validation-error): Discussione del forum con risposte dei moderatori sul disservizio e sulla regola antispam ritirata; rimanda all'avviso di integrità del servizio EX1545193.

4.  [MailRoute: Outlook.com Rejected Mail From Domains Without DMARC](https://mailroute.net/blog/outlook-rejecting-email-without-dmarc): Analisi dei log in uscita di un provider di posta sull'incidente dal 5 al 9 novembre 2026 e sul ritiro della regola antispam.

5.  [Mythic Beasts: Microsoft are rejecting your mail](https://www.mythic-beasts.com/blog/2026/11/09/microsoft-are-rejecting-your-mail/): Rapporto dell'hoster con oltre 500 rifiuti il primo giorno e risoluzione tramite `p=none`.

6.  [mailop: Microsoft requiring DMARC now or just us?](https://www.mail-archive.com/mailop@mailop.org/msg27569.html): Thread della mailing list degli operatori con le misurazioni di MXroute, Fastmail e one.com, inclusa la delimitazione a `NXDOMAIN`.

7.  [EasyDMARC: Microsoft Briefly Rejected Mail From Domains Without DMARC](https://easydmarc.com/blog/microsoft-rejecting-emails-without-dmarc/): Test riprodotto con SPF e DKIM validi e allineati, senza record DMARC, nonché informazioni sul ritiro della regola antispam.

8.  [heise online: Outlook.com: Die Mail ist echt und sie kommt trotzdem nicht an](https://www.heise.de/news/Outlook-com-Die-Mail-ist-echt-und-sie-kommt-trotzdem-nicht-an-11517776.html): Riepilogo in lingua tedesca dei rapporti del 9 novembre 2026.

9.  [RFC 7489: Domain-based Message Authentication, Reporting, and Conformance (DMARC)](https://datatracker.ietf.org/doc/html/rfc7489): Specifica, tra l'altro, sulla determinazione del record tramite il dominio organizzativo.

10.  [indice di sicurezza email Svizzera: registro delle modifiche](https://dns-drift.com/aenderungen): Modifiche giornaliere ai record DNS di 3364 organizzazioni svizzere; base dei numeri relativi ai comuni.
