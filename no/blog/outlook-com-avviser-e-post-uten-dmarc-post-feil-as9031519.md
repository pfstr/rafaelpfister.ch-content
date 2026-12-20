---
title: "Outlook.com avviser e-post uten DMARC-record: Feil AS9031519"
navTitle: "Outlook.com: AS9031519"
description: "Siden 5. november 2026 har Outlook.com, Hotmail og Live avvist meldinger fra domener uten DMARC-record med 550 5.7.1 og tillegget AS9031519, også ved lavt sendevolum. Hva Microsoft dokumenterer, hva operatører har målt, hvordan du kontrollerer ditt eget domene, og hva e-postsikkerhetsindeksen viser for sveitsiske kommuner."
date: "2026-11-10"
kategorie: "SMTP og e-postflyt"
timeToRead: "8 min. lesetid"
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
slug: "outlook-com-avviser-e-post-uten-dmarc-post-feil-as9031519"
translationId: "article-84656f0bf3da2006"
translationOf: outlook-com-dmarc-ablehnung-as9031519
translationSourceHash: cd5e64e42ef325aeaeb89765d323923ae3bdc32d0a51750ad9d97c56bed3745f
translationModel: gpt-5.6-terra
translatedAt: 2026-12-19T10:19:42.329Z
translationReview: automatic
url: https://rafaelpfister.ch/no/blog/outlook-com-avviser-e-post-uten-dmarc-post-feil-as9031519
aktualisiert: 2026-12-20
---

# Outlook.com avviser e-post uten DMARC-record: Feil AS9031519

Siden 5. november 2026 kommer meldinger til postbokser hos Outlook.com, Hotmail, Live og MSN tilbake med en ny feil dersom avsenderdomenet ikke har publisert en DMARC-record:

```text
550 5.7.1 Message rejected: Message lacks SPF/DKIM/DMARC Auth Records
(AS9031519)
```

Status for opplysningene: 10. november 2026.

## Hva Microsoft dokumenterer

Postmaster-retningslinjene til Outlook.com inneholder fortsatt bare regelen fra 5. mai 2025: Domener som sender mer enn 5000 meldinger per dag til Outlook.com-kontoer, må bestå SPF og DKIM og publisere en DMARC-record med minst `p=none`, som er justert via SPF eller DKIM. Meldinger som ikke oppfyller dette, havner først i søppelpostmappen og kan senere avvises med følgende feil:

```text
550; 5.7.515 Access denied, sending domain [SendingDomain] does not meet
the required authentication level.
```

For alle andre avsendere formulerer samme side bare en anbefaling. Tillegget `AS9031519` og feilmeldingen `Message lacks SPF/DKIM/DMARC Auth Records` forekommer verken i Postmaster-retningslinjene eller i støtteartikkelen om 5.7.515.

Microsoft har bare uttalt seg om den aktuelle situasjonen i Microsoft Q&A-forumene. En moderator merket «Microsoft External Staff» skrev 9. november at det foreligger en pågående feil i Exchange-tjenesten ved levering til Outlook.com, Hotmail.com og Live.com. Den er klassifisert som Service Degradation, og Microsoft undersøker årsaken. Innlegget oppgir ikke hendelsesnummer, årsak eller tidspunkt for utbedring. Det finnes ikke noe blogginnlegg, noen oppføring i Postmaster-retningslinjene eller noen offentlig Service Health-melding.

## Hva operatører har målt

De mest pålitelige dataene kommer fra e-postleverandører som har analysert loggene sine og publisert dem på e-postlisten mailop og i egne blogginnlegg (MailRoute, Mythic Beasts, MXroute, Fastmail, one.com, EasyDMARC). Observasjonene samsvarer:

- **Utløser:** Avsenderdomenet har ingen DMARC-record. SPF og DKIM var gyldige og justerte i de dokumenterte tilfellene. Feilmeldingen nevner riktignok alle tre metodene, men avvisningen skyldes den manglende DMARC-recorden.
- **Volum:** Også domener med få meldinger per uke er berørt, langt under grensen på 5000 per dag.
- **Mottakere:** Bare forbrukerpostboksene (outlook.com, hotmail.com, live.com, msn.com og landsvarianter som hotmail.de eller outlook.be). Exchange Online-tenanter som mottakere avviser ifølge foreliggende rapporter ikke med denne feilen.
- **Uregelmessig:** Bare en del av meldingene avvises. Å sende samme melding på nytt kan lykkes.
- **Utbedring:** En record med `v=DMARC1; p=none` var tilstrekkelig i de dokumenterte tilfellene. Etter publisering tok det mellom noen få minutter og omtrent halvannen time før Outlook.com godtok igjen.

To analyser avgrenser utløseren ytterligere: Hos one.com ble bare domener avvist der oppslaget av `_dmarc.<domain>` ender med `NXDOMAIN`. Domener der navnet finnes, men ingen TXT-record er til stede (`NOERROR` uten svar), var ikke berørt der. MXroute fant i én logg 367 avviste avsenderdomener, 286 av dem med `NXDOMAIN` på `_dmarc`. Denne avgrensningen bygger på data fra enkelte operatører og er ikke endelig avklart.

Siden middag 9. november har enkelte berørte meldt at avvisningene har opphørt. Microsoft har ikke bekreftet dette.

## Særtilfelle Microsoft 365 som avsender

Tenanter i Microsoft 365 er uforholdsmessig ofte berørt som avsendere. Microsoft 365 oppretter ingen DMARC-record for eget domene, og så lenge DKIM ikke er aktivert for domenet, signerer Exchange Online med tenantens `onmicrosoft.com`-domene. Leveringsstatusrapporten pakker dessuten avvisningen inn i en andre statuskode som viser til SPF:

```text
550 5.7.23 The message was rejected because of Sender Policy Framework
violation -> 550 5.7.1 Message rejected: Message lacks SPF/DKIM/DMARC
Auth Records (AS9031519)
```

SPF-recorden er i disse tilfellene som regel korrekt. Det er den indre feilen etter pilen som er avgjørende.

## Kontroller ditt eget domene

TXT-recorden under `_dmarc.<domain>` slås opp:

```bash
dig +short TXT _dmarc.example.com
```

```powershell
Resolve-DnsName -Type TXT -Name _dmarc.example.com
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `+short` | `dig` viser bare innholdet i recorden |
| `TXT` eller `-Type TXT` | Record-type for oppslaget |
| `_dmarc.example.com` eller `-Name` | oppslått navn: etiketten `_dmarc` foran avsenderdomenet |

</details>

Tom utdata ved `dig +short` eller feilen `DNS name does not exist` ved `Resolve-DnsName` betyr at ingen DMARC-record finnes. For underdomener gjelder: Dersom `news.example.com` sender og ikke selv har en record, gjelder ifølge RFC 7489 recorden for organisasjonsdomenet `example.com`.

[Mail-DNS-Check](https://rafaelpfister.ch/tools/mail-check) på denne siden kontrollerer DMARC sammen med SPF, DKIM og justering i én omgang.

## Umiddelbart tiltak og veien videre

Hvis recorden mangler, gjenoppretter denne oppføringen levering til Outlook.com:

```text
_dmarc.example.com.  3600  IN  TXT  "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com"
```

`p=none` endrer ikke behandlingen av e-postene dine hos andre mottakere og kan derfor publiseres uten forarbeid. `rua`-taggen er ikke nødvendig for aksept hos Outlook.com. Uten `rua` mottar du imidlertid ingen aggregatrapporter, og uten disse rapportene mangler grunnlaget for hvert videre steg. Adressen må nå en postboks eller en analysetjeneste som behandler XML-rapportene.

`p=none` beskytter ikke domenet mot misbruk. Recorden oppfyller bare akseptkravet. Følgende steg gir effektiv beskyttelse:

1. Registrer alle systemer som sender med domenet (e-postserver, nyhetsbrev-tjeneste, ERP, nettbutikk, skanner).
2. Hold SPF komplett og gyldig for disse systemene, med høyst ti DNS-oppslag.
3. Aktiver DKIM med eget domene, i Microsoft 365 per domene i Defender-portalen.
4. Analyser aggregatrapportene i noen uker og korriger ikke-justerte kilder.
5. Hev policyen til `p=quarantine` og deretter til `p=reject`.

[Guiden for DNS-administratorer](https://rafaelpfister.ch/blog/dns-records-e-mail-stolpersteine) beskriver de vanlige feilene ved publisering av disse recordene (doble SPF-records, for lange DKIM-nøkler, automatisk tilføyet sonenavn).

## Virkningen i Sveits: 152 kommuner på fem dager

[Mail-sikkerhetsindeksen Sveits](https://dns-drift.com/) kontrollerer hver natt DNS-recordene til 3364 sveitsiske organisasjoner, deriblant 2078 kommuner. [Endringsloggen](https://dns-drift.com/aenderungen) viser siden 6. november en bølge av nyopprettede DMARC-records. Datoen er alltid datoen for den nattlige avstemmingen.

| Avstemming | Organisasjoner som nylig fikk DMARC-record | hvorav kommuner |
|---|---|---|
| 19. oktober til 5. november | høyst 5 per dag | høyst 4 per dag |
| 6. november | 4 | 4 |
| 7. november | 22 | 21 |
| 8. november | 1 | 1 |
| 9. november | 2 | 2 |
| 10. november | 140 | 124 |

I løpet av fem dager publiserte 169 organisasjoner en DMARC-record for første gang, 152 av dem er kommuner. Antallet organisasjoner uten DMARC i indeksen sank fra 817 til 650. Tidspunktet sammenfaller med avvisningene hos Outlook.com. Jeg har ikke spurt kommunene selv om årsakene.

Recordene har følgende kjennetegn:

- **Policy:** 139 av de 152 kommunene har satt `p=none`, fem `p=quarantine`, tre `p=reject`. Hos fem består recorden bare av `v=DMARC1` uten `p=`-tagg og er dermed ugyldig.
- **Rapporter:** 114 records inneholder utelukkende `v=DMARC1; p=none`. Totalt har 124 av de 152 kommunene ingen `rua`-adresse oppført og mottar dermed ingen rapporter.
- **Sentrale omstillinger:** Endringene forekommer samlet. Den 10. november kom 32 kommuner i Genève til, med e-postservere som alle kjører under `acg-geneve.ch`, i tillegg til 26 kommuner i Zürich og 19 i Fribourg. Den 7. november gjaldt det åtte kommuner i Nidwalden og sju i Ticino. Samlingen etter e-postserver og kanton tyder på at IT-tjenesteleverandører satte recordene for alle kommunene de administrerer i én omgang.

For levering til Outlook.com er disse recordene tilstrekkelige. De beskytter ennå ikke kommunedomenene mot forfalskede avsendere: Uten `rua` mangler dataene for senere å kunne heve policyen. 537 av de 2078 kommunene i indeksen har fortsatt ingen DMARC-record.

## Vurdering

Det er uavklart om Microsoft trekker tilbake avvisningen eller bekrefter den som en regel. For planleggingen spiller det liten rolle: Google og Yahoo har krevd DMARC fra masseavsendere siden februar 2024, Microsoft siden mai 2025, og Postmaster-retningslinjene til Outlook.com anbefaler det til alle avsendere. Et domene uten DMARC-record var de siste dagene ikke lenger pålitelig leverbart hos en av de største e-postleverandørene. Recorden med `p=none` og `rua` publiseres på noen få minutter og har ingen bivirkninger for leveringen.

## Kilder

1.  [Outlook.com Postmaster: Policies, Practices, and Guidelines](https://substrate.office.com/ip-domain-management-snds/postmaster/Policies): Offisielle krav til avsendere; nevner grensen på 5000 meldinger per dag, feilen 5.7.515 og anbefalingen til alle avsendere.

2.  [Microsoft Support: Fix NDR error 550 5.7.515 in Outlook.com](https://support.microsoft.com/en-us/outlook/fix-ndr-error-550-5-7-515-in-outlook-com): Støtteartikkel om den dokumenterte feilen for avsendere med høyt volum.

3.  [Microsoft Q&A: SPF Validation Error](https://learn.microsoft.com/en-us/answers/questions/6063210/spf-validation-error): Forumtråd med moderatorens svar fra 9. november 2026 om den pågående feilen; foruminnlegg, ikke en offisiell Service Health-melding.

4.  [MailRoute: Outlook.com Is Quietly Rejecting Email From Domains Without DMARC](https://mailroute.net/blog/outlook-rejecting-email-without-dmarc): Analyse av utgående logger hos en e-postleverandør fra 5. november 2026.

5.  [Mythic Beasts: Microsoft are rejecting your mail](https://www.mythic-beasts.com/blog/2026/11/09/microsoft-are-rejecting-your-mail/): Hoster-rapport med over 500 avvisninger den første dagen og utbedring gjennom `p=none`.

6.  [mailop: Microsoft requiring DMARC now or just us?](https://www.mail-archive.com/mailop@mailop.org/msg27569.html): Tråd på operatørenes e-postliste med målingene fra MXroute, Fastmail og one.com, inkludert avgrensningen til `NXDOMAIN`.

7.  [EasyDMARC: Microsoft Rejecting Emails Without DMARC](https://easydmarc.com/blog/microsoft-rejecting-emails-without-dmarc/): Reprodusert test med gyldig og justert SPF og DKIM, uten DMARC-record.

8.  [heise online: Outlook.com: Die Mail ist echt und sie kommt trotzdem nicht an](https://www.heise.de/news/Outlook-com-Die-Mail-ist-echt-und-sie-kommt-trotzdem-nicht-an-11517776.html): Tyskspråklig oppsummering av rapportene fra 9. november 2026.

9.  [RFC 7489: Domain-based Message Authentication, Reporting, and Conformance (DMARC)](https://datatracker.ietf.org/doc/html/rfc7489): Spesifikasjon, blant annet om fastsettelse av recorden via organisasjonsdomenet.

10.  [Mail-sikkerhetsindeksen Sveits: Endringslogg](https://dns-drift.com/aenderungen): Daglige endringer i DNS-recordene til 3364 sveitsiske organisasjoner; grunnlag for tallene om kommunene.
