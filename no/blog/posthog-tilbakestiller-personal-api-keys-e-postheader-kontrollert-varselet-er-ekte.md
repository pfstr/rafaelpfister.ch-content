---
title: "PostHog tilbakestiller Personal API Keys: E-postheader kontrollert, varselet er ekte"
navTitle: "PostHog Key-tilbakestilling"
description: "PostHog informerer kunder per e-post om en sikkerhetshendelse og tilbakestiller Personal API Keys som et føre-var-tiltak. En offentlig kunngjøring fra leverandøren mangler foreløpig. Kontroll av e-postheaderen viser at SPF, DKIM og DMARC består for posthog.com, og at varselet er ekte. Artikkelen inneholder ordlyden, headeranalysen, de offentlig sporbare endringene i PostHog-repositoriet og nødvendige tiltak."
date: "2026-12-09"
kategorie: "Sikkerhetshull"
timeToRead: "7 min. lesetid"
themen:
  - sicherheitsluecken
produkte:
  - "sicherheitsluecken"
  - "mail-header-analyzer"
protokolle:
  - "mail-auth"
  - "haertung"
  - "apis"
hauptthema: "sicherheitsluecken"
slug: "posthog-tilbakestiller-personal-api-keys-e-postheader-kontrollert-varselet-er-ekte"
translationId: article-23be33056892c527
translationOf: posthog-api-key-reset
url: https://rafaelpfister.ch/no/blog/posthog-tilbakestiller-personal-api-keys-e-postheader-kontrollert-varselet-er-ekte
translationSourceHash: 7747bb6bb9e0c161f4ff7d429bee7eabae06ba4b8509f86c23899b43bd986bae
translationModel: gpt-5.6-terra
translatedAt: 2026-12-10T03:22:47.576Z
translationReview: automatic
---

# PostHog tilbakestiller Personal API Keys: E-postheader kontrollert, varselet er ekte

PostHog har siden 8. desember 2026 sendt sikkerhetsvarsler til kunder og tilbakestilt Personal API Keys som et føre-var-tiltak. Jeg har mottatt et slikt varsel og kontrollert headeren: E-posten kommer dokumenterbart fra PostHogs utsendelsesinfrastruktur. Jeg har ikke funnet noen offentlig kunngjøring fra leverandøren om hendelsen per 9. desember 2026. Opplysningene om hendelsen stammer derfor fra kundevarselet og er merket som sådan.

## Det viktigste kort fortalt

| Kjennetegn | Opplysning |
|---|---|
| Kilde | Kundevarsel fra PostHog per e-post av 8. desember 2026, intern identifikator INC-1107; ingen offentlig rådgivning (per 9. desember 2026) |
| Ekthet | SPF, DKIM og DMARC består for `posthog.com`; utsendelse via Amazon SES, svaradresse hos sikkerhetsteamet i PostHog |
| Hendelse ifølge PostHog | 16. november 2026 kunne en angriper lese små deler av minnet på PostHog-servere via en feil i et åpen kildekode-bibliotek |
| Mulig berørt | Personal API Keys og andre data fra forespørsler som ble behandlet på dette tidspunktet; innloggingsøkter som nå er utløpt |
| Rettet ifølge PostHog | på alle berørte tjenester innen 6. desember 2026, 21:29 UTC |
| Indikasjoner på lekkasje | ifølge PostHog ingen, verken for nøkler eller events, Session Recordings eller andre produktdata |
| Konsekvens for kunder | tilbakestilte Personal API Keys er ugyldige; integrasjoner som bruker dem, feiler til en ny nøkkel er lagt inn |
| Ikke berørt | Project API Key (`phc_…`); den er offentlig og kun ment for sending av events |

## Varslingen i sin helhet

![Sikkerhetsvarsel fra PostHog per e-post med tittelen «We're resetting your API key»: Den 16. november skal en angriper ha lest små deler av serverminnet via en feil i et tredjepartsbibliotek, Personal API Key blir tilbakestilt som et føre-var-tiltak, feilen skal være rettet innen 6. desember 21:29 UTC](../images/posthog-key-reset-mail.png)

## Hva PostHog opplyser

Ifølge varslingen bruker PostHog et åpen kildekode-bibliotek for å opprette forbindelser til kundenes databaser. En feil i dette biblioteket gjorde det mulig for en database kontrollert av angriperen å lese små deler av minnet på PostHog-serverne. Dette minnet kunne inneholde Personal API Keys og andre data fra forespørsler som ble behandlet samtidig. PostHog opplyser at de har sperret angriperens kontoer og tilbakestiller alle nøkler som ble brukt i den aktuelle perioden. Det skal følge en egen e-post for hver tilbakestilte nøkkel.

PostHog anbefaler tre tiltak: erstatte tilbakestilte nøkler, endre passord og nøkler for tilknyttede datakilder som et føre-var-tiltak, og kontrollere organisasjonen i Activity Log for ukjente endringer.

Biblioteket, et CVE-nummer og antallet berørte kunder er ikke oppgitt i varslingen. Hendelsen er foreløpig ikke oppført på siden Security Advisories i PostHog-håndboken.

## Er e-posten ekte? Kontroll av e-postheaderen

En e-post med innholdet «sikkerhetshendelse, forny API Keys» er også et vanlig phishing-oppsett. Så lenge leverandøren ikke offentlig bekrefter hendelsen, kan ektheten bare kontrolleres i headeren og i selve applikasjonen. De relevante linjene fra headeren i varslingen, med mottaker og avsenderperson fjernet:

```text
Authentication-Results: mx.microsoft.com 1; spf=pass (sender IP is
 54.240.14.43) smtp.mailfrom=feedback.posthog.com; dkim=pass (signature was
 verified) header.d=posthog.com;dkim=pass (signature was verified)
 header.d=amazonses.com;dmarc=pass action=none
 header.from=posthog.com;compauth=pass reason=100
Received: from a14-43.smtp-out.amazonses.com (54.240.14.43) by
 ...mail.protection.outlook.com with Microsoft SMTP Server
 (version=TLS1_3, cipher=TLS_AES_256_GCM_SHA384);
 Tue, 8 Dec 2026 21:12:43 +0000
DKIM-Signature: v=1; a=rsa-sha256; q=dns/txt; c=relaxed/simple;
	s=ko7criftaufkxyak4pe4mulhgiqmgb6e; d=posthog.com; t=1796764362;
	h=From:Reply-To:To:Subject:MIME-Version:Content-Type:Message-ID:Date;
From: ... <...@posthog.com>
Reply-To: security@posthog.com
Return-Path: ...@feedback.posthog.com
```

| Kontrollpunkt | Funn | Vurdering |
|---|---|---|
| DKIM | `dkim=pass` med `header.d=posthog.com`; signaturen dekker `From`, `Reply-To`, `Subject`, `Date` og `Message-ID` | Meldingen ble signert med en nøkkel der den offentlige delen er publisert i DNS for `posthog.com`. Domenet samsvarer med avsenderdomenet (alignment). |
| DKIM-selector | `ko7criftaufkxyak4pe4mulhgiqmgb6e._domainkey.posthog.com` er en CNAME til `…dkim.amazonses.com` | Easy DKIM fra Amazon SES: Bare den som administrerer DNS-sonen `posthog.com` kan opprette denne oppføringen. |
| SPF | `spf=pass` for `feedback.posthog.com`; SPF-posten er `v=spf1 include:amazonses.com -all` | Konvoluttavsenderen er et underdomene av `posthog.com`, noe som er tilstrekkelig for alignment i modusen `aspf=r`. |
| DMARC | `dmarc=pass`; policyen for `posthog.com` er `p=quarantine; sp=reject` | En forfalsket melding med avsender `posthog.com` ville ikke bestått DMARC-kontrollen og ville blitt flyttet til karantene. |
| Innleverende server | `54.240.14.43`, PTR `a14-43.smtp-out.amazonses.com`, navnet løses igjen til samme IP | Utsendelse via Amazon SES, region `us-east-1` (fra `Message-ID` og `Feedback-ID`). |
| Tidsstempel | DKIM `t=1796764362` tilsvarer 8. desember 2026, 21:12:42 UTC, identisk med `Date`-headeren; levering ett sekund senere | ingen avvik |
| Svaradresse | `Reply-To: security@posthog.com` | Svar går til PostHog og ikke til et fremmed domene. |
| Lenker | alle lenker peker til `app.posthog.com` og `posthog.com` | ingen henvisning til et fremmed domene |
| Exchange Online | `compauth=pass reason=100`, `SCL:1`, `SFV:NSPM` | klassifisert av Microsoft som autentisert og ikke som spam |

Resultatet: E-posten ble sendt via PostHogs utsendelsesinfrastruktur og signert med DKIM-nøkkelen for domenet `posthog.com`. Den er ikke phishing. Headerkontrollen beviser meldingsopprinnelsen, men ikke det beskrevne hendelsesforløpet; der forblir PostHog den eneste kilden.

## Hva som kan etterprøves offentlig

I det offentlige repositoriet `PostHog/posthog` er flere endringer i Data Warehouse-kildene synlige rundt det oppgitte tidspunktet for rettingen. De passer tidsmessig og innholdsmessig med varslingen. PostHog etablerer selv ingen sammenheng; koblingen er min vurdering.

| Tid (UTC) | Endring |
|---|---|
| 3. desember 2026 | FreeTDS publiserer to rådgivninger om minnefeil ved behandling av serversvar, rettet i versjon 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| 6. desember 2026, 18:26 | PR #148798: Flagg som gjør det mulig å pause alle synkroniseringer av en kildetype |
| 7. desember 2026, 10:08 | PR #148862: MSSQL-kilden bruker nå `python-tds` i stedet for `pymssql` og FreeTDS |
| 7. desember 2026, 15:31 | PR #149029: strengere håndtering av MSSQL-forbindelser |
| 8. desember 2026, 22:56 | PR #149766: Hemmeligheten til en kilde må angis på nytt når URL eller port endres |

FreeTDS er C-biblioteket som `pymssql` bruker til å kommunisere med Microsoft SQL Server. Rådgivningen GHSA-p7hq-f8v8-57jp beskriver en lesetilgang utenfor bufferen som en preparert server kan utløse. Dette samsvarer med mønsteret PostHog beskriver. Om det er nøyaktig denne feilen, er ikke bekreftet.

## Hvilke nøkler som er berørt

PostHog har to typer nøkler som ofte forveksles.

| Nøkkel | Prefiks | Formål | Berørt av tilbakestillingen |
|---|---|---|---|
| Project API Key | `phc_` | sende events; står i snippeten for nettstedet eller appen og er offentlig synlig | nei |
| Personal API Key | `phx_` | lese- og skrivetilgang til API-et på vegne av en bruker, begrenset av scopes | ja, hvis den ble brukt i den aktuelle perioden |

Hvilken skade en lekket Personal API Key kan muliggjøre, avhenger av scopes. En nøkkel med ett enkelt lesende scope tillater bare disse forespørslene. En nøkkel med full tilgang tillater alt brukeren selv har rett til, inkludert endringer i prosjekter, medlemmer og Feature Flags.

## Tiltak

1. **Kontroller nøkler i PostHog:** Under Settings, Personal API keys ser du hvilke nøkler som finnes, og når de sist ble brukt. Slett nøkler du ikke lenger kan knytte til noe.
2. **Kartlegg brukssteder:** Søk etter alle steder der en Personal API Key er lagret: CI-secrets, secret-lagre på skyplattformer, `.env`-filer, skript på servere, BI-verktøy og integrasjoner fra tredjeparter.
3. **Opprett en ny nøkkel med minimalt scope:** Begrens den nye nøkkelen til scopene og prosjektene som den aktuelle integrasjonen faktisk trenger. PostHog viser verdien bare én gang. Legg den direkte inn i secret-lageret og ikke i koden.
4. **Test integrasjonen:** En tilbakestilt nøkkel blir avvist av API-et med status 401. Kontroller etter utskiftingen at hver integrasjon mottar data igjen.
5. **Kontroller Activity Log:** Gå gjennom tiden siden 16. november 2026 for endringer du ikke kan knytte til noe: nye medlemmer, nye Personal API Keys, endrede Destinations eller eksporter.
6. **Endre tilgangsdata for tilknyttede datakilder:** Hvis du har tilknyttet eksterne datakilder i Data Warehouse, må du endre passordene og nøklene deres. Disse tilgangsdataene lagres hos PostHog og hører til dataene som behandles i forespørsler.

## Oppdag stille feil

En tilbakestilt nøkkel blir ikke alltid oppdaget umiddelbart. Integrasjoner som bare genererer en melding ved et bestemt resultat, gir ikke lenger noen melding med en ugyldig nøkkel, og dette kan ikke skilles fra en periode uten funn. Kontroller derfor for hver planlagte jobb som bruker PostHog-API-et, om en autentiseringsfeil (status 401 eller 403) utløser et eget varsel. En leverandør kan når som helst tilbakekalle en nøkkel, enten på grunn av en hendelse, en oppdaget lekkasje eller en utløpsdato.

## Personvernrettslig vurdering (Sveits)

PostHog er databehandler i denne konstellasjonen. Etter art. 24 nr. 3 i personvernloven (DSG) skal databehandleren melde et brudd på datasikkerheten til den behandlingsansvarlige så raskt som mulig. Med varslingen oppfyller PostHog denne plikten.

Den behandlingsansvarlige må selv vurdere om melding til EDÖB er nødvendig. Art. 24 nr. 1 DSG krever dette dersom bruddet sannsynligvis medfører høy risiko for personligheten eller de grunnleggende rettighetene til de berørte personene. Avgjørende er dataene som nøkkelen kunne gi tilgang til, og om det finnes indikasjoner på tilgang. Dokumenter vurderingen skriftlig med dato og begrunnelse. For behandlingsansvarlige som i tillegg er underlagt GDPR, gjelder art. 33 GDPR med fristen på 72 timer og en lavere meldingsterskel.

## Kilder

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): Liste over publiserte rådgivninger; hendelsen er ikke oppført der per 9. desember 2026.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personal API Keys, scopes og autentisering.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): Fremgangsmåte som PostHog bruker for å tilbakekalle oppdagede nøkler og informere eieren.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): Lesing og skriving utenfor grensen ved behandling av Compute Results, rettet i 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): Stack-skriving ved NUMERIC-verdier med presisjon 75 til 77, rettet i 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): Flagg for å pause alle synkroniseringer av en kildetype.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): Bytte av MSSQL-kilden fra pymssql og FreeTDS til python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): strengere håndtering av MSSQL-forbindelser.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): ny angivelse av hemmeligheten ved endret URL eller port for en kilde.

10.  [Fedlex: Personvernloven (DSG), art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): Melding av brudd på datasikkerheten.
