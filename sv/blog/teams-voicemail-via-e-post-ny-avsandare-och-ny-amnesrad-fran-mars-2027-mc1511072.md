---
title: "Teams-voicemail via e-post: ny avsändare och ny ämnesrad från mars 2027 (MC1511072)"
navTitle: "Voicemail-avsändare"
description: "Microsoft ändrar leveransen av Teams-voicemail via e-post: avsändaren blir framöver «Microsoft Teams» från den egna klientdomänen, och uppringaruppgifterna flyttas till ämnesraden. Artikeln visar vem som påverkas, hur du granskar transportregler, tillåtelselistor och automatiseringar samt vad som behöver anpassas före mars 2027."
date: "2026-11-02"
kategorie: "Microsoft Teams"
timeToRead: "4 min lästid"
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
slug: "teams-voicemail-via-e-post-ny-avsandare-och-ny-amnesrad-fran-mars-2027-mc1511072"
translationId: "article-b75c975f086dd0d5"
translationOf: teams-voicemail-mail-absender
translationSourceHash: ddbc06c9b49d9b2e00de62634a00742ce270f37f680a7519d25e575abbb6f8e4
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T03:23:18.688Z
translationReview: automatic
aktualisiert: 2026-12-13
url: https://rafaelpfister.ch/sv/blog/teams-voicemail-via-e-post-ny-avsandare-och-ny-amnesrad-fran-mars-2027-mc1511072
---

I Message Center-meddelandet MC1511072 från den 16 oktober 2026 meddelar Microsoft en ny leverans av voicemail-e-post från Teams. Enligt den aktuella planen börjar utrullningen i början av mars 2027 och ska vara slutförd i slutet av juni 2027. Microsoft förbehåller sig rätten att ändra tidsplanen och avser att återkomma med bindande datum och eventuella kundåtgärder i ett ytterligare meddelande. Bakgrunden är stöd för egna avsändardomäner (Bring Your Own Domain), så att voicemail-e-post följer organisationens SPF-, DKIM- och DMARC-principer.

## Vad som ändras

Fältet «Från» kommer inte längre att innehålla uppringarens namn, telefonnummer eller e-postadress. Dessa uppgifter visas i stället i ämnesraden och fortsatt i meddelandetexten. Visningen i Teams förblir oförändrad.

| Egenskap | I dag | Efter utrullningen |
|---|---|---|
| Avsändare (personlig voicemail) | Uppringarens namn eller nummer | `"Microsoft Teams" no-reply@<Standard-Tenant-Domain>` eller egen domän, om den har konfigurerats |
| Avsändardomän | `skype.voicemail.microsoft.com` vid PSTN-samtal, klientdomän vid Teams-till-Teams-samtal | Standardklientdomän eller egen domän |
| Ämnesrad (personlig voicemail) | `Voice mail (22 seconds)` | `Identified: John Smith (+19371817273) - Voicemail (00:22)` respektive `Unidentified: +19371817273 - Voicemail (00:22)` |
| Samtalskö (delad voicemail) | `Shared Voicemail (<CQ-Name>)` | Teams-till-Teams: `John Smith - Shared voicemail in <CQ-Name> (00:05)`; PSTN: med Entra-kontakt `John Smith (+37251223123) - Shared voicemail in <CQ-Name> (00:05)`, utan kontakt `+37251223123 - Shared voicemail in <CQ-Name> (00:05)` |
| Automatisk telefonväxel (delad voicemail) | `Shared Voicemail (<AA-Name>)` | Teams-till-Teams: `John Smith - Shared voicemail in <AA-Name> (00:11)`; PSTN: med Entra-kontakt `John Smith (+3725122312) - Shared voicemail in <AA-Name> (00:11)`, utan kontakt `+3725122312 - Shared voicemail in <AA-Name> (00:11)` |

För användarna får detta två synliga följder: I inkorgen visas alla voicemail-meddelanden med samma avsändare, «Microsoft Teams», och eftersom adressen är en no-reply-adress når funktionen «Svara» inte längre uppringaren.

## Vem som påverkas

Alla organisationer som använder Teams Calling med voicemail påverkas, alltså Teams Phone med Calling Plan, Operator Connect eller Direct Routing samt samtalsköer och automatiska telefonväxlar med delad voicemail. Meddelandet nämner inga licens- eller molnbegränsningar; utrullningen har aviserats globalt.

Åtgärder behövs där något är beroende av dagens avsändare eller ämnesrad:

- Exchange-transportregler som kontrollerar `skype.voicemail.microsoft.com`, uppringaren som avsändare eller ämnesraden `Voice mail` respektive `Shared Voicemail`
- Poster i tillåtelselistor: Tenant Allow/Block List, spoofing-tillåtelser, `AllowedSenderDomains` i antispamprinciper
- Inkorgsregler för användare och grupppostlådor för samtalsköer som sorterar eller vidarebefordrar voicemail utifrån avsändare eller ämnesrad
- Power Automate-flöden, ärendehanteringssystem och CRM-integreringar som läser uppringarens telefonnummer från avsändaren
- Föregående eller efterföljande gatewayer, till exempel vid centraliserat e-postflöde i hybridmiljö, som innehåller regler eller undantag för voicemail-domänen

## Så kontrollerar du om du påverkas

Följande frågor körs i en Exchange Online-PowerShell-session (`Connect-ExchangeOnline`).

### Sök efter transportregler

```powershell
$muster = 'skype\.voicemail|voice ?mail|shared voicemail'
Get-TransportRule |
  Where-Object { ($_ | Format-List * | Out-String) -match $muster } |
  Select-Object Name, State, Priority
```

<details class="options-details">
<summary>Alternativen förklaras</summary>

| Alternativ | Effekt |
|---|---|
| `$muster` | Reguljärt uttryck för dagens avsändardomän och dagens ämnesrader |
| `Format-List *` | Visar alla regelns egenskaper så att även villkor och undantag genomsöks |
| `Out-String` | Omvandlar utdata till text som `-match` tillämpas på |
| `Select-Object Name, State, Priority` | Visar endast namn, status och ordning för de regler som hittades |

</details>

Kontrollera varje regel som hittas för villkor som `FromAddressContainsWords`, `SenderDomainIs` eller `SubjectContainsWords`.

### Tillåtelselistor och antispamprinciper

```powershell
Get-TenantAllowBlockListItems -ListType Sender |
  Where-Object Value -match 'voicemail'
Get-TenantAllowBlockListSpoofItems |
  Where-Object SpoofedUser -match 'voicemail'
Get-HostedContentFilterPolicy |
  Select-Object Name, AllowedSenderDomains, AllowedSenders
```

<details class="options-details">
<summary>Alternativen förklaras</summary>

| Alternativ | Effekt |
|---|---|
| `-ListType Sender` | Läser avsändarposterna i Tenant Allow/Block List |
| `Where-Object Value -match 'voicemail'` | Filtrerar poster vars värde innehåller voicemail-domänen |
| `Get-TenantAllowBlockListSpoofItems` | Listar spoofing-tillåtelser och -blockeringar |
| `AllowedSenderDomains, AllowedSenders` | Tillåtelser direkt i antispamprinciperna |

</details>

### Fastställ faktisk e-posttrafik

Meddelandespårningen visar om och vart voicemail i dag levereras:

```powershell
Get-MessageTraceV2 -StartDate (Get-Date).AddDays(-10) -EndDate (Get-Date) -ResultSize 5000 |
  Where-Object { $_.SenderAddress -like '*@skype.voicemail.microsoft.com' -or $_.Subject -match 'voice ?mail' } |
  Group-Object RecipientAddress | Sort-Object Count -Descending |
  Select-Object Count, Name
```

<details class="options-details">
<summary>Alternativen förklaras</summary>

| Alternativ | Effekt |
|---|---|
| `-StartDate` / `-EndDate` | Sökperiod; Exchange Online levererar högst de senaste 90 dagarna och högst 10 dagar per fråga |
| `-ResultSize 5000` | Maximalt antal träffar per fråga |
| `Where-Object …` | Behåller e-post från PSTN-voicemail-domänen eller med voicemail-ämnesrad |
| `Group-Object RecipientAddress` | Räknar voicemail-meddelanden per mottagare |

</details>

Mottagarlistan visar vilka postlådor och grupppostlådor som tar emot voicemail. Där är det värt att granska inkorgsregler (`Get-InboxRule -Mailbox <Adresse>`) och anslutna flöden.

## Vad som behöver göras

1.  Anpassa regler till ämnesrad i stället för avsändare: Rikta nya villkor mot de framtida ämnesmönstren `- Voicemail (` och `- Shared voicemail in `. Låt gamla och nya villkor gälla parallellt tills utrullningen har nått den egna klientorganisationen.

2.  Ta bort tillåtelser för `skype.voicemail.microsoft.com` efter utrullningen. E-post från den egna klientdomänen behöver inget undantag; en tillåtelse för den egna domänen skulle vara en säkerhetsrisk eftersom den underlättar spoofing.

3.  Anpassa automatiseringar som läser uppringarens nummer från avsändaren. Numret kommer framöver att finnas inom parentes i ämnesraden eller, för okända uppringare, direkt efter `Unidentified:`.

4.  Förbered egen avsändardomän: Microsoft aviserar konfigurationsanvisningar för utskick från en egen domän i uppföljningsmeddelandet. Om DMARC för denna domän är satt till `p=reject`, måste SPF och DKIM täcka utskick från Exchange Online, annars hamnar voicemail i karantän.

5.  Informera användare och servicedesk: avsändare «Microsoft Teams», uppringaruppgifter i ämnesraden och det går inte längre att svara uppringaren via e-post.

## Ändringshistorik

- **13 december 2026:** Korrigerat: De nya ämnesmönstren för delad voicemail skiljer sig åt beroende på om samtalet är ett Teams-till-Teams- eller PSTN-samtal och på om en Entra-kontakt hittas.

## Källor

1.  [MC1511072: Microsoft Teams: Upcoming change to voicemail message delivery by email](https://mc.merill.net/message/MC1511072): arkiverad text från Message Center-meddelandet med tidsplan och jämförelse mellan nuvarande och framtida avsändare och ämnesrad.

2.  [Microsoft Learn: Get-MessageTraceV2](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/get-messagetracev2): parametrar och begränsningar för meddelandespårning i Exchange Online.

3.  [Microsoft Learn: Get-TenantAllowBlockListItems](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/get-tenantallowblocklistitems): hämtning av Tenant Allow/Block List.

4.  [Microsoft Learn: Set up voicemail for Teams](https://learn.microsoft.com/en-us/microsoftteams/set-up-phone-system-voicemail): grunderna för Teams-voicemail och leverans via e-post.
