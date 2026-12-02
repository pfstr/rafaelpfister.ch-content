---
title: "Zimbra Collaboration 10.1.22: Korrekturen für fünf NGINX-Schwachstellen im Proxy"
navTitle: "Zimbra Collaboration 10.1.22"
description: "Zimbra Collaboration 10.1.22 vom 2. Dezember 2026 behebt fünf Schwachstellen in der mitgelieferten NGINX-Komponente des Zimbra-Proxys, darunter drei mit CVSS 4.0 9.2. Aktualisiert wird nur das Proxy-Paket; Betreiber mit Proxy-Rolle sollten es zeitnah einspielen."
date: "2026-12-02"
kategorie: "Zimbra"
timeToRead: "5 Min. Lesezeit"
themen:
  - "zimbra"
produkte:
  - "zimbra"
protokolle:
  - "releases"
  - "tls"
slug: "zimbra-releases-10-1-22"
translationId: article-482f34aa133a431f
url: https://rafaelpfister.ch/blog/zimbra-releases-10-1-22
---

# Zimbra Collaboration 10.1.22: Korrekturen für fünf NGINX-Schwachstellen im Proxy

Zimbra hat am 2. Dezember 2026 das Patch-Release 10.1.22 von Zimbra Collaboration (Daffodil) veröffentlicht. Es ist ein reines Sicherheits-Release: Zimbra hat die anwendbaren Upstream-Korrekturen für fünf NGINX-Schwachstellen, die der Hersteller als „NGINX2Root vulnerabilities“ zusammenfasst, in die mitgelieferte NGINX-Komponente des Zimbra-Proxys zurückportiert. Drei der Lücken bewertet F5 als CNA mit CVSS 4.0 9.2, eine mit 8.7 und eine mit 8.3. Neue Funktionen, weitere Fehlerbehebungen oder Known Issues nennen die Release Notes nicht. Das Release richtet sich an alle Betreiber von Zimbra 10.1, auf deren Servern die Proxy-Rolle installiert ist. Zuletzt war Zimbra hier mit der ausgenutzten SNMP-Lücke ein Thema, siehe [CVE-2026-73570: Zimbra Command Injection über SNMP](/blog/zimbra-snmp-cve-2026-73570).

## Die Versionen im Überblick

| Version | Datum | Art | Kernpunkte |
|---|---|---|---|
| 10.1.22 | 02.12.2026 | Patch-Release | NGINX-Korrekturen im Proxy: CVE-2026-123007, CVE-2026-123633, CVE-2026-113425, CVE-2026-118899, CVE-2026-97629 |

## Sicherheitskorrekturen in 10.1.22

Die Release Notes führen die fünf CVE-Kennungen auf, lassen die Spalte für den CVSS-Wert aber leer. Die folgenden Angaben stammen aus den CVE-Einträgen, die F5 als CNA für NGINX veröffentlicht hat. Die dort genannten betroffenen Versionen beziehen sich auf NGINX Open Source und NGINX Plus, nicht auf Zimbra.

- **CVE-2026-123007, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Integer Underflow und Out-of-bounds Write (CWE-191, CWE-787) im Modul `ngx_http_v2_module`. Bei Konfigurationen mit HTTP/2 kann das Flow-Control-Fenster den zulässigen Wert überschreiten. Die Folge ist ein Heap Buffer Overflow, meist mit Absturz des Worker-Prozesses; Codeausführung ist möglich, wenn ASLR deaktiviert ist oder umgangen wird. Veröffentlicht am 18. November 2026.
- **CVE-2026-123633, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Use-after-free (CWE-416) im Modul `ngx_http_v2_module`. Betroffen sind Konfigurationen, die HTTP/2 gegenüber Clients verwenden und an ein Backend weiterleiten. Eine präparierte Anfrage kann den Fehler in einem Worker auslösen, dem die `worker_connections` ausgehen. Folgen sind Denial of Service und, bei deaktiviertem oder umgangenem ASLR, möglicherweise Codeausführung. Veröffentlicht am 18. November 2026.
- **CVE-2026-113425, CVSS 4.0 9.2 (CVSS 3.1 8.1):** Use-after-free (CWE-416) im Modul `ngx_mail_proxy_module`. Ein entfernter Angreifer ohne Anmeldung kann einen Worker zum Absturz bringen oder dessen Speicher beschädigen; Codeausführung ist bei deaktiviertem oder umgangenem ASLR möglich. Als Workaround nennt der CVE-Eintrag, die Listener auf vertrauenswürdige Netze zu beschränken. Veröffentlicht am 18. November 2026.
- **CVE-2026-118899, CVSS 4.0 8.7 (CVSS 3.1 7.5):** Endlosschleife (CWE-835) im Modul `ngx_http_core_module`. Ist an einer `listen`-Direktive im `http`-Block der Parameter `ssl` gesetzt und TLSv1.3 aktiviert, kann eine präparierte TLS-Verbindung beim Lesen des Request Body eine Endlosschleife im Worker auslösen. Der Worker nimmt danach keine Verbindungen mehr an. Es handelt sich um einen Denial of Service ohne Anmeldung. Veröffentlicht am 18. November 2026.
- **CVE-2026-97629, CVSS 4.0 8.3 (CVSS 3.1 6.5):** Verwendung einer nicht initialisierten Ressource (CWE-908) im Modul `ngx_http_ssl_module`. Wird `ssl_session_cache shared:name:size` ohne eigene `ssl_session_ticket_key`-Datei verwendet, kann ein Angreifer ohne Anmeldung Client-SSL-Sitzungen fälschen und damit unter Umständen die Prüfung von Client-Zertifikaten umgehen. Nicht betroffen sind laut CVE-Eintrag Systeme mit `ssl_session_tickets off`. Veröffentlicht am 14. Oktober 2026.

Die CISA-ADP-Bewertung in allen fünf CVE-Einträgen lautet „Exploitation: none“; in den Einträgen ist keine der Lücken als im CISA-KEV-Katalog geführt vermerkt (Stand 2. Dezember 2026). Die CVE-Einträge zu CVE-2026-123007 und CVE-2026-123633 verweisen allerdings auf veröffentlichte Forschungsarbeiten zur Remote Code Execution, unter anderem von Wiz, Rapid7 und Xint.io. Welche der genannten Konfigurationsbedingungen (HTTP/2, Mail-Proxy, TLSv1.3, Session-Cache) auf einen Zimbra-Proxy in seiner Standardkonfiguration zutreffen, geben die Release Notes nicht an.

## Geänderte Pakete

Laut Release Notes enthält 10.1.22 ausschliesslich Pakete für den Proxy:

| Paket | Version |
|---|---|
| `zimbra-proxy-patch` | 10.1.22.1795848496-1 |
| `zimbra-proxy-components` | 1.0.17-1zimbra8.8b1 |
| `zimbra-nginx` | 1.24.0-1zimbra8.8b9 |

Die NGINX-Version im Paketnamen bleibt 1.24.0; die Korrekturen sind zurückportiert, die Änderung zeigt sich nur in der Build-Kennung. Schwachstellenscanner, die allein die NGINX-Versionsnummer auswerten, können die Lücken deshalb auch nach dem Update weiter melden. Prüfen Sie in diesem Fall die installierte Paketversion von `zimbra-nginx`.

## Installation des Patches

Die Release Notes verweisen auf die Patch-Installationsanleitung für 10.1. Sie nennt für Systeme mit mehreren Servern die Reihenfolge LDAP, LDS, MTA, Proxy und zuletzt Mailbox. Patches sind kumulativ, ein automatisches Rollback gibt es nicht, und nach dem Update lässt sich nicht auf das vorherige Release zurückkehren. Der Hersteller empfiehlt deshalb vor jedem Patch ein vollständiges Backup sowie eine Sicherung von Konfigurationen Dritter wie SAML, da der Patch diese überschreibt.

Auf dem Proxy-Server unter RHEL lauten die Schritte gemäss Anleitung (als `root`):

```bash
yum clean metadata
yum check-update
yum install zimbra-proxy-patch
su - zimbra
zmproxyctl restart
zmmemcachedctl restart
```

Unter Ubuntu ersetzt `apt-get update` die beiden `yum`-Befehle zur Aktualisierung der Metadaten, das Paket wird mit `apt-get install zimbra-proxy-patch` installiert; die Neustarts von Proxy und Memcached sind identisch. Ist auf dem Proxy-Server SNMP installiert, nennt die Anleitung zusätzlich das Paket `zimbra-snmp-components`. Für Ubuntu weist die Anleitung darauf hin, dass der GPG-Schlüssel der Zimbra-Pakete abgelaufen ist und vor dem Update ein neuer Schlüssel bezogen werden muss; den Befehl dazu enthält die Anleitung.

## Supportstand anderer Branches

Auf der Seite Zimbra Releases ist für 10.0 das Ende des General Support am 30. Juni 2025 vermerkt (letzter Patch 10.0.18), für 9.0 das Ende der Technical Guidance am 30. Juni 2025 (letzter Patch 46). Ein Enddatum für den 10.1-Branch nennt die Seite nicht (Stand 2. Dezember 2026). Für die älteren Branches ist auf der Seite kein Patch mit den NGINX-Korrekturen aufgeführt.

## Empfohlenes Vorgehen

Zielversion ist 10.1.22. Da das Release nur die Proxy-Pakete ändert, betrifft das Update die Server mit Proxy-Rolle; bei Installationen, die noch nicht auf 10.1.21 stehen, enthält der kumulative Patch auch die Korrekturen der Zwischenversionen, die dann auf allen Rollen in der genannten Reihenfolge einzuspielen sind. Erstellen Sie vorher ein vollständiges Backup, sichern Sie SAML- und andere Fremdkonfigurationen und starten Sie nach der Installation Proxy und Memcached neu. Bis das Update eingespielt ist, nennen die CVE-Einträge als Workarounds, Mail-Proxy-Listener auf vertrauenswürdige Netze zu beschränken (CVE-2026-113425) und für CVE-2026-97629 entweder `ssl_session_tickets off` zu setzen oder Ticket-Schlüssel aus einer Datei per `ssl_session_ticket_key` zu laden; ob und wie sich diese Einstellungen in der von Zimbra generierten Proxy-Konfiguration dauerhaft setzen lassen, beschreiben die Quellen nicht. Für 10.0 und 9.0 ist kein Patch mit diesen Korrekturen aufgeführt; beide Branches haben laut Releases-Seite das Supportende erreicht.

## Quellen

1.  [Zimbra Wiki: Zimbra Releases/10.1.22](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.22): Release Notes mit Datum, den fünf CVE-Kennungen und der Paketliste.

2.  [Zimbra Wiki: Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases): Versionsübersicht mit aktuellem Patch-Stand und Supportende von 10.0 und 9.0.

3.  [Zimbra Wiki: Patch Installation 10.1](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.0/patch_installation): Installationsschritte, Reihenfolge im Multi-Server-Betrieb, Hinweise zu Backup und GPG-Schlüssel.

4.  [Zimbra Wiki: Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories): Übersicht der Sicherheitskorrekturen; Einträge zu 10.1.22 fehlten am 2. Dezember 2026 noch.

5.  [CVE.org: CVE-2026-123007](https://www.cve.org/CVERecord?id=CVE-2026-123007): Integer Underflow in ngx_http_v2_module, CVSS 4.0 9.2.

6.  [CVE.org: CVE-2026-123633](https://www.cve.org/CVERecord?id=CVE-2026-123633): Use-after-free in ngx_http_v2_module, CVSS 4.0 9.2.

7.  [CVE.org: CVE-2026-113425](https://www.cve.org/CVERecord?id=CVE-2026-113425): Use-after-free in ngx_mail_proxy_module, CVSS 4.0 9.2, Workaround über vertrauenswürdige Netze.

8.  [CVE.org: CVE-2026-118899](https://www.cve.org/CVERecord?id=CVE-2026-118899): Endlosschleife bei TLSv1.3 in ngx_http_core_module, CVSS 4.0 8.7.

9.  [CVE.org: CVE-2026-97629](https://www.cve.org/CVERecord?id=CVE-2026-97629): Gefälschte SSL-Sitzungen in ngx_http_ssl_module, CVSS 4.0 8.3, mit Workarounds.

10.  [CVE-2026-73570: Zimbra Command Injection über SNMP](/blog/zimbra-snmp-cve-2026-73570): Vorheriger Zimbra-Artikel zur ausgenutzten SNMP-Lücke, behoben in 10.1.20.
