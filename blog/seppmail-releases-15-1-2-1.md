---
title: "SEPPmail 15.1.2.1: Hotfix für LDAP-Regeln und Virenscan nach 15.1.2"
navTitle: "SEPPmail 15.1.2.1"
description: "SEPPmail 15.1.2.1 behebt zwei Regressionen aus 15.1.2: fehlschlagende LDAP-Regelbefehle und einen Virenscanner ohne Zugriff auf das temporäre Verzeichnis der Rule Engine. Dazu kommen OpenSSL 3.5.10 und Apache 2.4.72. Appliances auf 15.1.2 sollten das Update erhalten."
date: "2026-12-21"
kategorie: "SEPPmail"
timeToRead: "4 Min. Lesezeit"
themen:
  - "seppmail"
  - "hin-gateway"
produkte:
  - "seppmail"
  - "seppmail-releases"
  - "hin"
protokolle:
  - "releases"
  - "ldap"
slug: "seppmail-releases-15-1-2-1"
translationId: article-9ab8cbc268a562e6
url: https://rafaelpfister.ch/blog/seppmail-releases-15-1-2-1
---

# SEPPmail 15.1.2.1: Hotfix für LDAP-Regeln und Virenscan nach 15.1.2

SEPPmail hat am 21. Dezember 2026 das Hotfix-Release 15.1.2.1 veröffentlicht. Es behebt zwei Regressionen aus 15.1.2: Die LDAP-Regelbefehle `ldap_compare`, `ldap_read`, `ldap_getcerts` und `ldap_getpgpkeys` schlugen fehl, wenn die Base DN Werte aus der Nachricht enthielt, und der Virenscanner konnte nicht auf Nachrichten im temporären Verzeichnis der Rule Engine zugreifen. Ausserdem aktualisiert das Release OpenSSL auf 3.5.10 und Apache auf 2.4.72 und behebt mehrere kleinere Fehler in Rule Engine und GINA. Sicherheits-Fixes mit CVE-ID enthält 15.1.2.1 nicht. Das Release richtet sich an alle Betreiber von SEPPmail-Appliances, insbesondere an Systeme, die bereits auf 15.1.2 laufen, und auch an Appliances, die als HIN Mailgateway auf der SEPPmail-Firmware basieren. Der vorherige Stand ist im Artikel zu [SEPPmail 15.1.2](/blog/seppmail-releases-15-1-2) beschrieben.

## Die Versionen im Überblick

| Version | Datum | Art | Kernpunkte |
|---|---|---|---|
| 15.1.2.1 | 21.12.2026 | Hotfix | Fix der Regression bei LDAP-Regelbefehlen aus 15.1.2, Fix der Regression beim Virenscan aus 15.1.2, OpenSSL 3.5.10, Apache 2.4.72, gpg-agent-Prozesse und temporäre Verzeichnisse in GINA, keine CVEs |

## Regressionen aus 15.1.2

Beide Fehler gehen laut Revision History und Extended Release Notes auf Änderungen in 15.1.2 zurück.

- **LDAP-Regelbefehle:** Seit 15.1.2 wurden Nachrichtenwerte in der Base DN der Befehle `ldap_compare`, `ldap_read`, `ldap_getcerts` und `ldap_getpgpkeys` escaped, wodurch die Abfragen fehlschlugen. 15.1.2.1 escaped die DN nicht mehr. Betroffen sind Regeln, die in der Base DN eines dieser Befehle Werte aus der Nachricht verwenden. In 15.1.2 war mit dem Fix für CVE-2026-124836 das Escaping von Nachrichtenwerten in den LDAP-Filtern von `ldap_compare` und `ldap_read` hinzugekommen; ob die Regression auf diesen Fix zurückgeht, sagen die Release Notes nicht.
- **Virenscan:** Der Virenscanner konnte nicht auf Nachrichten im temporären Verzeichnis der Rule Engine zugreifen. Die Release Notes beschreiben weder die Auswirkung auf die Mailverarbeitung noch einen Workaround.

Prüfen Sie auf Appliances mit 15.1.2 die Logs auf fehlgeschlagene LDAP-Abfragen aus Regeln und auf Fehler des Virenscanners. Nach dem Update auf 15.1.2.1 sollten Sie Regeln mit den vier genannten Befehlen und den Virenscan mit einer Testnachricht prüfen.

## Weitere Änderungen

- **Bibliotheken:** OpenSSL ist auf 3.5.10 aktualisiert, Apache auf 2.4.72. Welche Schwachstellen in diesen Komponenten damit geschlossen werden, nennen die Release Notes nicht.
- **Datenbank:** Die LDAP-Datenbank unter OpenBSD ist robuster.
- **Rule Engine:** Sonderzeichen in Dateinamen von Anhängen und in Anfragen des MPKI-Connectors werden korrekt kodiert.
- **Webmail (GINA):** Nach der Entschlüsselung einer GINA-Nachricht oder der Lizenz blieben gpg-agent-Prozesse aktiv, und von GINA angelegte temporäre Verzeichnisse wurden nicht gelöscht. Beides ist behoben.

## Bekannte Probleme

- **CVE-IDs für die Sicherheits-Fixes aus 15.1.0:** weiterhin offen. Die Revision History führt für beide Einträge (CVSS 9.9 und 7.1) unverändert „CVE-ID: Pending“ (Stand 21. Dezember 2026).
- **NVD-Einträge zu CVE-2026-130637 und CVE-2026-124840 aus 15.1.2:** inzwischen veröffentlicht. Beide stehen seit dem 26. November 2026 in der NVD, mit dem NCSC als Quelle: CVE-2026-130637 mit CVSS 4.0 9.3 und CWE-1336, CVE-2026-124840 mit CVSS 4.0 9.2 und CWE-288. Die Werte entsprechen den Angaben in den Release Notes zu 15.1.2.
- **Regressionen aus 15.1.2 bei LDAP-Regelbefehlen und Virenscan:** behoben in 15.1.2.1.

Einen Abschnitt zu Known Issues enthalten die Release Notes für 15.1.2.1 nicht.

## Empfohlenes Vorgehen

Aktualisieren Sie auf 15.1.2.1. Das Release enthält alle Sicherheits-Fixes aus 15.1.2 und behebt die beiden Regressionen, die nach dem Update auf 15.1.2 LDAP-Regeln und den Virenscan beeinträchtigen. Systeme im 15.0-Branch aktualisieren Sie wie im Artikel zu [SEPPmail 15.1.1](/blog/seppmail-releases-15-1-1) beschrieben zuerst auf 15.0.7, das laut Revision History das Update auf 15.1 ermöglicht. Erstellen Sie vor dem Update ein Backup und bei virtuellen Appliances zusätzlich einen Snapshot, wie es die Herstellerdokumentation empfiehlt. Angaben zur Update-Reihenfolge im Cluster oder zu einer Mindestversion für 15.1.2.1 enthalten die Release Notes nicht (Stand 21. Dezember 2026).

## Quellen

1.  [SEPPmail-Dokumentation: Revision History](https://docs.seppmail.com/ch/20_revision-history.html): Release Notes zu 15.1.2.1 mit Datum, Regressions-Fixes und Bibliotheksversionen sowie Status der CVE-IDs aus 15.1.0.

2.  [SEPPmail: Extended Release Notes 15.1](https://downloads.seppmail.com/extrelnotes/151/ERN15.1.html): Ausführliche Beschreibung von 15.1.2.1, unter anderem zu den betroffenen LDAP-Regelbefehlen und zum Virenscan im temporären Verzeichnis der Rule Engine.

3.  [NVD: CVE-2026-130637](https://nvd.nist.gov/vuln/detail/CVE-2026-130637): Veröffentlicht am 26. November 2026, Quelle NCSC, CVSS 4.0 mit 9.3, CWE-1336.

4.  [NVD: CVE-2026-124840](https://nvd.nist.gov/vuln/detail/CVE-2026-124840): Veröffentlicht am 26. November 2026, Quelle NCSC, CVSS 4.0 mit 9.2, CWE-288.

5.  [SEPPmail 15.1.2: elf CVE-Fixes, vor allem in GINA, und Post-Quantum-TLS](/blog/seppmail-releases-15-1-2): Vorheriger Release-Stand mit den Sicherheits-Fixes aus 15.1.2, darunter CVE-2026-124836 zu den LDAP-Regelbefehlen.
