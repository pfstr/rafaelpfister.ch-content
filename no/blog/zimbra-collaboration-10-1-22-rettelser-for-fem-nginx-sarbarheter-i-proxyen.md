---
title: "Zimbra Collaboration 10.1.22: Rettelser for fem NGINX-sårbarheter i proxyen"
navTitle: "Zimbra Collaboration 10.1.22"
description: "Zimbra Collaboration 10.1.22 fra 2. desember 2026 retter fem sårbarheter i den medfølgende NGINX-komponenten i Zimbra-proxyen, inkludert tre med CVSS 4.0 9.2. Bare proxy-pakken oppdateres; operatører med proxy-rollen bør installere den snarlig."
date: "2026-12-02"
kategorie: "Zimbra"
timeToRead: "5 min lesetid"
themen:
  - zimbra
produkte:
  - "zimbra"
protokolle:
  - "releases"
  - "tls"
slug: "zimbra-collaboration-10-1-22-rettelser-for-fem-nginx-sarbarheter-i-proxyen"
translationId: article-482f34aa133a431f
translationOf: zimbra-releases-10-1-22
url: https://rafaelpfister.ch/no/blog/zimbra-collaboration-10-1-22-rettelser-for-fem-nginx-sarbarheter-i-proxyen
translationSourceHash: 0d9025142eadd568636c8807d78b1ba5d5df9b948d30e5fe1a1e165cd91a01c2
translationModel: gpt-5.6-terra
translatedAt: 2026-12-02T09:28:00.553Z
translationReview: automatic
---

# Zimbra Collaboration 10.1.22: Rettelser for fem NGINX-sårbarheter i proxyen

Zimbra publiserte 2. desember 2026 patchutgivelsen 10.1.22 for Zimbra Collaboration (Daffodil). Dette er en ren sikkerhetsutgivelse: Zimbra har tilbakeportert de relevante oppstrømsrettelsene for fem NGINX-sårbarheter, som produsenten oppsummerer som «NGINX2Root vulnerabilities», til den medfølgende NGINX-komponenten i Zimbra-proxyen. F5 vurderer tre av sårbarhetene som CNA til CVSS 4.0 9.2, én til 8.7 og én til 8.3. Release Notes nevner ingen nye funksjoner, ytterligere feilrettinger eller Known Issues. Utgivelsen er rettet mot alle operatører av Zimbra 10.1 der proxy-rollen er installert på serverne. Sist var Zimbra aktuelt her med den utnyttede SNMP-sårbarheten, se [CVE-2026-73570: Zimbra Command Injection via SNMP](/blog/zimbra-snmp-cve-2026-73570).

## Versjonene i oversikt

| Versjon | Dato | Type | Hovedpunkter |
|---|---|---|---|
| 10.1.22 | 02.12.2026 | Patchutgivelse | NGINX-rettelser i proxyen: CVE-2026-123007, CVE-2026-123633, CVE-2026-113425, CVE-2026-118899, CVE-2026-97629 |

## Sikkerhetsrettelser i 10.1.22

Release Notes oppgir de fem CVE-identifikatorene, men lar kolonnen for CVSS-verdi stå tom. Følgende opplysninger stammer fra CVE-oppføringene som F5 har publisert som CNA for NGINX. De berørte versjonene som er oppgitt der, gjelder NGINX Open Source og NGINX Plus, ikke Zimbra.

- **CVE-2026-123007, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Integer underflow og out-of-bounds write (CWE-191, CWE-787) i modulen `ngx_http_v2_module`. I konfigurasjoner med HTTP/2 kan flytkontrollvinduet overskride den tillatte verdien. Resultatet er en heap buffer overflow, vanligvis med krasj i worker-prosessen; kodekjøring er mulig dersom ASLR er deaktivert eller omgås. Publisert 18. november 2026.
- **CVE-2026-123633, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Use-after-free (CWE-416) i modulen `ngx_http_v2_module`. Berørt er konfigurasjoner som bruker HTTP/2 mot klienter og videresender til en backend. En manipulert forespørsel kan utløse feilen i en worker som går tom for `worker_connections`. Konsekvensene er denial of service og, dersom ASLR er deaktivert eller omgås, muligens kodekjøring. Publisert 18. november 2026.
- **CVE-2026-113425, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Use-after-free (CWE-416) i modulen `ngx_mail_proxy_module`. En ekstern angriper uten innlogging kan få en worker til å krasje eller skade minnet dens; kodekjøring er mulig dersom ASLR er deaktivert eller omgås. Som workaround oppgir CVE-oppføringen at lytterne skal begrenses til pålitelige nettverk. Publisert 18. november 2026.
- **CVE-2026-118899, CVSS 4.0 8.7 (CVSS 3.1 7.5):** Uendelig løkke (CWE-835) i modulen `ngx_http_core_module`. Dersom parameteren `ssl` er satt i en `listen`-direktiv i `http`-blokken og TLSv1.3 er aktivert, kan en manipulert TLS-forbindelse utløse en uendelig løkke i workeren under lesing av request body. Workeren godtar deretter ikke flere forbindelser. Dette er en denial of service uten innlogging. Publisert 18. november 2026.
- **CVE-2026-97629, CVSS 4.0 8.3 (CVSS 3.1 6.5):** Bruk av en ikke-initialisert ressurs (CWE-908) i modulen `ngx_http_ssl_module`. Dersom `ssl_session_cache shared:name:size` brukes uten egen `ssl_session_ticket_key`-fil, kan en angriper uten innlogging forfalske klient-SSL-økter og dermed under visse omstendigheter omgå kontrollen av klientsertifikater. Ifølge CVE-oppføringen er systemer med `ssl_session_tickets off` ikke berørt. Publisert 14. oktober 2026.

CISA-ADP-vurderingen i alle fem CVE-oppføringene er «Exploitation: none»; ingen av sårbarhetene er i oppføringene merket som ført i CISA KEV-katalogen (per 2. desember 2026). CVE-oppføringene for CVE-2026-123007 og CVE-2026-123633 viser imidlertid til publiserte forskningsarbeider om Remote Code Execution, blant annet fra Wiz, Rapid7 og Xint.io. Release Notes oppgir ikke hvilke av de nevnte konfigurasjonsbetingelsene (HTTP/2, Mail Proxy, TLSv1.3, Session Cache) som gjelder for en Zimbra-proxy i standardkonfigurasjonen.

## Endrede pakker

Ifølge Release Notes inneholder 10.1.22 utelukkende pakker for proxyen:

| Pakke | Versjon |
|---|---|
| `zimbra-proxy-patch` | 10.1.22.1795848496-1 |
| `zimbra-proxy-components` | 1.0.17-1zimbra8.8b1 |
| `zimbra-nginx` | 1.24.0-1zimbra8.8b9 |

NGINX-versjonen i pakkenavnet forblir 1.24.0; rettelsene er tilbakeportert, og endringen vises kun i build-identifikatoren. Sårbarhetsskannere som bare vurderer NGINX-versjonsnummeret, kan derfor fortsatt rapportere sårbarhetene etter oppdateringen. Kontroller i så fall den installerte pakkeversjonen av `zimbra-nginx`.

## Installering av patchen

Release Notes viser til installasjonsveiledningen for patcher til 10.1. For systemer med flere servere angir den rekkefølgen LDAP, LDS, MTA, Proxy og til slutt Mailbox. Patcher er kumulative, det finnes ingen automatisk rollback, og etter oppdateringen kan man ikke gå tilbake til forrige utgivelse. Produsenten anbefaler derfor en fullstendig sikkerhetskopi før hver patch, samt sikring av tredjepartskonfigurasjoner som SAML, ettersom patchen overskriver disse.

På proxy-serveren under RHEL er trinnene ifølge veiledningen som `root`:

```bash
yum clean metadata
yum check-update
yum install zimbra-proxy-patch
su - zimbra
zmproxyctl restart
zmmemcachedctl restart
```

I Ubuntu erstatter `apt-get update` de to `yum`-kommandoene for oppdatering av metadataene, og pakken installeres med `apt-get install zimbra-proxy-patch`; omstartene av Proxy og Memcached er identiske. Dersom SNMP er installert på proxy-serveren, angir veiledningen i tillegg pakken `zimbra-snmp-components`. For Ubuntu påpeker veiledningen at GPG-nøkkelen for Zimbra-pakkene er utløpt og at en ny nøkkel må hentes før oppdateringen; veiledningen inneholder kommandoen for dette.

## Supportstatus for andre grener

På siden Zimbra Releases er slutten på General Support for 10.0 oppgitt til 30. juni 2025 (siste patch 10.0.18), og slutten på Technical Guidance for 9.0 til 30. juni 2025 (siste patch 46). Siden oppgir ingen sluttdato for 10.1-grenen (per 2. desember 2026). For de eldre grenene er det ikke oppført noen patch med NGINX-rettelsene på siden.

## Anbefalt fremgangsmåte

Målversjonen er 10.1.22. Siden utgivelsen bare endrer proxy-pakkene, gjelder oppdateringen serverne med proxy-rollen; for installasjoner som ennå ikke kjører 10.1.21, inneholder den kumulative patchen også rettelsene i mellomversjonene, som da må installeres på alle roller i angitt rekkefølge. Opprett først en fullstendig sikkerhetskopi, sikre SAML- og andre tredjepartskonfigurasjoner, og start Proxy og Memcached på nytt etter installasjonen. Inntil oppdateringen er installert, oppgir CVE-oppføringene som workarounds å begrense Mail Proxy-lyttere til pålitelige nettverk (CVE-2026-113425) og, for CVE-2026-97629, enten å sette `ssl_session_tickets off` eller laste ticket-nøkler fra en fil via `ssl_session_ticket_key`; kildene beskriver ikke om og hvordan disse innstillingene kan settes varig i proxy-konfigurasjonen som genereres av Zimbra. For 10.0 og 9.0 er det ikke oppført noen patch med disse rettelsene; begge grenene har ifølge Releases-siden nådd slutten på supportperioden.

## Kilder

1.  [Zimbra Wiki: Zimbra Releases/10.1.22](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.22): Release Notes med dato, de fem CVE-identifikatorene og pakkelisten.

2.  [Zimbra Wiki: Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases): Versjonsoversikt med gjeldende patchstatus og slutten på support for 10.0 og 9.0.

3.  [Zimbra Wiki: Patch Installation 10.1](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.0/patch_installation): Installasjonstrinn, rekkefølge i multi-server-drift, merknader om sikkerhetskopi og GPG-nøkkel.

4.  [Zimbra Wiki: Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories): Oversikt over sikkerhetsrettelser; oppføringer for 10.1.22 manglet fortsatt 2. desember 2026.

5.  [CVE.org: CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007): Integer underflow i ngx_http_v2_module, CVSS 4.0 9.2.

6.  [CVE.org: CVE-2026-123633](https://www.cve.org/CVERecord?id=CVE-2026-123633): Use-after-free i ngx_http_v2_module, CVSS 4.0 9.2.

7.  [CVE.org: CVE-2026-113425](https://www.cve.org/CVERecord?id=CVE-2026-113425): Use-after-free i ngx_mail_proxy_module, CVSS 4.0 9.2, workaround via pålitelige nettverk.

8.  [CVE.org: CVE-2026-118899](https://www.cve.org/CVERecord?id=CVE-2026-118899): Uendelig løkke med TLSv1.3 i ngx_http_core_module, CVSS 4.0 8.7.

9.  [CVE.org: CVE-2026-97629](https://www.cve.org/CVERecord?id=CVE-2026-97629): Forfalskede SSL-økter i ngx_http_ssl_module, CVSS 4.0 8.3, med workarounds.

10.  [CVE-2026-73570: Zimbra Command Injection via SNMP](/blog/zimbra-snmp-cve-2026-73570): Forrige Zimbra-artikkel om den utnyttede SNMP-sårbarheten, rettet i 10.1.20.
