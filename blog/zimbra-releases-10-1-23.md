---
title: "Zimbra Collaboration 10.1.23: 20 Sicherheits-Fixes, Modern UI 5.0.0 mit CSP und neue Installationsreihenfolge"
navTitle: "Zimbra Collaboration 10.1.23"
description: "Zimbra Collaboration 10.1.23 vom 17. Dezember 2026 behebt 20 Sicherheitsprobleme, darunter zwei authentifizierte RCE-Lücken, eine Command Injection und Java4Shell im mitgelieferten OpenJDK. Modern UI 5.0.0 wird separat installiert; eigene Zimlets müssen vorher angepasst und CSP während des Updates abgeschaltet werden."
date: "2026-12-17"
kategorie: "Zimbra"
timeToRead: "8 Min. Lesezeit"
themen:
  - "zimbra"
produkte:
  - "zimbra"
protokolle:
  - "releases"
  - "haertung"
slug: "zimbra-releases-10-1-23"
translationId: article-c41cdb6af7612824
url: https://rafaelpfister.ch/blog/zimbra-releases-10-1-23
---

# Zimbra Collaboration 10.1.23: 20 Sicherheits-Fixes, Modern UI 5.0.0 mit CSP und neue Installationsreihenfolge

Zimbra hat am 17. Dezember 2026 das Patch-Release 10.1.23 von Zimbra Collaboration veröffentlicht. Die Release Notes führen 20 Sicherheits-Fixes auf, darunter zwei authentifizierte Remote-Code-Execution-Lücken, eine Command Injection, eine Rechteausweitung über `sudo`, eine Umgehung der Autorisierung bei der Postfach-Delegation und zahlreiche XSS-Lücken im Classic Web Client. Das mitgelieferte OpenJDK wird auf 17.0.21.1 angehoben und schliesst damit Java4Shell (CVE-2026-114938). Dazu kommen Modern UI 5.0.0 mit Content Security Policy (CSP), MFA für Exchange ActiveSync und rund 20 Fehlerbehebungen. Das Release ändert die Installation: Die Modern-UI-Pakete werden getrennt von `zimbra-patch` installiert, eigene Modern-Zimlets müssen vorher angepasst werden. Es richtet sich an alle Betreiber von Zimbra 10.1. Der vorherige Stand mit den NGINX-Fixes im Proxy ist im Artikel zu [Zimbra Collaboration 10.1.22](/blog/zimbra-releases-10-1-22) beschrieben.

## Die Versionen im Überblick

| Version | Datum | Art | Kernpunkte |
|---|---|---|---|
| 10.1.23 | 17.12.2026 | Patch-Release | 20 Sicherheits-Fixes (u. a. RCE, Command Injection, XSS, OpenJDK 17.0.21.1 gegen CVE-2026-114938), Modern UI 5.0.0 mit CSP, MFA für ActiveSync, getrennte Installation der Modern-UI-Pakete |

## Sicherheits-Fixes in 10.1.23

Die Tabelle der Sicherheits-Fixes in den Release Notes enthält nur eine Beschreibung je Eintrag, ohne CVE-Kennung, CVSS-Wert oder Einstufung; Ausnahmen sind die beiden OpenJDK-Einträge. Die Seite Zimbra Security Advisories enthielt am 17. Dezember 2026 noch keine Einträge zu 10.1.23. Keiner der Fixes ist in den Release Notes als ausgenutzt gekennzeichnet.

Fixes am Server:

- **Authentifizierte Remote Code Execution (zwei Lücken):** In der Admin SOAP API wird das Attribut `zimbraMtaMyNetworks` jetzt streng validiert; bei der Erzeugung der Konfiguration wird das Attribut `zimbraSpamSubjectTag` korrekt maskiert. Beide Lücken setzen eine Anmeldung voraus.
- **Command Injection in `zmauditswatch`:** Die Lücke erlaubte die Ausführung nicht autorisierter Systembefehle, wenn `zimbra_additional_logging` aktiviert ist.
- **Lokale Rechteausweitung:** Die `sudo`-Berechtigungen für das Werkzeug `zmunbound` sind eingeschränkt.
- **Umgehung der Autorisierung bei der Postfach-Delegation:** Zimbra hat die alten SOAP-Handler `GrantPermissionRequest` und `RevokePermissionRequest` entfernt. Prüfen Sie, ob eigene Skripte oder Integrationen diese Requests noch verwenden.
- **Versand über externe virtuelle Konten:** Externe virtuelle Konten konnten über veränderte SOAP-Requests Nachrichten versenden und im Ordner „Gesendet" interner Benutzer ablegen. Der Server prüft jetzt, ob das Konto zum angemeldeten Benutzer passt und ob das externe Konto senden darf (ZBUG-5175).

Fixes im Web Client:

- **Reflected XSS auf der Login-Seite** über den GET-Parameter `zrememberme`.
- **Stored XSS über präparierte HTML-E-Mails** im Classic Web App, die beim Anzeigen Skriptcode ausführen; die Release Notes bezeichnen diese Lücke als kritisch.
- **Weitere XSS-Lücken im Classic Web Client:** präparierte Organisator-Adressen im Kalender (beim Vorschlagen einer neuen Besprechungszeit), Teilnehmer-Adressen von Kalenderressourcen, Anzeigenamen von Absendern, der Attach-Mail-Picker, die HTML-Druckansicht von Konversationen (Betreff) und freigegebenen Ordnern (Metadaten), Dokumentvorschauen (Ersteller-Metadaten aus importierten Archiven), Kontaktbilder in freigegebenen Adressbüchern und XML-Anhänge.

Fixes in mitgelieferten Komponenten:

- **zimbra-php** ist auf 8.3.37 aktualisiert; die Release Notes nennen „multiple security vulnerabilities", aber keine CVE-Kennungen.
- **OpenJDK 17.0.21.1** behebt CVE-2026-114938 (Java4Shell). Oracle bewertet die Lücke als CNA mit CVSS 3.1 8.1 (Heap-based Buffer Overflow, CWE-122, hohe Angriffskomplexität, ohne Anmeldung über das Netzwerk). Die CISA-ADP-Bewertung im CVE-Eintrag lautet „Exploitation: none". Hintergrund und Bedingungen beschreibt der Artikel [Java4Shell (CVE-2026-114938)](/blog/java4shell-cve-2026-114938).
- **OpenJDK-Truststore:** Zimbra hat betroffene CA-Zertifikate aus dem Truststore entfernt, um CVE-2026-91403 zu beheben. Oracle bewertet diese Lücke in der JSSE-Komponente mit CVSS 3.1 9.1 (ohne Anmeldung über das Netzwerk, Auswirkung auf Vertraulichkeit und Integrität); CISA-ADP ordnet sie CWE-327 zu und vermerkt „Exploitation: none". Welche CA-Zertifikate entfernt wurden, nennen die Release Notes nicht.

In keinem der beiden CVE-Einträge ist ein Eintrag im CISA-KEV-Katalog vermerkt (Stand 17. Dezember 2026).

## Modern UI 5.0.0 und Content Security Policy

Das Modern Web App wechselt von 4.x auf Modern UI 5.0.0, das auf Node.js 24 LTS und npm 11 aufbaut und CSP nativ unterstützt. Die Policy wird über das Attribut `zimbraReverseProxyModernCSPPolicy` verwaltet, der Modus über `zimbraReverseProxyModernCSP`. Beim Einsatz der CloudSuite-Zimlets (Google Drive, Dropbox, Slack) müssen deren Origins in die Policy aufgenommen werden.

Eigene Modern-Zimlets, die für 10.1.22 oder früher gebaut wurden, müssen vor der Installation der Modern-UI-Pakete mit Node.js 24, npm 11 und `@zimbra/zimlet-cli` 20.0.0 neu gebaut und an die strengere CSP angepasst werden. Zimlets für das Classic Web App sind laut Installationsanleitung nicht betroffen.

Laut Installationsanleitung ist CSP in Multi-Server-Umgebungen standardmässig aktiv. Setzen Sie CSP auf dem ersten LDAP-Server vor dem Update auf `off`, prüfen Sie den Wert und starten Sie auf jedem Proxy-Server den Proxy neu (als Benutzer `zimbra`):

```bash
zmprov -l mcf zimbraReverseProxyModernCSP off
zmprov -l gcf zimbraReverseProxyModernCSP
zmproxyctl restart
```

<details class="options-details">
<summary>Optionen erklärt</summary>

| Option | Wirkung |
|---|---|
| `-l` | `zmprov` schreibt bzw. liest direkt im LDAP statt über SOAP |
| `mcf` | modifyConfig: setzt ein globales Konfigurationsattribut |
| `gcf` | getConfig: zeigt den aktuellen Wert eines globalen Attributs |
| `off`, `report-only`, `enforce` | CSP ausgeschaltet, nur protokollierend oder durchgesetzt |

</details>

Erst wenn alle Server aktualisiert und alle Zimlets migriert sind, setzen Sie den Wert auf `report-only` und prüfen die Browser-Konsole auf CSP-Verstösse; ohne Verstösse folgt `enforce`. Nach jeder Änderung ist `zmproxyctl restart` auf jedem Proxy-Server nötig. CSP-Einstellungen auf Domain-Ebene können die globale Einstellung übersteuern.

## Weitere Neuerungen

- **Authentifizierung:** MFA für Exchange ActiveSync bei Domains mit Okta-Anmeldung (Passwort plus TOTP), IdP-gestützte MFA für EAS (`custom:idp-ropc`), ein Schalter für Trusted Devices in der Admin Console und natives OAuth2 für die Zimbra-Native-App. Für EAS-MFA ist auf allen Mailbox-Servern zusätzlich das Paket `zimbra-extension-thirdparty-mfa` nötig. Die Installation aktiviert die Funktion nicht. Eine Domain darf erst auf `custom:idp-ropc` gesetzt werden, wenn alle Mailbox-Server auf 10.1.23 stehen und die Extension installiert ist. Die Release Notes warnen, dass eine Abweichung von der Reihenfolge im Admin Guide zu wiederholten Anmeldefehlern, Sperren durch den Rejection Cache oder gesperrten Okta-Konten führen kann.
- **Modern Web App:** 27 zusätzliche afrikanische Sprachen, eine Einstellung zur Skalierung des Kalenders, Lucide-Icons, Suche nach Absender und Betreff, neue Tastenkürzel, Autocomplete über das Zimlet `zimbra-zimlet-autocomplete` sowie eine wörterbuchbasierte Rechtschreibprüfung, die sich über `zimbraPrefSpellCheckBeforeSend` vor dem Senden erzwingen lässt.

## Fehlerbehebungen

Aus den behobenen Fehlern sind für den Betrieb vor allem diese relevant:

- ZBUG-5493: NullPointerException beim MIME-Parsing, die zu Fehlern bei der LMTP-Zustellung führte.
- ZBUG-5676: `zmrabbitmqctl` konnte Neustarts verhindern.
- ZBUG-5664: Lange Passwörter mit `]]` wurden fälschlich abgelehnt.
- ZBUG-5079: OutOfMemoryError beim REST-Export; ZBUG-4969: Importe schlugen im Wartungsmodus fehl.
- ZBUG-5723 und ZBUG-5655: „Send as Attachment" in ZCO 1952 und beschädigte Signaturformatierung in Outlook (ZCO, neu Build 1953).
- ZBUG-5267, ZBUG-4722, ZBUG-2512: EWS-Fehler mit fremden Postfächern im Absenderfeld, bei der Synchronisation mit Apple Mail und bei mehreren EWS-Konten.
- ZBUG-5440: Anhänge in Boxer über ActiveSync wurden nicht fertig geladen.
- ZBUG-5487: Die Suche im Modern Web App war auf 100 Treffer begrenzt.

## Installation des Patches

Die Installationsanleitung für 10.1.23 nennt für Multi-Server-Umgebungen die Reihenfolge LDAP, LDS, MTA, Proxy und zuletzt Mailbox. Patches sind kumulativ, ein automatisches Rollback gibt es nicht, und nach dem Update lässt sich nicht auf das vorherige Release zurückkehren. Erstellen Sie vorher ein vollständiges Backup und sichern Sie Konfigurationen Dritter wie SAML, da der Patch sie überschreibt.

Auf den Mailbox-Servern unterscheidet die Anleitung zwei Fälle. Ohne eigene Modern-Zimlets ist ein Systemupdate (`yum update` bzw. `apt upgrade`) möglich, das auch die Modern-UI-Pakete aktualisiert. Mit eigenen Modern-Zimlets werden die Pakete einzeln installiert und die Modern-UI-Pakete erst nach der Anpassung der Zimlets; unter RHEL lauten die Schritte gemäss Anleitung (als `root`, Neustart als `zimbra`):

```bash
yum clean metadata
yum check-update
yum install zimbra-patch
yum install zimbra-modern-ui zimbra-modern-zimlets zimbra-zimlet-document-editor
su - zimbra
zmmailboxdctl restart
```

Unter Ubuntu ersetzt `apt-get update` die beiden `yum`-Befehle zur Aktualisierung der Metadaten, die Pakete werden mit `apt-get install` installiert. Für die anderen Rollen nennt die Anleitung die Pakete `zimbra-ldap-patch`, `zimbra-lds-patch`, `zimbra-mta-patch` und `zimbra-proxy-patch` mit den jeweiligen Neustarts. Ab Patch 10.1.24, laut Release Notes für Februar 2027 geplant, installiert `zimbra-patch` die Modern-UI-Pakete wieder mit.

## Bekannte Probleme

- **Abgelaufener GPG-Schlüssel unter Ubuntu (offen):** Die Installationsanleitung für 10.1.23 weist weiterhin darauf hin, dass der GPG-Schlüssel der Zimbra-Pakete für Ubuntu abgelaufen ist und vor dem Update ein neuer Schlüssel bezogen werden muss; den Befehl dazu enthält die Anleitung.
- **NGINX-Version in Schwachstellenscannern (unverändert):** Das Paket `zimbra-nginx` steht in 10.1.23 auf Build 1.24.0-1zimbra8.8b10, die NGINX-Version im Paketnamen bleibt 1.24.0. Scanner, die nur die Versionsnummer auswerten, können die in 10.1.22 behobenen NGINX-Lücken deshalb weiter melden. Was sich gegenüber Build 8.8b9 geändert hat, nennen die Release Notes nicht.
- Eigene Known Issues führen die Release Notes zu 10.1.23 nicht auf.

## Supportstand anderer Branches

Auf der Seite Zimbra Releases ist für 10.0 das Ende des General Support am 30. Juni 2025 vermerkt, für 9.0 das Ende der Technical Guidance am 30. Juni 2025. Ein Enddatum für den 10.1-Branch nennt die Seite nicht (Stand 17. Dezember 2026).

## Empfohlenes Vorgehen

Aktualisieren Sie alle Zimbra-10.1-Server auf 10.1.23. Prüfen Sie vorher, ob eigene Modern-Zimlets im Einsatz sind, und bauen Sie diese gegebenenfalls mit Node.js 24, npm 11 und `@zimbra/zimlet-cli` 20.0.0 neu. Erstellen Sie ein vollständiges Backup, sichern Sie SAML- und andere Fremdkonfigurationen, setzen Sie CSP auf `off` und spielen Sie den Patch in der Reihenfolge LDAP, LDS, MTA, Proxy, Mailbox ein. Installieren Sie die Modern-UI-Pakete erst nach der Anpassung der Zimlets und aktivieren Sie CSP danach über `report-only` und `enforce`. EAS-MFA aktivieren Sie erst, wenn alle Mailbox-Server aktualisiert sind und die Extension installiert ist. Für 10.0 und 9.0 ist auf der Releases-Seite kein Patch mit diesen Fixes aufgeführt; beide Branches haben das Supportende erreicht.

## Quellen

1.  [Zimbra Wiki: Zimbra Releases/10.1.23](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23): Release Notes mit Datum, Neuerungen, Sicherheits-Fixes, Fehlerbehebungen und Paketliste.

2.  [Zimbra Wiki: Patch Installation 10.1.23](https://wiki.zimbra.com/wiki/Zimbra_Releases/10.1.23/patch_installation): Installationsschritte, Reihenfolge, CSP-Befehle, Modern-UI-Pakete, GPG-Schlüssel und EAS-MFA-Extension.

3.  [Zimbra Wiki: Zimbra Releases](https://wiki.zimbra.com/wiki/Zimbra_Releases): Versionsübersicht mit aktuellem Patch-Stand und Supportende von 10.0 und 9.0.

4.  [Zimbra Wiki: Zimbra Security Advisories](https://wiki.zimbra.com/wiki/Zimbra_Security_Advisories): Übersicht der Sicherheits-Fixes; Einträge zu 10.1.23 fehlten am 17. Dezember 2026 noch.

5.  [CVE.org: CVE-2026-114938](https://www.cve.org/CVERecord?id=CVE-2026-114938): Java4Shell, Heap-based Buffer Overflow in OpenJDK, CVSS 3.1 8.1 (Oracle).

6.  [CVE.org: CVE-2026-91403](https://www.cve.org/CVERecord?id=CVE-2026-91403): Lücke in der JSSE-Komponente von Java SE, CVSS 3.1 9.1 (Oracle).

7.  [Zimbra Collaboration 10.1.22: Fixes für fünf NGINX-Schwachstellen im Proxy](/blog/zimbra-releases-10-1-22): Vorheriger Release-Artikel mit den NGINX-Fixes und den offenen Punkten.

8.  [Java4Shell (CVE-2026-114938)](/blog/java4shell-cve-2026-114938): Hintergrund zur OpenJDK-Lücke, betroffene Konfigurationen und Workaround.
