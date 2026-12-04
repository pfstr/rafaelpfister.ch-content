---
title: "Paperless-ngx 3.4.1, 3.4.2 og 3.5.0: strengere ALLOWED_HOSTS, korrigert OIDC-2FA, asynkrone bulkoperasjoner"
navTitle: "Paperless-ngx 3.5.0"
description: "Paperless-ngx 3.5.0 tillater, når PAPERLESS_URL er angitt, bare vertsnavnet derfra og localhost, korrigerer den virkningsløse AMR-standardverdien fra 3.4.x og kjører bulkoperasjoner asynkront. Før oppdateringen bør du kontrollere hvilke vertsnavn Paperless-ngx nås via, og legge dem til i PAPERLESS_ALLOWED_HOSTS."
date: "2026-11-17"
kategorie: "Paperless-ngx"
timeToRead: "7 min lesetid"
themen:
  - paperless-ngx
produkte:
  - "paperless-ngx"
protokolle:
  - "releases"
slug: "paperless-ngx-3-4-1-3-4-2-og-3-5-0-strengere-allowed-hosts-korrigert-oidc-2fa-asynkrone"
translationId: article-4c816dd3cd08ff6e
translationOf: paperless-ngx-3-5-0
translationSourceHash: bb58253ab6df1b42e611b1dcfa085c9d3ba91539104850a0d491951ab9110f38
translationModel: gpt-5.6-terra
translatedAt: 2026-12-03T03:28:35.070Z
translationReview: automatic
url: https://rafaelpfister.ch/no/blog/paperless-ngx-3-4-1-3-4-2-og-3-5-0-strengere-allowed-hosts-korrigert-oidc-2fa-asynkrone
---

# Paperless-ngx 3.4.1, 3.4.2 og 3.5.0: strengere ALLOWED_HOSTS, korrigert OIDC-2FA, asynkrone bulkoperasjoner

Siden 3.4.0 har Paperless-ngx-prosjektet publisert tre versjoner: feilrettelsesutgivelsene 3.4.1 31. oktober 2026 og 3.4.2 3. november 2026, samt funksjonsutgivelsen 3.5.0 17. november 2026. De to patchversjonene retter først og fremst visningsfeil i det omarbeidede webgrensesnittet og oppdaterer Django og andre avhengigheter. 3.5.0 endrer standardverdien for tillatte vertsnavn, retter en feil som gjorde at innstillingen `PAPERLESS_SOCIAL_ACCOUNT_MFA_TRUSTED_AMR` som ble innført i 3.4.0, ikke hadde noen effekt, kjører alle bulkoperasjoner asynkront, rydder automatisk opp i utløpte økter og legger til arbeidsflyter som kan utløses manuelt. Ingen av de tre utgivelsene nevner en sikkerhetsmelding med CVE eller GHSA. Forrige status er beskrevet i artikkelen [Paperless-ngx 3.4.0: OIDC-innlogging uten dobbel 2FA, miniatyrbilder uten ImageMagick](/blog/paperless-ngx-3-4-0). Oppdateringene er rettet mot alle som drifter Paperless-ngx 3.x; installasjoner som nås via interne vertsnavn, og installasjoner med OIDC-innlogging, er særlig berørt.

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| 3.4.1 | 31.10.2026 | Feilrettelsesutgivelse | Rettinger i API-skjemaet og webgrensesnittet, lavere minnebruk i hvilemodus |
| 3.4.2 | 03.11.2026 | Feilrettelsesutgivelse | Bulkredigeringsoppgaver i Celery-arbeidere, installasjon av Tesseract-språk før indeksbygging, filelock 4.2.6, oppdateringer av Django og frontend-avhengigheter |
| 3.5.0 | 17.11.2026 | Funksjonsutgivelse | ALLOWED_HOSTS uten jokertegn når PAPERLESS_URL er angitt, korrigert AMR-standardverdi, asynkrone bulkoperasjoner, automatisk opprydding av økter, manuell arbeidsflytutløser, tagghierarki uten django-treenode |

## 3.4.1 og 3.4.2: Rettinger etter funksjonsutgivelsen

3.4.1 korrigerer plasseringen av en skjemaretting for `id`-felt (PR #14604), fjerner doble tilgangskontroller på åpningsknappen i dokumentkortene (PR #14601), skjuler i stor grad de nye PDF-kontrollene (PR #14595), flytter forhåndsvisningsknappen i dokumentlisten (PR #14594) og retter visningen av kontrollsummen i lys modus samt plasseringen av rullegardinmenyen for egendefinerte felt på mobilenheter (PR #14590). I tillegg laster Paperless-ngx flere moduler først ved behov, noe som reduserer minnebruken i hvilemodus (PR #14599).

3.4.2 inneholder elleve feilrettinger. Viktig for driften er:

- Importoppgaver fra `bulk_edit` kjører trygt i Celery-arbeiderne (PR #14653).
- Byggingen av søkeindeksen og LLM-indeksen venter til Tesseract-språkpakker er installert (PR #14670).
- filelock er på 4.2.6; utgivelsesnotatene begrunner oppdateringen med rettinger knyttet til ACL-er (PR #14656).
- Dokumenthistorikken viser taggnavn i stedet for ID-er (PR #14625), zoomknapper sender ikke lenger inn skjemaer (PR #14624), og navnet på en lagret visning beholdes ved lagring og lukking (PR #14667).

For avhengigheter oppdaterer 3.4.2 Django, django-guardian, django-filter og drf-spectacular-sidecar (PR #14661), turbohtml til 1.15.3 (PR #14662) og pdfjs-dist til 6.4.299 (PR #14644). Prosjektet erstatter det ikke lenger vedlikeholdte biblioteket ngx-bootstrap-icons med sin egen løsning (PR #14665). I eksempel-Compose-filene oppgraderes Gotenberg til 8.38 (PR #14634) og nginx til 1.31.7 (PR #14633). Utgivelsesnotatene for 3.4.1 og 3.4.2 merker ingen av disse oppføringene som sikkerhetsoppdateringer.

## 3.5.0: ALLOWED_HOSTS uten jokertegn

Utgivelsesnotatene for 3.5.0 begynner med en merknad om at enkelte brukere må tilpasse innstillingen `PAPERLESS_ALLOWED_HOSTS` (PR #14735). Frem til 3.4.2 dokumenterte prosjektet standardverdien `*` for `PAPERLESS_ALLOWED_HOSTS`, altså alle verter. Fra 3.5.0 gjelder ifølge konfigurasjonsdokumentasjonen:

- Hvis verken `PAPERLESS_URL` eller `PAPERLESS_ALLOWED_HOSTS` er angitt, godtar Paperless-ngx fortsatt enhver vert.
- Hvis bare `PAPERLESS_URL` er angitt, godtar Paperless-ngx bare vertsnavnet fra denne URL-en og `localhost`.
- `PAPERLESS_ALLOWED_HOSTS` legger til flere verter til `localhost` og vertsnavnet fra `PAPERLESS_URL`. `localhost` er alltid tillatt fordi Docker-helsekontrollen trenger den.
- `PAPERLESS_ALLOWED_HOSTS=*` tillater enhver vert, også når `PAPERLESS_URL` er angitt.

Dette berører installasjoner med `PAPERLESS_URL` angitt, som i tillegg nås via andre navn, for eksempel et internt vertsnavn, en IP-adresse eller tjenestenavnet i et containernettverk som andre tjenester bruker til å kalle API-et. Django avviser slike forespørsler etter oppdateringen. Legg inn alle ekstra navn i `PAPERLESS_ALLOWED_HOSTS` før oppdateringen, for eksempel:

```shell
PAPERLESS_URL=https://paperless.example.com
PAPERLESS_ALLOWED_HOSTS=paperless.intern.example.com
```

Du bør bare angi jokertegnverdien `*` hvis Paperless-ngx utelukkende er tilgjengelig i et isolert nettverk; dokumentasjonen anbefaler uttrykkelig at tillatte verter defineres for installasjoner på det åpne internett.

## 3.5.0: OIDC-innlogging og økter

Med 3.4.0 kom innstillingen `PAPERLESS_SOCIAL_ACCOUNT_MFA_TRUSTED_AMR`, som gjør at Paperless-ngx hopper over den lokale tofaktorforespørselen når OIDC-leverandøren rapporterer en pålitelig andre faktor i `amr`-claimen. Ifølge issue #14692 var listen over pålitelige verdier alltid tom i 3.4.x: Koden sendte `mfa` som skilletegn i stedet for som standardverdi. Uten angitt variabel, og også med `PAPERLESS_SOCIAL_ACCOUNT_MFA_TRUSTED_AMR=mfa`, spurte Paperless-ngx derfor fortsatt etter den lokale andre faktoren. PR #14693 retter dette i 3.5.0. Den dokumenterte standardverdien er `mfa`; innlogginger med passord krever fortsatt koden fra Paperless-ngx.

Dermed trer atferdsendringen som ble beskrevet i artikkelen om 3.4.0, først faktisk i kraft med 3.5.0: Brukere med lokalt konfigurert 2FA, der Identity Provider leverer `mfa` i `amr`-claimen, får ikke lenger en ny forespørsel etter oppdateringen. Kontroller før oppdateringen hvilke AMR-verdier leverandøren din sender. Dokumentasjonen krever at det bare angis verdier som betyr at en annen faktor faktisk ble brukt ved innloggingen. Samtidig oppgraderes django-allauth til 65.21.1 (PR #14672).

Paperless-ngx har hittil aldri fjernet utløpte økter fra databasen. Endringen ble utløst av issue #14721: Med `PAPERLESS_AUTO_LOGIN_USERNAME` oppstod en ny økt hvert 30. sekund, som aldri ble slettet. Fra 3.5.0 fjerner en planlagt oppgave utløpte økter (PR #14722). Tidspunktet styres av `PAPERLESS_SESSION_CLEANUP_TASK_CRON`; standardverdien er `0 3 * * *`, altså daglig klokken 03:00.

## 3.5.0: Bulkoperasjoner, arbeidsflyter og tagger

- **Asynkrone bulkoperasjoner:** Alle bulkoperasjoner på dokumenter og bulkredigering av metadata kjører via oppgavekøen (PR #14773, #14711) og vises i oppgavelisten. Ifølge API-dokumentasjonen svarer kølagte bulkoperasjoner med `{"result":"OK","task_id":"…"}`; resultatet hentes via `/api/tasks/?task_id=<uuid>`. Når bulkoppgaven er fullført, er følgeoppgaver som ny behandling av filer bare planlagt, ikke utført. Skript som arbeider videre med resultatet rett etter kallet, bør tilpasses tilsvarende.
- **Manuell arbeidsflytutløser:** Arbeidsflyter kan brukes på valgte dokumenter med den nye utløsertypen manuelt, i bulkredigeringen og i dokumentdetaljene (PR #14704).
- **Tagghierarki:** Paperless-ngx lagrer tagghierarkiet på nytt som en adjektensliste og bruker ikke lenger django-treenode (PR #14612). Oppdateringen inneholder en databasemigrering for dette. Forfatteren målte i en prototype med 6000 tagger på SQLite betydelig kortere tider, omtrent 1,3 i stedet for 4409 millisekunder for å opprette en tagg; verdiene er ikke kontrollert uavhengig. Ved sletting av en tagg kontrollerer Paperless-ngx i tillegg tilgangene til underordnede tagger (PR #14687).
- **Andre nyheter:** Notater til dokumenter vises som Markdown (PR #14626). En lokalt mellomlagret Hugging-Face-embedding-modell lastes uten forbindelse til huben (PR #14728), og KI-chatten filtrerer også blant mer enn 32 700 dokumenter (PR #14754).

## 3.5.0: flere feilrettinger

- **OCR-argumenter:** Argumentene som Paperless-ngx selv sender til OCRmyPDF (`input_file_or_options`, `output_file` og `sidecar`), avviser API-et; i `PAPERLESS_OCR_USER_ARGS` ignoreres de (PR #14734). Kontroller om konfigurasjonen din inneholder disse argumentene.
- **Arbeidsflyter:** Filnavnfilteret for planlagte arbeidsflyter bruker et regulært uttrykk som er kompatibelt med PostgreSQL (PR #14783).
- **E-post:** Lagrede e-poster skrives med CRLF-linjeslutt (PR #14745), og PDF/A-konverteringen av e-postarkiver kjører bare én gang (PR #14698).
- **Miniatyrbilder:** For bilder uten arkivversjon oppretter Paperless-ngx igjen miniatyrbilder (PR #14741).
- **Tilganger og kontoer:** Tilgangene for konfigurasjonsvisningen er standardisert (PR #14709), ved registrering av den første brukeren låser Paperless-ngx de berørte databaseradene (PR #14688), og passord vises med en konstant maskering (PR #14784). Forfatteren av PR #14709 vurderer uttrykkelig ikke endringen som en sårbarhet.

## Avhengigheter og sikkerhet

Det finnes ingen sikkerhetsrådgivning fra prosjektet om 3.4.1, 3.4.2 eller 3.5.0 (status 17. november 2026). Den nyeste rådgivningen GHSA-c8f3-pqr2-rr24 fra 16. oktober 2026 gjelder KI-klassifiseringsarbeidsflyter på dokumenter uten eier og er rettet siden 3.3.2; detaljer finnes i artikkelen om 3.4.0. Systemer på en eldre 3.x-versjon lukker også dette hullet ved oppdatering til 3.5.0.

## Kjente problemer

- **Lokal 2FA med OIDC til tross for AMR `mfa` (3.4.0 til 3.4.2):** rettet i 3.5.0 (issue #14692, PR #14693).
- **Kjente problemer i 3.5.0:** Utgivelsesnotatene nevner ingen (status 17. november 2026). Merknaden om `PAPERLESS_ALLOWED_HOSTS` er en tilsiktet atferdsendring.

## Anbefalt fremgangsmåte

Målversjonen er 3.5.0. Før oppdateringen må du fastslå hvilke vertsnavn Paperless-ngx nås via, og legge dem til i `PAPERLESS_ALLOWED_HOSTS`; kontroller også verdiene i `PAPERLESS_SOCIAL_ACCOUNT_MFA_TRUSTED_AMR`. Stopp pågående behandlinger som dokumentinntak, og opprett en sikkerhetskopi, slik administrasjonsdokumentasjonen krever. Ved Docker-installasjoner med image fra Docker Hub stopper du stakken med `docker compose down`, laster ned det nye imaget med `docker compose pull` og starter med `docker compose up`; databasemigreringene, inkludert den nye migreringen av tagghierarkiet, kjøres automatisk. Ved bare-metal-installasjoner oppdaterer du Python-pakkene med `pip install -r requirements.txt` og kjører migreringene i katalogen `src` med `python3 manage.py migrate`; deretter oppdaterer `python3 manage.py document_index reindex --if-needed` og `python3 manage.py document_llmindex migrate` søkeindeksen og LLM-indeksen ved behov. Ved oppdatering direkte fra 3.3.x gjelder også merknadene i artikkelen om 3.4.0, særlig om `pdftoppm`. En Docker-installasjon med eksternt dokumentlager beskrives i artikkelen [Drift av Paperless-ngx med lite lagringsplass](/blog/paperless-dokumente-clouddienst-auslagern).

## Kilder

1.  [GitHub: Paperless-ngx Release v3.5.0](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.5.0): Utgivelsesnotater med merknad om `PAPERLESS_ALLOWED_HOSTS`, nye funksjoner og feilrettinger.

2.  [GitHub: Paperless-ngx Release v3.4.2](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.4.2): Feilrettinger og oppdaterte avhengigheter.

3.  [GitHub: Paperless-ngx Release v3.4.1](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.4.1): Feilrettinger og lavere minnebruk i hvilemodus.

4.  [GitHub API: Paperless-ngx Releases](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases): Publiseringsdatoer for 3.4.1, 3.4.2 og 3.5.0.

5.  [Paperless-ngx: Konfigurasjonsdokumentasjon 3.5.0](https://github.com/paperless-ngx/paperless-ngx/blob/v3.5.0/docs/configuration.md): Ny atferd for `PAPERLESS_ALLOWED_HOSTS`, standardverdi for `PAPERLESS_SOCIAL_ACCOUNT_MFA_TRUSTED_AMR`, `PAPERLESS_SESSION_CLEANUP_TASK_CRON` og ignorerte OCR-argumenter.

6.  [Paperless-ngx: Konfigurasjonsdokumentasjon 3.4.2](https://github.com/paperless-ngx/paperless-ngx/blob/v3.4.2/docs/configuration.md): Tidligere standardverdi `*` for `PAPERLESS_ALLOWED_HOSTS`.

7.  [GitHub: Issue #14692, MFA trusted AMR alltid tom](https://github.com/paperless-ngx/paperless-ngx/issues/14692): Årsak og symptomer på den virkningsløse AMR-standardverdien i 3.4.x.

8.  [GitHub: PR #14722, automatisk opprydding av økter](https://github.com/paperless-ngx/paperless-ngx/pull/14722): Bakgrunn om økter som aldri ble slettet ved automatisk innlogging.

9.  [GitHub: PR #14612, tagghierarki som adjektensliste](https://github.com/paperless-ngx/paperless-ngx/pull/14612): Erstatning av django-treenode, migrering og forfatterens måleverdier.

10.  [Paperless-ngx: API-dokumentasjon 3.5.0](https://github.com/paperless-ngx/paperless-ngx/blob/v3.5.0/docs/api.md): Asynkrone bulkoperasjoner og henting via `task_id`.

11.  [Paperless-ngx: Administrasjonsdokumentasjon 3.5.0](https://github.com/paperless-ngx/paperless-ngx/blob/v3.5.0/docs/administration.md): Fremgangsmåte for oppdatering med Docker og bare metal.

12.  [GitHub: Paperless-ngx Security Advisories](https://github.com/paperless-ngx/paperless-ngx/security/advisories): Oversikt over rådgivningene, ingen for 3.4.1 til 3.5.0.
