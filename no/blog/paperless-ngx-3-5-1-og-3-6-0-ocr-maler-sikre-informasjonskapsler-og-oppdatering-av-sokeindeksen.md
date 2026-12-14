---
title: "Paperless-ngx 3.5.1 og 3.6.0: OCR-maler, sikre informasjonskapsler og oppdatering av søkeindeksen"
navTitle: "Paperless-ngx 3.6.0"
description: "Paperless-ngx 3.6.0 introduserer OCR-maler og alternativet PAPERLESS_COOKIE_SECURE, bygger søkeindeksen på nytt med tantivy 0.27 og retter feil ved låser, opplastinger og API-kall. Oppdater til 3.6.0, kontroller informasjonskapselalternativet ved utelukkende HTTPS-tilgang og planlegg nødvendig reindeksering."
date: "2026-12-11"
kategorie: "Paperless-ngx"
timeToRead: "6 min lesetid"
themen:
  - paperless-ngx
produkte:
  - "paperless-ngx"
protokolle:
  - "releases"
slug: "paperless-ngx-3-5-1-og-3-6-0-ocr-maler-sikre-informasjonskapsler-og-oppdatering-av-sokeindeksen"
translationId: article-5e7eaf764beff600
translationOf: paperless-ngx-3-6-0
url: https://rafaelpfister.ch/no/blog/paperless-ngx-3-5-1-og-3-6-0-ocr-maler-sikre-informasjonskapsler-og-oppdatering-av-sokeindeksen
translationSourceHash: b699c993611ae85066c1e2627f38aa26c8a9f29863f4c31028e69eb04092d88e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-12T03:20:29.496Z
translationReview: automatic
---

# Paperless-ngx 3.5.1 og 3.6.0: OCR-maler, sikre informasjonskapsler og oppdatering av søkeindeksen

Paperless-ngx 3.5.1 ble lansert 18. november 2026, og versjon 3.6.0 11. desember 2026. Patch-utgivelsen retter feil i AI-chatten, i oppgaver uten revisjonslogg og ved massebehandling. Versjon 3.6.0 legger til OCR-maler, kan merke økt-, CSRF- og språk-informasjonskapsler som Secure og inneholder en tvungen reindeksering etter oppdateringen av tantivy. Versjonen retter dessuten blant annet deadlocks ved samtidig dokumentredigering og -behandling. Oppdateringene er rettet mot operatører av Paperless-ngx 3.x. Forrige status er beskrevet i artikkelen [Paperless-ngx 3.4.1, 3.4.2 og 3.5.0: strengere ALLOWED_HOSTS, korrigert OIDC-2FA, asynkrone masseoperasjoner](/blog/paperless-ngx-3-5-0).

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| 3.5.1 | 18.11.2026 | Feilrettingsutgivelse | Tilpasning av chat-strømming, rettelse for oppgaver uten revisjonslogg, utvalg beholdes ved kølagt massebehandling |
| 3.6.0 | 11.12.2026 | Funksjonsutgivelse | OCR-maler, `PAPERLESS_COOKIE_SECURE`, tantivy 0.27 med reindeksering, rettelser for låser, opplastinger, Redis-buffer og API |

## 3.5.1: Chat og massebehandling

Versjon 3.5.1 justerer tidsstyringen for chat-strømming og retter strømmingen av AI-chat-svar under ASGI. En annen rettelse hindrer at oppgaver bruker `set_actor` når revisjonsloggen er deaktivert. Etter at en masseoperasjon er lagt i kø, beholdes utvalget i massebehandlingen. Release Notes nevner ingen sikkerhetsmelding og ingen kjente problemer.

## 3.6.0: OCR-maler for likeartede dokumenter

OCR-maler leser tekst fra definerte områder i et dokument og skriver resultatet til et Custom Field, tittelen, arkivserienummeret eller opprettelsesdatoen. Hver mal har en samsvarsmekanisme som avgjør ut fra dokumentinnholdet om den skal brukes automatisk. For utelukkende manuell bruk er `None` angitt som samsvar.

Områdene refererer til siden i eksempeldokumentet. Maler passer derfor først og fremst for dokumenter med identisk layout. Hvis flere maler samsvarer, fyller den alfabetisk første inn en verdi; senere maler overskriver den ikke. Område-OCR som startes manuelt eller via massebehandling, overskriver feltene den fyller ut. Hvis et område ikke leverer noen verdi, forblir feltet uendret. Tillatelsene for OCR-maler kreves for administrasjon; for å kjøre dem må en bruker ha tillatelse til å endre de aktuelle dokumentene og se malen.

## 3.6.0: Sikre informasjonskapsler og proxy-konfigurasjon

Med `PAPERLESS_COOKIE_SECURE=<bool>` kan økt-, CSRF- og språk-informasjonskapsler merkes med Secure-attributtet samtidig. Nettlesere sender da disse informasjonskapslene bare over HTTPS. Paperless-ngx anbefaler innstillingen når tilgangen utelukkende skjer via HTTPS, for eksempel bak en reverse proxy med TLS-terminering. Ikke aktiver alternativet så lenge Paperless-ngx også må være tilgjengelig via HTTP, fordi nettlesere ikke sender informasjonskapsler merket slik der.

Konfigurasjonsdokumentasjonen presiserer dessuten `PAPERLESS_ALLAUTH_TRUSTED_PROXY_COUNT`: Verdien angir antallet klarerte proxy-hopp i hver `X-Forwarded-For`-header, ikke antallet IP-adresser. En `X-Forwarded-For`-header må bare tas hensyn til dersom ikke-klarerte klienter ikke kan nå Paperless-ngx direkte. Verdien påvirker også hvilken adresse Django REST Framework bruker for API-tokenbegrensning.

Når `PAPERLESS_URL` er satt, godtar Paperless-ngx nå i tillegg til vertsnavnene der også loopback-vertene `localhost`, `127.0.0.1` og `[::1]`. Andre verter kan fortsatt legges til med `PAPERLESS_ALLOWED_HOSTS`. Verdien `*` tillater alle verter.

## 3.6.0: Søkeindeks, låser og flere rettelser

Paperless-ngx oppdaterer tantivy til 0.27 og bygger søkeindeksen på nytt. Den nye stemmeren genererer andre ordstammer for enkelte ord. Derfor øker prosjektet skjemaversjonen, slik at en reindeksering blir nødvendig ved neste oppstart. Kontroller indeksstatusen etter oppdateringen, og utfør den dokumenterte reindekseringen ved behov.

En rettelse hindrer deadlocks mellom databaselåser og den globale filsystemlåsen. De kunne oppstå ved tilstrekkelig mange samtidige dokumentendringer eller innlegginger i databaser med radlåser. I denne tilstanden ventet påfølgende lagringsoperasjoner bak filsystemlåsen frem til omstart. Endringen flytter filbevegelser til etter slutten av databasetransaksjonen.

Andre rettelser som er relevante for drift, er:

- Opplastinger strømmes til Scratch-katalogen i stedet for å leses helt inn i minnet.
- Bufferoppføringer signeres slik at verdier plassert i Redis ikke deserialiseres.
- API-URL-er som ikke passer, og ikke-numeriske dokument-ID-er gir JSON-404-svar; en TOTP-aktivering uten hemmelighet eller kode gir HTTP 400.
- Grensen for autofullføring begrenses slik at en svært høy verdi ikke avslutter prosessen.
- Passordlisten deles nå bare ved linjeskift. Dette retter problemer ved fjerning av PDF-passord med komma.
- Rettelsen for tokenbegrensning bak klarerte proxyer supplerer proxy-konfigurasjonen som er beskrevet ovenfor.

Release Notes nevner dessuten oppdaterte avhengigheter med åpne sikkerhetsråd. De tilordner ikke CVE-numre, CVSS-verdier eller berørte versjoner til disse oppdateringene. En sikkerhetsvurdering av disse enkelte avhengighetsoppdateringene er derfor fortsatt åpen per 11. desember 2026.

## Kjente problemer

- **Lokal 2FA ved OIDC til tross for AMR `mfa` (3.4.0 til 3.4.2):** Feilen som er dokumentert i forrige artikkel, er rettet siden 3.5.0.
- **Kjente problemer:** Release Notes for 3.5.1 og 3.6.0 nevner ingen kjente problemer (per 11. desember 2026).
- **GHSA-c8f3-pqr2-rr24:** Sikkerhetsrådet gjelder versjonene 3.0 til 3.3.2 og er rettet fra 3.3.2. Det har ingen CVE-oppføring og en CVSS-verdi på 4.3 (moderat). Versjon 3.6.0 er ikke berørt.

## Anbefalt fremgangsmåte

Oppdater til 3.6.0. Opprett først en sikkerhetskopi med Document Exporter; API-tokener er ikke inkludert og må opprettes på nytt etter en import. Ved en Docker-installasjon stopper du stacken, laster ned imaget med `docker compose pull` og starter den igjen. `docker compose up` kjører nye databasemigreringer. Ved en Bare-Metal-installasjon krever dokumentasjonen at det eksisterende Source Tree fjernes før en ny versjon pakkes ut, med unntak av de persistente katalogene og konfigurasjonen; deretter oppdaterer du Python-avhengighetene. Utfør reindekseringen ved behov med `python3 manage.py document_index reindex --if-needed` i katalogen `src` . Kontroller før omstart at `PAPERLESS_COOKIE_SECURE` passer til HTTPS-tilgangen, og at antallet klarerte proxy-hopp er riktig angitt.

## Kilder

1.  [GitHub: Paperless-ngx Release v3.5.1](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.5.1): Release Notes om chat-strømming, revisjonslogg og massebehandling.

2.  [GitHub: Paperless-ngx Release v3.6.0](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.6.0): Funksjoner, feilrettinger og avhengighetsoppdateringer.

3.  [GitHub API: Release v3.5.1](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases/tags/v3.5.1): Publiseringsdato og fullstendig utgivelsestekst.

4.  [GitHub API: Release v3.6.0](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases/tags/v3.6.0): Publiseringsdato og utgivelsestekst.

5.  [Paperless-ngx: Konfigurasjonsdokumentasjon 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/configuration.md): `PAPERLESS_COOKIE_SECURE`, tillatte verter og proxy-hopp.

6.  [Paperless-ngx: Bruksdokumentasjon 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/usage.md): Virkemåte, samsvar og tillatelser for OCR-maler.

7.  [GitHub: Pull Request #14989](https://github.com/paperless-ngx/paperless-ngx/pull/14989): tantivy 0.27, endrede ordstammer og tvungen reindeksering.

8.  [GitHub: Pull Request #14765](https://github.com/paperless-ngx/paperless-ngx/pull/14765): Årsak og rettelse for deadlocks ved samtidig redigering og behandling.

9.  [Paperless-ngx: Administrasjonsdokumentasjon 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/administration.md): Sikkerhetskopi, Docker-oppdatering, Bare-Metal-oppdatering og reindeksering.

10.  [GitHub Security Advisory GHSA-c8f3-pqr2-rr24](https://github.com/paperless-ngx/paperless-ngx/security/advisories/GHSA-c8f3-pqr2-rr24): Berørte og rettede versjoner samt CVSS-verdi.
