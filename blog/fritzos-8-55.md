---
title: "FRITZ!OS 8.55: Fix für die Linux-Kernel-Lücke CVE-2026-98432"
navTitle: "FRITZ!OS 8.55"
description: "FRITZ!OS 8.55 schliesst die Use-after-free-Lücke CVE-2026-98432 (CVSS 9.8) im IPv4-TCP-Stack des Linux-Kernels und aktiviert auf Wi-Fi-7-Modellen RSN Override. Das Update steht seit dem 17. Dezember 2026 für die FRITZ!Box 7590, 7690 und 5690 Pro bereit; installieren Sie es dort zeitnah."
date: "2026-12-17"
kategorie: "Home Assistant und IoT"
timeToRead: "4 Min. Lesezeit"
themen:
  - "smart-home-iot"
produkte:
  - "fritzos"
protokolle:
  - "releases"
  - "tcp"
slug: "fritzos-8-55"
translationId: article-4ebbeb1d99c2ee4f
url: https://rafaelpfister.ch/blog/fritzos-8-55
---

# FRITZ!OS 8.55: Fix für die Linux-Kernel-Lücke CVE-2026-98432

FRITZ! hat am 17. Dezember 2026 FRITZ!OS 8.55 für die FRITZ!Box 7590, 7690 und 5690 Pro veröffentlicht. Das Update folgt auf FRITZ!OS 8.51 und ist ein Wartungsupdate: Es schliesst die Linux-Kernel-Lücke CVE-2026-98432 bei IPv4-TCP-Verbindungen, die mit CVSS 3.1 9.8 bewertet ist, aktiviert auf der 7690 und der 5690 Pro RSN Override für die WLAN-Kompatibilität älterer Geräte und ergänzt die Sitemap der Benutzeroberfläche. Neue Funktionen für Internet, VPN, DNS oder Smart Home enthält 8.55 nicht; diese kamen mit 8.51. Für die FRITZ!Box 7590 AX, 5590 Fiber und 5530 Fiber ist 8.55 zum Stand 17. Dezember 2026 noch nicht erschienen. Das Update richtet sich an alle Betreiber der drei unterstützten Modelle, besonders an Installationen mit Fernzugriff oder Portfreigaben.

## Die Versionen im Überblick

| Version | Datum | Art | Kernpunkte |
|---|---|---|---|
| 8.55 | 17.12.2026 | Wartungsupdate | CVE-2026-98432 (CVSS 9.8) im Linux-Kernel behoben, RSN Override (7690, 5690 Pro), Sitemap mit Links zu Sicherung, Neustart und Werkseinstellungen |

Stand der beobachteten Modelle laut den Dateien `info_de.txt` der internationalen Ausgabe (Stand 17. Dezember 2026):

| Modell | Aktuelle Version | Release-Datum | 8.55 verfügbar |
|---|---|---|---|
| FRITZ!Box 7590 | 8.55 | 17.12.2026 | ja |
| FRITZ!Box 7690 | 8.55 | 17.12.2026 | ja |
| FRITZ!Box 5690 Pro | 8.55 | 17.12.2026 | ja |
| FRITZ!Box 7590 AX | 8.51 | 09.11.2026 | nein |
| FRITZ!Box 5590 Fiber | 8.51 | 17.11.2026 | nein |
| FRITZ!Box 5530 Fiber | 8.25 | 18.06.2026 | nein |

Die FRITZ!Box 5530 Fiber hat bisher auch 8.51 nicht erhalten.

## Sicherheits-Fix: CVE-2026-98432

Die Release Notes aller drei Modelle führen unter „Sicherheit" eine behobene „Sicherheitsverbesserung für IPv4-TCP-Verbindungen im Linux Kernel (CVE-2026-98432)". Laut CVE-Eintrag handelt es sich um einen Use-after-free im IPv4-TCP-Code des Kernels: `inet_opt` und `ireq_opt` wurden mit `kfree()` freigegeben, obwohl sie unter RCU noch gelesen werden konnten. Ein gleichzeitig verarbeitetes, erneut gesendetes SYN konnte dadurch in `ip_options_build()` auf bereits freigegebenen Speicher zugreifen; betroffen sind auch die Request-Socket-Migration und `tcp_v4_reqsk_destructor()`. Der Fix gibt die Optionen erst nach einer RCU-Grace-Period mit `kfree_rcu()` frei.

- **Bewertung:** CVSS 3.1 9.8 (Critical), Vektor `AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`, vergeben von der CNA des Linux-Kernels. NVD führt CWE-416 (Use After Free).
- **Betroffene Kernel:** ab 4.4 bis vor 5.10.272, 5.15.223, 6.1.190, 6.6.159, 6.12.113, 6.18.56 und 7.2.10 sowie 7.3-rc1 bis 7.3-rc6. Welche Kernel-Version FRITZ!OS verwendet, nennen die Release Notes nicht.
- **Veröffentlicht:** 15. Oktober 2026.

FRITZ! hat die Lücke am 6. November 2026 unter „Aktuelle Sicherheitsthemen" eingeordnet: Sie kann zu einem Systemabsturz oder zur Ausführung von Code führen; eine Ausnutzung sei dem Hersteller weder bei den eigenen Produkten noch bei anderen Linux-basierten Systemen bekannt. Updates wurden damals als „in Vorbereitung" angekündigt, ohne konkrete Modelle zu nennen. FRITZ!OS 8.55 ist für die 7590, 7690 und 5690 Pro dieses Update.

Für die 7590 AX, 5590 Fiber und 5530 Fiber nennen die aktuellen Release Notes keinen Fix für CVE-2026-98432 (Stand 17. Dezember 2026). Prüfen Sie auf diesen Modellen, bis 8.55 erscheint, welche Dienste aus dem Internet erreichbar sind (Fernzugriff, Portfreigaben, VPN), und deaktivieren Sie nicht benötigte Freigaben.

## WLAN: RSN Override

Auf der FRITZ!Box 7690 und der 5690 Pro ist mit 8.55 RSN Override (Robust Security Network Override) aktiviert. Laut Release Notes verbessert das die Kompatibilität zwischen älteren Geräten und neueren Standards wie WPA3 und Wi-Fi 7. Die Release Notes der 7590 enthalten diesen Eintrag nicht. Eine Einstellung, die Sie dafür ändern müssen, nennen die Release Notes nicht. Haben ältere WLAN-Clients bisher Verbindungsprobleme mit WPA3 gezeigt, lohnt sich nach dem Update ein erneuter Verbindungstest.

## System: erweiterte Sitemap

Die Übersicht der FRITZ!Box-Funktionen (Sitemap) enthält auf allen drei Modellen neu Links zum Sichern und Wiederherstellen der Einstellungen, zum Neustart und zum Zurücksetzen auf Werkseinstellungen. Weitere Änderungen nennen die Release Notes zu 8.55 nicht.

## Empfohlenes Vorgehen

Installieren Sie FRITZ!OS 8.55 auf der FRITZ!Box 7590, 7690 und 5690 Pro zeitnah, da es den Fix für CVE-2026-98432 enthält. Sichern Sie vorher die Einstellungen. Die Update-Datei ist laut Release Notes jeweils nur für das genannte Modell bestimmt. Systeme, die noch nicht auf 8.51 laufen, erhalten mit 8.55 zusätzlich die Neuerungen aus 8.51, die in den Release Notes des jeweiligen Modells aufgeführt sind; laut Release Notes der 5590 Fiber gehören dazu DNS-Filter für Heim- und Gastnetz, ein Kill-Switch und eine einstellbare MTU für WireGuard sowie die Änderung, dass `fritz.box` nicht mehr standardmässig als Domain per DHCP verteilt wird. Für die 7590 AX, 5590 Fiber und 5530 Fiber bleibt die aktuelle Version (8.51 bzw. 8.25) installiert, bis FRITZ! dort 8.55 bereitstellt; einen Termin nennt der Hersteller nicht (Stand 17. Dezember 2026).

## Quellen

1.  [FRITZ!: Release Notes FRITZ!Box 7590 (international)](https://download.fritz.com/fritzbox/fritzbox-7590/other/fritz.os/info_de.txt): FRITZ!OS 8.55 vom 17.12.2026 mit CVE-Fix und Sitemap-Erweiterung.

2.  [FRITZ!: Release Notes FRITZ!Box 7690 (international)](https://download.fritz.com/fritzbox/fritzbox-7690/other/fritz.os/info_de.txt): FRITZ!OS 8.55 vom 17.12.2026, zusätzlich RSN Override.

3.  [FRITZ!: Release Notes FRITZ!Box 5690 Pro (international)](https://download.fritz.com/fritzbox/fritzbox-5690-pro/other/fritz.os/info_de.txt): FRITZ!OS 8.55 vom 17.12.2026, zusätzlich RSN Override.

4.  [FRITZ!: Release Notes FRITZ!Box 7590 AX (international)](https://download.fritz.com/fritzbox/fritzbox-7590-ax/other/fritz.os/info_de.txt): aktuell FRITZ!OS 8.51 vom 09.11.2026.

5.  [FRITZ!: Release Notes FRITZ!Box 5590 Fiber (international)](https://download.fritz.com/fritzbox/fritzbox-5590-fiber/other/fritz.os/info_de.txt): aktuell FRITZ!OS 8.51 vom 17.11.2026, mit den Neuerungen aus 8.51.

6.  [FRITZ!: Release Notes FRITZ!Box 5530 Fiber (international)](https://download.fritz.com/fritzbox/fritzbox-5530-fiber/other/fritz.os/info_de.txt): aktuell FRITZ!OS 8.25 vom 18.06.2026.

7.  [FRITZ!: Aktuelle Sicherheitsthemen](https://fritz.com/pages/aktuelle-sicherheitsthemen): Einordnung von CVE-2026-98432 vom 06.11.2026, keine bekannte Ausnutzung.

8.  [NVD: CVE-2026-98432](https://nvd.nist.gov/vuln/detail/CVE-2026-98432): Use-after-free im IPv4-TCP-Code, CVSS 3.1 9.8, CWE-416, betroffene Kernel-Versionen.

9.  [CVE.org: CVE-2026-98432](https://www.cve.org/CVERecord?id=CVE-2026-98432): CNA-Eintrag des Linux-Kernels mit Beschreibung und Fix-Commits.
