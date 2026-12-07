---
title: "RustDesk 1.5.4: Unix-IPC mit Peer-Prüfung, Telegram-2FA ohne TLS-Fallback und Installer ohne Firewall-Regeln"
navTitle: "RustDesk 1.5.4"
description: "RustDesk 1.5.4 prüft unter Linux und macOS die Absender von IPC-Nachrichten, hält das Telegram-Bot-Token aus Logs und Verbindungen ohne gültiges Zertifikat heraus und setzt unter Android die Tastaturberechtigung durch. Neu sind unter anderem ein Installer-Parameter gegen Firewall-Regeln und DRM-Capture in allen Linux-Paketen. Ein Update aller Clients ist empfohlen."
date: "2026-12-07"
kategorie: "Fernwartung und Support"
timeToRead: "6 Min. Lesezeit"
themen:
  - "fernwartung"
produkte:
  - "rustdesk"
protokolle:
  - "releases"
  - "haertung"
slug: "rustdesk-1-5-4"
translationId: article-7749e048aece8765
url: https://rafaelpfister.ch/blog/rustdesk-1-5-4
---

# RustDesk 1.5.4: Unix-IPC mit Peer-Prüfung, Telegram-2FA ohne TLS-Fallback und Installer ohne Firewall-Regeln

RustDesk hat am 5. Dezember 2026 die Version 1.5.4 des Clients veröffentlicht, knapp vier Wochen nach 1.5.3. Das Release bringt zehn neue Funktionen, zwei Änderungen und 54 Fehlerbehebungen. Sicherheitsrelevant sind die Prüfung der Peer-Credentials bei der Unix-IPC unter Linux und macOS, der Umgang mit dem Telegram-Bot-Token bei der Zwei-Faktor-Anmeldung, die durchgesetzte Tastaturberechtigung unter Android und das Weglassen des voreingestellten Adressbuch-Passworts beim Sysinfo-Upload. Eine CVE oder ein Security Advisory nennt der Hersteller dazu nicht (Stand 7. Dezember 2026). Für Administratoren sind ausserdem der neue Installer-Parameter `FIREWALLRULES` unter Windows, das DRM-Capture in allen Linux-Paketen und das einstellbare Heartbeat-Intervall zum API-Server relevant. Der vorherige Stand ist im Artikel [RustDesk 1.5.3: Verbindung mit Freigabe, geprüfte Relay-Ziele und gehärtete Windows-IPC](/blog/rustdesk-1-5-3) beschrieben.

## Die Versionen im Überblick

| Version | Datum | Art | Kernpunkte |
|---|---|---|---|
| 1.5.4 | 05.12.2026 | Client-Release | Unix-IPC-Authentisierung, Telegram-Token ohne Log und TLS-Fallback, Android-Tastaturberechtigung, kein Adressbuch-Passwort im Sysinfo-Upload, `FIREWALLRULES` für Windows-Installer, DRM-Capture in allen Linux-Paketen, Heartbeat-Intervall, rustls 0.23.46, 54 Fehlerbehebungen |

Zwischen 1.5.3 und 1.5.4 ist auf der Release-Seite nur der Nightly-Build aufgeführt. Der Open-Source-Server (`rustdesk-server`) hat kein neues Release erhalten, die letzte Version ist weiterhin 1.1.16 vom 20. Juli 2026.

## Sicherheitsrelevante Fixes

### Unix-IPC mit Prüfung der Peer-Credentials (PR #17235)

Unter Linux und macOS prüft der Haupt-Listener die Peer-Credentials des Kernels, bevor er IPC-Nachrichten verarbeitet. Laut PR betrifft das unter anderem den Konfigurationsabgleich sowie Passwort- und Credential-Änderungen, die bisher nicht gegen die Identität des Absenders geprüft wurden. Der Listener akzeptiert neu nur root oder die eigene UID, bei installierten Versionen zusätzlich nur das erwartete Executable. Root-Verwaltungsbefehle prüfen UID und Executable des Servers, bevor sie Konfiguration oder Credentials senden, und Service-Sync-Nachrichten von Nicht-root-Clients müssen zu UID und PID des Prozesses passen, der den Socket des Benutzers hält. Der PR wurde am 30. November 2026 gemergt.

Der PR nennt folgende Einschränkungen:

- Kann ein noch laufender Listener nach einem Paket-Upgrade seinen eigenen Executable-Pfad nicht auflösen, lehnt er die Übernahme ab. Abhilfe laut PR: den Prozess neu starten, der den Socket hält.
- Teilen sich installierte und portable Kopie UID und Socket, hängt das Ergebnis davon ab, welche Kopie den Socket hält. Verwalten Sie einen installierten Listener mit der GUI derselben Installation.
- Unter Nix lehnt der Listener Peers ab, deren Executable auf einen anderen `/nix/store`-Pfad zeigt. Ein Upgrade mit gemischten Generationen ist laut Autor nicht getestet.

### Telegram-Bot-Token bei der Zwei-Faktor-Anmeldung (PR #17375)

Die Telegram-Bot-API erwartet das Token im Pfad der URL. Laut PR schrieb RustDesk bisher bei jeder 2FA-Anmeldung das Token in die Logdatei, wenn `api.telegram.org` nicht erreichbar war. Bei einem TLS-Fehler wiederholte der Client die Anfrage zudem mit akzeptierten ungültigen Zertifikaten, sodass eine Partei im Netzwerkpfad Token und 2FA-Code erhalten konnte. Neu sendet RustDesk Telegram-Anfragen einmal über rustls mit Zertifikatsprüfung (auf dem Desktop gegen die Root-Zertifikate des Betriebssystems), ohne Fallback und ohne URL in Fehlermeldungen. Die Debug-Ausgabe maskiert die Token-Felder.

Netze mit TLS-Interception, deren CA das Betriebssystem nicht vertraut, erreichen Telegram damit nicht mehr; der Autor bezeichnet das als beabsichtigt. Nutzen Sie Telegram für die 2FA hinter einem solchen Proxy, muss die Interception-CA im Zertifikatsspeicher des Systems liegen oder Telegram von der Interception ausgenommen sein. Massnahmen für Logdateien älterer Versionen nennt der PR nicht.

### Weitere Fixes

- **Android-Tastaturberechtigung (PR #17061):** Maus-, Touch- und Tastatureingaben einer Gegenstelle wurden laut PR auch dann weitergegeben, wenn die Tastaturberechtigung deaktiviert war. Neu prüfen alle drei Handler die Berechtigung vorher. Als Verhaltensänderung weckt ein Klick der Gegenstelle den Bildschirm nicht mehr, wenn die Eingabe nicht erlaubt ist; bei reinen Ansichtssitzungen muss der Benutzer am Gerät den Bildschirm einschalten.
- **Sysinfo-Upload (PR #17130):** Das voreingestellte Adressbuch-Passwort wird nicht mehr mit den Systeminformationen an den API-Server gesendet. Die übrigen Systeminformationen werden weiterhin übertragen.
- **Privacy Mode (PR #17090, #17333):** Fixes bei der Initialisierung und bei der Wiederherstellung nach einem Absturz der Anzeige.
- **Root-Terminals unter Linux (PR #17395):** auf den aktiven root-Desktop beschränkt.
- **Zwischenablage (PR #17065, #17113):** Clipboard-Dienste starten erst nach der Autorisierung, unter Windows ist ein Leck bei Clipboard-Antworten behoben.
- **rustls (PR #17371):** aktualisiert auf 0.23.46.

## Neue Funktionen für Betrieb und Deployment

### Windows-Installer ohne Firewall-Regeln (PR #17107)

Der Installer kennt den Parameter `FIREWALLRULES`. Der PR nennt folgende Aufrufe:

```powershell
msiexec /i RustDesk.msi /qn FIREWALLRULES=N
RustDesk.exe --silent-install FIREWALLRULES=N
```

<details class="options-details">
<summary>Optionen erklärt</summary>

| Option | Wirkung |
|---|---|
| `/i RustDesk.msi` | installiert das MSI-Paket |
| `/qn` | Installation ohne Benutzeroberfläche |
| `--silent-install` | stille Installation mit dem EXE-Installer |
| `FIREWALLRULES=N` | legt keine Firewall-Regeln an; `Y`, `y` oder `1` legen sie an, `N`, `n` oder `0` lassen sie weg |

</details>

Ohne Parameter verwendet der Installer die gespeicherte Auswahl, sonst legt er die Regeln an. Beide Installer speichern die Auswahl in der Registry, sodass MSI-Upgrades und EXE-Neuinstallationen sie übernehmen. Eine Deinstallation entfernt die Firewall-Regeln immer und löscht auch die gespeicherte Auswahl; nach einer vollständigen Deinstallation braucht eine Neuinstallation den Parameter erneut. Die Option gibt es nur auf der Kommandozeile. Laut PR kann die Upgrade-Deinstallation eines älteren Pakets die Regeln kurzzeitig neu anlegen, bevor das neue Paket sie entfernt.

### DRM-Capture in allen Linux-Paketen (PR #17089)

DRM/KMS-Capture ist nicht mehr im separaten Paket `rustdesk-unattended-wayland`, sondern in allen Linux-Paketen (deb, rpm, SUSE-rpm, Arch) enthalten. Das deb-Paket ersetzt `rustdesk-unattended-wayland`. Die Funktion ist standardmässig aus und wird über die Option `allow-drm-capture` aktiviert: in der GUI (Checkbox „Use DRM screen capture" im Wayland-Bereich der allgemeinen Einstellungen), per `sudo rustdesk --option allow-drm-capture Y` oder über eine Strategie bzw. einen Custom Client.

Laut PR gilt:

- Wer von `rustdesk-unattended-wayland` wechselt, findet DRM-Capture ausgeschaltet vor und muss es aktivieren.
- Eine Änderung der Option startet alle `--server`-Prozesse neu, trennt laufende Sitzungen und beendet offene Terminal-Sitzungen.
- Jeder lokale Benutzer, der die GUI öffnen kann, kann die Option für das ganze System einschalten. Soll das nicht möglich sein, setzen Sie den Wert über eine Strategie oder einen Custom Client fest.
- Lässt sich libdrmtap nicht laden (etwa bei alter glibc), sind Option und Hinweis ausgeblendet und das Capture läuft weiter über PipeWire.

### Weitere Neuerungen

- **Heartbeat-Intervall (PR #17256):** Die Option `api-idle-heartbeat-interval-seconds` legt fest, wie oft ein inaktives Gerät einen Heartbeat an den API-Server sendet. Standard sind 15 Sekunden, zulässig sind 15 bis 300 Sekunden. Laut PR ist das für Geräte mit volumenbasierter Verbindung gedacht. Bei einem Wechsel des API-Servers wird sofort ein Heartbeat gesendet.
- **Custom Clients (PR #16968, #17092, #17318):** eigener Text für den Quit-Button bei Incoming-only-Clients, Ausblenden der Anmeldung mit Benutzername und Passwort, Ausblenden von Aktionen und Menüs der Session-Toolbar.
- **macOS (PR #17135):** Anzeige einer entfernten Kamera.
- **Weitere:** Tastaturmodus in den Anzeigeeinstellungen (PR #17236), Linux-Build für riscv64 in der CI (PR #16374), grössenveränderbare Seitenleisten für Adressbuch und erreichbare Geräte (PR #17153). Die veraltete SELinux-Hinweiskarte ist entfernt (PR #17197).

## Fehlerbehebungen nach Plattform

- **macOS:** Panic beim Start, abbrechende Audioaufnahme bei Unterbruch des ScreenCaptureKit-Streams, Auswerfen des DMG beim Update, Datei-URLs in der Zwischenablage.
- **Windows:** Laufwerksanzeige beim Sortieren, Dateigrössen in Dateilisten, Unicode bei Auto-Type, Navigationstasten mit Extended-Flag, Prüfung auf Updates in der Registry, Hinweis bei fehlendem Dienst, 32-Bit-Terminal-Helper (ConPTY), Icon-Grössen.
- **Linux:** Fensterlayout nach Minimieren, horizontales Scrollen über uinput, relative Mausbewegung, leere X11-Cursor, transparenter Hintergrund ab Flutter 3.27, kein Start von `--server` im Ruhezustand, AppImage auf aarch64.
- **Wayland:** nicht zugeordnete Streams, Portale nur mit DMA-BUF (z. B. niri), kein Auswahlhinweis bei vorhandenem Restore-Token, diskrete Scroll-Schritte.
- **Android:** Log-Schalter, Synchronisation des Input-Service, Ausrichtung der virtuellen Maus, Dateimanager über der Navigationsleiste.
- **Weitere:** Sprachauswahl für Norwegisch, Reihenfolge der libsodium-Initialisierung, Fehlerweitergabe bei TCP und WebSocket, Zustellung des Schliessgrunds beim Herunterfahren, Dateivergleich mit Änderungszeit in ganzen Sekunden.

## Bekannte Probleme

- **Rollback-Schutz bei signierten Updates (aus 1.5.1):** offen. Die Release Notes zu 1.5.4 nennen dazu keine Änderung.
- **Portable Variante unter Windows (aus 1.5.1):** Die Release Notes zu 1.5.4 nennen dazu keine Änderung.
- **Trusted Devices V2 (aus 1.5.1):** Die bekannten Grenzen (asynchroner Widerruf, Ablauf nach Systemuhr des Hosts) sind in den Release Notes zu 1.5.4 nicht behandelt.
- **Relay-Fallback mit `--mask` (aus 1.5.3):** Die Release Notes zu 1.5.4 nennen dazu keine Änderung.
- **Pipe-Name vorab belegt (aus 1.5.3):** Die Release Notes zu 1.5.4 nennen dazu keine Änderung.
- **Strategie-Antworten (aus 1.5.3):** weiterhin nicht authentisiert. Die Release Notes zu 1.5.4 nennen dazu keine Änderung.
- **Übernahme des Unix-IPC-Listeners (neu):** Nach einem Paket-Upgrade kann die Übernahme scheitern, wenn der alte Listener seinen Executable-Pfad nicht auflöst (PR #17235). Unter macOS protokolliert der alte Listener laut Review eine Ablehnung, obwohl die Übernahme gelingt.
- **Android-Gesten (neu):** Wird die Berechtigung während einer Wisch- oder Ziehgeste entzogen, kann der Input-Service laut PR #17061 mitten in der Geste verbleiben.
- **DRM-Capture (neu):** Laut PR #17089 waren aarch64- und Arch-Pakete, der GDM-Greeter und SELinux unter Fedora/RHEL beim Merge nicht verifiziert.

## Empfohlenes Vorgehen

Aktualisieren Sie alle Clients auf 1.5.4. Unter Linux und macOS gehen Sie nach dem Paket-Upgrade davon aus, dass der laufende RustDesk-Prozess neu gestartet werden muss, falls die GUI keine Verbindung zum Listener aufbaut (PR #17235). Prüfen Sie vor dem Rollout, ob Sie die Telegram-2FA hinter einem TLS-Interception-Proxy einsetzen, ob unter Windows Firewall-Regeln per `FIREWALLRULES=N` unterdrückt werden sollen und ob Linux-Geräte bisher `rustdesk-unattended-wayland` nutzen; dort muss DRM-Capture nach dem Update aktiviert werden. Der Open-Source-Server muss für dieses Release nicht aktualisiert werden. Angaben zu Supportfristen enthalten die Release Notes nicht (Stand 7. Dezember 2026).

## Quellen

1.  [GitHub: RustDesk Release 1.5.4](https://github.com/rustdesk/rustdesk/releases/tag/1.5.4): Release Notes mit Datum, neuen Funktionen, Änderungen und Fehlerbehebungen.

2.  [GitHub: RustDesk Releases](https://github.com/rustdesk/rustdesk/releases): Versionsliste, zwischen 1.5.3 und 1.5.4 nur Nightly-Build.

3.  [GitHub: PR #17235, Unix IPC auth](https://github.com/rustdesk/rustdesk/pull/17235): Prüfung der Peer-Credentials, Kompatibilität und Einschränkungen.

4.  [GitHub: PR #17375, Telegram-Bot-Token](https://github.com/rustdesk/rustdesk/pull/17375): Token in Logs, TLS-Fallback und Verhalten hinter TLS-Interception.

5.  [GitHub: PR #17061, Android-Tastaturberechtigung](https://github.com/rustdesk/rustdesk/pull/17061): Durchsetzung der Berechtigung und Verhaltensänderung.

6.  [GitHub: PR #17130, Sysinfo ohne Adressbuch-Passwort](https://github.com/rustdesk/rustdesk/pull/17130): Entfernung des Passworts aus dem Upload.

7.  [GitHub: PR #17107, Installer ohne Firewall-Regeln](https://github.com/rustdesk/rustdesk/pull/17107): Parameter `FIREWALLRULES`, Aufrufe und Verhalten bei Upgrade und Deinstallation.

8.  [GitHub: PR #17089, DRM-Capture in allen Linux-Paketen](https://github.com/rustdesk/rustdesk/pull/17089): Option `allow-drm-capture`, Paketwechsel und offene Prüfungen.

9.  [GitHub: PR #17256, Heartbeat-Intervall](https://github.com/rustdesk/rustdesk/pull/17256): Option `api-idle-heartbeat-interval-seconds`, Standard und Bereich.

10.  [GitHub: RustDesk Security Advisories](https://github.com/rustdesk/rustdesk/security/advisories): keine veröffentlichten Advisories (Stand 7. Dezember 2026).

11.  [GitHub: rustdesk-server Releases](https://github.com/rustdesk/rustdesk-server/releases): letzte Server-Version 1.1.16 vom 20. Juli 2026.

12.  [RustDesk 1.5.3: Verbindung mit Freigabe, geprüfte Relay-Ziele und gehärtete Windows-IPC](/blog/rustdesk-1-5-3): vorheriger Release-Stand.
