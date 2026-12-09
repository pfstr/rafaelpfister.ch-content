---
title: "PostHog setzt Personal API Keys zurück: Mailheader geprüft, Benachrichtigung ist echt"
navTitle: "PostHog Key-Reset"
description: "PostHog informiert Kunden per E-Mail über einen Sicherheitsvorfall und setzt Personal API Keys vorsorglich zurück. Eine öffentliche Mitteilung des Herstellers fehlt bisher. Die Prüfung des Mailheaders zeigt: SPF, DKIM und DMARC bestehen für posthog.com, die Benachrichtigung ist echt. Der Artikel enthält den Wortlaut, die Header-Analyse, die öffentlich nachvollziehbaren Änderungen im PostHog-Repository und die nötigen Schritte."
date: "2026-12-09"
kategorie: "Sicherheitslücken"
timeToRead: "8 Min. Lesezeit"
themen:
  - "sicherheitsluecken"
produkte:
  - "sicherheitsluecken"
  - "mail-header-analyzer"
protokolle:
  - "mail-auth"
  - "haertung"
  - "apis"
hauptthema: "sicherheitsluecken"
slug: "posthog-api-key-reset"
translationId: article-23be33056892c527
url: https://rafaelpfister.ch/blog/posthog-api-key-reset
---

# PostHog setzt Personal API Keys zurück: Mailheader geprüft, Benachrichtigung ist echt

PostHog verschickt seit dem 8. Dezember 2026 Sicherheitshinweise an Kunden und setzt Personal API Keys vorsorglich zurück. Ich habe eine solche Benachrichtigung erhalten und ihren Header geprüft: Die E-Mail stammt nachweislich aus der Versandinfrastruktur von PostHog. Eine öffentliche Mitteilung des Herstellers zum Vorfall habe ich bis zum 9. Dezember 2026 nicht gefunden. Die Angaben zum Vorfall stammen deshalb aus der Kundenbenachrichtigung und sind als solche gekennzeichnet.

## Das Wichtigste in Kürze

| Merkmal | Angabe |
|---|---|
| Quelle | Kundenbenachrichtigung von PostHog per E-Mail vom 8. Dezember 2026, interne Kennung INC-1107; kein öffentliches Advisory (Stand 9. Dezember 2026) |
| Echtheit | SPF, DKIM und DMARC bestehen für `posthog.com`; Versand über Amazon SES, Antwortadresse beim Security-Team von PostHog |
| Vorfall laut PostHog | Am 16. November 2026 konnte ein Angreifer über einen Fehler in einer Open-Source-Bibliothek kleine Teile des Arbeitsspeichers von PostHog-Servern auslesen |
| Möglicherweise betroffen | Personal API Keys und weitere Daten aus Anfragen, die zu diesem Zeitpunkt verarbeitet wurden; Login-Sessions, die inzwischen abgelaufen sind |
| Behoben laut PostHog | auf allen betroffenen Diensten bis 6. Dezember 2026, 21:29 UTC |
| Hinweise auf Abfluss | laut PostHog keine, weder für Keys noch für Events, Session Recordings oder andere Produktdaten |
| Folge für Kunden | zurückgesetzte Personal API Keys sind ungültig; Integrationen, die sie verwenden, schlagen fehl, bis ein neuer Key hinterlegt ist |
| Nicht betroffen | der Project API Key (`phc_…`); er ist öffentlich und nur zum Senden von Events gedacht |

## Die Benachrichtigung im Wortlaut

![Sicherheitshinweis von PostHog per E-Mail mit dem Titel «We're resetting your API key»: Am 16. November habe ein Angreifer über einen Fehler in einer Drittbibliothek kleine Teile des Server-Arbeitsspeichers gelesen, der Personal API Key werde vorsorglich zurückgesetzt, der Fehler sei bis 6. Dezember 21:29 UTC behoben](../images/posthog-key-reset-mail.png)

## Was PostHog mitteilt

Nach der Benachrichtigung verwendet PostHog eine Open-Source-Bibliothek, um Verbindungen zu Datenbanken von Kunden aufzubauen. Ein Fehler in dieser Bibliothek erlaubte es einer vom Angreifer kontrollierten Datenbank, kleine Teile des Arbeitsspeichers der PostHog-Server zu lesen. In diesem Speicher konnten Personal API Keys und weitere Daten aus gleichzeitig verarbeiteten Anfragen liegen. PostHog hat nach eigenen Angaben die Konten des Angreifers gesperrt und setzt alle Keys zurück, die im fraglichen Zeitraum verwendet wurden. Zu jedem zurückgesetzten Key soll eine eigene E-Mail folgen.

PostHog empfiehlt drei Schritte: zurückgesetzte Keys ersetzen, Passwörter und Keys angebundener Datenquellen vorsorglich ändern und die Organisation im Activity Log auf unbekannte Änderungen prüfen.

Die Bibliothek, eine CVE-Nummer und die Zahl der betroffenen Kunden sind in der Benachrichtigung nicht genannt. Auf der Seite der Security Advisories im PostHog-Handbuch ist der Vorfall bisher nicht aufgeführt.

## Ist die E-Mail echt? Prüfung des Mailheaders

Eine E-Mail mit dem Inhalt «Sicherheitsvorfall, bitte API Keys erneuern» ist auch eine verbreitete Phishing-Vorlage. Solange der Hersteller den Vorfall nicht öffentlich bestätigt, lässt sich die Echtheit nur am Header und in der Anwendung selbst prüfen. Die relevanten Zeilen aus dem Header der Benachrichtigung, Empfänger und Absenderperson entfernt:

```text
Authentication-Results: mx.microsoft.com 1; spf=pass (sender IP is
 54.240.14.43) smtp.mailfrom=feedback.posthog.com; dkim=pass (signature was
 verified) header.d=posthog.com;dkim=pass (signature was verified)
 header.d=amazonses.com;dmarc=pass action=none
 header.from=posthog.com;compauth=pass reason=100
Received: from a14-43.smtp-out.amazonses.com (54.240.14.43) by
 ...mail.protection.outlook.com with Microsoft SMTP Server
 (version=TLS1_3, cipher=TLS_AES_256_GCM_SHA384);
 Tue, 8 Dec 2026 21:12:43 +0000
DKIM-Signature: v=1; a=rsa-sha256; q=dns/txt; c=relaxed/simple;
	s=ko7criftaufkxyak4pe4mulhgiqmgb6e; d=posthog.com; t=1796764362;
	h=From:Reply-To:To:Subject:MIME-Version:Content-Type:Message-ID:Date;
From: ... <...@posthog.com>
Reply-To: security@posthog.com
Return-Path: ...@feedback.posthog.com
```

| Prüfpunkt | Befund | Bewertung |
|---|---|---|
| DKIM | `dkim=pass` mit `header.d=posthog.com`; die Signatur deckt `From`, `Reply-To`, `Subject`, `Date` und `Message-ID` ab | Die Nachricht wurde mit einem Schlüssel signiert, dessen öffentlicher Teil im DNS von `posthog.com` veröffentlicht ist. Die Domain stimmt mit der Absenderdomain überein (Alignment). |
| DKIM-Selector | `ko7criftaufkxyak4pe4mulhgiqmgb6e._domainkey.posthog.com` ist ein CNAME auf `…dkim.amazonses.com` | Easy DKIM von Amazon SES: Nur wer die DNS-Zone `posthog.com` verwaltet, kann diesen Eintrag setzen. |
| SPF | `spf=pass` für `feedback.posthog.com`; der SPF-Record lautet `v=spf1 include:amazonses.com -all` | Der Envelope-Absender ist eine Subdomain von `posthog.com`, das genügt für das Alignment im Modus `aspf=r`. |
| DMARC | `dmarc=pass`; die Policy von `posthog.com` ist `p=quarantine; sp=reject` | Eine gefälschte Nachricht mit Absender `posthog.com` hätte die DMARC-Prüfung nicht bestanden und wäre in die Quarantäne verschoben worden. |
| Einliefernder Server | `54.240.14.43`, PTR `a14-43.smtp-out.amazonses.com`, der Name löst wieder auf dieselbe IP auf | Versand über Amazon SES, Region `us-east-1` (aus `Message-ID` und `Feedback-ID`). |
| Zeitstempel | DKIM `t=1796764362` entspricht 8. Dezember 2026, 21:12:42 UTC, identisch mit dem `Date`-Header; Zustellung eine Sekunde später | keine Auffälligkeit |
| Antwortadresse | `Reply-To: security@posthog.com` | Antworten gehen an PostHog und nicht an eine fremde Domain. |
| Links | alle Links zeigen auf `app.posthog.com` und `posthog.com` | kein Verweis auf eine fremde Domain |
| Exchange Online | `compauth=pass reason=100`, `SCL:1`, `SFV:NSPM` | von Microsoft als authentisiert und nicht als Spam eingestuft |

Das Ergebnis: Die E-Mail wurde über die Versandinfrastruktur von PostHog verschickt und mit dem DKIM-Schlüssel der Domain `posthog.com` signiert. Sie ist kein Phishing. Mit der Header-Prüfung ist die Herkunft der Nachricht belegt, der beschriebene Hergang jedoch nicht; dafür bleibt PostHog die einzige Quelle.

### Die Prüfung selbst nachvollziehen

Kopieren Sie den vollständigen Header der Benachrichtigung (in Outlook über Datei, Eigenschaften, Internetkopfzeilen) und werten Sie ihn aus, zum Beispiel mit dem [Mail-Header-Analyzer](/tools/header-analyzer) auf dieser Website, der den Header ausschliesslich im Browser verarbeitet. Die DNS-Einträge lassen sich unabhängig davon abfragen:

```powershell
Resolve-DnsName -Type TXT _dmarc.posthog.com
```

```powershell
Resolve-DnsName -Type TXT feedback.posthog.com
```

```powershell
$selector = "ko7criftaufkxyak4pe4mulhgiqmgb6e"
Resolve-DnsName -Type CNAME "$selector._domainkey.posthog.com"
```

Unabhängig vom Ergebnis gilt: Verwenden Sie keine Links aus der E-Mail. Öffnen Sie PostHog über Ihr Lesezeichen (`eu.posthog.com` oder `us.posthog.com`) und prüfen Sie den Zustand Ihrer Keys dort.

## Was sich öffentlich nachvollziehen lässt

Im öffentlichen Repository `PostHog/posthog` sind rund um den genannten Fix-Zeitpunkt mehrere Änderungen an den Data-Warehouse-Quellen sichtbar. Sie passen zeitlich und inhaltlich zur Benachrichtigung. PostHog stellt selbst keinen Zusammenhang her; die Zuordnung ist meine Einschätzung.

| Zeit (UTC) | Änderung |
|---|---|
| 3. Dezember 2026 | FreeTDS veröffentlicht zwei Advisories zu Speicherfehlern beim Verarbeiten von Serverantworten, behoben in Version 1.5.22 (GHSA-p7hq-f8v8-57jp, GHSA-ggxg-8qfh-jq86) |
| 6. Dezember 2026, 18:26 | PR #148798: Flag, mit dem sich alle Syncs eines Quellentyps pausieren lassen |
| 7. Dezember 2026, 10:08 | PR #148862: Die MSSQL-Quelle verwendet neu `python-tds` statt `pymssql` und FreeTDS |
| 7. Dezember 2026, 15:31 | PR #149029: strengere Behandlung von MSSQL-Verbindungen |
| 8. Dezember 2026, 22:56 | PR #149766: Das Secret einer Quelle muss neu eingegeben werden, wenn sich URL oder Port ändern |

FreeTDS ist die C-Bibliothek, über die `pymssql` mit Microsoft SQL Server spricht. Das Advisory GHSA-p7hq-f8v8-57jp beschreibt einen Lesezugriff ausserhalb des Puffers, den ein präparierter Server auslösen kann. Das entspricht dem Muster, das PostHog beschreibt. Ob es sich um genau diesen Fehler handelt, ist nicht bestätigt.

## Welche Keys betroffen sind

PostHog kennt zwei Arten von Keys, die oft verwechselt werden.

| Key | Präfix | Zweck | Vom Reset betroffen |
|---|---|---|---|
| Project API Key | `phc_` | Events senden; steht im Snippet der Website oder App und ist öffentlich sichtbar | nein |
| Personal API Key | `phx_` | Lese- und Schreibzugriff auf die API im Namen eines Benutzers, begrenzt durch Scopes | ja, wenn er im fraglichen Zeitraum verwendet wurde |

Welcher Schaden mit einem abgeflossenen Personal API Key möglich wäre, hängt von seinen Scopes ab. Ein Key mit einem einzelnen lesenden Scope erlaubt nur diese Abfragen. Ein Key mit vollem Zugriff erlaubt alles, was der Benutzer selbst darf, auch Änderungen an Projekten, Mitgliedern und Feature Flags.

## Massnahmen

1. **Keys in PostHog prüfen:** Unter Settings, Personal API keys ist sichtbar, welche Keys existieren und wann sie zuletzt verwendet wurden. Löschen Sie Keys, die Sie nicht mehr zuordnen können.
2. **Verwendungsorte inventarisieren:** Suchen Sie alle Stellen, an denen ein Personal API Key hinterlegt ist: CI-Secrets, Secret-Speicher von Cloud-Plattformen, `.env`-Dateien, Skripte auf Servern, BI-Werkzeuge und Integrationen von Drittanbietern.
3. **Neuen Key mit minimalem Scope anlegen:** Beschränken Sie den neuen Key auf die Scopes und Projekte, die die jeweilige Integration tatsächlich braucht. PostHog zeigt den Wert nur einmal an. Hinterlegen Sie ihn direkt im Secret-Speicher und nicht im Code.
4. **Integration testen:** Ein zurückgesetzter Key wird von der API mit dem Status 401 abgelehnt. Prüfen Sie nach dem Austausch, ob jede Integration wieder Daten erhält.
5. **Activity Log prüfen:** Sehen Sie die Zeit seit dem 16. November 2026 auf Änderungen durch, die Sie nicht zuordnen können: neue Mitglieder, neue Personal API Keys, geänderte Destinations oder Exporte.
6. **Zugangsdaten angebundener Datenquellen ändern:** Wenn Sie im Data Warehouse externe Datenquellen angebunden haben, ändern Sie deren Passwörter und Keys. Diese Zugangsdaten liegen bei PostHog und gehören zu den Daten, die in Anfragen verarbeitet werden.

## Stille Ausfälle erkennen

Ein zurückgesetzter Key fällt nicht in jedem Fall sofort auf. Integrationen, die nur bei einem bestimmten Ergebnis eine Meldung erzeugen, liefern mit einem ungültigen Key keine Meldung mehr, und das ist von einem Zeitraum ohne Befund nicht zu unterscheiden. Prüfen Sie deshalb bei jedem geplanten Job, der die PostHog-API verwendet, ob ein Authentisierungsfehler (Status 401 oder 403) eine eigene Benachrichtigung auslöst. Ein Anbieter kann einen Key jederzeit widerrufen, ob wegen eines Vorfalls, eines erkannten Leaks oder eines Ablaufdatums.

## Datenschutzrechtliche Einordnung (Schweiz)

PostHog ist in dieser Konstellation Auftragsbearbeiter. Nach Art. 24 Abs. 3 des Datenschutzgesetzes (DSG) meldet der Auftragsbearbeiter dem Verantwortlichen eine Verletzung der Datensicherheit so rasch als möglich. Mit der Benachrichtigung kommt PostHog dieser Pflicht nach.

Der Verantwortliche muss selbst beurteilen, ob eine Meldung an den EDÖB nötig ist. Art. 24 Abs. 1 DSG verlangt sie, wenn die Verletzung voraussichtlich zu einem hohen Risiko für die Persönlichkeit oder die Grundrechte der betroffenen Personen führt. Massgebend sind die Daten, die mit dem Key erreichbar waren, und die Frage, ob es Anzeichen für einen Zugriff gibt. Halten Sie die Beurteilung mit Datum und Begründung schriftlich fest. Für Verantwortliche, die zusätzlich der DSGVO unterstehen, gilt Art. 33 DSGVO mit der Frist von 72 Stunden und einer tieferen Meldeschwelle.

## Quellen

1.  [PostHog Handbook: Security advisories](https://posthog.com/handbook/company/security-advisories): Liste der veröffentlichten Advisories; der Vorfall ist dort am 9. Dezember 2026 nicht aufgeführt.

2.  [PostHog Docs: API overview](https://posthog.com/docs/api): Personal API Keys, Scopes und Authentisierung.

3.  [PostHog Docs: Revoke a leaked personal API key](https://posthog.com/docs/api/revoke-leaked-key): Verfahren, mit dem PostHog erkannte Keys widerruft und den Besitzer informiert.

4.  [FreeTDS: GHSA-p7hq-f8v8-57jp](https://github.com/FreeTDS/freetds/security/advisories/GHSA-p7hq-f8v8-57jp): Out-of-bounds Read und Write beim Verarbeiten von Compute Results, behoben in 1.5.22.

5.  [FreeTDS: GHSA-ggxg-8qfh-jq86](https://github.com/FreeTDS/freetds/security/advisories/GHSA-ggxg-8qfh-jq86): Stack Write bei NUMERIC-Werten mit Präzision 75 bis 77, behoben in 1.5.22.

6.  [PostHog PR #148798](https://github.com/PostHog/posthog/pull/148798): Flag zum Pausieren aller Syncs eines Quellentyps.

7.  [PostHog PR #148862](https://github.com/PostHog/posthog/pull/148862): Umstellung der MSSQL-Quelle von pymssql und FreeTDS auf python-tds.

8.  [PostHog PR #149029](https://github.com/PostHog/posthog/pull/149029): strengere Behandlung von MSSQL-Verbindungen.

9.  [PostHog PR #149766](https://github.com/PostHog/posthog/pull/149766): erneute Eingabe des Secrets bei geänderter URL oder geändertem Port einer Quelle.

10.  [Fedlex: Datenschutzgesetz (DSG), Art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): Meldung von Verletzungen der Datensicherheit.
