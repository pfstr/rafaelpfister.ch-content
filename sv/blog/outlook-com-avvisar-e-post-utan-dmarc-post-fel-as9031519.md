---
title: "Outlook.com avvisade e-post utan DMARC-post: fel AS9031519"
navTitle: "Outlook.com: AS9031519"
description: "Från den 5 till den 9 november 2026 avvisade Outlook.com, Hotmail och Live meddelanden från domäner utan DMARC-post med 550 5.7.1 och tillägget AS9031519, även vid låg sändningsvolym. Microsoft drog tillbaka den felaktiga spamregeln. Vad operatörer mätte, hur du kontrollerar din egen domän och vad e-postsäkerhetsindexet för schweiziska kommuner visar."
date: "2026-11-10"
kategorie: "SMTP och e-postflöde"
timeToRead: "8 min läsning"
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
slug: "outlook-com-avvisar-e-post-utan-dmarc-post-fel-as9031519"
translationId: "article-84656f0bf3da2006"
translationOf: outlook-com-dmarc-ablehnung-as9031519
translationSourceHash: 7eb25d0198524295a5139024e4b3a8f0c4d749e29bd94b14d1e8f03abb6ebf1e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-21T03:24:41.462Z
translationReview: required
aktualisiert: 2026-12-20
url: https://rafaelpfister.ch/sv/blog/outlook-com-avvisar-e-post-utan-dmarc-post-fel-as9031519
---

# Outlook.com avvisade e-post utan DMARC-post: fel AS9031519

Från den 5 till den 9 november 2026 avvisade Outlook.com, Hotmail, Live och MSN en del av meddelandena från domäner utan DMARC-post med följande fel:

```text
550 5.7.1 Message rejected: Message lacks SPF/DKIM/DMARC Auth Records
(AS9031519)
```

Microsoft drog tillbaka ändringen av spamreglerna och bekräftade att e-postflödet hade återställts.

## Vad Microsoft dokumenterar

Outlook.coms postmaster-riktlinjer innehåller fortfarande bara regeln från den 5 maj 2025: Domäner som skickar fler än 5 000 meddelanden per dag till Outlook.com-konton måste klara SPF och DKIM samt publicera en DMARC-post med minst `p=none`, som är anpassad via SPF eller DKIM. Meddelanden som inte uppfyller detta hamnar först i skräppostmappen och kan senare avvisas med följande fel:

```text
550; 5.7.515 Access denied, sending domain [SendingDomain] does not meet
the required authentication level.
```

För alla andra avsändare formulerar samma sida endast en rekommendation. Tillägget `AS9031519` och feltexten `Message lacks SPF/DKIM/DMARC Auth Records` förekommer varken i postmaster-riktlinjerna eller i supportartikeln om 5.7.515.

I Microsoft Q&A bekräftade en moderator märkt som «Microsoft External Staff» efter att störningen hade åtgärdats: En ändring av spamreglerna hade felaktigt klassificerat legitima meddelanden som SPF-överträdelser. Microsoft drog tillbaka ändringen och statusen var «Service Restored». Den offentliga postmaster-riktlinjen nämner fortfarande inget generellt DMARC-krav för avsändare med låg sändningsvolym.

## Vad operatörer mätte

De mest tillförlitliga uppgifterna kommer från e-postleverantörer som analyserade sina loggar och publicerade resultaten på mailinglistan mailop samt i egna blogginlägg (MailRoute, Mythic Beasts, MXroute, Fastmail, one.com, EasyDMARC). Observationerna för störningsperioden överensstämmer:

- **Utlösare:** Avsändardomänen hade ingen DMARC-post. SPF och DKIM var giltiga och anpassade i de dokumenterade fallen. Feltexten nämner visserligen alla tre metoderna, men avvisningarna drabbade domäner utan DMARC-post.
- **Volym:** Även domäner med få meddelanden per vecka drabbades, långt under gränsen på 5 000 per dag.
- **Mottagare:** Endast konsumentpostlådorna (outlook.com, hotmail.com, live.com, msn.com och landsvarianter som hotmail.de eller outlook.be) berördes. Enligt tillgängliga rapporter avvisade Exchange Online-klientorganisationer som mottagare inte med detta fel.
- **Oregelbundet:** Endast en del av meddelandena avvisades. Ett nytt försök att skicka samma meddelande kunde lyckas.
- **Åtgärd:** En post med `v=DMARC1; p=none` räckte i de dokumenterade fallen. Efter publiceringen tog det mellan några minuter och cirka en och en halv timme innan Outlook.com åter accepterade meddelanden.

Två utvärderingar begränsar utlösaren ytterligare: Hos one.com avvisades endast domäner där uppslaget av `_dmarc.<domain>` avslutas med `NXDOMAIN`. Domäner där namnet fanns men där ingen TXT-post fanns (`NOERROR` utan svar) berördes inte där. MXroute fann i en logg 367 avvisade avsändardomäner, varav 286 med `NXDOMAIN` på `_dmarc`. Denna avgränsning bygger på data från enskilda operatörer och är inte slutgiltigt klarlagd.

Microsoft bekräftade senare att en ändring av spamreglerna orsakade avvisningarna, drog tillbaka den och återställde e-postflödet.

## Specialfall: Microsoft 365 som avsändare

Klientorganisationer i Microsoft 365 var oproportionerligt drabbade som avsändare. För en egen domän skapar Microsoft 365 ingen DMARC-post, och så länge DKIM inte är aktiverat för domänen signerar Exchange Online med klientorganisationens `onmicrosoft.com`-domän. Leveransstatusrapporten kapslade dessutom in avvisningen i en andra statuskod som hänvisar till SPF:

```text
550 5.7.23 The message was rejected because of Sender Policy Framework
violation -> 550 5.7.1 Message rejected: Message lacks SPF/DKIM/DMARC
Auth Records (AS9031519)
```

SPF-posten var i dessa fall vanligtvis korrekt. Det avgörande var det inre felet efter pilen.

## Kontrollera din egen domän

TXT-posten under `_dmarc.<domain>` efterfrågas:

```bash
dig +short TXT _dmarc.example.com
```

```powershell
Resolve-DnsName -Type TXT -Name _dmarc.example.com
```

<details class="options-details">
<summary>Förklarade alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `+short` | `dig` visar endast postens innehåll |
| `TXT` respektive `-Type TXT` | Typ av post för uppslaget |
| `_dmarc.example.com` respektive `-Name` | efterfrågat namn: etiketten `_dmarc` före avsändardomänen |

</details>

Tom utdata vid `dig +short` eller felet `DNS name does not exist` vid `Resolve-DnsName` betyder att ingen DMARC-post finns. För underdomäner gäller: Om `news.example.com` skickar och själv saknar en post, gäller enligt RFC 7489 posten för organisationsdomänen `example.com`.

[Mail-DNS-Check](https://rafaelpfister.ch/tools/mail-check) på denna sida kontrollerar DMARC tillsammans med SPF, DKIM och anpassning i ett enda steg.

## Omedelbar åtgärd och vägen vidare

Under störningen återställde denna post leveransen till Outlook.com i de dokumenterade fallen:

```text
_dmarc.example.com.  3600  IN  TXT  "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com"
```

`p=none` ändrar ingenting i hur dina e-postmeddelanden hanteras hos andra mottagare och kan därför publiceras utan förberedelser. Taggen `rua` krävdes inte för acceptans hos Outlook.com under störningen. Utan `rua` begärs dock inga aggregerade rapporter, och utan dessa rapporter saknas underlaget för varje ytterligare steg. Adressen måste nå en postlåda eller en analystjänst som bearbetar XML-rapporterna.

`p=none` skyddar inte domänen mot missbruk. Under störningen uppfyllde posten endast det felaktigt tillämpade acceptansvillkoret. För ett effektivt skydd följer dessa steg:

1. Inventera alla system som skickar med domänen (e-postservrar, nyhetsbrevstjänst, ERP, webbshop, skannrar).
2. Håll SPF för dessa system fullständigt och giltigt, med högst tio DNS-uppslag.
3. Aktivera DKIM med den egna domänen, i Microsoft 365 per domän i Defender-portalen.
4. Utvärdera de aggregerade rapporterna under några veckor och korrigera icke-anpassade källor.
5. Höj policyn till `p=quarantine` och därefter till `p=reject`.

De typiska felen vid publicering av dessa poster (dubbla SPF-poster, för långa DKIM-nycklar, automatiskt tillagt zonnamn) beskrivs i [Guide för DNS-administratörer](https://rafaelpfister.ch/blog/dns-records-e-mail-stolpersteine).

## Effekten i Schweiz: 152 kommuner på fem dagar

[Mail-säkerhetsindex Schweiz](https://dns-drift.com/) kontrollerar varje natt DNS-posterna för 3 364 schweiziska organisationer, däribland 2 078 kommuner. [Ändringsloggen](https://dns-drift.com/aenderungen) visar sedan den 6 november en våg av nypublicerade DMARC-poster. Datumet avser alltid den nattliga avstämningen.

| Avstämning | Organisationer som nyligen fått DMARC-post | därav kommuner |
|---|---|---|
| 19 oktober till 5 november | högst 5 per dag | högst 4 per dag |
| 6 november | 4 | 4 |
| 7 november | 22 | 21 |
| 8 november | 1 | 1 |
| 9 november | 2 | 2 |
| 10 november | 140 | 124 |

På fem dagar publicerade 169 organisationer för första gången en DMARC-post, varav 152 är kommuner. Antalet organisationer utan DMARC i indexet sjönk från 817 till 650. Tidpunkten sammanfaller med avvisningarna hos Outlook.com. Jag har inte frågat kommunerna själva om orsakerna.

Posterna har följande kännetecken:

- **Policy:** 139 av de 152 kommunerna har angett `p=none`, fem `p=quarantine`, tre `p=reject`. För fem består posten endast av `v=DMARC1` utan taggen `p=` och är därmed ogiltig.
- **Rapporter:** 114 poster innehåller uteslutande `v=DMARC1; p=none`. Totalt har 124 av de 152 kommunerna inte angett någon `rua`-adress och får därmed inga rapporter.
- **Centrala omläggningar:** Ändringarna sker samlat. Den 10 november tillkom 32 kommuner i Genève, vars e-postservrar alla kör under `acg-geneve.ch`, samt 26 kommuner i Zürich och 19 i Fribourg. Den 7 november var det åtta kommuner i Nidwalden och sju i Ticino. Grupperingen efter e-postserver och kanton tyder på att IT-tjänsteleverantörer satte posterna för alla kommuner de ansvarar för i ett enda steg.

Under störningen räckte dessa poster i de dokumenterade fallen för leverans till Outlook.com. Som skydd av kommunernas domäner mot förfalskade avsändare fungerar de ännu inte: Utan `rua` begärs inga aggregerade rapporter som förbereder en senare höjning av policyn. 537 av de 2 078 kommunerna i indexet saknade vid denna tidpunkt fortfarande en DMARC-post.

## Bedömning

Microsoft drog tillbaka den felaktiga spamregeln. De publicerade kraven för storsändare påverkas inte av detta: Sedan maj 2025 kräver Microsoft SPF, DKIM och DMARC från domäner med fler än 5 000 dagliga meddelanden till Outlook.com och rekommenderar dessa metoder till alla avsändare. Incidenten visar att en DMARC-post med `p=none` och `rua` även för mindre avsändare är en meningsfull grund. Den möjliggör utvärdering av sändningskällorna innan policyn höjs till `quarantine` eller `reject`.

## Ändringshistorik

- **20 december 2026:** Korrigerat: AS9031519 var inget nytt generellt DMARC-krav för små avsändare. Microsoft drog tillbaka den felaktiga spamregeln och bekräftade att e-postflödet hade återställts.

## Källor

1.  [Outlook.com Postmaster: Policies, Practices, and Guidelines](https://substrate.office.com/ip-domain-management-snds/postmaster/Policies): Officiella krav för avsändare; anger gränsen på 5 000 meddelanden per dag, felet 5.7.515 och rekommendationen till alla avsändare.

2.  [Microsoft Support: Fix NDR error 550 5.7.515 in Outlook.com](https://support.microsoft.com/en-us/outlook/fix-ndr-error-550-5-7-515-in-outlook-com): Supportartikel om det dokumenterade felet för avsändare med hög volym.

3.  [Microsoft Q&A: SPF Validation Error](https://learn.microsoft.com/en-us/answers/questions/6063210/spf-validation-error): Forumtråd med moderatorsvar om störningen och den tillbakadragna spamregeln; hänvisar till Service Health-meddelandet EX1545193.

4.  [MailRoute: Outlook.com Rejected Mail From Domains Without DMARC](https://mailroute.net/blog/outlook-rejecting-email-without-dmarc): Analys av utgående loggar från en e-postleverantör om incidenten den 5 till 9 november 2026 och tillbakadragandet av spamregeln.

5.  [Mythic Beasts: Microsoft are rejecting your mail](https://www.mythic-beasts.com/blog/2026/11/09/microsoft-are-rejecting-your-mail/): Hoster-rapport med över 500 avvisningar första dagen och åtgärden via `p=none`.

6.  [mailop: Microsoft requiring DMARC now or just us?](https://www.mail-archive.com/mailop@mailop.org/msg27569.html): Tråd från operatörernas mailinglista med mätningar från MXroute, Fastmail och one.com, inklusive avgränsningen till `NXDOMAIN`.

7.  [EasyDMARC: Microsoft Briefly Rejected Mail From Domains Without DMARC](https://easydmarc.com/blog/microsoft-rejecting-emails-without-dmarc/): Reproducerat test med giltigt och anpassat SPF och DKIM, utan DMARC-post, samt uppgifter om tillbakadragandet av spamregeln.

8.  [heise online: Outlook.com: Die Mail ist echt und sie kommt trotzdem nicht an](https://www.heise.de/news/Outlook-com-Die-Mail-ist-echt-und-sie-kommt-trotzdem-nicht-an-11517776.html): Tyskspråkig sammanfattning av rapporterna från den 9 november 2026.

9.  [RFC 7489: Domain-based Message Authentication, Reporting, and Conformance (DMARC)](https://datatracker.ietf.org/doc/html/rfc7489): Specifikation, bland annat om fastställande av posten via organisationsdomänen.

10.  [Mail-säkerhetsindex Schweiz: Ändringslogg](https://dns-drift.com/aenderungen): Dagliga ändringar av DNS-posterna för 3 364 schweiziska organisationer; underlag för siffrorna om kommunerna.
