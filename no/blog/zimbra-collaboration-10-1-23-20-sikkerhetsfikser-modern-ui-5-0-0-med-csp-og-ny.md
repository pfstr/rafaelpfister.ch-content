---
title: "Zimbra Collaboration 10.1.23: 20 sikkerhetsfikser, Modern UI 5.0.0 med CSP og ny installasjonsrekkefølge"
navTitle: "Zimbra Collaboration 10.1.23"
description: "Zimbra Collaboration 10.1.23 fra 17. desember 2026 løser 20 sikkerhetsproblemer, inkludert to autentiserte RCE-sårbarheter, en Command Injection og Java4Shell i den medfølgende OpenJDK. Modern UI 5.0.0 installeres separat; egne Zimlets må tilpasses på forhånd og CSP må slås av under oppdateringen."
date: "2026-12-17"
kategorie: "Zimbra"
timeToRead: "8 min lesetid"
themen:
  - zimbra
produkte:
  - "zimbra"
protokolle:
  - "releases"
  - "haertung"
slug: "zimbra-collaboration-10-1-23-20-sikkerhetsfikser-modern-ui-5-0-0-med-csp-og-ny"
translationId: article-c41cdb6af7612824
translationOf: zimbra-releases-10-1-23
url: https://rafaelpfister.ch/no/blog/zimbra-collaboration-10-1-23-20-sikkerhetsfikser-modern-ui-5-0-0-med-csp-og-ny
translationSourceHash: a467b12f46acfe961aa0cf13a5fbae555a4c895c2eb0f4a8303162c8616976d5
translationModel: gpt-5.6-terra
translatedAt: 2026-12-17T09:42:04.012Z
translationReview: automatic
---

# Zimbra Collaboration 10.1.23: 20 sikkerhetsfikser, Modern UI 5.0.0 med CSP og ny installasjonsrekkefølge

Zimbra publiserte 17. desember 2026 patch-utgivelsen 10.1.23 av Zimbra Collaboration. Release Notes lister opp 20 sikkerhetsfikser, inkludert to autentiserte Remote Code Execution-sårbarheter, en Command Injection, en rettighetseskalering via `sudo`, en omgåelse av autorisering ved postboksdelegering og en rekke XSS-sårbarheter i Classic Web Client. Den medfølgende OpenJDK oppgraderes til 17.0.21.1 og lukker dermed Java4Shell (CVE-2026-114938). I tillegg kommer Modern UI 5.0.0 med Content Security Policy (CSP), MFA for Exchange ActiveSync og rundt 20 feilrettinger. Utgivelsen endrer installasjonen: Modern UI-pakkene installeres separat fra `zimbra-patch`, og egne Modern Zimlets må tilpasses på forhånd. Den er rettet mot alle operatører av Zimbra 10.1. Den forrige versjonen med NGINX-fiksene i proxyen er beskrevet i artikkelen om [Zimbra Collaboration 10.1.22](/blog/zimbra-releases-10-1-22).

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| 10.1.23 | 17.12.2026 | Patch-utgivelse | 20 sikkerhetsfikser (bl.a. RCE, Command Injection, XSS, OpenJDK 17.0.21.1 mot CVE-2026-114938), Modern UI 5.0.0 med CSP, MFA for ActiveSync, separat installasjon av Modern UI-pakkene |

## Sikkerhetsfikser i 10.1.23

Tabellen over sikkerhetsfikser i Release Notes inneholder kun en beskrivelse per oppføring, uten CVE-identifikator, CVSS-verdi eller klassifisering; unntakene er de to OpenJDK-oppføringene. Siden Zimbra Security Advisories inneholdt fortsatt ingen oppføringer for 10.1.23 17. desember 2026. Ingen av fiksene er merket som utnyttet i Release Notes.

Fikser på serveren:

- **Autentisert Remote Code Execution (to sårbarheter):** I Admin SOAP API valideres attributtet `zimbraMtaMyNetworks` nå strengt; ved opprettelse av konfigurasjonen escapes attributtet `zimbraSpamSubjectTag` korrekt. Begge sårbarhetene krever innlogging.
- **Command Injection i `zmauditswatch`:** Sårbarheten tillot kjøring av uautoriserte systemkommandoer når `zimbra_additional_logging` er aktivert.
- **Lokal rettighetseskalering:** `sudo`-rettighetene for verktøyet `zmunbound` er begrenset.
- **Omgåelse av autorisering ved postboksdelegering:** Zimbra har fjernet de gamle SOAP-handlerne `GrantPermissionRequest` og `RevokePermissionRequest`. Kontroller om egne skript eller integrasjoner fortsatt bruker disse forespørslene.
- **Sending via eksterne virtuelle kontoer:** Eksterne virtuelle kontoer kunne sende meldinger via endrede SOAP-forespørsler og legge dem i «Sendt»-mappen til interne brukere. Serveren kontrollerer nå om kontoen samsvarer med den innloggede brukeren, og om den eksterne kontoen har lov til å sende (ZBUG-5175).

Fikser i Web Client:

- **Reflected XSS på innloggingssiden** via GET-parameteren `zrememberme`.
- **Stored XSS via manipulerte HTML-e-poster** i Classic Web App, som kjører skriptkode ved visning; Release Notes klassifiserer denne sårbarheten som kritisk.
- **Flere XSS-sårbarheter i Classic Web Client:** manipulerte organisatoradresser i kalenderen (ved forslag om nytt møtetidspunkt), deltakeradresser fra kalenderressurser, visningsnavn på avsendere, Attach-Mail-Picker, HTML-utskriftsvisningen av samtaler (emne) og delte mapper (metadata), dokumentforhåndsvisninger (opprettermetadata fra importerte arkiver), kontaktbilder i delte adressebøker og XML-vedlegg.

Fikser i medfølgende komponenter:

- **zimbra-php** er oppdatert til 8.3.37; Release Notes nevner «multiple security vulnerabilities», men ingen CVE-identifikatorer.
- **OpenJDK 17.0.21.1** løser CVE-2026-114938 (Java4Shell). Oracle vurderer sårbarheten som CNA med CVSS 3.1 8.1 (Heap-based Buffer Overflow, CWE-122, høy angrepskompleksitet, uten innlogging over nettverket). CISA-ADP-vurderingen i CVE-oppføringen er «Exploitation: none». Bakgrunn og betingelser beskrives i artikkelen [Java4Shell (CVE-2026-114938)](/blog/java4shell-cve-2026-114938).
- **OpenJDK-Truststore:** Zimbra har fjernet berørte CA-sertifikater fra Truststore for å løse CVE-2026-91403. Oracle vurderer denne sårbarheten i JSSE-komponenten med CVSS 3.1 9.1 (uten innlogging over nettverket, påvirkning på konfidensialitet og integritet); CISA-ADP tilordner den CWE-327 og angir «Exploitation: none». Release Notes oppgir ikke hvilke CA-sertifikater som ble fjernet.

Ingen av de to CVE-oppføringene har en oppføring i CISA-KEV-katalogen (per 17. desember 2026).

## Modern UI 5.0.0 og Content Security Policy

Modern Web App går fra 4.x til Modern UI 5.0.0, som bygger på Node.js 24 LTS og npm 11 og støtter CSP direkte. Policyen administreres via attributtet `zimbraReverseProxyModernCSPPolicy`, og modusen via `zimbraReverseProxyModernCSP`. Ved bruk av CloudSuite-Zimlets (Google Drive, Dropbox, Slack) må deres origins inkluderes i policyen.

Egne Modern Zimlets som ble bygget for 10.1.22 eller tidligere, må bygges på nytt med Node.js 24, npm 11 og `@zimbra/zimlet-cli` 20.0.0 og tilpasses den strengere CSP-en før installasjon av Modern UI-pakkene. Zimlets for Classic Web App er ifølge installasjonsveiledningen ikke berørt.

Ifølge installasjonsveiledningen er CSP aktivert som standard i multi-server-miljøer. Sett CSP på den første LDAP-serveren til `off` før oppdateringen, kontroller verdien og start proxyen på nytt på hver proxy-server (som bruker `zimbra`):

```bash
zmprov -l mcf zimbraReverseProxyModernCSP off
zmprov -l gcf zimbraReverseProxyModernCSP
zmproxyctl restart
```

<details class="options-details">
<summary>Forklaring av alternativer</summary>

| Alternativ | Virkning |
|---|---|
| `-l` | `zmprov` skriver eller leser direkte i LDAP i stedet for via SOAP |
| `mcf` | modifyConfig: setter et globalt konfigurasjonsattributt |
| `gcf` | getConfig: viser gjeldende verdi for et globalt attributt |
| `off`, `report-only`, `enforce` | CSP deaktivert, kun rapporterende eller håndhevet |

</details>

Først når alle servere er oppdatert og alle Zimlets er migrert, setter du verdien til `report-only` og kontrollerer nettleserkonsollen for CSP-brudd; uten brudd følger `enforce`. Etter hver endring må `zmproxyctl restart` kjøres på hver proxy-server. CSP-innstillinger på domenenivå kan overstyre den globale innstillingen.

## Andre nyheter

- **Autentisering:** MFA for Exchange ActiveSync i domener med Okta-innlogging (passord pluss TOTP), IdP-støttet MFA for EAS (`custom:idp-ropc`), en bryter for Trusted Devices i Admin Console og innebygd OAuth2 for Zimbra Native App. For EAS-MFA kreves i tillegg pakken `zimbra-extension-thirdparty-mfa` på alle postboksservere. Installasjonen aktiverer ikke funksjonen. Et domene må først settes til `custom:idp-ropc` når alle postboksservere kjører 10.1.23 og utvidelsen er installert. Release Notes advarer om at avvik fra rekkefølgen i Admin Guide kan føre til gjentatte innloggingsfeil, låsing via Rejection Cache eller låste Okta-kontoer.
- **Modern Web App:** 27 ekstra afrikanske språk, en innstilling for skalering av kalenderen, Lucide-ikoner, søk etter avsender og emne, nye hurtigtaster, autofullføring via Zimlet-en `zimbra-zimlet-autocomplete` samt ordbokbasert stavekontroll, som kan tvinges før sending via `zimbraPrefSpellCheckBeforeSend`.

## Feilrettinger

Av de løste feilene er særlig disse relevante for drift:

- ZBUG-5493: NullPointerException ved MIME-parsing, som førte til feil ved LMTP-levering.
- ZBUG-5676: `zmrabbitmqctl` kunne forhindre omstarter.
- ZBUG-5664: Lange passord med `]]` ble feilaktig avvist.
- ZBUG-5079: OutOfMemoryError ved REST-eksport; ZBUG-4969: Importer feilet i vedlikeholdsmodus.
- ZBUG-5723 og ZBUG-5655: «Send as Attachment» i ZCO 1952 og ødelagt signaturformatering i Outlook (ZCO, ny build 1953).
- ZBUG-5267, ZBUG-4722, ZBUG-2512: EWS-feil med fremmede postbokser i avsenderfeltet, ved synkronisering med Apple Mail og ved flere EWS-kontoer.
- ZBUG-5440: Vedlegg i Boxer via ActiveSync ble ikke lastet ferdig.
- ZBUG-5487: Søk i Modern Web App var begrenset til 100 treff.

## Installasjon av patchen

Installasjonsveiledningen for 10.1.23 angir rekkefølgen LDAP, LDS, MTA, Proxy og til slutt Mailbox for multi-server-miljøer. Patcher er kumulative, det finnes ingen automatisk rollback, og etter oppdateringen kan du ikke gå tilbake til forrige utgivelse. Opprett en fullstendig sikkerhetskopi på forhånd og ta vare på tredjepartskonfigurasjoner som SAML, siden patchen overskriver dem.

På postboksserverne skiller veiledningen mellom to tilfeller. Uten egne Modern Zimlets er en systemoppdatering (`yum update` eller `apt upgrade`) mulig, som også oppdaterer Modern UI-pakkene. Med egne Modern Zimlets installeres pakkene enkeltvis, og Modern UI-pakkene først etter at Zimlets er tilpasset; under RHEL er stegene ifølge veiledningen som følger (som `root`, omstart som `zimbra`):

```bash
yum clean metadata
yum check-update
yum install zimbra-patch
yum install zimbra-modern-ui zimbra-modern-zimlets zimbra-zimlet-document-editor
su - zimbra
zmmailboxdctl restart
```

Under Ubuntu erstatter `apt-get update` de to `yum`-kommandoene for oppdatering av metadata, og pakkene installeres med `apt-get install`. For de andre rollene angir veiledningen pakkene `zimbra-ldap-patch`, `zimbra-lds-patch`, `zimbra-mta-patch` og `zimbra-proxy-patch` med tilhørende omstarter. Fra patch 10.1.24, som ifølge Release Notes er planlagt for februar 2027, installerer `zimbra-patch` Modern UI-pakkene igjen.

## Kjente problemer

- **Utløpt GPG-nøkkel under Ubuntu (åpen):** Installasjonsveiledningen for 10.1.23 påpeker fortsatt at GPG-nøkkelen for Zimbra-pakkene til Ubuntu er utløpt, og at en ny nøkkel må hentes før oppdateringen; veiledningen inneholder kommandoen for dette.
- **NGINX-versjon i sårbarhetsskannere (uendret):** Pakken `zimbra-nginx` har i 10.1.23 build 1.24.0-1zimbra8.8b10, mens NGINX-versjonen i pakkenavnet fortsatt er 1.24.0. Skannere som kun vurderer versjonsnummeret, kan derfor fortsatt rapportere NGINX-sårbarhetene som ble løst i 10.1.22. Release Notes oppgir ikke hva som er endret sammenlignet med build 8.8b9.
- Release Notes for 10.1.23 lister ikke opp egne Known Issues.

## Supportstatus for andre grener

På siden Zimbra Releases er slutten på General Support for 10.0 angitt til 30. juni 2025, og slutten på Technical Guidance for 9.0 til 30. juni 2025. Siden oppgir ingen sluttdato for 10.1-grenen (per 17. desember 2026).

## Anbefalt fremgangsmåte

Oppdater alle Zimbra 10.1-servere til 10.1.23. Kontroller på forhånd om egne Modern Zimlets er i bruk, og bygg dem eventuelt på nytt med Node.js 24, npm 11 og `@zimbra/zimlet-cli` 20.0.0. Opprett en fullstendig sikkerhetskopi, ta vare på SAML- og andre tredjepartskonfigurasjoner, sett CSP til `off` og installer patchen i rekkefølgen LDAP, LDS, MTA, Proxy, Mailbox. Installer Modern UI-pakkene først etter tilpasning av Zimlets, og aktiver deretter CSP via `report-only` og `enforce`. Aktiver EAS-MFA først når alle postboksservere er oppdatert og utvidelsen er installert. For 10.0 og 9.0 er ingen patch med disse fiksene oppført på Releases-siden; begge grenene har nådd slutten på supportperioden.

## Kilder

1.  [Zimbra Wiki: Zimbra Releases/10.1.23](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23): Release Notes med dato, nyheter, sikkerhetsfikser, feilrettinger og pakkeliste.

2.  [Zimbra Wiki: Patch Installation 10.1.23](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23/patch_installation): Installasjonstrinn, rekkefølge, CSP-kommandoer, Modern UI-pakker, GPG-nøkkel og EAS-MFA-utvidelse.

3.  [Zimbra Wiki: Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases): Versjonsoversikt med gjeldende patch-status og slutten på support for 10.0 og 9.0.

4.  [Zimbra Wiki: Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories): Oversikt over sikkerhetsfikser; oppføringer for 10.1.23 manglet fortsatt 17. desember 2026.

5.  [CVE.org: CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938): Java4Shell, Heap-based Buffer Overflow i OpenJDK, CVSS 3.1 8.1 (Oracle).

6.  [CVE.org: CVE-2026-91403](https://www.cve.org/CVERecord?id=CVE-2026-91403): Sårbarhet i JSSE-komponenten i Java SE, CVSS 3.1 9.1 (Oracle).

7.  [Zimbra Collaboration 10.1.22: Fikser for fem NGINX-sårbarheter i proxyen](/blog/zimbra-releases-10-1-22): Forrige utgivelsesartikkel med NGINX-fiksene og de åpne punktene.

8.  [Java4Shell (CVE-2026-114938)](/blog/java4shell-cve-2026-114938): Bakgrunn om OpenJDK-sårbarheten, berørte konfigurasjoner og workaround.
