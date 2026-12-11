---
title: "PostHog återställer Personal API Keys: e-posthuvud kontrollerat, meddelandet är äkta"
navTitle: "PostHog Key-återställning"
description: "PostHog informerar kunder via e-post om en säkerhetsincident och återställer Personal API Keys i förebyggande syfte. Ett offentligt meddelande från tillverkaren saknas fortfarande. Granskningen av e-posthuvudet visar: SPF, DKIM och DMARC godkänns för posthog.com, meddelandet är äkta. Artikeln innehåller ordalydelsen, headeranalysen, de offentligt spårbara ändringarna i PostHog-repositoriet och de nödvändiga stegen."
date: "2026-12-09"
kategorie: "Säkerhetsbrister"
timeToRead: "7 min läsning"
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
slug: "posthog-aterstaller-personal-api-keys-e-posthuvud-kontrollerat-meddelandet-ar-akta"
translationId: article-23be33056892c527
translationOf: posthog-api-key-reset
url: https://rafaelpfister.ch/sv/blog/posthog-aterstaller-personal-api-keys-e-posthuvud-kontrollerat-meddelandet-ar-akta
translationSourceHash: 7747bb6bb9e0c161f4ff7d429bee7eabae06ba4b8509f86c23899b43bd986bae
translationModel: gpt-5.6-terra
translatedAt: 2026-12-10T03:22:14.987Z
translationReview: required
---

# PostHog återställer Personal API Keys: e-posthuvud kontrollerat, meddelandet är äkta

PostHog har sedan den 8 december 2026 skickat säkerhetsmeddelanden till kunder och återställer Personal API Keys i förebyggande syfte. Jag har fått ett sådant meddelande och kontrollerat dess header: e-postmeddelandet kommer bevisligen från PostHogs sändningsinfrastruktur. Jag har inte hittat något offentligt meddelande från tillverkaren om incidenten fram till den 9 december 2026. Uppgifterna om incidenten kommer därför från kundmeddelandet och är markerade som sådana.

## Det viktigaste i korthet

| Egenskap | Uppgift |
|---|---|
| Källa | Kundmeddelande från PostHog via e-post den 8 december 2026, intern identifierare INC-1107; inget offentligt advisory (status 9 december 2026) |
| Äkthet | SPF, DKIM och DMARC godkänns för `posthog.com`; skickat via Amazon SES, svarsadress hos PostHogs säkerhetsteam |
| Incident enligt PostHog | Den 16 november 2026 kunde en angripare via ett fel i ett open source-bibliotek läsa små delar av arbetsminnet på PostHog-servrar |
| Möjligen berört | Personal API Keys och andra data från förfrågningar som behandlades vid tidpunkten; inloggningssessioner som numera har löpt ut |
| Åtgärdat enligt PostHog | på alla berörda tjänster senast den 6 december 2026, 21:29 UTC |
| Indikationer på läckage | enligt PostHog inga, varken för keys eller för events, Session Recordings eller andra produktdata |
| Konsekvens för kunder | återställda Personal API Keys är ogiltiga; integrationer som använder dem misslyckas tills en ny key har lagts in |
| Inte berört | Project API Key (`phc_…`); den är offentlig och endast avsedd för att skicka events |

## Meddelandet i sin helhet

![Säkerhetsmeddelande från PostHog via e-post med titeln «We're resetting your API key»: Den 16 november ska en angripare ha läst små delar av serverarbetsminnet via ett fel i ett tredjepartsbibliotek, Personal API Key återställs i förebyggande syfte, felet ska ha åtgärdats senast den 6 december 21:29 UTC](../images/posthog-key-reset-mail.png)

## Vad PostHog meddelar

Enligt meddelandet använder PostHog ett open source-bibliotek för att upprätta anslutningar till kunders databaser. Ett fel i detta bibliotek gjorde det möjligt för en databas som kontrollerades av angriparen att läsa små delar av arbetsminnet på PostHog-servrarna. Personal API Keys och andra data från samtidigt behandlade förfrågningar kan ha funnits i detta minne. PostHog uppger att de har spärrat angriparens konton och återställer alla keys som användes under den aktuella perioden. Ett separat e-postmeddelande ska följa för varje återställd key.

PostHog rekommenderar tre steg: ersätt återställda keys, ändra lösenord och keys för anslutna datakällor i förebyggande syfte samt kontrollera organisationens Activity Log för okända ändringar.

Biblioteket, ett CVE-nummer och antalet berörda kunder nämns inte i meddelandet. Incidenten finns ännu inte med på sidan för Security Advisories i PostHog-handboken.

## Är e-postmeddelandet äkta? Kontroll av e-posthuvudet

Ett e-postmeddelande med innehållet «säkerhetsincident, förnya API Keys» är också en vanlig phishing-mall. Så länge tillverkaren inte bekräftar incidenten offentligt går äktheten endast att kontrollera genom headern och i själva applikationen. De relevanta raderna från meddelandets header, med mottagare och avsändarperson borttagna:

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

| Kontrollpunkt | Resultat | Bedömning |
|---|---|---|
| DKIM | `dkim=pass` med `header.d=posthog.com`; signaturen omfattar `From`, `Reply-To`, `Subject`, `Date` och `Message-ID` | Meddelandet är signerat med en key vars offentliga del publiceras i DNS för `posthog.com`. Domänen överensstämmer med avsändardomänen (alignment). |
| DKIM-selector | `ko7criftaufkxyak4pe4mulhgiqmgb6e._domainkey.posthog.com` är en CNAME till `…dkim.amazonses.com` | Easy DKIM från Amazon SES: Endast den som hanterar DNS-zonen `posthog.com` kan skapa denna post. |
| SPF | `spf=pass` för `feedback.posthog.com`; SPF-posten är `v=spf1 include:amazonses.com -all` | Kuvertavsändaren är en subdomän till `posthog.com`, vilket räcker för alignment i läget `aspf=r`. |
| DMARC | `dmarc=pass`; policyn för `posthog.com` är `p=quarantine; sp=reject` | Ett förfalskat meddelande med avsändaren `posthog.com` skulle inte ha godkänts i DMARC-kontrollen och skulle ha flyttats till karantän. |
| Inlämnande server | `54.240.14.43`, PTR `a14-43.smtp-out.amazonses.com`, namnet slås åter upp till samma IP-adress | Skickat via Amazon SES, region `us-east-1` (från `Message-ID` och `Feedback-ID`). |
| Tidsstämpel | DKIM `t=1796764362` motsvarar 8 december 2026, 21:12:42 UTC, identiskt med headern `Date`; leverans en sekund senare | inget avvikande |
| Svarsadress | `Reply-To: security@posthog.com` | Svar går till PostHog och inte till en extern domän. |
| Länkar | alla länkar går till `app.posthog.com` och `posthog.com` | ingen hänvisning till en extern domän |
| Exchange Online | `compauth=pass reason=100`, `SCL:1`, `SFV:NSPM` | klassificerat av Microsoft som autentiserat och inte som spam |

Slutsatsen: E-postmeddelandet skickades via PostHogs sändningsinfrastruktur och signerades med DKIM-keyn för domänen `posthog.com`. Det är inte phishing. Headerkontrollen bevisar meddelandets ursprung, men inte det beskrivna händelseförloppet; där förblir PostHog den enda källan.

## Vad som går att följa offentligt

I det offentliga repositoriet `PostHog/posthog` syns flera ändringar av Data Warehouse-källorna kring den angivna tidpunkten för fixen. De passar tidsmässigt och innehållsmässigt med meddelandet. PostHog gör själv ingen koppling; bedömningen är min.

| Tid (UTC) | Ändring |
|---|---|
| 3 december 2026 | FreeTDS publicerar två advisories om minnesfel vid behandling av serversvar, åtgärdade i version 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| 6 december 2026, 18:26 | PR #148798: Flagga som gör det möjligt att pausa alla synkroniseringar för en källtyp |
| 7 december 2026, 10:08 | PR #148862: MSSQL-källan använder nu `python-tds` i stället för `pymssql` och FreeTDS |
| 7 december 2026, 15:31 | PR #149029: striktare hantering av MSSQL-anslutningar |
| 8 december 2026, 22:56 | PR #149766: En källas secret måste anges på nytt om URL eller port ändras |

FreeTDS är C-biblioteket genom vilket `pymssql` kommunicerar med Microsoft SQL Server. Advisory GHSA-p7hq-f8v8-57jp beskriver en läsning utanför bufferten som en preparerad server kan utlösa. Det motsvarar mönstret som PostHog beskriver. Det är inte bekräftat om det rör sig om just detta fel.

## Vilka keys som berörs

PostHog har två typer av keys som ofta förväxlas.

| Key | Prefix | Syfte | Berörs av återställningen |
|---|---|---|---|
| Project API Key | `phc_` | Skicka events; finns i webbplatsens eller appens snippet och är offentligt synlig | nej |
| Personal API Key | `phx_` | Läs- och skrivåtkomst till API:et i en användares namn, begränsad av scopes | ja, om den användes under den aktuella perioden |

Vilken skada en läckt Personal API Key kan medföra beror på dess scopes. En key med ett enda läsande scope tillåter endast dessa frågor. En key med full åtkomst tillåter allt som användaren själv får göra, även ändringar av projekt, medlemmar och Feature Flags.

## Åtgärder

1. **Kontrollera keys i PostHog:** Under Settings, Personal API keys visas vilka keys som finns och när de senast användes. Radera keys som du inte längre kan identifiera.
2. **Inventera användningsställen:** Sök efter alla ställen där en Personal API Key är lagrad: CI-secrets, secret-lagring hos molnplattformar, `.env`-filer, skript på servrar, BI-verktyg och tredjepartsintegrationer.
3. **Skapa en ny key med minsta möjliga scope:** Begränsa den nya keyn till de scopes och projekt som den aktuella integrationen faktiskt behöver. PostHog visar värdet bara en gång. Lägg in det direkt i secret-lagringen och inte i koden.
4. **Testa integrationen:** En återställd key avvisas av API:et med status 401. Kontrollera efter bytet att varje integration åter får data.
5. **Kontrollera Activity Log:** Gå igenom tiden sedan den 16 november 2026 efter ändringar som du inte kan identifiera: nya medlemmar, nya Personal API Keys, ändrade destinations eller exporter.
6. **Ändra inloggningsuppgifter för anslutna datakällor:** Om du har anslutit externa datakällor i Data Warehouse ska du ändra deras lösenord och keys. Dessa inloggningsuppgifter lagras hos PostHog och hör till de data som behandlas i förfrågningar.

## Upptäck tysta fel

En återställd key märks inte alltid omedelbart. Integrationer som endast skapar ett meddelande vid ett visst resultat ger inte längre något meddelande med en ogiltig key, och det går inte att skilja från en period utan resultat. Kontrollera därför för varje schemalagt jobb som använder PostHog-API:et att ett autentiseringsfel (status 401 eller 403) utlöser en egen avisering. En leverantör kan när som helst återkalla en key, oavsett om det beror på en incident, en upptäckt läcka eller ett utgångsdatum.

## Dataskyddsrättslig bedömning (Schweiz)

PostHog är personuppgiftsbiträde i denna konstellation. Enligt artikel 24.3 i dataskyddslagen (DSG) ska personuppgiftsbiträdet så snart som möjligt anmäla en kränkning av datasäkerheten till den personuppgiftsansvarige. Med meddelandet uppfyller PostHog denna skyldighet.

Den personuppgiftsansvarige måste själv bedöma om en anmälan till EDÖB behövs. Artikel 24.1 DSG kräver detta när kränkningen sannolikt medför en hög risk för de berörda personernas personlighet eller grundläggande rättigheter. Avgörande är vilka data som kunde nås med keyn och om det finns indikationer på åtkomst. Dokumentera bedömningen skriftligt med datum och motivering. För personuppgiftsansvariga som även omfattas av GDPR gäller artikel 33 GDPR med tidsfristen på 72 timmar och en lägre anmälningströskel.

## Källor

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): Lista över publicerade advisories; incidenten är inte upptagen där den 9 december 2026.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personal API Keys, scopes och autentisering.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): Förfarande genom vilket PostHog återkallar upptäckta keys och informerar ägaren.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): Läsning och skrivning utanför gränserna vid behandling av Compute Results, åtgärdat i 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): Stackskrivning vid NUMERIC-värden med precision 75 till 77, åtgärdat i 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): Flagga för att pausa alla synkroniseringar för en källtyp.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): Byte av MSSQL-källan från pymssql och FreeTDS till python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): striktare hantering av MSSQL-anslutningar.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): ny inmatning av secret vid ändrad URL eller ändrad port för en källa.

10.  [Fedlex: Dataskyddslagen (DSG), artikel 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): Anmälan av kränkningar av datasäkerheten.
