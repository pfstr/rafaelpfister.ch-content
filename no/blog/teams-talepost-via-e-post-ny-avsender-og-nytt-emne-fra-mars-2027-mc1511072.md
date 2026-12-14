---
title: "Teams-voicemail via e-post: ny avsender og nytt emne fra mars 2027 (MC1511072)"
navTitle: "Voicemail-avsender"
description: "Microsoft endrer leveringen av Teams-voicemaile via e-post: Avsenderen blir fremover «Microsoft Teams» fra eget tenant-domene, og informasjon om innringeren flyttes til emnefeltet. Artikkelen viser hvem som berøres, hvordan du kontrollerer transportregler, tillatelseslister og automatiseringer, og hva som må tilpasses før mars 2027."
date: "2026-11-02"
kategorie: "Microsoft Teams"
timeToRead: "4 min. lesetid"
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
slug: "teams-talepost-via-e-post-ny-avsender-og-nytt-emne-fra-mars-2027-mc1511072"
translationId: "article-b75c975f086dd0d5"
translationOf: teams-voicemail-mail-absender
translationSourceHash: ddbc06c9b49d9b2e00de62634a00742ce270f37f680a7519d25e575abbb6f8e4
translationModel: gpt-5.6-terra
translatedAt: 2026-12-14T03:23:39.717Z
translationReview: automatic
aktualisiert: 2026-12-13
url: https://rafaelpfister.ch/no/blog/teams-talepost-via-e-post-ny-avsender-og-nytt-emne-fra-mars-2027-mc1511072
---

Med Message Center-meldingen MC1511072 av 16. oktober 2026 varsler Microsoft en ny levering av voicemail-e-poster fra Teams. Utrullingen skal etter gjeldende plan starte tidlig i mars 2027 og være fullført innen utgangen av juni 2027; Microsoft forbeholder seg retten til utsettelser og vil ettersende bindende datoer samt eventuelle kundehandlinger i en senere melding. Bakgrunnen er støtte for egne avsenderdomener (Bring Your Own Domain), slik at voicemail-e-postene følger organisasjonens SPF-, DKIM- og DMARC-retningslinjer.

## Hva som endres

«Fra»-feltet vil fremover verken inneholde navn, telefonnummer eller e-postadresse til innringeren. Denne informasjonen vil i stedet stå i emnefeltet og fortsatt i meldingsteksten. Visningen i Teams forblir uendret.

| Kjennetegn | I dag | Etter utrulling |
|---|---|---|
| Avsender (personlig voicemail) | Navn eller nummer til innringeren | `"Microsoft Teams" no-reply@<Standard-Tenant-Domain>` eller eget domene, hvis konfigurert |
| Avsenderdomene | `skype.voicemail.microsoft.com` ved PSTN-anrop, tenant-domene ved Teams-til-Teams-anrop | Standard tenant-domene eller eget domene |
| Emne (personlig voicemail) | `Voice mail (22 seconds)` | `Identified: John Smith (+19371817273) - Voicemail (00:22)` eller `Unidentified: +19371817273 - Voicemail (00:22)` |
| Anropskø (delt voicemail) | `Shared Voicemail (<CQ-Name>)` | Teams-til-Teams: `John Smith - Shared voicemail in <CQ-Name> (00:05)`; PSTN: med Entra-kontakt `John Smith (+37251223123) - Shared voicemail in <CQ-Name> (00:05)`, uten kontakt `+37251223123 - Shared voicemail in <CQ-Name> (00:05)` |
| Automatisk sentralbord (delt voicemail) | `Shared Voicemail (<AA-Name>)` | Teams-til-Teams: `John Smith - Shared voicemail in <AA-Name> (00:11)`; PSTN: med Entra-kontakt `John Smith (+3725122312) - Shared voicemail in <AA-Name> (00:11)`, uten kontakt `+3725122312 - Shared voicemail in <AA-Name> (00:11)` |

For brukerne har dette to synlige konsekvenser: I innboksen vises alle voicemaile med samme avsender, «Microsoft Teams», og fordi adressen er en No-Reply-adresse, vil funksjonen «Svar» ikke lenger nå innringeren.

## Hvem som berøres

Alle organisasjoner som bruker Teams Calling med voicemail, berøres, det vil si Teams Phone med Calling Plan, Operator Connect eller Direct Routing, samt anropskøer og automatiske sentralbord med delt voicemail. Meldingen nevner ingen lisens- eller skybegrensninger; utrullingen er varslet globalt.

Det er nødvendig å gjøre noe der noe avhenger av dagens avsender eller emne:

- Exchange-transportregler som kontrollerer `skype.voicemail.microsoft.com`, innringeren som avsender eller emnet `Voice mail` eller `Shared Voicemail`
- Oppføringer i tillatelseslister: Tenant Allow/Block List, spoof-tillatelser, `AllowedSenderDomains` i anti-spam-retningslinjer
- Innboksregler for brukere og gruppepostbokser for anropskøer som sorterer eller videresender voicemail basert på avsender eller emne
- Power-Automate-flyter, saksbehandlingssystemer og CRM-integrasjoner som leser innringerens telefonnummer fra avsenderen
- Foranstilte eller etterstilte gatewayer (for eksempel ved sentralisert e-postflyt i hybridmiljøer) som inneholder regler eller unntak for voicemail-domenet

## Slik kontrollerer du om du berøres

Følgende spørringer kjøres i en Exchange Online-PowerShell-økt (`Connect-ExchangeOnline`).

### Søk i transportregler

```powershell
$muster = 'skype\.voicemail|voice ?mail|shared voicemail'
Get-TransportRule |
  Where-Object { ($_ | Format-List * | Out-String) -match $muster } |
  Select-Object Name, State, Priority
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `$muster` | Regulært uttrykk for dagens avsenderdomene og dagens emnetekster |
| `Format-List *` | Viser alle egenskapene til regelen, slik at betingelser og unntak også gjennomsøkes |
| `Out-String` | Konverterer utdataene til tekst som `-match` brukes på |
| `Select-Object Name, State, Priority` | Viser bare navn, status og rekkefølge for reglene som ble funnet |

</details>

Kontroller hver regel som blir funnet, for betingelser som `FromAddressContainsWords`, `SenderDomainIs` eller `SubjectContainsWords`.

### Tillatelseslister og anti-spam-retningslinjer

```powershell
Get-TenantAllowBlockListItems -ListType Sender |
  Where-Object Value -match 'voicemail'
Get-TenantAllowBlockListSpoofItems |
  Where-Object SpoofedUser -match 'voicemail'
Get-HostedContentFilterPolicy |
  Select-Object Name, AllowedSenderDomains, AllowedSenders
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `-ListType Sender` | Leser avsenderoppføringene i Tenant Allow/Block List |
| `Where-Object Value -match 'voicemail'` | Filtrerer oppføringer der verdien inneholder voicemail-domenet |
| `Get-TenantAllowBlockListSpoofItems` | Viser spoof-tillatelser og -blokker |
| `AllowedSenderDomains, AllowedSenders` | Tillatelser direkte i anti-spam-retningslinjene |

</details>

### Kartlegg faktisk e-postvolum

Meldingssporing viser om og hvor voicemail leveres i dag:

```powershell
Get-MessageTraceV2 -StartDate (Get-Date).AddDays(-10) -EndDate (Get-Date) -ResultSize 5000 |
  Where-Object { $_.SenderAddress -like '*@skype.voicemail.microsoft.com' -or $_.Subject -match 'voice ?mail' } |
  Group-Object RecipientAddress | Sort-Object Count -Descending |
  Select-Object Count, Name
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `-StartDate` / `-EndDate` | Søkeperiode; Exchange Online leverer maksimalt de siste 90 dagene, og høyst 10 dager per spørring |
| `-ResultSize 5000` | Maksimalt antall treff per spørring |
| `Where-Object …` | Beholder e-poster fra PSTN-voicemail-domenet eller med voicemail-emne |
| `Group-Object RecipientAddress` | Teller voicemail per mottaker |

</details>

Mottakerlisten viser hvilke postbokser og gruppepostbokser som mottar voicemail. Der er det verdt å se på innboksregler (`Get-InboxRule -Mailbox <Adresse>`) og tilknyttede flyter.

## Hva som må gjøres

1.  Legg om regler fra avsender til emne: Tilpass nye betingelser til de fremtidige emnemønstrene `- Voicemail (` og `- Shared voicemail in `. Frem til utrullingen har nådd egen tenant, bør gamle og nye betingelser kjøres parallelt.

2.  Fjern tillatelser for `skype.voicemail.microsoft.com` etter utrullingen. E-poster fra eget tenant-domene trenger ikke unntak; en tillatelse for eget domene vil være en sikkerhetsrisiko fordi den letter spoofing.

3.  Tilpass automatiseringer som leser innringerens nummer fra avsenderen. Nummeret vil fremover stå i parentes i emnefeltet, eller for ukjente innringere rett etter `Unidentified:`.

4.  Forbered eget avsenderdomene: Microsoft vil kunngjøre konfigurasjonsveiledningen for sending fra eget domene i oppfølgingsmeldingen. Hvis DMARC for dette domenet er satt til `p=reject`, må SPF og DKIM dekke sending fra Exchange Online, ellers havner voicemailene i karantene.

5.  Informer brukere og servicedesk: Avsender «Microsoft Teams», innringerdata i emnefeltet, og det er ikke lenger mulig å svare innringeren per e-post.

## Endringslogg

- **13. desember 2026:** Korrigert: De nye emnemønstrene for delt voicemail varierer avhengig av Teams-til-Teams- eller PSTN-anrop og av om en Entra-kontakt blir funnet.

## Kilder

1.  [MC1511072: Microsoft Teams: Upcoming change to voicemail message delivery by email](https://mc.merill.net/message/MC1511072): arkivert tekst av Message Center-meldingen med tidsplan og sammenligning av dagens og fremtidig avsender og emne.

2.  [Microsoft Learn: Get-MessageTraceV2](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/get-messagetracev2): parametere og begrensninger for meldingssporing i Exchange Online.

3.  [Microsoft Learn: Get-TenantAllowBlockListItems](https://learn.microsoft.com/en-us/powershell/module/exchangepowershell/get-tenantallowblocklistitems): henting av Tenant Allow/Block List.

4.  [Microsoft Learn: Set up voicemail for Teams](https://learn.microsoft.com/en-us/microsoftteams/set-up-phone-system-voicemail): grunnleggende informasjon om Teams-voicemail og levering via e-post.
