---
title: "Outlook.com avviste e-post uten DMARC-post: Feil AS9031519"
navTitle: "Outlook.com: AS9031519"
description: "Fra 5. til 9. november 2026 avviste Outlook.com, Hotmail og Live meldinger fra domener uten DMARC-post med 550 5.7.1 og tillegget AS9031519, også ved lavt sendevolum. Microsoft trakk tilbake den feilaktige spamregelen. Hva operatører har målt, hvordan du kontrollerer ditt eget domene og hva e-postsikkerhetsindeksen for sveitsiske kommuner viser."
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
translationSourceHash: 7eb25d0198524295a5139024e4b3a8f0c4d749e29bd94b14d1e8f03abb6ebf1e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-21T03:25:24.887Z
translationReview: automatic
aktualisiert: 2026-12-20
url: https://rafaelpfister.ch/no/blog/outlook-com-avviser-e-post-uten-dmarc-post-feil-as9031519
---

# Outlook.com avviste e-post uten DMARC-post: Feil AS9031519

Fra 5. til 9. november 2026 avviste Outlook.com, Hotmail, Live og MSN en del av meldingene fra domener uten DMARC-post med følgende feil:

```text
550 5.7.1 Message rejected: Message lacks SPF/DKIM/DMARC Auth Records
(AS9031519)
```

Microsoft trakk tilbake endringen i spamreglene og bekreftet at e-postflyten var gjenopprettet.

## Hva Microsoft dokumenterer

Postmaster-retningslinjene for Outlook.com inneholder fortsatt bare regelen fra 5. mai 2025: Domener som sender mer enn 5000 meldinger per dag til Outlook.com-kontoer, må bestå SPF og DKIM og publisere en DMARC-post med minst `p=none`, som er justert mot SPF eller DKIM. Meldinger som ikke oppfyller dette, havner først i søppelpostmappen og kan senere avvises med følgende feil:

```text
550; 5.7.515 Access denied, sending domain [SendingDomain] does not meet
the required authentication level.
```

For alle andre avsendere formulerer samme side bare en anbefaling. Tillegget `AS9031519` og feilmeldingen `Message lacks SPF/DKIM/DMARC Auth Records` forekommer verken i Postmaster-retningslinjene eller i støtteartikkelen om 5.7.515.

I Microsoft Q&A bekreftet en moderator merket «Microsoft External Staff» etter at hendelsen var avsluttet: En endring i spamreglene hadde feilaktig klassifisert legitime meldinger som SPF-brudd. Microsoft trakk tilbake endringen, og statusen var «Service Restored». Den offentlige Postmaster-retningslinjen nevner fortsatt ingen generell DMARC-plikt for avsendere med lavt sendevolum.

## Hva operatører har målt

De mest pålitelige dataene kommer fra e-postleverandører som har analysert loggene sine og publisert dem på e-postlisten mailop samt i egne blogginnlegg (MailRoute, Mythic Beasts, MXroute, Fastmail, one.com, EasyDMARC). For perioden med hendelsen samsvarer observasjonene:

- **Utløser:** Avsenderdomenet hadde ingen DMARC-post. SPF og DKIM var gyldige og justerte i de dokumenterte tilfellene. Feilmeldingen nevner riktignok alle tre metodene, men avvisningene rammet domener uten DMARC-post.
- **Volum:** Også domener med få meldinger per uke ble rammet, langt under grensen på 5000 per dag.
- **Mottakere:** Bare forbrukerpostkassene (outlook.com, hotmail.com, live.com, msn.com og landsvarianter som hotmail.de eller outlook.be) ble rammet. Exchange Online-tenanter som mottakere avviste etter de foreliggende rapportene ikke med denne feilen.
- **Uregelmessig:** Bare en del av meldingene ble avvist. En ny sending av samme melding kunne gå gjennom.
- **Løsning:** En post med `v=DMARC1; p=none` var tilstrekkelig i de dokumenterte tilfellene. Etter publisering tok det mellom noen få minutter og omtrent halvannen time før Outlook.com godtok igjen.

To analyser avgrenser utløseren ytterligere: Hos one.com ble bare domener avvist der oppslaget av `_dmarc.<domain>` endte med `NXDOMAIN`. Domener der navnet eksisterte, men bare ingen TXT-post var tilgjengelig (`NOERROR` uten svar), ble ikke rammet der. MXroute fant i én logg 367 avviste avsenderdomener, 286 av dem med `NXDOMAIN` på `_dmarc`. Denne avgrensningen bygger på data fra enkeltoperatører og er ikke endelig avklart.

Microsoft bekreftet senere at en endring i spamreglene forårsaket avvisningene, trakk den tilbake og gjenopprettet e-postflyten.

## Særtilfelle Microsoft 365 som avsender

Tenanter i Microsoft 365 var over gjennomsnittet rammet som avsendere. Microsoft 365 oppretter ingen DMARC-post for et eget domene, og så lenge DKIM ikke er aktivert for domenet, signerer Exchange Online med tenantens `onmicrosoft.com`-domene. Leveringsstatusrapporten pakket dessuten avvisningen inn i en annen statuskode som viser til SPF:

```text
550 5.7.23 The message was rejected because of Sender Policy Framework
violation -> 550 5.7.1 Message rejected: Message lacks SPF/DKIM/DMARC
Auth Records (AS9031519)
```

SPF-posten var vanligvis korrekt i disse tilfellene. Det avgjørende var den indre feilen etter pilen.

## Kontroller ditt eget domene

TXT-posten under `_dmarc.<domain>` blir slått opp:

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
| `+short` | `dig` viser bare innholdet i posten |
| `TXT` eller `-Type TXT` | Posttype for oppslaget |
| `_dmarc.example.com` eller `-Name` | Navn det slås opp på: etiketten `_dmarc` foran avsenderdomenet |

</details>

Tom utdata ved `dig +short` eller feilen `DNS name does not exist` ved `Resolve-DnsName` betyr at ingen DMARC-post finnes. For underdomener gjelder: Dersom `news.example.com` sender og selv ikke har noen post, gjelder posten for organisasjonsdomenet `example.com` i henhold til RFC 7489.

[Mail-DNS-Check](https://rafaelpfister.ch/tools/mail-check) på denne siden kontrollerer DMARC sammen med SPF, DKIM og justering i én operasjon.

## Umiddelbart tiltak og veien videre

Under hendelsen gjenopprettet denne oppføringen levering til Outlook.com i de dokumenterte tilfellene:

```text
_dmarc.example.com.  3600  IN  TXT  "v=DMARC1; p=none; rua=mailto:dmarc-reports@example.com"
```

`p=none` endrer ingenting i behandlingen av e-postene dine hos andre mottakere og kan derfor publiseres uten forarbeid. `rua`-taggen var ikke nødvendig for godkjenning hos Outlook.com under hendelsen. Uten `rua` blir det imidlertid ikke bedt om aggregerte rapporter, og uten disse rapportene mangler grunnlaget for hvert videre steg. Adressen må nå en postkasse eller en analysetjeneste som behandler XML-rapportene.

`p=none` beskytter ikke domenet mot misbruk. Under hendelsen oppfylte posten bare den feilaktig anvendte betingelsen for godkjenning. For effektiv beskyttelse følger disse stegene:

1. Kartlegg alle systemer som sender med domenet (e-postserver, nyhetsbrevtjeneste, ERP, nettbutikk, skanner).
2. Hold SPF komplett og gyldig for disse systemene, med maksimalt ti DNS-oppslag.
3. Aktiver DKIM med eget domene, i Microsoft 365 per domene i Defender-portalen.
4. Analyser de aggregerte rapportene i noen uker og korriger kilder som ikke er justert.
5. Hev policyen til `p=quarantine` og deretter til `p=reject`.

[Guide for DNS-administratorer](https://rafaelpfister.ch/blog/dns-records-e-mail-stolpersteine) beskriver de typiske feilene ved publisering av disse postene (dobbeltførte SPF-poster, for lange DKIM-nøkler, automatisk tilføyd sonenavn).

## Virkningen i Sveits: 152 kommuner på fem dager

[E-postsikkerhetsindeksen Sveits](https://dns-drift.com/) kontrollerer hver natt DNS-postene til 3364 sveitsiske organisasjoner, deriblant 2078 kommuner. [Endringsloggen](https://dns-drift.com/aenderungen) viser siden 6. november en bølge av nylig publiserte DMARC-poster. Datoen er alltid datoen for den nattlige avstemmingen.

| Avstemming | Organisasjoner som nylig fikk DMARC-post | hvorav kommuner |
|---|---|---|
| 19. oktober til 5. november | maksimalt 5 per dag | maksimalt 4 per dag |
| 6. november | 4 | 4 |
| 7. november | 22 | 21 |
| 8. november | 1 | 1 |
| 9. november | 2 | 2 |
| 10. november | 140 | 124 |

På fem dager har 169 organisasjoner publisert en DMARC-post for første gang, hvorav 152 er kommuner. Antallet organisasjoner uten DMARC i indeksen falt fra 817 til 650. Tidspunktet sammenfaller med avvisningene hos Outlook.com. Jeg har ikke undersøkt årsakene hos kommunene selv.

Postene har følgende kjennetegn:

- **Policy:** 139 av de 152 kommunene har satt `p=none`, fem `p=quarantine`, tre `p=reject`. Hos fem består posten bare av `v=DMARC1` uten `p=`-tagg og er dermed ugyldig.
- **Rapporter:** 114 poster inneholder utelukkende `v=DMARC1; p=none`. Til sammen har 124 av de 152 kommunene ingen `rua`-adresse oppført og mottar dermed ingen rapporter.
- **Sentrale omlegginger:** Endringene skjer samlet. Den 10. november kom 32 kommuner i Genève til, der e-postserverne alle kjører under `acg-geneve.ch`, i tillegg til 26 kommuner i Zürich og 19 kommuner i Fribourg. Den 7. november var det åtte kommuner i Nidwalden og sju i Ticino. Samlingen etter e-postserver og kanton tyder på at IT-tjenesteleverandører har satt postene for alle kommunene de forvalter i én operasjon.

Under hendelsen var disse postene tilstrekkelige for levering til Outlook.com i de dokumenterte tilfellene. De beskytter ennå ikke kommunedomenene mot forfalskede avsendere: Uten `rua` blir det ikke bedt om aggregerte rapporter som forbereder en senere heving av policyen. 537 av de 2078 kommunene i indeksen hadde fortsatt ingen DMARC-post på dette tidspunktet.

## Vurdering

Microsoft trakk tilbake den feilaktige spamregelen. De publiserte kravene for storavsendere forblir upåvirket: Siden mai 2025 har Microsoft krevd SPF, DKIM og DMARC fra domener med mer enn 5000 daglige meldinger til Outlook.com, og anbefaler disse metodene til alle avsendere. Hendelsen viser at en DMARC-post med `p=none` og `rua` også er et fornuftig grunnlag for mindre avsendere. Den gjør det mulig å analysere sendekildene før policyen heves til `quarantine` eller `reject`.

## Endringshistorikk

- **20. desember 2026:** Korrigert: AS9031519 var ikke en ny generell DMARC-plikt for små avsendere. Microsoft trakk tilbake den feilaktige spamregelen og bekreftet at e-postflyten var gjenopprettet.

## Kilder

1.  [Outlook.com Postmaster: Policies, Practices, and Guidelines](https://substrate.office.com/ip-domain-management-snds/postmaster/Policies): Offisielle krav til avsendere; nevner grensen på 5000 meldinger per dag, feilen 5.7.515 og anbefalingen til alle avsendere.

2.  [Microsoft Support: Fix NDR error 550 5.7.515 in Outlook.com](https://support.microsoft.com/en-us/outlook/fix-ndr-error-550-5-7-515-in-outlook-com): Støtteartikkel om den dokumenterte feilen for avsendere med høyt volum.

3.  [Microsoft Q&A: SPF Validation Error](https://learn.microsoft.com/en-us/answers/questions/6063210/spf-validation-error): Forumtråd med moderatorsvar om hendelsen og den tilbaketrukne spamregelen; viser til Service Health-meldingen EX1545193.

4.  [MailRoute: Outlook.com Rejected Mail From Domains Without DMARC](https://mailroute.net/blog/outlook-rejecting-email-without-dmarc): Analyse av utgående logger hos en e-postleverandør om hendelsen fra 5. til 9. november 2026 og tilbaketrekkingen av spamregelen.

5.  [Mythic Beasts: Microsoft are rejecting your mail](https://www.mythic-beasts.com/blog/2026/11/09/microsoft-are-rejecting-your-mail/): Hoster-rapport med over 500 avvisninger den første dagen og løsningen via `p=none`.

6.  [mailop: Microsoft requiring DMARC now or just us?](https://www.mail-archive.com/mailop@mailop.org/msg27569.html): Tråd på operatørens e-postliste med målingene fra MXroute, Fastmail og one.com, inkludert avgrensningen til `NXDOMAIN`.

7.  [EasyDMARC: Microsoft Briefly Rejected Mail From Domains Without DMARC](https://easydmarc.com/blog/microsoft-rejecting-emails-without-dmarc/): Reprodusert test med gyldig og justert SPF og DKIM, uten DMARC-post, samt opplysninger om tilbaketrekkingen av spamregelen.

8.  [heise online: Outlook.com: Die Mail ist echt und sie kommt trotzdem nicht an](https://www.heise.de/news/Outlook-com-Die-Mail-ist-echt-und-sie-kommt-trotzdem-nicht-an-11517776.html): Tyskspråklig oppsummering av rapportene fra 9. november 2026.

9.  [RFC 7489: Domain-based Message Authentication, Reporting, and Conformance (DMARC)](https://datatracker.ietf.org/doc/html/rfc7489): Spesifikasjon, blant annet om fastsettelse av posten via organisasjonsdomenet.

10.  [E-postsikkerhetsindeksen Sveits: Endringslogg](https://dns-drift.com/aenderungen): Daglige endringer i DNS-postene til 3364 sveitsiske organisasjoner; grunnlag for tallene om kommunene.
