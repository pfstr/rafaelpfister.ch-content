---
title: "Ignite 2026: Microsoft plant automatische Sicherheitsupdates für Exchange, SharePoint und Skype for Business on-premises"
navTitle: "Ignite: On-Prem absichern"
description: "In der Ignite-Session BRK215 kündigt Microsoft für die On-Premises-Server automatische Sicherheitsupdates ab Dezember 2026, einen Standard-Konfigurationsmodus und den Emergency Mitigation Service 2.0 für das erste Quartal 2027 an. Der Artikel fasst die Session zusammen und zeigt, was Exchange-Administratoren heute prüfen können."
date: "2026-12-01"
kategorie: "Exchange OnPrem / Hybrid"
timeToRead: "7 Min. Lesezeit"
themen:
  - "exchange-onprem-hybrid"
produkte:
  - "exchange-on-premises"
protokolle:
  - "haertung"
  - "migration"
slug: "ignite-2026-on-prem-absichern"
translationId: article-d5b203708c04632f
url: https://rafaelpfister.ch/blog/ignite-2026-on-prem-absichern
---

# Ignite 2026: Microsoft plant automatische Sicherheitsupdates für Exchange, SharePoint und Skype for Business on-premises

An der Microsoft Ignite 2026 hat Microsoft in der Session BRK215 «Your On-prem estate: Act now. Reduce risk.» dargelegt, wie das Unternehmen die On-Premises-Server von Exchange, SharePoint und Skype for Business gegen Angriffe absichern will. Die Session fand am 19. November 2026 statt und ist als Aufzeichnung mit Folien verfügbar. Es sprachen Matt Swann (VP und Distinguished Engineer, verantwortlich für Application Security, Intrusion Detection und Incident Response bei OneDrive und SharePoint) und John Bergin (Director, zuständig für Exchange Server und Skype for Business Server). Für Administratoren sind drei geplante Neuerungen relevant: automatische Sicherheitsupdates ab Dezember 2026, ein Standard-Konfigurationsmodus und der Emergency Mitigation Service 2.0, beide für das erste Quartal 2027 angekündigt.

## Ausgangslage: Angriffe auf erreichbare, ungepatchte Server

Microsoft nennt drei staatlich gesteuerte Gruppen, die On-Premises-Infrastruktur angreifen:

| Gruppe | Vorgehen laut Microsoft |
|---|---|
| Linen Typhoon | Nutzt Schwachstellen in aus dem Internet erreichbaren SharePoint-Servern und richtet dauerhaften Zugriff ein. |
| Violet Typhoon | Scannt exponierte Web-Infrastruktur und installiert nach erfolgreicher Ausnutzung Web Shells. |
| Volt Typhoon | Greift öffentlich erreichbare Edge-Geräte an, verwendet vorhandene Systemwerkzeuge (Living off the Land) und bereitet spätere Zugriffe vor. |

Das gemeinsame Ziel ist laut Folie privilegierte Infrastruktur, die aus dem Internet erreichbar ist und Sicherheitsupdates verzögert erhält. Linen Typhoon und Violet Typhoon sind die Gruppen, die Microsoft im Juli 2025 bei der Ausnutzung der SharePoint-Schwachstellen (ToolShell) beobachtet hat.

Als zweiten Faktor nennt Microsoft den Einsatz von KI auf Angreiferseite. Die Folien verweisen auf den Bericht von Anthropic zur Operation GTG-1002, bei der eine staatlich unterstützte Gruppe KI für Aufklärung, Schwachstellensuche, Ausnutzung und Aktivitäten nach der Kompromittierung eingesetzt hat, sowie auf Beobachtungen von Google zur KI-Nutzung entlang der gesamten Angriffskette. In der Session berichten die Sprecher zudem, dass Microsoft deutlich mehr doppelte Meldungen im Bug-Bounty-Programm erhält. Microsoft wertet das als Hinweis darauf, dass viele unabhängige Forscher dieselben Schwachstellen mit KI-Unterstützung finden.

Die Kombination aus Erreichbarkeit aus dem Internet, bekannten Schwachstellen und verzögertem Patchen bezeichnet Microsoft als das zentrale Risiko. Laut Folie werden Schwachstellen zunehmend innerhalb von Stunden nach Erscheinen des Patches ausgenutzt, weil Angreifer die Updates analysieren und den behobenen Fehler rekonstruieren.

## Die Patch-Lücke und die Aufgabenteilung

Microsoft unterteilt den Lebenszyklus einer Schwachstelle in vier Phasen: Entdeckung, Bau des Patches, Veröffentlichung, Installation. Bis zur Veröffentlichung besteht vor allem das Risiko, dass Angreifer die Schwachstelle selbst finden. Ab der Veröffentlichung steigt das Risiko der Ausnutzung, bis der Patch auf allen Servern installiert ist.

| Verantwortung | Aufgabe |
|---|---|
| Microsoft | Schwachstelle analysieren, Fix bauen, testen, veröffentlichen; bei hohem Risiko schneller als im regulären Zyklus |
| Kunde | Fix auf allen eigenen Servern installieren; bis dahin verfügbare Mitigations anwenden |

In der Session nennen die Sprecher drei Lücken, die sie in Kundenumgebungen am häufigsten sehen:

1.  **Nicht mehr unterstützte Versionen**: Der Standard-Support und die Sicherheitsupdates sind beendet. Laut den Sprechern stösst Microsoft in Kundenumgebungen teilweise noch auf Exchange 2007 im Produktivbetrieb. Seit dem November-SU erhalten auch Exchange 2016 und 2019 keine Updates mehr (siehe [Exchange-Sicherheitsupdates vom November 2026](/blog/exchange-security-updates-november-2026)).
2.  **Fehlende Updates**: Bekannte Schwachstellen bleiben offen, weil Updates nicht oder spät installiert werden.
3.  **Direkte Erreichbarkeit aus dem Internet und schwache Einstellungen**: Server ohne vorgeschalteten Reverse Proxy mit Pre-Authentication und mit deaktivierten Schutzfunktionen. Interne Server müssen zusätzlich gegen Lateral Movement geschützt werden.

## Was Microsoft plant: Configure, Protect, Patch

Unter dem Namen «On-Premises Baseline Security Mode» fasst Microsoft drei Arbeitsbereiche zusammen. Sie gelten für die unterstützten Versionen von SharePoint Server, Exchange Server und Skype for Business Server.

| Bereich | Heute verfügbar | Geplant |
|---|---|---|
| Configure | Bewertung der Konfiguration | Standard-Konfigurationsmodus mit den von Microsoft empfohlenen Sicherheitseinstellungen und Erkennung von Abweichungen über die Zeit (Configuration Drift) |
| Protect | Interim-Mitigations, bei Exchange über den Emergency Mitigation Service (EM-Service) | Emergency Mitigation Service 2.0, standardmässig aktiviert und mit erweiterten Steuerungsmöglichkeiten |
| Patch | Schnellere Sicherheitsreleases bei hohem Risiko, bei Bedarf ausserhalb des regulären Zyklus (Out of Band) | Automatische Installation von Sicherheitsupdates, wenn die Installation verzögert wird |

Die Folien nennen folgende Termine:

| Termin | Neuerung | Produkte |
|---|---|---|
| Dezember 2026 | Automatische Sicherheitsupdates | Verbundene («connected») Installationen von SharePoint Server, Exchange Server und Skype for Business Server |
| Q1 2027 | Standard-Konfigurationsmodus | Unterstützte On-Premises-Workloads |
| Q1 2027 | Emergency Mitigation Service 2.0 | Exchange Server und Skype for Business Server; SharePoint Server ab Januar 2027 |

Microsoft schreibt auf der Folie selbst, dass Verfügbarkeit und Umfang den Angaben der Produktteams folgen. Es handelt sich um geplante Funktionen. Was «connected» technisch voraussetzt und wie sich die automatischen Updates mit Wartungsfenstern und Change-Prozessen vereinbaren lassen, hat Microsoft in der Session nicht im Detail erklärt. Für Umgebungen mit festen Wartungsfenstern ist das die wichtigste offene Frage. Der Artikel wird ergänzt, sobald Microsoft die Dokumentation dazu veröffentlicht.

Die Sprecher betonen, dass Microsoft weiterhin in die On-Premises-Produkte investiert. Gleichzeitig empfehlen sie, Workloads nach Microsoft 365 zu migrieren, wo das möglich ist. Als Begründung nennen sie, dass Microsoft in der Cloud Mitigations schneller verteilen kann und dort zentrale Telemetrie zur Verfügung hat.

## Was Sie heute prüfen können

Microsoft empfiehlt eine Reihenfolge in vier Schritten: Inventar erstellen, migrieren, was migriert werden kann, die verbleibenden Server auf unterstützte Versionen aktualisieren, Updates und Schutzfunktionen aktivieren.

### Inventar führen

Für jeden Server empfiehlt Microsoft, die folgenden Angaben zu erfassen: Produkt und Build, installierter Update-Stand, Ende des Supports, Anspruch auf Sicherheitsupdates, Erreichbarkeit aus dem Internet und verantwortliche Person, nächste Massnahme mit Termin. Server, die aus dem Internet erreichbar sind oder deren Support beendet ist, haben Priorität.

Für Exchange liefert der Exchange Health Checker die meisten dieser Angaben, darunter Build, fehlende Updates, Extended Protection, AMSI und TLS-Einstellungen:

```powershell
.\HealthChecker.ps1 -Server EX01
.\HealthChecker.ps1 -BuildHtmlServersReport
```

<details class="options-details">
<summary>Optionen erklärt</summary>

| Option | Wirkung |
|---|---|
| `-Server EX01` | Prüft den angegebenen Exchange-Server. Ohne Angabe prüft das Skript den lokalen Server. |
| `-BuildHtmlServersReport` | Erstellt aus den XML-Ergebnissen der vorherigen Läufe einen HTML-Bericht über alle geprüften Server. |

</details>

Für SharePoint verweist Microsoft auf den SharePoint Health Analyzer.

### Emergency Mitigation Service prüfen

Der EM-Service von Exchange lädt Mitigations für bekannte Schwachstellen von Microsoft und wendet sie an, bis das Sicherheitsupdate installiert ist. Ob er aktiv ist und welche Mitigations angewendet wurden, zeigen diese Befehle in der Exchange Management Shell:

```powershell
Get-OrganizationConfig | Format-List MitigationsEnabled
Get-ExchangeServer |
    Format-Table Name, MitigationsEnabled, MitigationsApplied, MitigationsBlocked
```

<details class="options-details">
<summary>Optionen erklärt</summary>

| Option | Wirkung |
|---|---|
| `MitigationsEnabled` (Organisation) | Zeigt, ob der EM-Service für die gesamte Organisation aktiviert ist. |
| `MitigationsEnabled` (Server) | Zeigt, ob der EM-Service auf dem einzelnen Server aktiviert ist. |
| `MitigationsApplied` | Listet die Mitigations, die auf dem Server angewendet sind. |
| `MitigationsBlocked` | Listet die Mitigations, die für den Server blockiert wurden. |

</details>

Der EM-Service benötigt eine ausgehende Verbindung zum Office Config Service (OCS). Ist der Server ohne Internetzugriff betrieben, kann er keine Mitigations abrufen.

### Erreichbarkeit aus dem Internet reduzieren

Microsoft empfiehlt, OWA und SharePoint nicht direkt aus dem Internet erreichbar zu machen, sondern über einen unterstützten Reverse Proxy mit Pre-Authentication zu veröffentlichen. Für die einzelnen Produkte nennen die Folien folgende Härtungsmassnahmen:

| Produkt | Massnahmen |
|---|---|
| Exchange | Extended Protection, Download Domains, TLS-Konfiguration |
| SharePoint | Administration mit minimalen Rechten, AMSI-Integration, TLS und Zertifikatspflege |
| Skype for Business | Rollenbasierter Zugriff, TLS und Mutual TLS, Zertifikatspflege |

### AMSI und Defender Antivirus

Exchange und SharePoint übergeben HTTP-Anfragen über AMSI (Antimalware Scan Interface) an die installierte Antivirus-Lösung. Microsoft empfiehlt, die AMSI-Prüfung des Request Body bei beiden Produkten zu verifizieren und Engine und Signaturen von Defender Antivirus aktuell zu halten. Mitigations und AMSI verschaffen laut Microsoft Zeit; sie ersetzen die Installation der Sicherheitsupdates nicht.

### Migration planen

Für Workloads, die migriert werden können, nennt Microsoft den Mail Migration Advisor für Exchange und einen Scan für SharePoint als ersten Schritt. Berechtigte Kunden erhalten über FastTrack Unterstützung bei der Planung und Durchführung. Nach der Migration sollen die alten Server ausser Betrieb genommen und die zugehörigen Zugänge entfernt werden.

## Einordnung

Neu sind vor allem die automatischen Sicherheitsupdates. Bisher lag die Installation vollständig beim Betreiber. Wenn Microsoft Updates künftig automatisch installiert, sobald ein Betreiber zu lange wartet, verschiebt sich die Kontrolle über den Zeitpunkt. Für Umgebungen mit Abhängigkeiten von Drittprodukten (Verschlüsselungs-Gateways, Archivlösungen, Transport Agents) ist das relevant, weil Updates in der Vergangenheit wiederholt Nebenwirkungen hatten. Klären Sie deshalb, sobald die Dokumentation vorliegt, wie die automatische Installation gesteuert oder verzögert werden kann und was eine Installation als «connected» einstuft.

Unabhängig davon bleiben die Empfehlungen aus der Session gültig, die keine neue Funktion voraussetzen: nur unterstützte Versionen betreiben, Sicherheitsupdates innerhalb von Tagen installieren und Server nicht direkt aus dem Internet erreichbar machen.

## Quellen

1.  [Microsoft Ignite 2026, Session BRK215: Your On-prem estate: Act now. Reduce risk.](https://ignite.microsoft.com/en-US/sessions/1787856605632001EFai-1791588269349001CPgM): Sessionseite mit Aufzeichnung, Folien und Transkript; Grundlage für die Termine und Empfehlungen in diesem Artikel.

2.  [Microsoft Learn: Exchange Emergency Mitigation Service](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-emergency-mitigation-service): Funktionsweise, Voraussetzungen und Konfiguration des heutigen EM-Service.

3.  [Microsoft Learn: Configure Windows Extended Protection in Exchange Server](https://learn.microsoft.com/en-us/exchange/plan-and-deploy/post-installation-tasks/security-best-practices/exchange-extended-protection): Voraussetzungen und Konfiguration von Extended Protection.

4.  [CSS-Exchange: Exchange Health Checker](https://microsoft.github.io/CSS-Exchange/Diagnostics/HealthChecker/): Dokumentation und Download des Skripts, inklusive aller Parameter.

5.  [Microsoft Security Blog: Disrupting active exploitation of on-premises SharePoint vulnerabilities](https://www.microsoft.com/en-us/security/blog/2025/07/22/disrupting-active-exploitation-of-on-premises-sharepoint-vulnerabilities/): Analyse vom Juli 2025 zu Linen Typhoon und Violet Typhoon.

6.  [Anthropic: Disrupting the first reported AI-orchestrated cyber espionage campaign](https://www.anthropic.com/news/disrupting-AI-espionage): Bericht zur Operation GTG-1002, auf den die Folien verweisen.
