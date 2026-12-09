---
title: "Exchange-Sicherheitsupdates vom Dezember 2026: 13 CVEs behoben, OWA-Notfallmitigation bleibt nötig"
navTitle: "Exchange SU 12/2026"
description: "Das Sicherheitsupdate KB5133455 für Exchange Server SE behebt 13 Schwachstellen und aktualisiert den Server auf Build 15.2.2562.58. Für die aktiv ausgenutzte OWA-Schwachstelle CVE-2026-145693 gibt es weiterhin keinen dauerhaften Fix: Die Microsoft-Mitigation muss aktiv bleiben."
date: "2026-12-09"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "7 Min. Lesezeit"
themen:
  - "exchange-updates"
  - "exchange-onprem-hybrid"
  - "sicherheitsluecken"
produkte:
  - "exchange-updates"
protokolle:
  - "releases"
  - "powershell"
  - "haertung"
slug: "exchange-security-updates-dezember-2026"
translationId: article-88e8948f56d8b0fd
url: https://rafaelpfister.ch/blog/exchange-security-updates-dezember-2026
---

# Exchange-Sicherheitsupdates vom Dezember 2026: 13 CVEs behoben, OWA-Notfallmitigation bleibt nötig

Microsoft veröffentlichte am 8. Dezember 2026 ein Sicherheitsupdate (SU) für Exchange Server SE. KB5133455 behebt 13 Schwachstellen; keine davon war laut Security Update Guide vorab öffentlich bekannt oder wird aktiv ausgenutzt. Besonders ist in diesem Monat, dass die bereits aktiv ausgenutzte OWA-Schwachstelle CVE-2026-145693 nicht Teil des SUs ist: Für sie bleibt die Notfallmitigation erforderlich.

## Für welche Exchange-Versionen das Update verfügbar ist

Das SU vom 8. Dezember 2026 steht für folgende Version bereit:

- **Exchange Server SE, Exchange Server SE RTM Dec26SU**: KB5133455, Build 15.2.2562.58 (15.02.2562.058).

Den eigenen Stand können Sie mit der Übersicht der [Exchange-Buildnummern](/tools/exchange-builds) abgleichen.

Exchange 2016 und Exchange 2019 werden nicht mehr unterstützt, nicht mehr auf Schwachstellen getestet und erhalten keine Updates. Das Period-2-ESU-Programm ist beendet. Microsoft stuft beide Versionen als dauerhaft verwundbar ein und empfiehlt den Umstieg auf Exchange Server SE. Exchange Online ist für die mit diesem SU behobenen Schwachstellen bereits geschützt. In Hybrid-Umgebungen muss das SU dennoch auf jedem Exchange-Server sowie auf Servern und Arbeitsstationen mit Exchange Management Tools installiert werden.

## Die Schwachstellen im Überblick

| CVE | Typ | CVSS |
| --- | --- | --- |
| CVE-2026-118155 | Elevation of Privilege | 8.8 |
| CVE-2026-118158 | Remote Code Execution | 9.8 |
| CVE-2026-132569 | Remote Code Execution | 8.1 |
| CVE-2026-132570 | Elevation of Privilege | 6.5 |
| CVE-2026-132571 | Information Disclosure | 5.9 |
| CVE-2026-132572 | Remote Code Execution | 8.1 |
| CVE-2026-132573 | Spoofing | 9.3 |
| CVE-2026-132575 | Remote Code Execution | 9.8 |
| CVE-2026-132576 | Elevation of Privilege | 6.5 |
| CVE-2026-132577 | Denial of Service | 7.5 |
| CVE-2026-132578 | Spoofing | 7.4 |
| CVE-2026-139917 | Elevation of Privilege | 7.4 |
| CVE-2026-139921 | Elevation of Privilege | 5.4 |

Vier Remote-Code-Execution-Schwachstellen stuft Microsoft als *Critical* ein. [CVE-2026-118158](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) und [CVE-2026-132575](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) haben jeweils CVSS 9.8. Bei CVE-2026-118158 kann ein nicht authentifizierter Angreifer eine präparierte E-Mail mit Anhang senden. Exchange verarbeitet den Anhang für die Indizierung automatisch, der Empfänger muss weder die Nachricht noch den Anhang öffnen. Microsoft nennt als Ursache einen Use-after-free-Fehler (CWE-416).

[CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569) hat CVSS 8.1 und ist die einzige der 13 Schwachstellen, deren Ausnutzung Microsoft für die aktuelle Softwareversion als «Exploitation More Likely» bewertet. Ein nicht authentifizierter Angreifer kann laut FAQ einen präparierten E-Mail-Anhang senden und damit ohne Benutzerinteraktion Code auf dem Server ausführen. Ursache ist ein Heap-basierter Buffer Overflow (CWE-122).

Auch [CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) betrifft den Zugriff auf Postfachdaten: Ein authentifizierter Angreifer mit delegierten eDiscovery-Berechtigungen kann Postfachverwaltungsoperationen ausserhalb seines zugewiesenen Bereichs ausführen. Damit sind unberechtigter Zugriff auf Postfachinhalte und Änderungen an Postfachobjekten möglich. Microsoft bewertet die Lücke mit CVSS 8.8; die Ursache ist fehlerhafte Autorisierung (CWE-863). Für keine der 13 CVEs meldet Microsoft eine öffentliche Bekanntmachung oder aktive Ausnutzung.

## Zwei behobene Funktionsprobleme

KB5133455 behebt zwei weitere Probleme: Modern Auth mit einem New-AuthServer konnte wegen einer falschen Hash-Berechnung für `federationmetadata.xml` fehlschlagen. Zudem konnte OAuth-Authentifizierung eine übermässige Anzahl LDAP-Abfragen auslösen. Der KB-Artikel nennt keine weiteren Schritte nach der Installation für diese beiden Fixes.

## CVE-2026-145693: Mitigation bleibt erforderlich

Das Dezember-SU behebt die aktiv ausgenutzte OWA-Schwachstelle [CVE-2026-145693](/blog/exchange-owa-zero-day-cve-2026-145693) nicht. Microsoft nennt für einen dauerhaften Fix ein künftiges Exchange-SE-Update, ein Veröffentlichungsdatum ist mit Stand 9. Dezember 2026 nicht bekannt. Die Schwachstelle erlaubt unter bestimmten Interaktionsbedingungen die Ausführung von JavaScript im Browser-Kontext, wenn ein Benutzer eine präparierte E-Mail in Outlook Web Access öffnet.

Die Mitigation ist dieselbe wie für CVE-2026-42897. Server, auf denen die frühere Mitigation weiter aktiv ist, sind laut Microsoft bereits für CVE-2026-145693 mitigiert. Der Exchange Emergency Mitigation Service aktiviert die Massnahme automatisch, sofern er aktiv ist und Exchange mindestens den Stand von Juni 2026 hat. In getrennten oder isolierten Umgebungen nennt Microsoft das Exchange on-premises Mitigation Tool als Alternative. Die Mitigation schützt nicht bei Zugriff auf OWA mit Internet Explorer oder Microsoft Edge im Internet-Explorer-Modus, weil diese Clients Content Security Policy nicht unterstützen.

Administratoren, die Mitigation M2.1.0 früher blockiert haben, erhalten sie nicht automatisch erneut über den Exchange Emergency Mitigation Service. CERT-EU nennt für die Prüfung folgenden Befehl:

```powershell
Get-ExchangeServer | Format-List Name, MitigationsApplied, MitigationsBlocked
```

M2.1.0 muss unter `MitigationsApplied` und darf nicht unter `MitigationsBlocked` erscheinen. Weitere Informationen zur Mitigation enthält der [Artikel zum OWA-Problem](/blog/exchange-owa-zero-day-cve-2026-145693).

## Bekannte Probleme

Der KB-Artikel KB5133455 enthält keinen Abschnitt zu Known Issues, und die SU-Ankündigung nennt keine bekannten Probleme für dieses Update (Stand 9. Dezember 2026). Microsoft weist zugleich darauf hin, dass die Dokumentation bei Veröffentlichung noch unvollständig sein kann. Die Mitigation für CVE-2026-145693 hat bekannte Auswirkungen: Die Kalenderdruckfunktion in OWA funktioniert nicht, Inline-Bilder können im Lesebereich falsch angezeigt werden, das Healthset `OWACalendar.Proxy` kann als fehlerhaft erscheinen und veröffentlichte Kalender können mit Fehler 500 fehlschlagen. Microsoft nennt als Ausweichmöglichkeiten für Drucken und Inline-Bilder den Outlook-Desktopclient; Kalenderdaten lassen sich auch kopieren oder als Bildschirmaufnahme erfassen.

## Installation und Nachbereitung

Microsoft empfiehlt, vor der Installation mit dem [Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker) zu prüfen, welche CUs, SUs oder manuellen Schritte für die Server erforderlich sind. Installieren Sie anschliessend KB5133455, starten Sie den Server neu und prüfen Sie, ob alle Exchange-Dienste gestartet sind. Deaktivierte Dienste nach dem Setup weisen laut Microsoft auf eine unterbrochene Installation hin. Bei Fehlern während oder nach der Installation verweist Microsoft auf das [SetupAssist-Skript](https://aka.ms/ExSetupAssist).

Die Installationsdatei heisst `ExchangeSubscriptionEdition-KB5133455-x64-en.exe`; das Update trägt die Bezeichnung SU13 und ersetzt das November-SU KB5133453. SUs sind kumulativ, daher genügt die Installation des aktuellen SUs auf einem unterstützten Stand. Microsoft rät von einer Deinstallation von Sicherheitsupdates ab. Wechseln Sie nach der SU-Installation das Auth-Zertifikat, führen Sie in Hybrid-Umgebungen den Hybrid Configuration Wizard erneut aus.

Installieren Sie zudem regelmässig die Windows-Server-Updates. Microsoft verweist für den Dezember-Zyklus auf CVE-2026-135353, die Exchange beeinträchtigen kann, sowie auf das .NET-Update zu CVE-2026-142748 für alle Exchange-Server.

## Empfohlenes Vorgehen

Installieren Sie KB5133455 zeitnah auf allen Exchange-SE-Servern und Systemen mit Exchange Management Tools. Prüfen Sie danach Build 15.2.2562.58 und die Exchange-Dienste. Kontrollieren Sie zugleich die aktive Mitigation M2.1.0 für CVE-2026-145693 und belassen Sie sie bis zum angekündigten dauerhaften Fix. Exchange 2016 und 2019 benötigen eine Ablösung durch Exchange Server SE, da Microsoft für diese Versionen keine Sicherheitsupdates mehr bereitstellt.

## Quellen

1.  [Released: December 2026 Exchange Server Security Updates – Microsoft Community Hub](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442): Ankündigung des SUs, unterstützte Version, Installationshinweise sowie ESU- und Hybrid-Hinweise.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition RTM: December 08, 2026 (KB5133455) – Microsoft Support](https://support.microsoft.com/help/5133455): CVE-Liste, behobene Funktionsprobleme, Installationsdatei und ersetztes November-SU.

3.  [December 2026 Security Updates – Microsoft Security Response Center](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec): CVSS, CVE-Typen, Ausnutzungseinschätzungen, Ursachen und FAQ-Angaben zu den 13 Schwachstellen.

4.  [Exchange Server build numbers and release dates – Microsoft Learn](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): Build 15.2.2562.58 vom 8. Dezember 2026 und Supportstatus älterer Exchange-Versionen.

5.  [Addressing the Exchange Server December 2026 vulnerability CVE-2026-145693 – Microsoft Community Hub](https://techcommunity.microsoft.com/blog/exchange/addressing-the-exchange-server-december-2026-vulnerability-cve-2026-145693/4579588): Aktive Ausnutzung, weiterhin erforderliche Mitigation, Einschränkungen und noch ausstehender dauerhafter Fix.

6.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server – CERT-EU](https://cert.europa.eu/publications/security-advisories/2026-023/): Prüfung der Mitigation M2.1.0 und Hinweis auf nicht geschützte Internet-Explorer-Clients.

7.  [Neue Sicherheitsupdates für Exchange Server (Dezember 2026) – Frankys Web](https://www.frankysweb.de/neue-sicherheitsupdates-fuer-exchange-server-dezember-2026/): Deutschsprachige Einordnung der 13 CVEs und der weiterhin erforderlichen OWA-Mitigation.

8.  [Exchange Server Health Checker – Microsoft CSS-Exchange](https://aka.ms/ExchangeHealthChecker): Prüfung von Update-Stand und weiteren erforderlichen Schritten.
