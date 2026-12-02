---
title: "Home Assistant 2026.11.1 bis 2026.12.0: Home Assistant Link, neue Cover-Steuerung und FRITZ!Box-Fixes"
navTitle: "Home Assistant 2026.12.0"
description: "Home Assistant 2026.12.0 benennt Home Assistant Cloud in Home Assistant Link um, bringt einen neuen Cover-Dialog, erweiterte Button-Trigger und zahlreiche Backward-incompatible changes. Die Patch-Releases 2026.11.1 bis 2026.11.3 enthalten Fixes für FRITZ!Box Tools, Midea und den Marketplace. Prüfen Sie vor dem Update die Änderungen an Covers, Z-Wave, Matter und den FRITZ!Box-Buttons."
date: "2026-12-02"
kategorie: "Home Assistant und IoT"
timeToRead: "7 Min. Lesezeit"
themen:
  - "smart-home-iot"
produkte:
  - "home-assistant"
protokolle:
  - "releases"
slug: "home-assistant-2026-12-0"
translationId: article-8132b25b4b6da3f7
url: https://rafaelpfister.ch/blog/home-assistant-2026-12-0
---

# Home Assistant 2026.11.1 bis 2026.12.0: Home Assistant Link, neue Cover-Steuerung und FRITZ!Box-Fixes

Seit Home Assistant 2026.11.0 sind die Patch-Releases 2026.11.1 (9. November 2026), 2026.11.2 (16. November 2026) und 2026.11.3 (23. November 2026) sowie am 2. Dezember 2026 das Monatsrelease 2026.12.0 erschienen. Die Patch-Releases enthalten Fixes für Integrationen, darunter FRITZ!Box Tools, Midea und den mit 2026.11 eingeführten Marketplace, sowie mehrere Änderungen, die Zugangsdaten aus Logs und Diagnosedaten fernhalten. 2026.12.0 benennt Home Assistant Cloud in Home Assistant Link um, führt einen neuen Dialog für Covers, zusätzliche Button-Trigger und 15 neue Integrationen ein und entfernt die Integrationen Crownstone und Fitbit. Einen Sicherheits-Fix mit CVE nennen die Release Notes nicht. Das Update richtet sich an alle Betreiber von Home Assistant; wer Covers, Z-Wave, Matter, ZHA oder die Buttons von FRITZ!Box Tools in Automationen nutzt, sollte die Backward-incompatible changes vorab lesen. Der vorherige Stand ist im Artikel zu [Home Assistant 2026.11.0](/blog/home-assistant-2026-11-0) beschrieben.

## Die Versionen im Überblick

| Version | Datum | Art | Kernpunkte |
|---|---|---|---|
| 2026.11.1 | 09.11.2026 | Patch-Release | Midea schliesst Geräteverbindungen beim Stoppen, Marketplace-Fixes, zufällige Webhook-ID für ONVIF-Events, Validierung der MQTT-Payload-Kodierung |
| 2026.11.2 | 16.11.2026 | Patch-Release | FRITZ!OS-Versionserkennung und Diagnose älterer FRITZ!Repeater, midea-local 15.2.0, aioftp 0.28.3 (security), Passwörter und Konfigurationswerte nicht mehr in Logs und Diagnosedaten |
| 2026.11.3 | 23.11.2026 | Patch-Release | Fünf FRITZ!Box-Tools-Fixes, Midea entfernt nicht unterstützte AC-Entitäten, Marketplace-Fixes, keine Header-Werte von RESTful Command mehr im Log |
| 2026.12.0 | 02.12.2026 | Monatsrelease | Home Assistant Link, neuer Cover-Dialog, Button-Trigger für Mehrfachdruck und Halten, Energie-Dashboard mit Batterieflüssen, 15 neue Integrationen, Crownstone und Fitbit entfernt |

## Patch-Releases 2026.11.1 bis 2026.11.3

Die drei Patch-Releases enthalten keine neuen Funktionen, sondern Fixes und Updates von Abhängigkeiten für einzelne Integrationen. Für den Betrieb sind vor allem die Änderungen relevant, die sensible Daten betreffen:

- **2026.11.1:** ONVIF verwendet für Events eine zufällige Webhook-ID, MQTT validiert die Payload-Kodierung und behandelt eine unbekannte Kodierung beim Empfang.
- **2026.11.2:** Das Passwort von Solar-Log und Kontokennungen von Alexa Devices werden in den Diagnosedaten unkenntlich gemacht, `empty_config_schema` protokolliert keine Konfigurationswerte mehr, und die Abhängigkeit aioftp der Integration Yi wird mit dem Vermerk „(security)" auf 0.28.3 angehoben. `input_text.set_value` weist Werte zurück, die nicht zum definierten Muster passen.
- **2026.11.3:** RESTful Command schreibt keine Header-Werte mehr ins Log, go2rtc fügt Streams mit Zugangsdaten in der URL nicht erneut hinzu, und die Zugangsdaten von Switcher werden in den Diagnosedaten unkenntlich gemacht. Für die Anmeldung akzeptiert Home Assistant beim Abruf der IndieAuth-`client_id` grosse Response-Header.

Eine CVE- oder Advisory-Nummer nennen die Release Notes zu keinem dieser Punkte. Wenn Sie Diagnosedaten oder Logs aus älteren Versionen weitergegeben haben, prüfen Sie, ob darin Passwörter oder API-Header enthalten waren.

Der Marketplace erhielt in 2026.11.1 und 2026.11.3 Fixes: Rate-Limit-Verbindungsfehler werden ohne Traceback protokolliert, das README wird nach Installation oder Deinstallation neu geladen, der aufgelöste Inhalt bleibt erhalten, wenn die Installation aus dem Katalog auf einen anderen Weg ausweicht, und die gzip-Datei einer Dashboard-Karte erhält dieselben Dateirechte wie die Karte selbst.

## FRITZ!Box Tools

2026.11.2 behebt die Erkennung der FRITZ!OS-Version und die Diagnose älterer FRITZ!Repeater. 2026.11.3 enthält fünf weitere Fixes: Die Verfügbarkeit der Profil-Schalter wird korrekt angezeigt, die Integration ruft die API der FRITZ!Box seltener auf, bei älteren Konfigurationseinträgen wird die fehlende SSL-Option ergänzt, bei der Migration der Schalter tritt keine doppelte Unique ID mehr auf, und der Dialog für die erneute Anmeldung verweist auf die Dokumentation zu den Zugangsdaten.

2026.12.0 entfernt laut Changelog die als veraltet markierten Buttons für Cleanup und Firmware-Update aus FRITZ!Box Tools. Den Firmware-Status zeigt laut Integrationsdokumentation eine Update-Entität. Prüfen Sie vor dem Update, ob Automationen, Skripte oder Dashboards einen dieser beiden Buttons verwenden. Zusätzlich nennt der Changelog Link-Sensoren für verbundene Geräte, Release Notes in der Update-Entität, einen Fix für das Aufräumen veralteter Geräte, den Erhalt registrierter Sensoren während des Neustarts der FRITZ!Box und einen Workaround für fehlschlagende Abfragen des Gäste-WLANs. FRITZ!Box Call Monitor erhält einen Reconfigure-Flow, mit dem sich die Einrichtung nachträglich ändern lässt.

Für die Anwesenheitserkennung über die FRITZ!Box, wie sie im [digitalSTROM-Artikel](/blog/digitalstrom-home-assistant) beschrieben ist, nennen die Release Notes keine weitere Verhaltensänderung an den Device Trackern. Es gilt weiterhin, was im Vorgängerartikel zu neu angelegten Trackern steht: Sie werden deaktiviert angelegt und müssen vor der Verwendung aktiviert werden.

## Midea und digitalSTROM

Die offizielle Integration `Midea` schliesst ab 2026.11.1 die Geräteverbindungen, wenn Home Assistant stoppt, und überspringt nach der Prüfung des Keys einen doppelten Geräteabruf. 2026.11.2 hebt die Bibliothek midea-local auf 15.2.0 an und ergänzt Übersetzungen für die Modi von Luftbefeuchtern. 2026.11.3 aktualisiert midea-local auf 15.2.1 und entfernt bei Klimageräten Entitäten für Funktionen, die das Gerät nicht unterstützt. Prüfen Sie nach dem Update, ob Dashboards oder Automationen auf eine solche, nun entfernte Entität verweisen. In 2026.12.0 kommen Entitäten für Mikrowellen und ein Anion-Schalter für Luftentfeuchter vom Typ A1 hinzu.

Die Custom Integration `Midea AC LAN`, die in den Artikeln zur [Midea PortaSplit](/blog/midea-portasplit-home-assistant) verwendet wird, ist von diesen Änderungen getrennt. Für sie sind die Marketplace-Fixes relevant, sofern sie über den Marketplace installiert ist; 2026.12.0 liest dafür unter anderem ältere `hacs.json`-Werte und behandelt eine fehlende HACS-Version als nicht gesetzt.

Zu digitalSTROM enthalten weder die Patch-Releases noch der Changelog von 2026.12.0 einen Eintrag.

## Home Assistant Link und neue Funktionen in 2026.12.0

Home Assistant Cloud heisst ab 2026.12 Home Assistant Link. Laut Release-Blogpost ist der Dienst derselbe und es ist nichts zu tun; die Integration verwendet weiterhin die Domain `cloud`, YAML-Konfiguration, Automationen und Skripte arbeiten weiter. Cloud-Backups heissen nun Off-site-Backups. Der Changelog nennt für die Remote-Verbindung über Link zudem die Option, Client-Zertifikate zu verlangen, und Home Assistant erfasst nun, wann ein Long-lived Access Token zuletzt verwendet wurde.

Der neue Cover-Dialog zeigt eine Darstellung des Covers, über die sich die Position setzen lässt; Covers mit Tilt erhalten einen Umschalter zwischen Position und Tilt sowie Favoritenpositionen. Der Trigger „Button pressed" deckt nun physische Fernbedienungen und Wandschalter mit zwei-, drei- und vierfachem Drücken ab, neu sind die Trigger „Button held" und „Button hold ended" sowie die Bedingung „Button is being held". Vollständig unterstützt werden diese laut Release-Blogpost von ZHA und ISY/IoX.

Im Energie-Dashboard können Batterien Netz-, Solar-, Haus- und Einspeiseflüsse getrennt melden, die Batteriekapazität lässt sich aus einem Sensor übernehmen, und das Stromdiagramm zeigt die Nettokosten. Für die Fehlersuche gibt es einen Dialog mit Details zum Start, einen Menüpunkt Health je Integration und auf der Speicherseite für alle Installationsarten eine Karte zur Datenbank. Der MCP-Server von Home Assistant stellt einen Tool-Satz „Home Assistant" bereit, der nur Administratoren zur Verfügung steht und sich auf Lesezugriff beschränken lässt. Die nächste Generation der Sprachsteuerung ist als Vorschau unter Labs verfügbar.

## Backward-incompatible changes in 2026.12.0

Die vollständige Liste mit 38 Einträgen steht im Release-Blogpost. Für den Betrieb sind vor allem diese Punkte relevant:

- **Covers mit Tilt:** Bei BleBox, Lutron Caséta und Qbus öffnet der Tilt-Toggle Lamellen, die bei 100 geschlossen sind. Zum Schliessen bei 0 verwenden Sie die Aktion für Close tilt. Bei Overkiz setzt das Öffnen des Tilts einer bioklimatischen Pergola von Somfy den Wert 60; für die bisherige Position setzen Sie die Tilt-Position auf 100. Somfy-RTS-Jalousien, die nur Tilt unterstützen, verlieren Open, Close und Stop.
- **Z-Wave:** Die Device Classes von Shutters ändern sich, Fenster-Trigger erfassen sie nicht mehr. Verwenden Sie Cover-Trigger. Vorausgesetzt werden zwave-js-server 3.12.0 oder neuer, die Z-Wave JS App ab 1.11.0 bzw. Z-Wave JS UI ab v11.26.2.
- **Matter, ZHA und HomeKit Device:** Geräte mit mehreren Ausgängen erhalten je Ausgang ein Child Device, die angezeigten Namen ändern sich. Bei Matter ändern sich zudem die Device Classes von Covers. Prüfen Sie Gruppierungen, Templates und Automationen.
- **UniFi Network:** Port- und Outlet-Entitäten werden Child Devices zugeordnet, was `device_entities()` und `device_id()` in Templates betrifft. Entity-IDs bleiben erhalten.
- **Supervisor:** Der Websocket-Befehl `supervisor/api` verlangt Administratorrechte. Ingress-Anfragen enthalten den Header `X-Forwarded-Prefix`; `X-Ingress-Path` ist veraltet und wird in 2027.12 entfernt. Apps sollten nur einen der beiden Header auswerten, sonst wird der Pfad doppelt angewendet.
- **Recorder und SQL:** Datenbanknamen in URLs werden URL-dekodiert. Ein wörtliches `%` schreiben Sie als `%25`.
- **SmartThings:** Neue Einrichtungen können die Anmeldung über Home Assistant Cloud nicht mehr nutzen und benötigen ein Personal Access Token mit aktivem API-Plan.
- **System Bridge:** Die Aktionen für Power, Open, Keypress und Text verlangen Administratorrechte, Fehler lassen die Aktion fehlschlagen.
- **AprilAire:** MAC-Adressen werden beim ersten Start migriert. Die Migration lässt sich nicht rückgängig machen; nach einem Downgrade schlägt die Einrichtung mit „Invalid MAC address" fehl.
- **Fitbit und Crownstone:** Beide Integrationen sind entfernt. Fitbit-Nutzer richten Google Health ein und entfernen danach die Fitbit-Einträge; eine automatische Migration gibt es nicht.
- **Custom Integrations:** Data Entry Flows mit einfachen Strings als Step-Typ lösen einen `TypeError` aus. Betroffene Integrationen müssen `FlowResultType` oder die Flow-Helper verwenden.

## Bekannte Probleme

Der Vorgängerartikel führte keine offenen Known Issues. Auch die Release Notes von 2026.11.1 bis 2026.12.0 nennen keine Known Issues. Die Security Advisories im GitHub-Repository von Home Assistant Core enthalten zum 2. Dezember 2026 keinen Eintrag, der im November oder Dezember 2026 veröffentlicht wurde.

## Empfohlenes Vorgehen

Aktualisieren Sie auf 2026.12.0. Lesen Sie vor dem Update die Backward-incompatible changes im Release-Blogpost für die bei Ihnen eingesetzten Integrationen, besonders zu Covers, Z-Wave, Matter, ZHA und UniFi. Erstellen Sie vorher ein Backup, da sich Migrationen wie die von AprilAire nicht rückgängig machen lassen. Bei Z-Wave aktualisieren Sie zuerst zwave-js-server bzw. die Z-Wave JS App. Ersetzen Sie in Automationen und Dashboards die entfernten Buttons für Cleanup und Firmware-Update von FRITZ!Box Tools und kontrollieren Sie nach dem Update die Midea-Klimageräte auf entfernte Entitäten sowie im Marketplace, ob alle Custom Integrations geladen sind. Wer bei 2026.11.x bleiben will, sollte mindestens 2026.11.3 installieren, das die Fixes für FRITZ!Box Tools, Midea und den Marketplace enthält.

## Quellen

1.  [Home Assistant: 2026.12: Under cover](https://www.home-assistant.io/blog/2026/12/02/release-202612/): Release-Blogpost mit Home Assistant Link, Cover-Dialog, Button-Triggern, Energie-Dashboard, entfernten Integrationen und den Backward-incompatible changes.

2.  [Home Assistant: Full changelog for Home Assistant 2026.12](https://www.home-assistant.io/changelogs/core-2026.12): Vollständiger Changelog, darunter die Einträge zu FRITZ!Box Tools, FRITZ!Box Call Monitor, Midea, Marketplace und HTTP.

3.  [GitHub: home-assistant/core Releases](https://github.com/home-assistant/core/releases): Release 2026.12.0 vom 2. Dezember 2026 und 2026.11.3 vom 23. November 2026 mit vollständiger Änderungsliste.

4.  [GitHub: home-assistant/core Release 2026.11.1](https://github.com/home-assistant/core/releases/tag/2026.11.1): Patch-Release vom 9. November 2026 mit Midea-, Marketplace-, ONVIF- und MQTT-Fixes.

5.  [GitHub: home-assistant/core Release 2026.11.2](https://github.com/home-assistant/core/releases/tag/2026.11.2): Patch-Release vom 16. November 2026 mit FRITZ!Box-, Midea- und aioftp-Updates sowie unkenntlich gemachten Zugangsdaten in Diagnosedaten.

6.  [Home Assistant: AVM FRITZ!Box Tools](https://www.home-assistant.io/integrations/fritz/): Integrationsdokumentation mit Button- und Update-Entitäten.

7.  [GitHub: Security Advisories home-assistant/core](https://github.com/home-assistant/core/security): Veröffentlichte Sicherheitshinweise, Stand 2. Dezember 2026 ohne Eintrag aus November oder Dezember 2026.

8.  [Home Assistant 2026.11.0: Marketplace statt HACS und neue Entitätsnamen](/blog/home-assistant-2026-11-0): Vorheriger Stand mit Marketplace und Änderungen an den FRITZ!Box-Device-Trackern.

9.  [Midea PortaSplit in Home Assistant: Einrichtung und Dashboard](/blog/midea-portasplit-home-assistant): Installation der Custom Integration Midea AC LAN.

10.  [digitalSTROM mit Home Assistant verbinden](/blog/digitalstrom-home-assistant): Lokale digitalSTROM-Integration und Anwesenheit über die FRITZ!Box.
