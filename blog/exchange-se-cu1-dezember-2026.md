---
title: "Exchange Server SE CU1 vom Dezember 2026: Neuer Produktkey und Sicherheitsupdate erforderlich"
navTitle: "Exchange SE CU1"
description: "Exchange Server SE CU1 und das Sicherheitsupdate KB5133456 sind am 10. Dezember 2026 erschienen. CU1 führt unter anderem einen neuen Produktkey ein; anschliessend muss das SU installiert werden, das 13 im Security Update Guide ausgewiesene Schwachstellen behebt."
date: "2026-12-10"
aktualisiert: "2026-12-11"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "10 Min. Lesezeit"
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
slug: "exchange-se-cu1-dezember-2026"
translationId: article-08b353519fc8cb25
url: https://rafaelpfister.ch/blog/exchange-se-cu1-dezember-2026
---

# Exchange Server SE CU1 vom Dezember 2026: Neuer Produktkey und Sicherheitsupdate erforderlich

Microsoft veröffentlichte am 10. Dezember 2026 das Cumulative Update 1 (CU1) für Exchange Server SE sowie das Sicherheitsupdate KB5133456. Der Security Update Guide weist für das Release 13 behobene Schwachstellen aus; keine davon war vorab öffentlich bekannt oder wird aktiv ausgenutzt. Besonderheit dieses Termins: CU1 allein schützt nicht vor diesen Schwachstellen, nach dem CU1-Upgrade ist zusätzlich das Sicherheitsupdate erforderlich.

## Für welche Exchange-Versionen das Update verfügbar ist

Am 10. Dezember 2026 stehen folgende Builds für Exchange Server SE bereit:

- **Exchange Server SE, Exchange Server SE CU1 Dec26SU**: KB5133456, Build 15.02.2956.6 (15.02.2956.006).
- **Exchange Server SE, Exchange Server SE CU1**: KB5086984, Build 15.02.2956.4 (15.02.2956.004).

Den eigenen Stand können Sie mit der Übersicht der [Exchange-Buildnummern](/tools/exchange-builds) abgleichen.

Exchange Server 2016 und Exchange Server 2019 erhalten keine Updates mehr, das Period-2-ESU-Programm ist beendet. Microsoft stuft beide Versionen als dauerhaft verwundbar ein und empfiehlt Exchange Server SE für On-Premises-Installationen.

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

[CVE-2026-118158](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118158) und [CVE-2026-132575](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132575) sind kritische Remote-Code-Execution-Schwachstellen mit CVSS 9.8. Microsoft nennt für beide einen Use-after-free-Fehler (CWE-416), über den ein nicht authentifizierter Angreifer Code über das Netzwerk ausführen kann.

Bei [CVE-2026-132569](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-132569) bewertet Microsoft die Ausnutzung in der aktuellen Softwareversion als wahrscheinlicher. Die Schwachstelle hat CVSS 8.1 und beruht auf einem Heap-basierten Buffer Overflow (CWE-122). Laut FAQ kann ein nicht authentifizierter Angreifer einen präparierten E-Mail-Anhang an einen betroffenen Server senden und ohne Benutzerinteraktion Code auf dem Server ausführen.

[CVE-2026-118155](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-118155) ist eine Elevation-of-Privilege-Schwachstelle mit CVSS 8.8. Microsoft beschreibt eine fehlerhafte Autorisierung (CWE-863), über die ein authentifizierter Angreifer seine Berechtigungen über das Netzwerk erhöhen kann. Für alle 13 CVEs meldet Microsoft weder eine öffentliche Bekanntmachung noch aktive Ausnutzung.

## CU1 und Sicherheitsupdate in der richtigen Reihenfolge installieren

CU1 bringt Fixes für nicht sicherheitsrelevante Probleme und neue Funktionen. Microsoft nennt unter anderem Fixes für fehlerhafte eDiscovery-Suchergebnisse, die Entschlüsselung von IRM-Nachrichten nach Aktivierung von UseMSIPC, die Zertifikatkonfiguration von POP und IMAP nach einem Upgrade sowie eine Active-Directory-Replikationsstörung bei Exchange SE PrepareSchema auf einem Windows-Server-2025-Schema-Master.

Mit CU1 ändern sich auch Voraussetzungen und Lizenzierung. CU1 benötigt .NET Framework, Visual C++ 14 Redistributable und IIS URL Rewrite; UCMA sowie die Visual-C++-Redistributables 2012 und 2013 werden nicht mehr benötigt. Laut Ankündigung des Exchange-Teams können Sie die älteren Redistributables nach dem Upgrade entfernen, sofern keine andere Software auf dem Server sie verwendet.

### Neuer Produktkey

Exchange SE RTM akzeptierte noch den Exchange-2019-Key. Ab CU1 ist ein eigener Exchange-SE-Produktkey erforderlich, und zwar bei jedem In-place-Upgrade von Exchange Server 2019 oder Exchange SE RTM mit Standard- oder Enterprise-Key sowie bei jeder Neuinstallation von CU1. Ohne neuen Key läuft der Server im Evaluierungsmodus mit eingeschränkter Funktionalität. Den Volumenlizenz-Key finden Sie laut Microsoft im Microsoft 365 Admin Center unter **Billing > Your products > View downloads and keys** (deutsche Oberfläche: Abrechnung > Ihre Produkte).

Setup fragt den Key nach erfolgreicher Voraussetzungsprüfung ab. Bei einem unbeaufsichtigten Upgrade übergeben Sie ihn als Parameter:

```powershell
.\Setup.exe /m:Upgrade /IAcceptExchangeServerLicenseTerms_DiagnosticDataON /ProductKey:"<Produktkey>"
```

<details class="options-details">
<summary>Optionen erklärt</summary>

| Option | Wirkung |
|---|---|
| `.\Setup.exe` | Startet Setup aus dem aktuellen Verzeichnis. Microsoft verlangt den vollständigen Pfad oder das Präfix `.\`, siehe [Installation und Nachbereitung](#installation-und-nachbereitung). |
| `/m:Upgrade` | Aktualisiert die vorhandene Exchange-Installation auf CU1. |
| `/IAcceptExchangeServerLicenseTerms_DiagnosticDataON` | Akzeptiert die Lizenzbedingungen und schaltet das Senden von Diagnosedaten ein; mit `_DiagnosticDataOFF` bleibt es aus. Der alte Schalter ohne Zusatz funktioniert seit den CUs vom September 2021 nicht mehr. |
| `/ProductKey:"<Produktkey>"` | Hinterlegt den neuen Exchange-SE-Key. Mit `0000-0000-0000-0000-0000` läuft der Server im Evaluierungsmodus weiter. |

</details>

Der Wechsel ist laut Microsoft einmalig: Ist ein Server auf CU1 oder neuer, müssen Sie den Key bei späteren CUs nicht erneut eingeben. Für Server, die nur für die Hybridverwaltung eingesetzt werden, nennt Microsoft eine Ausnahme: Das In-place-Upgrade braucht keinen neuen Key, und bei einer Neuinstallation lässt sich während Setup der 180-Tage-Evaluierungsmodus wählen und danach der Hybrid Configuration Wizard ausführen.

### Sicherheitsupdate nach CU1

Der Security Update Guide beantwortet die Schutzfrage ausdrücklich: CU1 ohne das Dezember-SU schützt nicht vor den genannten Schwachstellen. Installieren Sie nach KB5086984 deshalb KB5133456. Das SU behebt zusätzlich ein Problem mit falschen Frei/Gebucht-Informationen von Microsoft Graph in einer Exchange-SE-Hybridumgebung.

### TLS 1.3, Zertifikate und ActiveSync

CU1 unterstützt TLS 1.3 auf Windows Server 2022 und 2025 für alle Protokolle, neu auch für SMTP; auf Windows Server 2019 gibt es kein TLS 1.3. Bei einer Neuinstallation von CU1 auf diesen Betriebssystemen ist TLS 1.3 standardmässig aktiv. Ein Upgrade auf CU1 ändert laut Exchange-Team bestehende TLS-Einstellungen nicht. Bei SMTP ist nur eingehendes TLS 1.3 auf dem Frontend des Mailbox-Servers automatisch aktiv. Für ausgehende Verbindungen setzen Sie auf dem Sendeconnector `FrontendProxyEnabled`, für Edge-Transport-Server ist ein Registry-Wert nötig:

```powershell
# Mailbox-Server: ausgehendes SMTP über TLS 1.3
Set-SendConnector "Name des Connectors" -FrontendProxyEnabled $true

# Edge-Transport-Server: SMTP über TLS 1.3
New-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\ExchangeServer\v15\Diagnostics" -Name "Tls13AdditionalProcesses" -Value "EdgeTransport" -Type String
```

<details class="options-details">
<summary>Optionen erklärt</summary>

| Option | Wirkung |
|---|---|
| `-FrontendProxyEnabled $true` | Leitet ausgehende Mails des Connectors über den Frontend-Transportdienst, der TLS 1.3 beherrscht. Das ändert den Mailfluss; prüfen Sie danach die Zustellung. |
| `Tls13AdditionalProcesses` = `EdgeTransport` | Schaltet TLS 1.3 zusätzlich für den Transportprozess des Edge-Servers ein. |

</details>

ECC-Zertifikate sind ab CU1 standardmässig aktiviert; den Registry-Schlüssel, den ECC bisher brauchte, benötigen Sie nicht mehr. Für Federation Trust, das Exchange-OAuth-Zertifikat und bei konfigurierter AD-FS-anspruchsbasierter Authentifizierung nennt Microsoft weiterhin RSA-Zertifikate als Voraussetzung.

Zwei kleinere Neuerungen nennt die Ankündigung des Exchange-Teams zusätzlich. Die Laufzeit selbstsignierter Zertifikate war bisher fest auf fünf Jahre eingestellt; `New-ExchangeCertificate` erhält mit CU1 die Parameter `-NotBefore` und `-NotAfter`, mit denen Sie Beginn und Ende der Gültigkeit selbst festlegen. Ausserdem lassen sich sehr alte oder nicht unterstützte Exchange-ActiveSync-Clients jetzt per Setting Override anhand ihrer Clientversion sperren. Die Dokumentation zu beiden Funktionen war am 11. Dezember 2026 noch nicht verfügbar: Die Cmdlet-Referenz führt die beiden Parameter noch nicht, und die verlinkte Anleitung zur EAS-Sperre ist noch nicht abrufbar. Microsoft weist in der Ankündigung selbst darauf hin, dass die Dokumentation beim Release unvollständig sein kann.

## Bekannte Probleme

Die KB-Artikel zu CU1 und zum SU enthalten mit Stand 10. Dezember 2026 keinen Abschnitt zu bekannten Problemen. Die Exchange-Team-Ankündigung vom 8. Dezember behandelt nur das SU für Exchange SE RTM; eine separate primäre Ankündigung für CU1 und KB5133456 war mit diesem Stand nicht dokumentiert.

Die offene OWA-Schwachstelle CVE-2026-145693 bleibt vom neuen SU unberührt. Der dauerhafte Fix soll in einem künftigen Exchange-SE-Update erscheinen. Die Mitigation M2.1.0 bleibt daher erforderlich, wie im [Artikel zu den Sicherheitsupdates vom Dezember](/blog/exchange-security-updates-dezember-2026) beschrieben. Server mit der Mitigation für CVE-2026-42897 sind bereits für CVE-2026-145693 mitigiert. Der Schutz gilt nicht für OWA-Zugriffe mit Internet Explorer oder Microsoft Edge im Internet-Explorer-Modus. M2.1.0 muss unter `MitigationsApplied` erscheinen und darf nicht unter `MitigationsBlocked` stehen.

## Installation und Nachbereitung

Prüfen Sie vor und nach der Installation mit dem [Exchange Server Health Checker](https://aka.ms/ExchangeHealthChecker) den Update-Stand und weitere erforderliche Schritte. Microsoft empfiehlt, den Server vor der Installation eines Updates neu zu starten, damit ausstehende Windows-Updates vollständig abgeschlossen sind. Testen Sie CU1 nach Möglichkeit zuerst in einer Laborumgebung. Starten Sie Setup bei einer unbeaufsichtigten Installation mit dem vollständigen Pfad zu `Setup.exe` oder, aus dem CU-Verzeichnis heraus, mit dem Präfix `.\`. Sonst kann Setup laut Exchange-Team einen Erfolg melden, obwohl die Installation nicht durchgelaufen ist. Installieren Sie CU1, sofern der Server noch nicht auf diesem Stand ist, und anschliessend KB5133456. Starten Sie den Server nach Abschluss von Setup neu und prüfen Sie, ob alle Exchange-Dienste gestartet sind. Deaktivierte Dienste weisen laut Microsoft auf eine unterbrochene Installation hin. Bei Fehlern während oder nach der Installation nennt Microsoft das [SetupAssist-Skript](https://aka.ms/ExSetupAssist).

Exchange Online ist laut Microsoft bereits gegen die mit dem SU behobenen Schwachstellen geschützt. Das SU muss dennoch auf Exchange-Servern sowie auf Servern und Arbeitsstationen mit Exchange Management Tools installiert werden. Ändern Sie nach einer SU-Installation das Auth-Zertifikat, führen Sie den Hybrid Configuration Wizard erneut aus. Sicherheitsupdates sind kumulativ; Microsoft rät von ihrer Deinstallation ab.

## Empfohlenes Vorgehen

Planen Sie das CU1-Upgrade mit dem erforderlichen Produktkey und den neuen Voraussetzungen; auf Windows Server 2022 und 2025 prüfen Sie zusätzlich, ob Sie TLS 1.3 für ausgehendes SMTP und auf Edge-Servern einschalten wollen. Installieren Sie danach KB5133456 auf allen Exchange-SE-Servern und Systemen mit Exchange Management Tools, prüfen Sie Build 15.02.2956.6 sowie die Dienste und belassen Sie die Mitigation M2.1.0 aktiv. Für Exchange Server 2016 und 2019 ist die Migration zu Exchange Server SE erforderlich, da diese Versionen keine Sicherheitsupdates mehr erhalten. Exchange SE RTM bleibt nach der N-1-Regel unterstützt und erhält laut Exchange-Team Sicherheitsupdates, bis das nächste CU erscheint. Hybrid-Umgebungen und Cloud-Archive für lokale Postfächer verlangen dagegen das jeweils neueste CU.

## Quellen

1.  [Cumulative Update 1 for Exchange Server Subscription Edition: December 10, 2026 (KB5086984)](https://support.microsoft.com/help/5086984): CU1, behobene nicht sicherheitsrelevante Probleme und Downloadpaket.

2.  [Description of the security update for Microsoft Exchange Server Subscription Edition CU1: December 10, 2026 (KB5133456)](https://support.microsoft.com/help/5133456): Sicherheitsupdate, CVE-Liste, Hybrid-Fix und Health-Checker-Hinweis.

3.  [December 2026 Security Updates](https://api.msrc.microsoft.com/cvrf/v3.0/cvrf/2026-Dec): CVSS, Schwachstellentypen, Ausnutzungseinschätzungen, CWE und FAQ zu den 13 CVEs.

4.  [Exchange Server build numbers and release dates](https://learn.microsoft.com/en-us/exchange/new-features/build-numbers-and-release-dates): Builds von CU1 und CU1 Dec26SU sowie Supportstatus älterer Versionen.

5.  [Release notes for Exchange Server Subscription Edition (SE)](https://learn.microsoft.com/en-us/exchange/release-notes): Neue Voraussetzungen, Lizenzierung, TLS 1.3 und ECC-Zertifikate in CU1.

6.  [Upgrade to Exchange Server SE CU1 Product Key](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/upgrade-to-exchange-server-se-cu1): Produktkey-Anforderung und Ausnahme für Hybridverwaltungsserver.

7.  [Released: December 2026 Exchange Server Security Updates](https://techcommunity.microsoft.com/blog/exchange/released-december-2026-exchange-server-security-updates/4579442): Installationshinweise, Health Checker, Exchange Management Tools und ausstehender Fix für CVE-2026-145693.

8.  [Critical Zero-Day Vulnerability in Microsoft Exchange Server](https://cert.europa.eu/publications/security-advisories/2026-023/): Fortbestehende OWA-Mitigation M2.1.0 und Einschränkung bei Internet-Explorer-Clients.

9.  [Released: Exchange Subscription Edition (SE) Cumulative Update 1 – Microsoft Community Hub](https://techcommunity.microsoft.com/blog/exchange/released-exchange-subscription-edition-se-cumulative-update-1/4581076): Ankündigung vom 10. Dezember 2026 mit Produktkey, Voraussetzungen, TLS 1.3, Zertifikatlaufzeit, EAS-Clientsperre, Installationshinweisen und Supportregeln.

10. [Exchange Server TLS configuration best practices – Microsoft Learn](https://learn.microsoft.com/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-tls-configuration): TLS-1.3-Unterstützung nach Betriebssystem sowie Befehle für ausgehendes SMTP und Edge Transport.

11. [Upgrade Exchange to the latest Cumulative Update – Microsoft Learn](https://learn.microsoft.com/exchange/plan-and-deploy/install-cumulative-updates): Syntax für unbeaufsichtigte Upgrades und Lizenzschalter.
