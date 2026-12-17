---
title: "Zimbra Collaboration 10.1.23: 20 säkerhetsfixar, Modern UI 5.0.0 med CSP och ny installationsordning"
navTitle: "Zimbra Collaboration 10.1.23"
description: "Zimbra Collaboration 10.1.23 från den 17 december 2026 åtgärdar 20 säkerhetsproblem, däribland två autentiserade RCE-sårbarheter, en Command Injection och Java4Shell i det medföljande OpenJDK. Modern UI 5.0.0 installeras separat; egna Zimlets måste anpassas i förväg och CSP ska stängas av under uppdateringen."
date: "2026-12-17"
kategorie: "Zimbra"
timeToRead: "8 min lästid"
themen:
  - zimbra
produkte:
  - "zimbra"
protokolle:
  - "releases"
  - "haertung"
slug: "zimbra-collaboration-10-1-23-20-sakerhetsfixar-modern-ui-5-0-0-med-csp-och-ny"
translationId: article-c41cdb6af7612824
translationOf: zimbra-releases-10-1-23
url: https://rafaelpfister.ch/sv/blog/zimbra-collaboration-10-1-23-20-sakerhetsfixar-modern-ui-5-0-0-med-csp-och-ny
translationSourceHash: a467b12f46acfe961aa0cf13a5fbae555a4c895c2eb0f4a8303162c8616976d5
translationModel: gpt-5.6-terra
translatedAt: 2026-12-17T09:41:00.904Z
translationReview: automatic
---

# Zimbra Collaboration 10.1.23: 20 säkerhetsfixar, Modern UI 5.0.0 med CSP och ny installationsordning

Zimbra publicerade den 17 december 2026 patchversionen 10.1.23 av Zimbra Collaboration. Release Notes listar 20 säkerhetsfixar, däribland två autentiserade sårbarheter för fjärrkörning av kod, en Command Injection, en behörighetseskalering via `sudo`, ett kringgående av auktorisering vid postlådelegering och många XSS-sårbarheter i Classic Web Client. Det medföljande OpenJDK uppdateras till 17.0.21.1 och åtgärdar därmed Java4Shell (CVE-2026-114938). Därtill kommer Modern UI 5.0.0 med Content Security Policy (CSP), MFA för Exchange ActiveSync och omkring 20 felrättningar. Versionen ändrar installationen: Modern UI-paketen installeras separat från `zimbra-patch`, och egna Modern Zimlets måste anpassas i förväg. Den riktar sig till alla operatörer av Zimbra 10.1. Föregående version med NGINX-fixarna i proxyn beskrivs i artikeln [Zimbra Collaboration 10.1.22](/blog/zimbra-releases-10-1-22).

## Versionerna i översikt

| Version | Datum | Typ | Huvudpunkter |
|---|---|---|---|
| 10.1.23 | 17.12.2026 | Patchversion | 20 säkerhetsfixar (bl.a. RCE, Command Injection, XSS, OpenJDK 17.0.21.1 mot CVE-2026-114938), Modern UI 5.0.0 med CSP, MFA för ActiveSync, separat installation av Modern UI-paketen |

## Säkerhetsfixar i 10.1.23

Tabellen över säkerhetsfixar i Release Notes innehåller bara en beskrivning per post, utan CVE-identifierare, CVSS-värde eller klassificering; undantagen är de två OpenJDK-posterna. Sidan Zimbra Security Advisories innehöll den 17 december 2026 ännu inga poster för 10.1.23. Ingen av fixarna är markerad som utnyttjad i Release Notes.

Fixar på servern:

- **Autentiserad Remote Code Execution (två sårbarheter):** I Admin SOAP API valideras attributet `zimbraMtaMyNetworks` nu strikt; vid skapandet av konfigurationen maskeras attributet `zimbraSpamSubjectTag` korrekt. Båda sårbarheterna förutsätter inloggning.
- **Command Injection i `zmauditswatch`:** Sårbarheten gjorde det möjligt att köra obehöriga systemkommandon om `zimbra_additional_logging` är aktiverat.
- **Lokal behörighetseskalering:** Behörigheterna för `sudo` för verktyget `zmunbound` har begränsats.
- **Kringgående av auktorisering vid postlådelegering:** Zimbra har tagit bort de gamla SOAP-hanterarna `GrantPermissionRequest` och `RevokePermissionRequest`. Kontrollera om egna skript eller integrationer fortfarande använder dessa requests.
- **Skickande via externa virtuella konton:** Externa virtuella konton kunde skicka meddelanden via ändrade SOAP-requests och placera dem i mappen ”Skickat” hos interna användare. Servern kontrollerar nu om kontot hör till den inloggade användaren och om det externa kontot får skicka (ZBUG-5175).

Fixar i Web Client:

- **Reflected XSS på inloggningssidan** via GET-parametern `zrememberme`.
- **Stored XSS via manipulerade HTML-e-postmeddelanden** i Classic Web App, som kör skriptkod vid visning; Release Notes klassificerar denna sårbarhet som kritisk.
- **Ytterligare XSS-sårbarheter i Classic Web Client:** manipulerade organisatörsadresser i kalendern (vid förslag på ny mötestid), deltagaradresser från kalenderresurser, visningsnamn för avsändare, Attach-Mail-Picker, HTML-utskriftsvyn för konversationer (ämne) och delade mappar (metadata), dokumentförhandsvisningar (skaparmetadata från importerade arkiv), kontaktbilder i delade adressböcker och XML-bilagor.

Fixar i medföljande komponenter:

- **zimbra-php** har uppdaterats till 8.3.37; Release Notes nämner ”multiple security vulnerabilities”, men inga CVE-identifierare.
- **OpenJDK 17.0.21.1** åtgärdar CVE-2026-114938 (Java4Shell). Oracle bedömer sårbarheten som CNA med CVSS 3.1 8.1 (Heap-based Buffer Overflow, CWE-122, hög attackkomplexitet, utan inloggning via nätverket). CISA-ADP-bedömningen i CVE-posten är ”Exploitation: none”. Bakgrund och villkor beskrivs i artikeln [Java4Shell (CVE-2026-114938)](/blog/java4shell-cve-2026-114938).
- **OpenJDK-Truststore:** Zimbra har tagit bort berörda CA-certifikat från Truststore för att åtgärda CVE-2026-91403. Oracle bedömer denna sårbarhet i JSSE-komponenten med CVSS 3.1 9.1 (utan inloggning via nätverket, påverkan på konfidentialitet och integritet); CISA-ADP klassificerar den som CWE-327 och noterar ”Exploitation: none”. Release Notes anger inte vilka CA-certifikat som har tagits bort.

Ingen av de två CVE-posterna har en post i CISA KEV-katalogen (status den 17 december 2026).

## Modern UI 5.0.0 och Content Security Policy

Modern Web App går från 4.x till Modern UI 5.0.0, som bygger på Node.js 24 LTS och npm 11 och har inbyggt stöd för CSP. Policyn hanteras via attributet `zimbraReverseProxyModernCSPPolicy`, och läget via `zimbraReverseProxyModernCSP`. Vid användning av CloudSuite-Zimlets (Google Drive, Dropbox, Slack) måste deras origins läggas till i policyn.

Egna Modern Zimlets som byggts för 10.1.22 eller tidigare måste byggas om med Node.js 24, npm 11 och `@zimbra/zimlet-cli` 20.0.0 samt anpassas till den striktare CSP:n innan Modern UI-paketen installeras. Zimlets för Classic Web App påverkas enligt installationsanvisningen inte.

Enligt installationsanvisningen är CSP som standard aktivt i miljöer med flera servrar. Sätt CSP på den första LDAP-servern till `off` före uppdateringen, kontrollera värdet och starta om proxyn på varje proxyserver (som användaren `zimbra`):

```bash
zmprov -l mcf zimbraReverseProxyModernCSP off
zmprov -l gcf zimbraReverseProxyModernCSP
zmproxyctl restart
```

<details class="options-details">
<summary>Förklarade alternativ</summary>

| Alternativ | Effekt |
|---|---|
| `-l` | `zmprov` skriver respektive läser direkt i LDAP i stället för via SOAP |
| `mcf` | modifyConfig: anger ett globalt konfigurationsattribut |
| `gcf` | getConfig: visar det aktuella värdet för ett globalt attribut |
| `off`, `report-only`, `enforce` | CSP avstängt, endast rapporterande eller tillämpat |

</details>

Först när alla servrar har uppdaterats och alla Zimlets har migrerats sätter du värdet till `report-only` och kontrollerar webbläsarkonsolen för CSP-överträdelser; utan överträdelser följer `enforce`. Efter varje ändring krävs `zmproxyctl restart` på varje proxyserver. CSP-inställningar på domännivå kan åsidosätta den globala inställningen.

## Ytterligare nyheter

- **Autentisering:** MFA för Exchange ActiveSync för domäner med Okta-inloggning (lösenord plus TOTP), IdP-stödd MFA för EAS (`custom:idp-ropc`), en växel för Trusted Devices i Admin Console och inbyggd OAuth2 för Zimbra Native App. För EAS-MFA krävs dessutom paketet `zimbra-extension-thirdparty-mfa` på alla mailbox-servrar. Installationen aktiverar inte funktionen. En domän får sättas till `custom:idp-ropc` först när alla mailbox-servrar kör 10.1.23 och extensionen är installerad. Release Notes varnar för att avvikelser från ordningen i Admin Guide kan leda till upprepade inloggningsfel, spärrar genom Rejection Cache eller spärrade Okta-konton.
- **Modern Web App:** 27 ytterligare afrikanska språk, en inställning för skalning av kalendern, Lucide-ikoner, sökning efter avsändare och ämne, nya kortkommandon, autofyllning via Zimlet `zimbra-zimlet-autocomplete` samt en ordboksbaserad stavningskontroll som kan tvingas före sändning via `zimbraPrefSpellCheckBeforeSend`.

## Felrättningar

Bland de åtgärdade felen är särskilt dessa relevanta för drift:

- ZBUG-5493: NullPointerException vid MIME-parsning, vilket ledde till fel vid LMTP-leverans.
- ZBUG-5676: `zmrabbitmqctl` kunde förhindra omstarter.
- ZBUG-5664: Långa lösenord med `]]` avvisades felaktigt.
- ZBUG-5079: OutOfMemoryError vid REST-export; ZBUG-4969: importer misslyckades i underhållsläge.
- ZBUG-5723 och ZBUG-5655: ”Send as Attachment” i ZCO 1952 och skadad signaturformatering i Outlook (ZCO, ny build 1953).
- ZBUG-5267, ZBUG-4722, ZBUG-2512: EWS-fel med andra postlådor i avsändarfältet, vid synkronisering med Apple Mail och med flera EWS-konton.
- ZBUG-5440: Bilagor i Boxer via ActiveSync laddades inte klart.
- ZBUG-5487: Sökningen i Modern Web App var begränsad till 100 träffar.

## Installation av patchen

Installationsanvisningen för 10.1.23 anger ordningen LDAP, LDS, MTA, Proxy och sist Mailbox för miljöer med flera servrar. Patchar är kumulativa, det finns ingen automatisk rollback och efter uppdateringen går det inte att återgå till föregående version. Skapa först en fullständig backup och säkerhetskopiera tredjepartskonfigurationer som SAML, eftersom patchen skriver över dem.

På mailbox-servrarna skiljer instruktionen mellan två fall. Utan egna Modern Zimlets är en systemuppdatering (`yum update` respektive `apt upgrade`) möjlig, som även uppdaterar Modern UI-paketen. Med egna Modern Zimlets installeras paketen individuellt och Modern UI-paketen först efter anpassning av Zimlets; under RHEL är stegen enligt instruktionen följande (som `root`, omstart som `zimbra`):

```bash
yum clean metadata
yum check-update
yum install zimbra-patch
yum install zimbra-modern-ui zimbra-modern-zimlets zimbra-zimlet-document-editor
su - zimbra
zmmailboxdctl restart
```

Under Ubuntu ersätter `apt-get update` de två `yum`-kommandona för uppdatering av metadata, och paketen installeras med `apt-get install`. För de andra rollerna anger instruktionen paketen `zimbra-ldap-patch`, `zimbra-lds-patch`, `zimbra-mta-patch` och `zimbra-proxy-patch` med respektive omstarter. Från patch 10.1.24, som enligt Release Notes är planerad till februari 2027, installerar `zimbra-patch` åter Modern UI-paketen.

## Kända problem

- **Utgången GPG-nyckel under Ubuntu (öppet):** Installationsanvisningen för 10.1.23 påpekar fortfarande att GPG-nyckeln för Zimbra-paketen för Ubuntu har gått ut och att en ny nyckel måste hämtas före uppdateringen; instruktionen innehåller kommandot för detta.
- **NGINX-version i sårbarhetsskannrar (oförändrat):** Paketet `zimbra-nginx` har i 10.1.23 build 1.24.0-1zimbra8.8b10, medan NGINX-versionen i paketnamnet förblir 1.24.0. Skannrar som bara utvärderar versionsnumret kan därför fortsatt rapportera NGINX-sårbarheterna som åtgärdades i 10.1.22. Release Notes anger inte vad som har ändrats jämfört med build 8.8b9.
- Release Notes för 10.1.23 listar inga egna Known Issues.

## Supportstatus för andra grenar

På sidan Zimbra Releases anges slutet för General Support för 10.0 till den 30 juni 2025 och slutet för Technical Guidance för 9.0 till den 30 juni 2025. Sidan anger inget slutdatum för 10.1-grenen (status den 17 december 2026).

## Rekommenderat tillvägagångssätt

Uppdatera alla Zimbra 10.1-servrar till 10.1.23. Kontrollera först om egna Modern Zimlets används och bygg vid behov om dem med Node.js 24, npm 11 och `@zimbra/zimlet-cli` 20.0.0. Skapa en fullständig backup, säkerhetskopiera SAML- och andra tredjepartskonfigurationer, sätt CSP till `off` och installera patchen i ordningen LDAP, LDS, MTA, Proxy, Mailbox. Installera Modern UI-paketen först efter anpassning av Zimlets och aktivera sedan CSP via `report-only` och `enforce`. Aktivera EAS-MFA först när alla mailbox-servrar har uppdaterats och extensionen är installerad. För 10.0 och 9.0 listas ingen patch med dessa fixar på Releases-sidan; båda grenarna har nått slutet av sin supportperiod.

## Källor

1.  [Zimbra Wiki: Zimbra Releases/10.1.23](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23): Release Notes med datum, nyheter, säkerhetsfixar, felrättningar och paketlista.

2.  [Zimbra Wiki: Patch Installation 10.1.23](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23/patch_installation): Installationssteg, ordning, CSP-kommandon, Modern UI-paket, GPG-nyckel och EAS-MFA-extension.

3.  [Zimbra Wiki: Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases): Versionsöversikt med aktuell patchstatus och slutet för support av 10.0 och 9.0.

4.  [Zimbra Wiki: Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories): Översikt över säkerhetsfixar; poster för 10.1.23 saknades ännu den 17 december 2026.

5.  [CVE.org: CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938): Java4Shell, Heap-based Buffer Overflow i OpenJDK, CVSS 3.1 8.1 (Oracle).

6.  [CVE.org: CVE-2026-91403](https://www.cve.org/CVERecord?id=CVE-2026-91403): Sårbarhet i JSSE-komponenten i Java SE, CVSS 3.1 9.1 (Oracle).

7.  [Zimbra Collaboration 10.1.22: Fixar för fem NGINX-sårbarheter i proxyn](/blog/zimbra-releases-10-1-22): Föregående releaseartikel med NGINX-fixarna och de öppna punkterna.

8.  [Java4Shell (CVE-2026-114938)](/blog/java4shell-cve-2026-114938): Bakgrund om OpenJDK-sårbarheten, berörda konfigurationer och workaround.
