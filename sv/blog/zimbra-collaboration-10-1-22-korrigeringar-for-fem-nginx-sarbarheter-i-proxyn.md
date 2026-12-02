---
title: "Zimbra Collaboration 10.1.22: Korrigeringar för fem NGINX-sårbarheter i proxyn"
navTitle: "Zimbra Collaboration 10.1.22"
description: "Zimbra Collaboration 10.1.22 från den 2 december 2026 åtgärdar fem sårbarheter i Zimbra-proxyns medföljande NGINX-komponent, varav tre med CVSS 4.0 9.2. Endast proxypaketet uppdateras; operatörer med proxyrollen bör installera det snarast."
date: "2026-12-02"
kategorie: "Zimbra"
timeToRead: "5 min läsning"
themen:
  - zimbra
produkte:
  - "zimbra"
protokolle:
  - "releases"
  - "tls"
slug: "zimbra-collaboration-10-1-22-korrigeringar-for-fem-nginx-sarbarheter-i-proxyn"
translationId: article-482f34aa133a431f
translationOf: zimbra-releases-10-1-22
url: https://rafaelpfister.ch/sv/blog/zimbra-collaboration-10-1-22-korrigeringar-for-fem-nginx-sarbarheter-i-proxyn
translationSourceHash: 0d9025142eadd568636c8807d78b1ba5d5df9b948d30e5fe1a1e165cd91a01c2
translationModel: gpt-5.6-terra
translatedAt: 2026-12-02T09:27:32.634Z
translationReview: automatic
---

# Zimbra Collaboration 10.1.22: Korrigeringar för fem NGINX-sårbarheter i proxyn

Zimbra publicerade den 2 december 2026 patchversionen 10.1.22 av Zimbra Collaboration (Daffodil). Det är en ren säkerhetsversion: Zimbra har backportat tillämpliga uppströmskorrigeringar för fem NGINX-sårbarheter, som tillverkaren sammanfattar som ”NGINX2Root vulnerabilities”, till Zimbra-proxyns medföljande NGINX-komponent. F5, i rollen som CNA, bedömer tre av sårbarheterna till CVSS 4.0 9.2, en till 8.7 och en till 8.3. Versionsanteckningarna nämner inga nya funktioner, ytterligare felrättningar eller Known Issues. Versionen riktar sig till alla operatörer av Zimbra 10.1 vars servrar har proxyrollen installerad. Senast Zimbra uppmärksammades här var med den utnyttjade SNMP-sårbarheten, se [CVE-2026-73570: Zimbra Command Injection via SNMP](/blog/zimbra-snmp-cve-2026-73570).

## Versionerna i översikt

| Version | Datum | Typ | Huvudpunkter |
|---|---|---|---|
| 10.1.22 | 02.12.2026 | Patchversion | NGINX-korrigeringar i proxyn: CVE-2026-123007, CVE-2026-123633, CVE-2026-113425, CVE-2026-118899, CVE-2026-97629 |

## Säkerhetskorrigeringar i 10.1.22

Versionsanteckningarna listar de fem CVE-beteckningarna men lämnar kolumnen för CVSS-värdet tom. Följande uppgifter kommer från CVE-posterna som F5 har publicerat som CNA för NGINX. De berörda versionerna som anges där avser NGINX Open Source och NGINX Plus, inte Zimbra.

- **CVE-2026-123007, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Integer underflow och out-of-bounds write (CWE-191, CWE-787) i modulen `ngx_http_v2_module`. I konfigurationer med HTTP/2 kan flödeskontrollfönstret överskrida det tillåtna värdet. Följden är ett heap buffer overflow, vanligtvis med en kraschad worker-process; kodexekvering är möjlig om ASLR är inaktiverat eller kringgås. Publicerad den 18 november 2026.
- **CVE-2026-123633, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Use-after-free (CWE-416) i modulen `ngx_http_v2_module`. Konfigurationer som använder HTTP/2 mot klienter och vidarebefordrar till en backend berörs. En preparerad begäran kan utlösa felet i en worker vars `worker_connections` tar slut. Följderna är denial of service och, om ASLR är inaktiverat eller kringgås, eventuellt kodexekvering. Publicerad den 18 november 2026.
- **CVE-2026-113425, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Use-after-free (CWE-416) i modulen `ngx_mail_proxy_module`. En fjärrangripare utan inloggning kan få en worker att krascha eller skada dess minne; kodexekvering är möjlig om ASLR är inaktiverat eller kringgås. Som lösning anger CVE-posten att begränsa lyssnarna till betrodda nätverk. Publicerad den 18 november 2026.
- **CVE-2026-118899, CVSS 4.0 8.7 (CVSS 3.1 7.5):** Oändlig loop (CWE-835) i modulen `ngx_http_core_module`. Om parametern `ssl` är inställd i en `listen`-direktiv i `http`-blocket och TLSv1.3 är aktiverat, kan en preparerad TLS-anslutning utlösa en oändlig loop i workern när request body läses. Workern accepterar därefter inga fler anslutningar. Det handlar om denial of service utan inloggning. Publicerad den 18 november 2026.
- **CVE-2026-97629, CVSS 4.0 8.3 (CVSS 3.1 6.5):** Användning av en oinitierad resurs (CWE-908) i modulen `ngx_http_ssl_module`. Om `ssl_session_cache shared:name:size` används utan en egen `ssl_session_ticket_key`-fil kan en angripare utan inloggning förfalska klient-SSL-sessioner och därmed under vissa omständigheter kringgå kontrollen av klientcertifikat. Enligt CVE-posten berörs inte system med `ssl_session_tickets off`. Publicerad den 14 oktober 2026.

CISA-ADP-bedömningen i samtliga fem CVE-poster lyder ”Exploitation: none”; ingen av sårbarheterna anges i posterna som upptagen i CISA KEV-katalogen (status den 2 december 2026). CVE-posterna för CVE-2026-123007 och CVE-2026-123633 hänvisar dock till publicerade forskningsarbeten om Remote Code Execution, bland annat från Wiz, Rapid7 och Xint.io. Versionsanteckningarna anger inte vilka av de nämnda konfigurationsvillkoren (HTTP/2, mail proxy, TLSv1.3, sessionscache) som gäller för en Zimbra-proxy i standardkonfiguration.

## Ändrade paket

Enligt versionsanteckningarna innehåller 10.1.22 enbart paket för proxyn:

| Paket | Version |
|---|---|
| `zimbra-proxy-patch` | 10.1.22.1795848496-1 |
| `zimbra-proxy-components` | 1.0.17-1zimbra8.8b1 |
| `zimbra-nginx` | 1.24.0-1zimbra8.8b9 |

NGINX-versionen i paketnamnet förblir 1.24.0; korrigeringarna är backportade och ändringen syns endast i build-beteckningen. Sårbarhetsskannrar som enbart utvärderar NGINX-versionsnumret kan därför fortsätta rapportera sårbarheterna även efter uppdateringen. Kontrollera i så fall den installerade paketversionen av `zimbra-nginx`.

## Installation av patchen

Versionsanteckningarna hänvisar till installationsanvisningen för patchar till 10.1. För system med flera servrar anger den ordningen LDAP, LDS, MTA, Proxy och sist Mailbox. Patchar är kumulativa, det finns ingen automatisk återställning och det går inte att återgå till den föregående versionen efter uppdateringen. Tillverkaren rekommenderar därför en fullständig säkerhetskopia före varje patch samt en säkerhetskopia av tredjepartskonfigurationer som SAML, eftersom patchen skriver över dem.

På proxyservern under RHEL är stegen enligt anvisningen följande (som `root`):

```bash
yum clean metadata
yum check-update
yum install zimbra-proxy-patch
su - zimbra
zmproxyctl restart
zmmemcachedctl restart
```

Under Ubuntu ersätter `apt-get update` de två `yum`-kommandona för uppdatering av metadata, och paketet installeras med `apt-get install zimbra-proxy-patch`; omstarterna av Proxy och Memcached är identiska. Om SNMP är installerat på proxyservern anger anvisningen dessutom paketet `zimbra-snmp-components`. För Ubuntu påpekar anvisningen att GPG-nyckeln för Zimbra-paketen har gått ut och att en ny nyckel måste hämtas före uppdateringen; anvisningen innehåller kommandot för detta.

## Supportstatus för andra grenar

På sidan Zimbra Releases anges slutet på General Support för 10.0 till den 30 juni 2025 (senaste patch 10.0.18) och slutet på Technical Guidance för 9.0 till den 30 juni 2025 (senaste patch 46). Sidan anger inget slutdatum för 10.1-grenen (status den 2 december 2026). För de äldre grenarna listas ingen patch med NGINX-korrigeringarna på sidan.

## Rekommenderat tillvägagångssätt

Målversionen är 10.1.22. Eftersom versionen endast ändrar proxypaketen berör uppdateringen servrar med proxyrollen; för installationer som ännu inte kör 10.1.21 innehåller den kumulativa patchen även korrigeringarna från mellanversionerna, vilka då ska installeras på samtliga roller i angiven ordning. Skapa först en fullständig säkerhetskopia, säkerhetskopiera SAML- och andra tredjepartskonfigurationer och starta om Proxy och Memcached efter installationen. Tills uppdateringen är installerad anger CVE-posterna som lösningar att begränsa mail-proxy-lyssnare till betrodda nätverk (CVE-2026-113425) och, för CVE-2026-97629, antingen ange `ssl_session_tickets off` eller läsa in ticketnycklar från en fil med `ssl_session_ticket_key`; källorna beskriver inte om eller hur dessa inställningar kan göras permanent i den proxykonfiguration som Zimbra genererar. För 10.0 och 9.0 listas ingen patch med dessa korrigeringar; enligt releasesidan har båda grenarna nått slutet av sin support.

## Källor

1.  [Zimbra Wiki: Zimbra Releases/10.1.22](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.22): Versionsanteckningar med datum, de fem CVE-beteckningarna och paketlistan.

2.  [Zimbra Wiki: Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases): Versionsöversikt med aktuell patchstatus och supportslut för 10.0 och 9.0.

3.  [Zimbra Wiki: Patch Installation 10.1](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.0/patch_installation): Installationssteg, ordning vid drift med flera servrar, information om säkerhetskopiering och GPG-nyckel.

4.  [Zimbra Wiki: Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories): Översikt över säkerhetskorrigeringar; poster för 10.1.22 saknades fortfarande den 2 december 2026.

5.  [CVE.org: CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007): Integer underflow i ngx_http_v2_module, CVSS 4.0 9.2.

6.  [CVE.org: CVE-2026-123633](https://www.cve.org/CVERecord?id=CVE-2026-123633): Use-after-free i ngx_http_v2_module, CVSS 4.0 9.2.

7.  [CVE.org: CVE-2026-113425](https://www.cve.org/CVERecord?id=CVE-2026-113425): Use-after-free i ngx_mail_proxy_module, CVSS 4.0 9.2, lösning via betrodda nätverk.

8.  [CVE.org: CVE-2026-118899](https://www.cve.org/CVERecord?id=CVE-2026-118899): Oändlig loop med TLSv1.3 i ngx_http_core_module, CVSS 4.0 8.7.

9.  [CVE.org: CVE-2026-97629](https://www.cve.org/CVERecord?id=CVE-2026-97629): Förfalskade SSL-sessioner i ngx_http_ssl_module, CVSS 4.0 8.3, med lösningar.

10.  [CVE-2026-73570: Zimbra Command Injection via SNMP](/blog/zimbra-snmp-cve-2026-73570): Föregående Zimbra-artikel om den utnyttjade SNMP-sårbarheten, åtgärdad i 10.1.20.
