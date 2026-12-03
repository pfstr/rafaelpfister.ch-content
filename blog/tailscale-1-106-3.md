---
title: "Tailscale 1.104.4 bis 1.106.3: SSH- und Serve-Fixes, Post-Quanten-Handshake"
navTitle: "Tailscale 1.106.3"
description: "Tailscale 1.104.4 bis 1.104.7 schliessen vier Lücken in Tailscale SSH und Serve, eine Rechteausweitung im Windows-Installer und eine Lücke im API-Server-Proxy des Kubernetes Operators. 1.106.3 schützt WireGuard-Handshakes mit ML-KEM-768 und bringt unter Windows die Windowed UI als Beta. Aktualisieren Sie die Clients auf 1.106.3."
date: "2026-12-03"
kategorie: "Netzwerk und VPN"
timeToRead: "6 Min. Lesezeit"
themen:
  - "tailscale"
  - "vpn-fernzugriff"
produkte:
  - "tailscale"
protokolle:
  - "releases"
  - "ssh"
  - "verschluesselung"
slug: "tailscale-1-106-3"
translationId: article-bf403f0f4a474256
url: https://rafaelpfister.ch/blog/tailscale-1-106-3
---

# Tailscale 1.104.4 bis 1.106.3: SSH- und Serve-Fixes, Post-Quanten-Handshake

Tailscale hat zwischen dem 28. Oktober und dem 2. Dezember 2026 die Client-Versionen 1.104.4, 1.104.5, 1.104.6, 1.104.7 und 1.106.3 veröffentlicht. Die vier Patch-Releases im 1.104-Branch beheben die Security Bulletins TS-2026-014 bis TS-2026-017 in Tailscale SSH und Tailscale Serve, eine Rechteausweitung im Windows-Installer, mehrere Verbindungsprobleme sowie mit dem Kubernetes Operator 1.104.7 das Bulletin TS-2026-018. 1.106.3 ist das neue Stable-Release: WireGuard-Handshakes zwischen unterstützten Peers verwenden ML-KEM-768, Windows erhält die Windowed UI als Beta und neue Policies, dazu kommen Fixes für alle Plattformen. Die Releases richten sich an alle Betreiber von Tailscale-Clients, besonders an Admins, die Tailscale SSH, Tailscale Serve oder den Kubernetes Operator einsetzen. Grundlagen zu Tailscale beschreibt der Artikel [Was ist eigentlich Tailscale und welche Vorteile bietet es gegenüber traditionellen VPN-Verbindungen?](/blog/tailscale-vorteile-vpn).

## Die Versionen im Überblick

| Version | Datum | Art | Kernpunkte |
|---|---|---|---|
| 1.104.4 | 28.10.2026 | Security-Release | TS-2026-014 bis TS-2026-017 (Tailscale SSH und Serve) |
| 1.104.5 | 02.11.2026 | Patch-Release | Rechteausweitung im Windows-.exe-Installer behoben, SSH- und Serve-Fixes |
| 1.104.6 | 10.11.2026 | Patch-Release | Verbindungsprobleme bei ruhenden Verbindungen, nach Modern Standby (Windows) und bei DNS (macOS) |
| 1.104.7 | 12.11.2026 | Patch-Release | Go 1.27.4 (TLS-ClientHello-Problem mit Middleboxes), Kubernetes Operator mit Fix für TS-2026-018 |
| 1.106.3 | 02.12.2026 | Stable-Release | ML-KEM-768 im WireGuard-Handshake, Windowed UI (Beta) unter Windows, neue Policies, Fixes für alle Plattformen |

Laut Changelog war 1.104.3 nur intern veröffentlicht; 1.106.0, 1.106.1 und 1.106.2 waren Release Candidates ausschliesslich zum Testen.

## Sicherheits-Fixes in 1.104.4

Alle vier Bulletins datieren vom 26. Oktober 2026 und sind in 1.104.4 behoben. Tailscale nennt auf der Bulletin-Seite weder CVE-Nummern noch CVSS-Werte oder eine Severity (Stand 3. Dezember 2026).

- **TS-2026-014, Unix-Socket-Forwarding in Tailscale SSH:** Die Pfadprüfung erfolgte nur lexikalisch, die Operationen liefen als root. Über `ssh -L` waren privilegierte Verbindungen möglich, über `ssh -R` liessen sich Sockets ersetzen, und eine Race Condition umging die Pfad-Allowlist. So liessen sich root-only-Sockets wie der Docker-Socket oder der lokale API-Socket von `tailscaled` erreichen. Betroffen ist Tailscale SSH, wenn die Zugriffsrichtlinien lokales oder Remote-Forwarding erlauben. Seit 1.104.4 läuft das Forwarding im Namen des authentifizierten Benutzers. Als Workaround nennt das Bulletin die Umgebungsvariable `TS_SSH_DISABLE_FORWARDING=1` für den `tailscaled`-Dienst mit anschliessendem Neustart; Tailscale SSH bleibt dabei aktiv.
- **TS-2026-015, Denial of Service in Tailscale SSH:** Wiederholte Window-Change-Nachrichten und angehängte Umgebungsvariablen liessen den Speicherverbrauch von `tailscaled` unbegrenzt wachsen, auch über das Ende der Verbindung hinaus. Folge ist ein OOM-Kill von `tailscaled`, der alle Verbindungen des Nodes unterbricht. Voraussetzung ist eine authentifizierte, von der Richtlinie erlaubte SSH-Session.
- **TS-2026-016, Tailscale Serve mit Unix-Backends:** TCP-Forwards zu Unix-Sockets liefen als root, der Symlink-Schutz griff nur beim Laden der Konfiguration. Über den lokalen API-Socket war laut Bulletin eine vollständige Übernahme des Nodes möglich. Betroffen sind Nodes, auf denen ein lokaler Operator Serve-Konfigurationen schreiben kann oder lokale Benutzer Schreibzugriff auf konfigurierte Backend-Pfade haben. 1.104.4 prüft die Backend-Pfade bei jeder Verbindung neu.
- **TS-2026-017, Capabilities in Tailscale Serve:** Durch eine Race Condition bei parallelen HTTP/2-Streams konnten `Tailscale-App-Capabilities` eines Mounts in Anfragen an einen anderen Mount gelangen. Betroffen ist Serve mit TLS und mindestens zwei Mounts mit unterschiedlichen Capability-Anforderungen auf demselben Node.

Prüfen Sie in der Tailnet Policy, welche Nodes Tailscale SSH mit Forwarding erlauben und auf welchen Nodes Serve mit Unix-Socket-Backends oder mehreren Mounts konfiguriert ist. Diese Nodes sollten zuerst aktualisiert werden.

## Windows-Installer und Verbindungs-Fixes in 1.104.5 und 1.104.6

1.104.5 behebt laut Changelog ein Problem im Windows-.exe-Installer, das während der Installation zu einer Rechteausweitung führen konnte. Bestehende Installationen müssen laut Hersteller nicht neu installiert werden. Eine Bulletin-Nummer nennt Tailscale dafür nicht. Für alle Plattformen behebt 1.104.5 Verbindungsstaus bei Tailscale SSH, Serve und tsnet in Netzen mit Paketverlust. SSH-Sessions werden nicht mehr getrennt, wenn eine Check-Mode-Freigabe abläuft, und SSH-Neustarts bleiben nicht mehr hängen. Unter macOS, iOS und tvOS sind Verbindungen zuverlässiger, wenn das Netz ein Ziel als nicht erreichbar meldet.

1.104.6 behebt ein seltenes Verbindungsproblem bei ruhenden Verbindungen. Unter Windows bauen Geräte ohne Always On oder Unattended-Modus nach dem Aufwachen aus Modern Standby die Verbindung wieder korrekt auf. Unter macOS sind die Fehlerbehandlung bei mehreren Network Extensions verbessert, eine Race Condition in der DNS-Konfiguration behoben, und MagicDNS wählt bei Netzwechseln keinen suffixgebundenen Resolver mehr als globalen Resolver.

## Go 1.27.4 und Kubernetes Operator in 1.104.7

Der Client 1.104.7 ist mit Go 1.27.4 gebaut. Damit ist ein TLS-ClientHello-Problem behoben, bei dem bestimmte Middleboxes Verbindungen zur Control Plane störten. Das Container-Image 1.104.7 enthält ausser Bibliotheksupdates keine Änderungen.

Der Kubernetes Operator 1.104.7 behebt TS-2026-018 vom 12. November 2026: Der API-Server-Proxy identifizierte Aufrufer ersatzweise über den Header `X-Forwarded-For`. Ein Host ohne eigene Tailscale-Identität, der über eine Subnet Route erreichbar war, konnte sich so als beliebiger Node im Tailnet ausgeben, auch als Node mit Cluster-Admin-Rechten. Betroffen sind ProxyGroups mit `spec.type: kube-apiserver` oder `k8s-proxy` im Standalone-Betrieb, wenn `acceptRoutes` aktiv ist und ein ACL-Grant Verbindungen von Hosts aus Subnetzen erlaubt. Der In-Process-Proxy des Operators ist nicht betroffen. Seit 1.104.7 gilt nur noch die Quelladresse der Verbindung. Konnten Hosts aus den Subnetzen den Proxy erreichen, empfiehlt das Bulletin, die Kubernetes-Audit-Logs auf unerwartete Identitäten zu prüfen.

## Neuerungen in 1.106.3 für alle Plattformen

- **Post-Quanten-Schutz:** WireGuard-Handshakes zwischen unterstützten Peers verwenden ML-KEM-768 (Noise IKhfs) als Schutz gegen Angriffe nach dem Muster „store now, decrypt later".
- **Workload Identity Federation:** Die automatische Erzeugung von ID-Tokens wird jetzt auch auf Microsoft Azure unterstützt. Das neue Flag `auth-exchange-attempts` für `tailscale up` legt fest, wie oft der Token-Austausch für Workload Identity Federation oder OAuth-Clients versucht wird.
- **Fixes:** Client-Logs werden nach einem Netzwerkausfall wieder ohne Neustart von Tailscale hochgeladen, und `tailscale status` zeigt beim Start keine irrelevanten Health-Warnungen mehr.

Der Changelog nennt nicht, welche Peers den ML-KEM-Handshake unterstützen (Stand 3. Dezember 2026). Nach den Angaben gilt der Schutz zwischen Peers, die beide eine unterstützte Version einsetzen; ältere Clients im Tailnet profitieren davon nicht.

## Plattformspezifische Änderungen in 1.106.3

### Windows

Die Windowed UI ist als Beta auf 64-Bit-Geräten mit Windows 10 Version 1903 oder neuer verfügbar, sofern Side Loading aktiviert ist, und wird auf geeigneten Geräten standardmässig installiert. Mit der neuen Policy `HideWindowedUI` lässt sie sich blockieren. Ebenfalls neu unter Windows ist die Policy `HiddenNetworkDevices`. Device-Posture-Warnungen und -Benachrichtigungen erscheinen in der Windowed UI. Das Tray-Menü übernimmt Änderungen an `AlwaysOn.Enabled` ohne Neustart des Clients.

Behoben sind unter anderem: ein Fehler beim Neustart der GUI während eines Upgrades, der das gesamte Upgrade zurückrollen konnte; eine fehlschlagende DNS-Konfiguration, wenn ein anderer Prozess wie der Windows DNS Client die hosts-Datei geöffnet hatte; direkt in der Registry geänderte Systemrichtlinien, die `tailscale syspolicy reload` zwar meldete, aber erst nach einem Dienst-Neustart durchsetzte; und ein Client, der mit aktiver Policy `AlwaysOn.OverrideWithReason` nach dem Start fälschlich als getrennt erschien. Ausgehende Verbindungen einschliesslich DNS-over-HTTPS starten auf Geräten mit vielen Routen oder Netzwerkschnittstellen schneller.

Wer Tailscale per Policy verteilt und die Windowed UI vorerst nicht einführen möchte, kann `HideWindowedUI` vor dem Rollout von 1.106.3 setzen.

### macOS

Verwaltete Konfigurationen aus dem MDM haben jetzt Vorrang vor benutzerschreibbaren lokalen Defaults; zuvor war es umgekehrt. Prüfen Sie nach dem Update, ob Ihre MDM-Profile die gewünschten Werte enthalten. Behoben sind ausserdem ein Startproblem durch die Einstellung „Launch Tailscale at login", die Wahl eines suffixspezifischen lokalen Resolvers als globaler Resolver durch MagicDNS, ein Fehler, durch den MagicSock keine Pakete empfing, und ein DNS-Cache, der bei Peer-Änderungen nicht geleert wurde. Grosse Taildrop-Übertragungen benötigen weniger Speicher.

### Linux

Der Durchsatz steigt, wenn Tailscale gleichzeitig mit mehreren Peers kommuniziert. `tailscale status` meldet wieder, wenn eine neuere Version verfügbar ist; derselbe Fix ist auch unter Windows enthalten.

### iOS und tvOS

Unter iOS lässt sich Tailscale für die Anmeldung auf einem tvOS-Gerät verwenden, auf tvOS ist das die Standardmethode; QR-Code und Auth Key bleiben über die Play/Pause-Taste erreichbar. Die Policy `ExitNodesPicker=hide` blendet unter iOS den Exit-Node-Picker aus. tvOS zeigt auf dem Top Shelf Schnellaktionen zum Verbinden, zur Nutzung oder zum Betrieb als Exit Node. Behoben sind auf beiden Plattformen der DNS-Cache bei Peer-Änderungen und ein Pufferfehler, der Verbindungen blockieren konnte. Hintergrund zu Exit Nodes steht im Artikel [Tailscale: Exit-Node und Subnetz-Routen im Vergleich](/blog/tailscale-exit-node-subnet-routes).

### Android

Launcher-Shortcuts zum Verbinden und Trennen sind über langes Drücken des App-Icons verfügbar und lassen sich von Automatisierungs-Apps nutzen. Die DNS-Auflösung beim Wechsel zwischen WLAN und Mobilfunk ist zuverlässiger. Behoben sind ein Absturz im Hintergrund, fehlende Backend-Updates in grossen oder stark genutzten Tailnets und eine Geräteliste, die nach Abmelden oder Kontowechsel Geräte des vorherigen Tailnets zeigte.

## Bekannte Probleme

Der Changelog nennt für 1.104.4 bis 1.106.3 keine Known Issues (Stand 3. Dezember 2026). Weiterhin gilt aus 1.104.1: macOS 13 Ventura oder neuer und iOS 16 oder neuer sind erforderlich. Ob 1.106.3 diese Voraussetzungen ändert, geht aus dem Changelog nicht hervor.

## Empfohlenes Vorgehen

Aktualisieren Sie die Clients auf 1.106.3. Mindestens sollte überall 1.104.4 laufen, da dort TS-2026-014 bis TS-2026-017 behoben sind; Nodes mit Tailscale SSH und Forwarding oder mit Serve sind vorrangig. Bis zum Update lässt sich das Forwarding in Tailscale SSH mit `TS_SSH_DISABLE_FORWARDING=1` in der Umgebung von `tailscaled` deaktivieren, wie es TS-2026-014 nennt. Den Kubernetes Operator aktualisieren Sie auf 1.104.7 oder neuer, wenn ProxyGroups vom Typ `kube-apiserver` oder `k8s-proxy` mit `acceptRoutes` im Einsatz sind, und prüfen die Audit-Logs. Unter Windows sollten Sie vor dem Rollout von 1.106.3 entscheiden, ob die Windowed UI per `HideWindowedUI` blockiert wird; unter macOS sollten Sie nach dem Update kontrollieren, ob die MDM-Werte wie erwartet greifen. Angaben zum Supportende älterer Client-Versionen enthalten Changelog und Bulletins nicht (Stand 3. Dezember 2026).

## Quellen

1.  [Tailscale: Changelog](https://tailscale.com/changelog): Einträge zu 1.104.4, 1.104.5, 1.104.6, 1.104.7 und 1.106.3 mit Datum und Änderungen je Plattform, Hinweise zu 1.104.3 und den Release Candidates 1.106.0 bis 1.106.2.

2.  [Tailscale: Security Bulletins](https://tailscale.com/security-bulletins): TS-2026-014 bis TS-2026-017 (behoben in 1.104.4) und TS-2026-018 (behoben in 1.104.7) mit Beschreibung, Voraussetzungen und Massnahmen.

3.  [Was ist eigentlich Tailscale und welche Vorteile bietet es gegenüber traditionellen VPN-Verbindungen?](/blog/tailscale-vorteile-vpn): Grundlagen zu Tailscale.

4.  [Tailscale: Exit-Node und Subnetz-Routen im Vergleich](/blog/tailscale-exit-node-subnet-routes): Hintergrund zu Exit Nodes und Subnet Routes.
