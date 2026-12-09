---
title: "PostHog återställer personliga API-nycklar: kontrollera avisering, ersätt nyckel, upptäck driftstopp"
navTitle: "Återställning av PostHog-nyckel"
description: "PostHog informerar kunder om en säkerhetsincident och återställer personliga API-nycklar i förebyggande syfte. Något offentligt meddelande från tillverkaren saknas fortfarande. Artikeln skiljer informationen i aviseringen från det som kan verifieras offentligt och beskriver stegen: kontrollera aviseringen, inventera nycklar, skapa nya med minsta möjliga omfattning och synliggöra tysta driftstopp i automatiseringar."
date: "2026-12-09"
kategorie: "Cloudflare"
timeToRead: "7 min lästid"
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
slug: "posthog-aterstaller-personliga-api-nycklar-kontrollera-avisering-ersatt-nyckel-upptack"
translationId: article-23be33056892c527
translationOf: posthog-api-key-reset
url: https://rafaelpfister.ch/sv/blog/posthog-aterstaller-personliga-api-nycklar-kontrollera-avisering-ersatt-nyckel-upptack
translationSourceHash: 37db4b8741ad1d1e3fb57c615c1c9c481b53eb911c0b083c0e5dbf3fbef32135
translationModel: gpt-5.6-terra
translatedAt: 2026-12-09T09:44:08.949Z
translationReview: required
---

# PostHog återställer personliga API-nycklar: kontrollera avisering, ersätt nyckel, upptäck driftstopp

PostHog har sedan början av december 2026 skickat säkerhetsmeddelanden till kunder och återställer personliga API-nycklar i förebyggande syfte. Jag har också fått aviseringen: hos mig hämtar en Cloudflare Worker webbanalysdata via Query API en gång per dag, och just den nyckeln berörs. Jag har inte hittat något offentligt meddelande från PostHog om incidenten fram till den 9 december 2026. Uppgifterna nedan kommer därför från kundaviseringen och är märkta som sådana.

## Det viktigaste i korthet

| Egenskap | Uppgift |
|---|---|
| Källa | Kundavisering från PostHog via e-post, intern identifierare INC-1107; inget offentligt advisory (status 9 december 2026) |
| Incident enligt PostHog | Den 16 november 2026 kunde en angripare, via ett fel i ett bibliotek med öppen källkod, läsa små delar av arbetsminnet på PostHog-servrar |
| Möjligen berörda | Personliga API-nycklar och ytterligare data från förfrågningar som behandlades vid den tidpunkten; inloggningssessioner som nu har löpt ut |
| Åtgärdat enligt PostHog | på alla berörda tjänster senast den 6 december 2026, 21:29 UTC |
| Indikationer på läckage | enligt PostHog inga, varken för nycklar eller för händelser eller andra produktdata |
| Följd för kunder | återställda personliga API-nycklar är ogiltiga; automatiseringar som använder dem misslyckas tills en ny nyckel har lagts in |
| Inte berörd | projektnyckeln (`phc_…`) i spårningssnutten; den är offentlig och avsedd endast för att skicka händelser |

## Vad PostHog meddelar

Enligt aviseringen använder PostHog ett bibliotek med öppen källkod för att ansluta till kundernas databaser. Ett fel i detta bibliotek gjorde det möjligt för en databas som kontrollerades av angriparen att läsa små delar av arbetsminnet på PostHog-servrarna. I detta minne kan personliga API-nycklar och ytterligare data från förfrågningar som behandlades samtidigt ha funnits. Enligt PostHog har angriparens konton spärrats och alla nycklar som användes under den aktuella perioden återställs. Ett separat e-postmeddelande ska följa för varje återställd nyckel.

PostHog rekommenderar tre steg: ersätt återställda nycklar, ändra lösenord och nycklar för anslutna datakällor i förebyggande syfte och kontrollera organisationens Activity Log efter okända ändringar.

Biblioteket, ett CVE-nummer och antalet berörda kunder nämns inte i aviseringen. Incidenten finns ännu inte med på sidan Security Advisories i PostHog-handboken.

## Vad som kan verifieras offentligt

I det offentliga arkivet `PostHog/posthog` syns flera ändringar kring den angivna tidpunkten för åtgärden i datalagrets källor. De passar tidsmässigt och innehållsmässigt med aviseringen. PostHog etablerar själv inget samband; kopplingen är min bedömning.

| Tid (UTC) | Ändring |
|---|---|
| 3 december 2026 | FreeTDS publicerar två advisories om minnesfel vid behandling av serversvar, åtgärdade i version 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| 6 december 2026, 18:26 | PR #148798: Flagga som gör det möjligt att pausa alla synkroniseringar av en källtyp |
| 7 december 2026, 10:08 | PR #148862: MSSQL-källan använder nu `python-tds` i stället för `pymssql` och FreeTDS |
| 7 december 2026, 15:31 | PR #149029: strängare hantering av MSSQL-anslutningar |
| 8 december 2026, 22:56 | PR #149766: En källas hemlighet måste anges på nytt om URL eller port ändras |

FreeTDS är C-biblioteket genom vilket `pymssql` kommunicerar med Microsoft SQL Server. Advisory GHSA-p7hq-f8v8-57jp beskriver en läsning utanför bufferten som en preparerad server kan utlösa. Det motsvarar mönstret som PostHog beskriver. Det är inte bekräftat att det rör sig om just detta fel.

## Kontrollera aviseringen innan du agerar

Ett e-postmeddelande med innehållet ”säkerhetsincident, förnya API-nycklar” är också en vanlig phishing-mall. Så länge tillverkaren inte bekräftar incidenten offentligt går äktheten bara att kontrollera i själva e-postmeddelandet och i applikationen.

- **Kontrollera headers:** Avsändardomänen måste vara `posthog.com`, och DKIM och DMARC måste godkännas (`dkim=pass`, `dmarc=pass` i headern `Authentication-Results`).
- **Använd inte länkar i e-postmeddelandet:** Öppna PostHog via ditt bokmärke (`eu.posthog.com` eller `us.posthog.com`) och logga in där.
- **Kontrollera status i applikationen:** Under Settings, Personal API keys syns vilka nycklar som finns och när de senast användes. En återställd nyckel är inte längre giltig där.

Ange aldrig en nyckel eller ett lösenord i ett formulär som du har nått via en länk i ett e-postmeddelande. En ny nyckel skapas uteslutande i PostHog-applikationen.

## Vilka nycklar som berörs

PostHog har två typer av nycklar som ofta förväxlas.

| Nyckel | Prefix | Syfte | Berörs av återställningen |
|---|---|---|---|
| Project API Key | `phc_` | Skicka händelser; finns i spårningssnutten och är synlig i webbläsaren | nej |
| Personal API Key | `phx_` | Läs- och skrivåtkomst till API:et i en användares namn, begränsad av scopes | ja, om den användes under den aktuella perioden |

Vilken skada som skulle vara möjlig med en läckt personlig API-nyckel beror på dess scopes. En nyckel med endast scopet `query:read` tillåter frågor mot data för de delade projekten, men inga ändringar av projekt, användare eller feature flags. En nyckel med full åtkomst tillåter allt som användaren själv får göra.

## Åtgärder

### 1. Inventera nycklar

Sök efter alla ställen där en personlig API-nyckel är lagrad: Secrets för Cloudflare Workers, GitHub Actions-secrets, CI-variabler, `.env`-filer, skript på servrar, BI-verktyg. I koden kan du söka efter variabelns namn; själva värdet bör bara finnas i hemlighetslagringen.

```powershell
npx wrangler secret list
```

```powershell
gh secret list --repo <owner>/<repo>
```

I mitt fall var det exakt ett ställe: en hemlighet på en Worker.

### 2. Skapa en ny nyckel med minsta möjliga scope

Skapa en ny nyckel i PostHog under Settings, Personal API keys. Begränsa den till de scopes som automatiseringen faktiskt behöver och till de projekt den läser. För en ren utvärdering via Query API räcker `query:read`. PostHog visar värdet bara en gång.

Ta sedan bort alla gamla nycklar som du inte längre kan koppla till något.

### 3. Ersätt hemligheten och testa

I en Cloudflare Worker skrivs hemligheten över utan att någon ny driftsättning av koden behövs. Wrangler frågar efter värdet interaktivt, så det hamnar inte i shell-historiken.

```powershell
npx wrangler secret put POSTHOG_PERSONAL_API_KEY
```

En minimal fråga mot Query API visar om den nya nyckeln fungerar:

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
<summary>Förklaring av alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `Method` | HTTP-metod; Query API förväntar sig `POST` |
| `Uri` | Query API:s slutpunkt; `eu.posthog.com` för EU-molnet, `us.posthog.com` för USA-molnet, samt det numeriska projekt-ID:t |
| `Headers` | Den personliga API-nyckeln som Bearer-token; läses här från en miljövariabel så att den inte står i skriptet |
| `ContentType` | API:et förväntar sig JSON |
| `Body` | En HogQL-fråga utan dataåtkomst (`select 1`) som endast kontrollerar autentisering och scope |

</details>

En giltig nyckel ger ett resultat med värdet `1`. En återställd nyckel ger status 401, och en nyckel utan rätt scope ger 403.

### 4. Kontrollera Activity Log och datakällor

Kontrollera organisationens Activity Log för tiden sedan den 16 november 2026 efter ändringar som du inte kan koppla till något: nya medlemmar, nya personliga API-nycklar, ändrade destinations eller exporter. Om du har anslutit externa datakällor i Data Warehouse, ändra deras lösenord och nycklar. Dessa inloggningsuppgifter lagras hos PostHog och hör till de data som behandlas i förfrågningar.

## Gör tysta driftstopp synliga

Återställningen gjorde mig uppmärksam på en svaghet i den egna automatiseringen. Workern skickar bara e-post när utvärderingen innehåller något rapporteringsvärt. Ett fel i frågan skrevs bara till loggen. Med en ogiltig nyckel skulle Workern alltså inte längre ha skickat e-post, och det skulle inte gå att skilja från en dag utan några resultat.

Ändringen är liten: Om den schemalagda körningen misslyckas skickar Workern ett kort e-postmeddelande med felmeddelandet. Vid status 401 eller 403 står det i ämnesraden att nyckeln är ogiltig.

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

Detta gäller varje automatisering som normalt inte rapporterar något: Ett autentiseringsfel behöver en egen avisering. En leverantör kan när som helst återkalla en nyckel, oavsett om det beror på en incident, en upptäckt läcka eller ett utgångsdatum.

## Dataskyddsrättslig bedömning (Schweiz)

PostHog är i denna konstellation personuppgiftsbiträde. Enligt artikel 24.3 i dataskyddslagen (DSG) ska personuppgiftsbiträdet så snart som möjligt anmäla en överträdelse av datasäkerheten till den personuppgiftsansvarige. Genom aviseringen uppfyller PostHog denna skyldighet.

Den personuppgiftsansvarige, alltså operatören av webbplatsen eller applikationen, måste själv bedöma om en anmälan till EDÖB är nödvändig. Artikel 24.1 DSG kräver detta om överträdelsen sannolikt leder till en hög risk för de berörda personernas personlighet eller grundläggande rättigheter. Avgörande är vilka data som kunde nås med nyckeln och om det finns tecken på åtkomst. För pseudonymiserade webbanalysdata utan indikation på läckage föreligger vanligtvis ingen hög risk. Dokumentera bedömningen skriftligt med datum och motivering. För personuppgiftsansvariga som även omfattas av GDPR gäller artikel 33 GDPR med en frist på 72 timmar och en lägre anmälningströskel.

## Källor

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): Lista över publicerade advisories; incidenten finns inte med där den 9 december 2026.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personliga API-nycklar, scopes och autentisering.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): Förfarande genom vilket PostHog återkallar identifierade nycklar och informerar ägaren.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): Läsning och skrivning utanför gränserna vid behandling av Compute Results, åtgärdat i 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): Stackskrivning vid NUMERIC-värden med precision 75 till 77, åtgärdat i 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): Flagga för att pausa alla synkroniseringar av en källtyp.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): Byte av MSSQL-källan från pymssql och FreeTDS till python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): Strängare hantering av MSSQL-anslutningar.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): Ny inmatning av hemligheten när en källas URL eller port ändras.

10.  [Cloudflare Docs: Secrets](https://developers.cloudflare.com/workers/configuration/secrets/): Ange och lista Secrets för Workers.

11.  [Fedlex: Datenschutzgesetz (DSG), Art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): Anmälan av överträdelser av datasäkerheten.
