---
title: "PostHog tilbakestiller Personal API Keys: Kontroller varselet, erstatt nøkkelen, oppdag driftsavbrudd"
navTitle: "Tilbakestilling av PostHog-nøkkel"
description: "PostHog informerer kunder om en sikkerhetshendelse og tilbakestiller Personal API Keys som et føre-var-tiltak. En offentlig uttalelse fra leverandøren mangler fortsatt. Artikkelen skiller mellom opplysningene i varselet og det som kan etterprøves offentlig, og beskriver trinnene: kontroller varselet, kartlegg nøkler, opprett nye med minimalt scope og gjør stille feil i automatiseringer synlige."
date: "2026-12-09"
kategorie: "Cloudflare"
timeToRead: "7 min lesetid"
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
slug: "posthog-tilbakestiller-personal-api-keys-kontroller-varselet-erstatt-nokkelen-oppdag"
translationId: article-23be33056892c527
translationOf: posthog-api-key-reset
url: https://rafaelpfister.ch/no/blog/posthog-tilbakestiller-personal-api-keys-kontroller-varselet-erstatt-nokkelen-oppdag
translationSourceHash: 37db4b8741ad1d1e3fb57c615c1c9c481b53eb911c0b083c0e5dbf3fbef32135
translationModel: gpt-5.6-terra
translatedAt: 2026-12-09T09:44:43.079Z
translationReview: automatic
---

# PostHog tilbakestiller Personal API Keys: Kontroller varselet, erstatt nøkkelen, oppdag driftsavbrudd

PostHog har siden begynnelsen av desember 2026 sendt sikkerhetsvarsler til kunder og tilbakestiller Personal API Keys som et føre-var-tiltak. Jeg har også mottatt varselet: Hos meg henter en Cloudflare Worker webanalysedata én gang daglig via Query API, og nettopp denne nøkkelen er berørt. Jeg har ikke funnet noen offentlig uttalelse fra PostHog om hendelsen per 9. desember 2026. Opplysningene nedenfor stammer derfor fra kundevarselet og er merket som sådan.

## Det viktigste kort fortalt

| Kjennetegn | Opplysning |
|---|---|
| Kilde | Kundevarsel fra PostHog via e-post, intern referanse INC-1107; ingen offentlig rådgivning (per 9. desember 2026) |
| Hendelse ifølge PostHog | Den 16. november 2026 kunne en angriper lese små deler av arbeidsminnet på PostHog-servere via en feil i et åpen kildekode-bibliotek |
| Mulig berørt | Personal API Keys og andre data fra forespørsler som ble behandlet på det aktuelle tidspunktet; innloggingsøkter som nå er utløpt |
| Utbedret ifølge PostHog | på alle berørte tjenester innen 6. desember 2026 kl. 21:29 UTC |
| Tegn på eksfiltrering | ifølge PostHog ingen, verken for nøkler, hendelser eller andre produktdata |
| Konsekvens for kunder | tilbakestilte Personal API Keys er ugyldige; automatiseringer som bruker dem, feiler til en ny nøkkel er lagret |
| Ikke berørt | prosjektnøkkelen (`phc_…`) i sporingssnutten; den er offentlig og bare ment for å sende hendelser |

## Hva PostHog opplyser

Ifølge varselet bruker PostHog et åpen kildekode-bibliotek for å opprette forbindelser til kundenes databaser. En feil i dette biblioteket gjorde det mulig for en database kontrollert av angriperen å lese små deler av arbeidsminnet på PostHog-serverne. Dette minnet kunne inneholde Personal API Keys og andre data fra forespørsler som ble behandlet samtidig. PostHog opplyser at de har sperret angriperens kontoer og tilbakestiller alle nøkler som ble brukt i det aktuelle tidsrommet. Det skal sendes en egen e-post for hver tilbakestilte nøkkel.

PostHog anbefaler tre tiltak: erstatt tilbakestilte nøkler, endre passord og nøkler for tilkoblede datakilder som et føre-var-tiltak, og kontroller organisasjonens Activity Log for ukjente endringer.

Biblioteket, et CVE-nummer og antallet berørte kunder er ikke nevnt i varselet. Hendelsen er foreløpig ikke oppført på siden Security Advisories i PostHog-håndboken.

## Hva som kan etterprøves offentlig

I det offentlige repositoriet `PostHog/posthog` er flere endringer i Data Warehouse-kildene synlige rundt det oppgitte tidspunktet for utbedringen. De passer tidsmessig og innholdsmessig med varselet. PostHog selv etablerer ingen sammenheng; koblingen er min vurdering.

| Tid (UTC) | Endring |
|---|---|
| 3. desember 2026 | FreeTDS publiserer to advisories om minnefeil ved behandling av serversvar, utbedret i versjon 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| 6. desember 2026, 18:26 | PR #148798: Flagg som gjør det mulig å sette alle synkroniseringer av en kildetype på pause |
| 7. desember 2026, 10:08 | PR #148862: MSSQL-kilden bruker nå `python-tds` i stedet for `pymssql` og FreeTDS |
| 7. desember 2026, 15:31 | PR #149029: strengere håndtering av MSSQL-forbindelser |
| 8. desember 2026, 22:56 | PR #149766: Hemmeligheten til en kilde må angis på nytt når URL eller port endres |

FreeTDS er C-biblioteket som `pymssql` bruker for å kommunisere med Microsoft SQL Server. Advisoret GHSA-p7hq-f8v8-57jp beskriver en lesing utenfor buffergrensen som en manipulert server kan utløse. Det tilsvarer mønsteret som PostHog beskriver. Det er ikke bekreftet at det gjelder akkurat denne feilen.

## Kontroller varselet før du handler

En e-post med innholdet «Sikkerhetshendelse, vennligst forny API Keys» er også en vanlig phishing-mal. Så lenge leverandøren ikke offentlig bekrefter hendelsen, kan ektheten bare kontrolleres i selve e-posten og i applikasjonen.

- **Kontroller headerne:** Avsenderdomenet må være `posthog.com`, og DKIM og DMARC må bestå (`dkim=pass`, `dmarc=pass` i headeren `Authentication-Results`).
- **Ikke bruk lenker fra e-posten:** Åpne PostHog via bokmerket ditt (`eu.posthog.com` eller `us.posthog.com`) og logg inn der.
- **Se statusen i applikasjonen:** Under Settings, Personal API keys ser du hvilke nøkler som finnes og når de sist ble brukt. En tilbakestilt nøkkel er ikke lenger gyldig der.

Oppgi aldri en nøkkel eller et passord i et skjema du har kommet til via en lenke i en e-post. En ny nøkkel opprettes utelukkende i PostHog-applikasjonen.

## Hvilke nøkler som er berørt

PostHog har to typer nøkler som ofte forveksles.

| Nøkkel | Prefiks | Formål | Berørt av tilbakestillingen |
|---|---|---|---|
| Project API Key | `phc_` | Sende hendelser; ligger i sporingssnutten og er synlig i nettleseren | nei |
| Personal API Key | `phx_` | Lese- og skrivetilgang til API-et på vegne av en bruker, begrenset av scopes | ja, hvis den ble brukt i det aktuelle tidsrommet |

Hvilken skade en eksfiltrert Personal API Key kan føre til, avhenger av scopene. En nøkkel med bare scopet `query:read` tillater spørringer mot dataene i de delte prosjektene, men ingen endringer i prosjekter, brukere eller Feature Flags. En nøkkel med full tilgang tillater alt brukeren selv har rett til.

## Tiltak

### 1. Kartlegg nøkler

Finn alle steder der en Personal API Key er lagret: Secrets for Cloudflare Workers, GitHub Actions-secrets, CI-variabler, `.env`-filer, skript på servere, BI-verktøy. I koden kan du søke etter variabelnavnet; selve verdien bør bare ligge i Secret-lageret.

```powershell
npx wrangler secret list
```

```powershell
gh secret list --repo <owner>/<repo>
```

I mitt tilfelle var det nøyaktig ett sted: et Secret i en Worker.

### 2. Opprett en ny nøkkel med minimalt scope

Opprett en ny nøkkel i PostHog under Settings, Personal API keys. Begrens den til scopene automatiseringen faktisk trenger, og til prosjektene den leser fra. For ren analyse via Query API er `query:read` tilstrekkelig. PostHog viser verdien bare én gang.

Slett deretter alle gamle nøkler du ikke lenger kan knytte til noe.

### 3. Erstatt Secret og test

I en Cloudflare Worker overskrives Secret uten at det er nødvendig med en ny utrulling av koden. Wrangler ber om verdien interaktivt, slik at den ikke vises i shell-historikken.

```powershell
npx wrangler secret put POSTHOG_PERSONAL_API_KEY
```

En minimal spørring mot Query API viser om den nye nøkkelen fungerer:

```powershell
$params = @{
  Method      = "Post"
  Uri         = "https://eu.posthog.com/api/projects/<Projekt-ID>/query/"
  Headers     = @{ Authorization = "Bearer $env:POSTHOG_PERSONAL_API_KEY" }
  ContentType = "application/json"
  Body        = '{"query":{"kind":"HogQLQuery","query":"select 1"}}'
}
Invoke-RestMethod @params
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `Method` | HTTP-metode; Query API forventer `POST` |
| `Uri` | Endepunkt for Query API; `eu.posthog.com` for EU-skyen, `us.posthog.com` for USA-skyen, samt den numeriske prosjekt-ID-en |
| `Headers` | Personal API Key som Bearer-token; leses her fra en miljøvariabel slik at den ikke står i skriptet |
| `ContentType` | API-et forventer JSON |
| `Body` | En HogQL-spørring uten datatilgang (`select 1`), som bare kontrollerer autentisering og scope |

</details>

En gyldig nøkkel returnerer et resultat med verdien `1`. En tilbakestilt nøkkel returnerer status 401, og en nøkkel uten passende scope returnerer 403.

### 4. Kontroller Activity Log og datakilder

Kontroller organisasjonens Activity Log for tiden siden 16. november 2026 for endringer du ikke kan knytte til noe: nye medlemmer, nye Personal API Keys, endrede Destinations eller eksporter. Hvis du har koblet eksterne datakilder til Data Warehouse, må du endre passordene og nøklene deres. Disse tilgangsdataene lagres hos PostHog og hører til dataene som behandles i forespørsler.

## Gjør stille feil synlige

Tilbakestillingen gjorde meg oppmerksom på en svakhet i min egen automatisering. Workeren sender bare en e-post når analysen inneholder noe som er verdt å melde. En feil i spørringen ble bare skrevet til loggen. Med en ugyldig nøkkel ville Workeren altså ikke lenger sendt e-post, og det ville ikke vært mulig å skille fra en dag uten funn.

Endringen er liten: Hvis den planlagte kjøringen feiler, sender Workeren en kort e-post med feilmeldingen. Ved status 401 eller 403 står det i emnefeltet at nøkkelen er ugyldig.

```ts
ctx.waitUntil(
  runDigest(env).catch(async (err) => {
    console.error("digest failed:", err);
    await reportFailure(env, err).catch((e) =>
      console.error("failure mail failed:", e),
    );
  }),
);
```

Dette gjelder enhver automatisering som normalt ikke melder noe: Et autentiseringsavbrudd trenger sitt eget varsel. En leverandør kan når som helst tilbakekalle en nøkkel, enten på grunn av en hendelse, en oppdaget lekkasje eller en utløpsdato.

## Vurdering etter personvernlovgivningen (Sveits)

PostHog er databehandler i denne konstellasjonen. Etter art. 24 nr. 3 i personvernloven (DSG) skal databehandleren så raskt som mulig melde et brudd på datasikkerheten til behandlingsansvarlig. Med varselet oppfyller PostHog denne plikten.

Den behandlingsansvarlige, altså operatøren av nettstedet eller applikasjonen, må selv vurdere om melding til EDÖB er nødvendig. Art. 24 nr. 1 DSG krever dette dersom bruddet sannsynligvis medfører høy risiko for de berørte personenes personlighet eller grunnleggende rettigheter. Avgjørende er dataene som var tilgjengelige med nøkkelen, og om det finnes tegn på tilgang. For pseudonyme webanalysedata uten tegn på eksfiltrering foreligger det som regel ingen høy risiko. Dokumenter vurderingen skriftlig med dato og begrunnelse. For behandlingsansvarlige som i tillegg er underlagt GDPR, gjelder art. 33 GDPR med en frist på 72 timer og en lavere terskel for melding.

## Kilder

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): Liste over publiserte advisories; hendelsen var ikke oppført der 9. desember 2026.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personal API Keys, scopes og autentisering.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): Fremgangsmåte som PostHog bruker for å tilbakekalle oppdagede nøkler og informere eieren.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): Lesing og skriving utenfor buffergrensen ved behandling av Compute Results, utbedret i 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): Stack-skriving ved NUMERIC-verdier med presisjon 75 til 77, utbedret i 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): Flagg for å sette alle synkroniseringer av en kildetype på pause.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): Overgang for MSSQL-kilden fra pymssql og FreeTDS til python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): strengere håndtering av MSSQL-forbindelser.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): ny inntasting av Secret ved endret URL eller port for en kilde.

10.  [Cloudflare Docs: Secrets](https://developers.cloudflare.com/workers/configuration/secrets/): Angi og liste opp Secrets for Workers.

11.  [Fedlex: Personvernloven (DSG), art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): Melding av brudd på datasikkerheten.
