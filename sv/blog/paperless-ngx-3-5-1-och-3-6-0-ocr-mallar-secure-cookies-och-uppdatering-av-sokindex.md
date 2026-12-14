---
title: "Paperless-ngx 3.5.1 och 3.6.0: OCR-mallar, Secure-cookies och uppdatering av sökindex"
navTitle: "Paperless-ngx 3.6.0"
description: "Paperless-ngx 3.6.0 introducerar OCR-mallar och alternativet PAPERLESS_COOKIE_SECURE, bygger om sökindexet med tantivy 0.27 och åtgärdar fel i lås, uppladdningar och API-anrop. Uppdatera till 3.6.0, kontrollera cookie-alternativet vid åtkomst enbart via HTTPS och planera för den nödvändiga omindexeringen."
date: "2026-12-11"
kategorie: "Paperless-ngx"
timeToRead: "6 min lästid"
themen:
  - paperless-ngx
produkte:
  - "paperless-ngx"
protokolle:
  - "releases"
slug: "paperless-ngx-3-5-1-och-3-6-0-ocr-mallar-secure-cookies-och-uppdatering-av-sokindex"
translationId: article-5e7eaf764beff600
translationOf: paperless-ngx-3-6-0
url: https://rafaelpfister.ch/sv/blog/paperless-ngx-3-5-1-och-3-6-0-ocr-mallar-secure-cookies-och-uppdatering-av-sokindex
translationSourceHash: b699c993611ae85066c1e2627f38aa26c8a9f29863f4c31028e69eb04092d88e
translationModel: gpt-5.6-terra
translatedAt: 2026-12-12T03:20:07.936Z
translationReview: automatic
---

# Paperless-ngx 3.5.1 och 3.6.0: OCR-mallar, Secure-cookies och uppdatering av sökindex

Paperless-ngx 3.5.1 släpptes den 18 november 2026, och version 3.6.0 den 11 december 2026. Patchversionen åtgärdar fel i AI-chatten, i uppgifter utan audit-logg och vid massredigering. Version 3.6.0 lägger till OCR-mallar, kan markera sessions-, CSRF- och språkcookies som Secure och innehåller en tvingande omindexering efter uppdateringen av tantivy. Dessutom åtgärdar versionen bland annat deadlocks vid samtidig dokumentredigering och bearbetning. Uppdateringarna riktar sig till operatörer av Paperless-ngx 3.x. Föregående status beskrivs i artikeln [Paperless-ngx 3.4.1, 3.4.2 och 3.5.0: striktare ALLOWED_HOSTS, korrigerad OIDC-2FA, asynkrona massoperationer](/blog/paperless-ngx-3-5-0).

## Versionerna i korthet

| Version | Datum | Typ | Huvudpunkter |
|---|---|---|---|
| 3.5.1 | 18.11.2026 | Buggfixversion | Anpassning av chattstreaming, fix för uppgifter utan audit-logg, urvalet vid köad massredigering behålls |
| 3.6.0 | 11.12.2026 | Funktionsversion | OCR-mallar, `PAPERLESS_COOKIE_SECURE`, tantivy 0.27 med omindexering, fixar för lås, uppladdningar, Redis-cache och API |

## 3.5.1: Chatt och massredigering

Version 3.5.1 anpassar tidsinställningen för chattstreaming och åtgärdar streaming av AI-chattsvar under ASGI. Ytterligare en fix förhindrar att uppgifter använder `set_actor` när audit-loggen är inaktiverad. Efter att en massoperation har köats behålls urvalet i massredigeringen. Release Notes nämner inget säkerhetsmeddelande och inga Known Issues.

## 3.6.0: OCR-mallar för likartade dokument

OCR-mallar läser text från fastställda områden i ett dokument och skriver resultatet till ett Custom Field, titeln, arkivserienumret eller skapandedatumet. Varje mall har en matchningsmekanism som avgör om den ska tillämpas automatiskt utifrån dokumentets innehåll. För enbart manuell användning är `None` avsett som matchning.

Områdena utgår från sidan i exempeldokumentet. Mallar passar därför främst för dokument med identisk layout. Om flera mallar matchar fyller den alfabetiskt första i ett värde; senare mallar skriver inte över det. Områdes-OCR som startas manuellt eller via massredigering skriver över de fält som den fyller i. Om ett område inte ger något värde förblir fältet oförändrat. Behörigheter för OCR-mallar krävs för hantering; för att köra dem behöver en användare behörighet att ändra respektive dokument och se mallen.

## 3.6.0: Secure-cookies och proxykonfiguration

Med `PAPERLESS_COOKIE_SECURE=<bool>` kan sessions-, CSRF- och språkcookies förses med Secure-attributet. Webbläsare skickar då endast dessa cookies via HTTPS. Paperless-ngx rekommenderar inställningen när åtkomst enbart sker via HTTPS, till exempel bakom en omvänd proxy med TLS-terminering. Aktivera inte alternativet så länge Paperless-ngx även måste vara åtkomligt via HTTP, eftersom webbläsare då inte skickar de markerade cookies.

Konfigurationsdokumentationen förtydligar även `PAPERLESS_ALLAUTH_TRUSTED_PROXY_COUNT`: Värdet anger antalet betrodda proxyhopp i varje `X-Forwarded-For`-header, inte antalet IP-adresser. En `X-Forwarded-For`-header får endast beaktas om ej betrodda klienter inte kan nå Paperless-ngx direkt. Värdet påverkar också vilken adress Django REST Framework använder för API-tokenbegränsning.

När `PAPERLESS_URL` är angivet accepterar Paperless-ngx nu, utöver dess värdnamn, även loopback-värdarna `localhost`, `127.0.0.1` och `[::1]`. Fler värdar kan fortfarande läggas till med `PAPERLESS_ALLOWED_HOSTS`. Värdet `*` tillåter alla värdar.

## 3.6.0: Sökindex, lås och ytterligare fixar

Paperless-ngx uppdaterar tantivy till 0.27 och bygger om sökindexet. Den nya stemmern skapar andra ordstammar för enskilda ord. Därför höjer projektet schemaversionen, så att en omindexering krävs vid nästa start. Kontrollera indexstatusen efter uppdateringen och utför vid behov den dokumenterade omindexeringen.

En fix förhindrar deadlocks mellan databaslås och det globala filsystemslåset. De kunde uppstå vid tillräckligt många samtidiga dokumentändringar eller inmatningar i databaser med Row Locks. I detta tillstånd väntade efterföljande sparåtgärder bakom filsystemslåset fram till omstart. Ändringen flyttar filförflyttningar till efter databastransaktionens slut.

Ytterligare fixar som är relevanta för driften är:

- Uppladdningar streamas till Scratch-katalogen i stället för att läsas in helt i minnet.
- Cacheposter signeras så att värden placerade i Redis inte deserialiseras.
- API-URL:er som inte matchar och icke-numeriska dokument-ID:n ger JSON-404-svar; TOTP-aktivering utan Secret eller kod ger HTTP 400.
- Gränsen för Autocomplete begränsas så att ett mycket högt värde inte avslutar processen.
- Lösenordslistan delas nu endast vid radbrytningar. Det åtgärdar problem vid borttagning av PDF-lösenord med kommatecken.
- Fixen för tokenbegränsning bakom betrodda proxyservrar kompletterar proxykonfigurationen som beskrivs ovan.

Release Notes nämner dessutom uppdaterade beroenden med öppna Security Advisories. De tilldelar inte dessa uppdateringar några CVE-nummer, CVSS-värden eller berörda versioner. En säkerhetsbedömning av dessa enskilda beroendeuppdateringar är därför öppen per den 11 december 2026.

## Kända problem

- **Lokal 2FA vid OIDC trots AMR `mfa` (3.4.0 till 3.4.2):** Felet som dokumenterades i föregående artikel är åtgärdat sedan 3.5.0.
- **Known Issues:** Release Notes för 3.5.1 och 3.6.0 nämner inga Known Issues (per den 11 december 2026).
- **GHSA-c8f3-pqr2-rr24:** Advisoret berör versionerna 3.0 till 3.3.2 och är åtgärdat från och med 3.3.2. Det har ingen CVE-post och ett CVSS-värde på 4.3 (Moderate). Version 3.6.0 berörs inte.

## Rekommenderat tillvägagångssätt

Uppdatera till 3.6.0. Skapa först en säkerhetskopia med Document Exporter; API-tokens ingår inte i den och måste skapas på nytt efter en import. Vid en Docker-installation stoppar du stacken, hämtar imagen med `docker compose pull` och startar den igen. `docker compose up` kör nya databasmigreringar. Vid en Bare-Metal-installation kräver dokumentationen att det befintliga Source Tree tas bort före uppackning av en ny version, med undantag för de persistenta katalogerna och konfigurationen; därefter uppdaterar du Python-beroendena. Utför vid behov omindexeringen med `python3 manage.py document_index reindex --if-needed` i katalogen `src` . Kontrollera före omstarten att `PAPERLESS_COOKIE_SECURE` passar HTTPS-åtkomsten och att antalet betrodda proxyhopp är korrekt angivet.

## Källor

1.  [GitHub: Paperless-ngx Release v3.5.1](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.5.1): Release Notes om chattstreaming, audit-logg och massredigering.

2.  [GitHub: Paperless-ngx Release v3.6.0](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.6.0): Funktioner, buggfixar och beroendeuppdateringar.

3.  [GitHub API: Release v3.5.1](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases/tags/v3.5.1): Publiceringsdatum och fullständig releasetext.

4.  [GitHub API: Release v3.6.0](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases/tags/v3.6.0): Publiceringsdatum och releasetext.

5.  [Paperless-ngx: Konfigurationsdokumentation 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/configuration.md): `PAPERLESS_COOKIE_SECURE`, tillåtna värdar och proxyhopp.

6.  [Paperless-ngx: Användningsdokumentation 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/usage.md): Funktion, matchning och behörigheter för OCR-mallar.

7.  [GitHub: Pull Request #14989](https://github.com/paperless-ngx/paperless-ngx/pull/14989): tantivy 0.27, ändrade ordstammar och tvingande omindexering.

8.  [GitHub: Pull Request #14765](https://github.com/paperless-ngx/paperless-ngx/pull/14765): Orsak och fix för deadlocks vid samtidig redigering och bearbetning.

9.  [Paperless-ngx: Administrationsdokumentation 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/administration.md): Säkerhetskopia, Docker-uppdatering, Bare-Metal-uppdatering och omindexering.

10.  [GitHub Security Advisory GHSA-c8f3-pqr2-rr24](https://github.com/paperless-ngx/paperless-ngx/security/advisories/GHSA-c8f3-pqr2-rr24): Berörda och åtgärdade versioner samt CVSS-värde.
