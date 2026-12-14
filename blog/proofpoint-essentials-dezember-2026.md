---
title: "Proofpoint Essentials Dezember 2026: Limite für Archive Import und fünf Fixes"
navTitle: "Proofpoint Essentials 14.12.2026"
description: "Das Release von Proofpoint Essentials vom 14. Dezember 2026 begrenzt einzelne EML-Dateien im Archive Import auf 375 MB und behebt fünf Fehler, unter anderem bei Release & Approve und beim Ablaufdatum des Azure Client Secret. Für das Release selbst ist nichts zu tun; die Graph-Berechtigung Mail-Advanced.ReadWrite.All aus dem November-Release muss weiterhin vor Jahresende ergänzt werden."
date: "2026-12-14"
kategorie: "Proofpoint"
timeToRead: "3 Min. Lesezeit"
themen:
  - "proofpoint"
  - "microsoft-365-exchange"
produkte:
  - "proofpoint-essentials"
  - "proofpoint-releases"
  - "exchange-online"
  - "entra"
protokolle:
  - "releases"
  - "apis"
slug: "proofpoint-essentials-dezember-2026"
translationId: article-4ca94bfdde66871d
url: https://rafaelpfister.ch/blog/proofpoint-essentials-dezember-2026
---

# Proofpoint Essentials Dezember 2026: Limite für Archive Import und fünf Fixes

Proofpoint hat am 14. Dezember 2026 Release Notes für Proofpoint Essentials veröffentlicht, den Cloud-Dienst für E-Mail-Sicherheit in kleinen und mittleren Unternehmen. Das Release steht laut Proofpoint bis zum 18. Dezember 2026 allen Kunden zur Verfügung und erfordert keine Aktion. Es führt eine Grössenlimite von 375 MB pro EML-Datei im Archive Import ein und behebt fünf Fehler, darunter einen, bei dem Bulk-Aktionen mit Release & Approve Adressen der eigenen Domain fälschlich in die Safe Senders List übernehmen konnten. Sicherheits-Fixes mit CVE nennen die Release Notes nicht. Das Release richtet sich an Administratoren und Partner, die Proofpoint Essentials betreuen; Betreiber des Proofpoint Protection Server (PPS, On-Premises) betrifft es nicht. Offen bleibt die Änderung aus dem Release vom 12. November 2026, die im Artikel zu [Proofpoint Essentials November 2026](/blog/proofpoint-essentials-november-2026) beschrieben ist: One-Click Message Pull und Automatic Remediation benötigen ab dem 1. Januar 2027 die Microsoft-Graph-Berechtigung `Mail-Advanced.ReadWrite.All`.

## Die Versionen im Überblick

| Version | Datum | Art | Kernpunkte |
|---|---|---|---|
| Release vom 14. Dezember 2026 | 14.12.2026 (Verteilung bis 18.12.2026) | Verbesserung und Fixes | EML-Dateien im Archive Import höchstens 375 MB, fünf Fixes (Safe Senders List, CSV-Import, Log-Details, Fehlerbanner, Ablaufdatum Azure Client Secret) |

## Archive Import: höchstens 375 MB pro EML-Datei

Laut Release Notes gilt im Archive Import neu eine Limite für einzelne EML-Dateien: Jede Datei darf höchstens 375 MB gross sein. Wie Proofpoint Essentials grössere Dateien behandelt, steht in den Release Notes nicht (Stand 14. Dezember 2026). Planen Sie einen Import von Altdaten, prüfen Sie vorher, ob einzelne EML-Dateien über 375 MB liegen, und behandeln Sie diese separat.

## Fixes

Das Release behebt laut Proofpoint diese Fehler:

- **Release & Approve als Bulk-Aktion:** Adressen der eigenen Domain konnten fälschlich in die Safe Senders List aufgenommen werden. Prüfen Sie nach der Verteilung des Release, ob die Safe Senders List Ihrer Organisation Einträge mit eigenen Domain-Adressen enthält, die über diese Bulk-Aktion entstanden sind, und entfernen Sie sie bei Bedarf. Die Release Notes nennen dazu keinen eigenen Schritt; bestehende Einträge erwähnen sie nicht.
- **CSV-Import:** Die primäre Adresse eines Benutzers wurde in den Alias-Spalten wiederholt.
- **Log-Details:** Bei Nachrichten mit Anhang stand in den Log-Details „Attachment: none".
- **Integrationen:** Bei einer erfolgreichen Integration erschien ein Fehlerbanner.
- **Azure Client Secret:** Das Ablaufdatum des Azure Client Secret entspricht in der Kundentabelle und in den Azure-Einstellungen jetzt dem Secret, das Proofpoint Essentials tatsächlich verwendet. Nutzen Sie das angezeigte Ablaufdatum nach der Verteilung, um die Erneuerung des Secret in der Entra-App zu planen.

## Bekannte Probleme

Die Release Notes vom 14. Dezember 2026 nennen keine bekannten Probleme. Aus dem Vorgängerartikel bleibt ein Punkt offen:

- **Graph-Berechtigung `Mail-Advanced.ReadWrite.All` (offen):** Laut Release vom 12. November 2026 benötigen One-Click Message Pull und Automatic Remediation nach dem 1. Januar 2027 diese Application Permission. Microsoft setzt die Einschränkung für das Bearbeiten sensibler Eigenschaften versendeter oder empfangener Nachrichten über die Graph-API laut Microsoft 365 Developer Blog ab dem 31. Dezember 2026 durch; eine Verschiebung nennt die Seite nicht (Stand 14. Dezember 2026). Das Dezember-Release ändert daran nichts. Die Schritte für die Microsoft Integration App und für manuell angelegte Entra-Anwendungen stehen im Artikel zu [Proofpoint Essentials November 2026](/blog/proofpoint-essentials-november-2026).

## Empfohlenes Vorgehen

Für das Release vom 14. Dezember 2026 ist keine Aktion nötig; Proofpoint verteilt es bis zum 18. Dezember 2026 an alle Kunden. Ergänzen Sie, falls noch nicht geschehen, die Berechtigung `Mail-Advanced.ReadWrite.All` in der Entra-App für Proofpoint Essentials vor dem 31. Dezember 2026 und lassen Sie die Admin-Zustimmung erteilen. Prüfen Sie nach der Verteilung das nun korrekt angezeigte Ablaufdatum des Azure Client Secret sowie die Safe Senders List auf Einträge mit eigenen Domain-Adressen. Prüfen Sie vor einem Archive Import, ob einzelne EML-Dateien die Limite von 375 MB überschreiten.

## Quellen

1.  [Proofpoint Essentials: Release Notes](https://help.proofpoint.com/Essentials/Additional_Resources/Release_Notes): Einträge vom 14. Dezember 2026 (Verteilung bis 18. Dezember 2026, Limite im Archive Import, fünf Fixes) und vom 12. November 2026 (Berechtigung `Mail-Advanced.ReadWrite.All` ab 1. Januar 2027).

2.  [Microsoft 365 Developer Blog: Graph API updates to sensitive email properties](https://devblogs.microsoft.com/microsoft365dev/graph-api-updates-to-sensitive-email-properties/): Durchsetzung ab 31. Dezember 2026, Mail-Advanced-Berechtigungen mit Admin-Zustimmung, keine Verschiebung vermerkt.
