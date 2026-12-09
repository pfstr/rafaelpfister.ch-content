---
title: "RustDesk 1.5.5: IPC-Schutz für portable Windows-Services und uinput bei Sitzungswechsel"
navTitle: "RustDesk 1.5.5"
description: "RustDesk 1.5.5 authentisiert unter Windows den IPC-Service der portablen Variante und widerruft unter Linux uinput-Verbindungen bei logind-Sitzungswechseln. Das Release ergänzt Optionen für Custom Clients und behebt Probleme bei Zwischenablage, Verbindungsablehnung und Tastaturbedienung. Aktualisieren Sie die Clients auf 1.5.5 und berücksichtigen Sie die bekannten Einschränkungen."
date: "2026-12-09"
kategorie: "Fernwartung und Support"
timeToRead: "6 Min. Lesezeit"
themen:
  - "fernwartung"
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-5"
translationId: article-ba8e0c85975108cf
url: https://rafaelpfister.ch/blog/rustdesk-1-5-5
---

# RustDesk 1.5.5: IPC-Schutz für portable Windows-Services und uinput bei Sitzungswechsel

RustDesk hat Version 1.5.5 am 8. Dezember 2026 veröffentlicht. Der Client authentisiert den IPC-Service der portablen Windows-Variante vor der Token-Übergabe und trennt unter Linux uinput-Verbindungen bei einem Wechsel der aktiven logind-Sitzung. Hinzu kommen Steuerungsmöglichkeiten für Custom Clients sowie Fixes für Zwischenablage, abgelehnte Verbindungen und die Tastaturbedienung. Das Release richtet sich an Betreiber verwalteter RustDesk-Clients und an Anwender der portablen Windows-Variante. Der vorherige Stand ist im Artikel [RustDesk 1.5.4: Unix-IPC mit Peer-Prüfung, Telegram-2FA ohne TLS-Fallback und Installer ohne Firewall-Regeln](/blog/rustdesk-1-5-4) beschrieben.

## Die Versionen im Überblick

| Version | Datum | Art | Kernpunkte |
|---|---|---|---|
| 1.5.5 | 08.12.2026 | Client-Release | Authentisierung des IPC-Service der portablen Windows-Variante, uinput-Widerruf bei logind-Sitzungswechseln, Custom-Client-Optionen, Zwischenablage-Fixes und Verbindungs-Fixes |

Der Open-Source-Server `rustdesk-server` hat zu diesem Client-Release kein neues Release erhalten. Seine Release-Liste führt weiterhin 1.1.16 vom 20. Juli 2026 als aktuelle Version.

## Portable Windows-Variante prüft IPC vor der Token-Übergabe

Bei der portablen Windows-Variante besitzt der RustDesk-Hauptprozess den IPC-Listener, während ein LocalSystem-Helper zurückverbindet. Laut PR #17455 konnte der Hauptprozess den Helper starten, nachdem die Listener-Erstellung fehlgeschlagen war. Der Helper übermittelte sein Einmal-Token dabei, bevor er den Eigentümer der verbundenen Pipe geprüft hatte.

Version 1.5.5 wartet vor beiden Elevation-Pfaden auf die Listener-Erstellung. Der Helper prüft den gestarteten Prozess anhand von Erstellungszeit und nativem Pfad der ausführbaren Datei. Anschliessend prüft er PID und Sitzung des Pipe-Servers und führt den Token-Handshake auf derselben Verbindung aus. Screen- und Cursor-Worker erhalten Shared Memory erst nach erfolgreichem Handshake. Verbindungen von einem unerwarteten Launcher oder einer unerwarteten ausführbaren Datei weist RustDesk ab.

Für Betreiber portabler Clients ist die Pfadprüfung relevant: Der PR beschreibt eine Pfadidentität, jedoch keine gesonderte Attestierung der in Prozesse eingeblendeten Bytes. Für Logon muss das Konto die Berechtigung `WRITE_DAC` für das Verzeichnis der ausführbaren Datei haben, sonst startet der Helper nicht. Bei der gepackten Sciter-Ausgabe liegt dieses Verzeichnis unter `%LOCALAPPDATA%` des startenden Benutzers.

## Linux: uinput bei Wechsel der aktiven Sitzung widerrufen

Der Linux-Dienst kann nach einem Verlust des Seats eine uinput-Verbindung zu einer Desktop-Sitzung behalten. PR #17483 abonniert deshalb die Änderungen der aktiven `seat0`-Sitzung von logind und widerruft Tastatur-, Maus- und Steuerungsverbindungen, sobald das Monitoring einen Wechsel meldet. Der verwaltete Wayland-Server kann danach für die aktive Sitzung neu starten und frische Eingabekanäle öffnen.

Dieser Neustart trennt aktive Viewer und Terminal-Sitzungen. Ein Neustart von logind oder von System D-Bus setzt uinput aus, bis das Monitoring wieder verfügbar ist; danach startet der verwaltete Wayland-`--server` einmal neu. Bei Root-Greeter-Servern ohne DRM oder mit `RUSTDESK_FORCED_DISPLAY_SERVER=x11` gilt weiterhin die Seat-Prüfung. Erfolgt ein Sitzungswechsel zwischen Service-Aktualisierung und Start, wartet der Start bis zum nächsten Service-Takt.

## Funktionen für Verbindungssteuerung und Custom Clients

Mit der lokalen Option `allow-close-other-connections-on-remote-desktop-window-close` und dem Wert `Y` kann RustDesk beim Schliessen des letzten Remote-Desktop-Tabs oder -Fensters weitere Verbindungen zum selben Peer schliessen. Dies betrifft Dateiübertragung, TCP-Tunnel, RDP, Kamera und Terminal. Die Option ist standardmässig ausgeschaltet. Mehrere Desktop-Ansichten desselben Peers bleiben bestehen, solange noch eine davon geöffnet ist.

Die Zuordnung erfolgt innerhalb eines Controller-Prozesses über die Peer-ID. Eine Peer-ID und eine IP-Adresse derselben Maschine gelten dabei als unterschiedliche Ziele. Eine Verbindung im Aufbau kann den Schliessauftrag verpassen, wenn Rust-Command-Channel und Flutter-Event-Stream noch nicht initialisiert sind.

Custom Clients erhalten drei neue Optionen für ausgehende Verbindungsaktionen auf dem steuernden Gerät:

- `hide-view-camera-menu` blendet «View camera» aus.
- `hide-terminal-menu` blendet «Terminal» und «Terminal (Run as administrator)» aus.
- `hide-tcp-tunneling-menu` blendet «TCP tunneling and RDP» aus.

Die Optionen wirken auf Peer-Karten, Remote-ID-Menüs, Request-Approval-Untermenüs und die Session-Toolbar, soweit die jeweilige Plattform die Aktion anbietet. Ein fehlender Wert oder `N` belässt die üblichen Menüs. Kommandozeilenstarts, `rustdesk://`-Links, Session-Erstellung und Berechtigungen auf dem gesteuerten Gerät ändern sich dadurch nicht.

## Weitere Fixes

- **macOS-Zwischenablage:** RustDesk nimmt die Date-URL-Eigentümerprüfung aus 1.5.4 zurück, nachdem Anwender Abstürze beim Zugriff auf die Zwischenablage meldeten. Damit entspricht der Code wieder dem Stand von 1.5.3. Eine vom Peer kopierte Datei muss auf dem Mac erneut innerhalb von 30 Sekunden eingefügt werden.
- **Windows-Zwischenablage:** Im File-only-Modus weist RustDesk Anfragen für ungültige oder nicht erlaubte Formate zurück. Dateiübertragungen über die Zwischenablage bleiben erhalten.
- **Abgelehnte Verbindungen:** Nach einer manuellen Ablehnung wartet der Host bis zu einer Sekunde auf das Schliessen durch die Gegenstelle. So erhält die Gegenstelle Zeit für den Schliessgrund. Bei einem blockierten Relay ist die Zustellung damit nicht garantiert.
- **Tastaturbedienung:** Mit der Tabulatortaste kann der Fokus im Shortcut-Recorder wieder zu den Dialogschaltflächen wechseln. Modifizierte Tab-Kombinationen bleiben für die Aufzeichnung verfügbar.
- **Session-Namen:** Die Dropdown-Liste im CM-Tab zeigt Session-Namen an.

Die Release Notes nennen keine CVE-Nummern und keine CVSS-Werte. Die Security-Advisories-Seite des Projekts weist am 9. Dezember 2026 keine veröffentlichten Advisories aus.

## Bekannte Probleme

- **Rollback-Schutz bei signierten Updates:** offen. Die Quellen zu 1.5.5 nennen keine Änderung.
- **Portable Windows-Variante:** Ein erneuter Start kann bei einem blockierten Helper scheitern. Der Listener erholt sich laut PR #17455 innerhalb von 15 Sekunden. Für Logon ist `WRITE_DAC` im Verzeichnis der ausführbaren Datei erforderlich.
- **Trusted Devices V2:** Die bekannten Grenzen zum asynchronen Widerruf und zum Ablauf nach der Systemuhr des Hosts werden in den Quellen zu 1.5.5 nicht behandelt.
- **Relay-Fallback mit `--mask`, vorab belegter Pipe-Name und nicht authentisierte Strategie-Antworten:** Die Quellen zu 1.5.5 nennen dazu keine Änderung.
- **Übernahme des Unix-IPC-Listeners, Android-Gesten und DRM-Capture:** Die Quellen zu 1.5.5 nennen dazu keine Änderung.
- **macOS-Datei-Zwischenablage:** Dateien vom Peer müssen innerhalb von 30 Sekunden eingefügt werden. Die Einschränkung besteht wieder, weil der Fix aus 1.5.4 wegen Abstürzen zurückgenommen wurde.
- **Linux-uinput:** Bei Neustart von logind oder System D-Bus setzt RustDesk uinput bis zur Wiederherstellung des Monitorings aus und startet den verwalteten Wayland-`--server` neu. Aktive Viewer und offene Terminals werden dabei getrennt.
- **Schliessen weiterer Verbindungen:** Eine Verbindung im Aufbau kann den Schliessauftrag verpassen, wenn die dafür benötigten Kanäle noch nicht initialisiert sind.

## Empfohlenes Vorgehen

Aktualisieren Sie die Clients auf 1.5.5. Prüfen Sie bei portablen Windows-Installationen die Berechtigung `WRITE_DAC` für das Verzeichnis der ausführbaren Datei, wenn RustDesk am Logon verwendet wird. Planen Sie bei Linux-Geräten mit verwaltetem Wayland-Server Sitzungsunterbrüche bei logind- oder System-D-Bus-Neustarts ein. Setzen Sie die neue Option zum Schliessen weiterer Verbindungen nur nach einem Test ein, wenn Dateiübertragungen, Terminal- oder Tunnel-Sitzungen beim Schliessen des letzten Remote-Desktop-Fensters mit beendet werden sollen. Die Release Notes nennen keine Update-Befehle oder Supportfristen (Stand 9. Dezember 2026).

## Quellen

1.  [GitHub: RustDesk Release 1.5.5](https://github.com/rustdesk/rustdesk/releases/tag/1.5.5): Release Notes mit Datum, Funktionen und Fixes.

2.  [GitHub: RustDesk Releases](https://github.com/rustdesk/rustdesk/releases): Versionsliste mit 1.5.5 und 1.5.4.

3.  [GitHub: PR #17455, portable service IPC](https://github.com/rustdesk/rustdesk/pull/17455): Authentisierung des IPC-Service, Token-Handshake und bekannte Grenzen.

4.  [GitHub: PR #17483, uinput bei logind-Sitzungswechseln](https://github.com/rustdesk/rustdesk/pull/17483): Widerruf von uinput-Verbindungen, Wayland-Neustart und Einschränkungen.

5.  [GitHub: PR #17447, weitere Verbindungen schliessen](https://github.com/rustdesk/rustdesk/pull/17447): Option, Verhalten und bekannte Timing-Einschränkung.

6.  [GitHub: PR #17442, Menüs in Custom Clients ausblenden](https://github.com/rustdesk/rustdesk/pull/17442): Optionen und Geltungsbereich für Kamera, Terminal und TCP-Tunneling.

7.  [GitHub: PR #17476, macOS-Datei-Zwischenablage](https://github.com/rustdesk/rustdesk/pull/17476): Rücknahme der Eigentümerprüfung, Absturzberichte und 30-Sekunden-Einschränkung.

8.  [GitHub: PR #17463, File-only-Modus unter Windows](https://github.com/rustdesk/rustdesk/pull/17463): Zurückweisung nicht erlaubter Zwischenablageformate.

9.  [GitHub: PR #17445, abgelehnte Verbindungen](https://github.com/rustdesk/rustdesk/pull/17445): Wartezeit für die Übermittlung des Schliessgrunds.

10.  [GitHub: PR #17421, Tab im Shortcut-Recorder](https://github.com/rustdesk/rustdesk/pull/17421): Tastaturfokus und Shortcut-Aufzeichnung.

11.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): keine veröffentlichten Advisories am 9. Dezember 2026.

12.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): weiterhin 1.1.16 vom 20. Juli 2026.

13.  [RustDesk 1.5.4: Unix-IPC mit Peer-Prüfung, Telegram-2FA ohne TLS-Fallback und Installer ohne Firewall-Regeln](/blog/rustdesk-1-5-4): vorheriger Release-Stand.
