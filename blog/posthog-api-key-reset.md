---
title: "PostHog setzt Personal API Keys zurück: Benachrichtigung prüfen, Key ersetzen, Ausfälle erkennen"
navTitle: "PostHog Key-Reset"
description: "PostHog informiert Kunden über einen Sicherheitsvorfall und setzt Personal API Keys vorsorglich zurück. Eine öffentliche Mitteilung des Herstellers fehlt bisher. Der Artikel trennt die Angaben der Benachrichtigung von dem, was sich öffentlich nachvollziehen lässt, und beschreibt die Schritte: Benachrichtigung prüfen, Keys inventarisieren, mit minimalem Scope neu anlegen und stille Ausfälle in Automationen sichtbar machen."
date: "2026-12-09"
kategorie: "Cloudflare"
timeToRead: "7 Min. Lesezeit"
themen:
  - "cloudflare-workers"
produkte:
  - "cloudflare-workers"
protokolle:
  - "haertung"
  - "apis"
hauptthema: "cloudflare-workers"
slug: "posthog-api-key-reset"
translationId: article-23be33056892c527
url: https://rafaelpfister.ch/blog/posthog-api-key-reset
---

# PostHog setzt Personal API Keys zurück: Benachrichtigung prüfen, Key ersetzen, Ausfälle erkennen

PostHog verschickt seit Anfang Dezember 2026 Sicherheitshinweise an Kunden und setzt Personal API Keys vorsorglich zurück. Ich habe die Benachrichtigung ebenfalls erhalten: Bei mir liest ein Cloudflare Worker einmal täglich über die Query-API Web-Analytics-Daten aus, und genau dieser Key ist betroffen. Eine öffentliche Mitteilung von PostHog zum Vorfall habe ich bis zum 9. Dezember 2026 nicht gefunden. Die folgenden Angaben stammen deshalb aus der Kundenbenachrichtigung und sind als solche gekennzeichnet.

## Das Wichtigste in Kürze

| Merkmal | Angabe |
|---|---|
| Quelle | Kundenbenachrichtigung von PostHog per E-Mail, interne Kennung INC-1107; kein öffentliches Advisory (Stand 9. Dezember 2026) |
| Vorfall laut PostHog | Am 16. November 2026 konnte ein Angreifer über einen Fehler in einer Open-Source-Bibliothek kleine Teile des Arbeitsspeichers von PostHog-Servern auslesen |
| Möglicherweise betroffen | Personal API Keys und weitere Daten aus Anfragen, die zu diesem Zeitpunkt verarbeitet wurden; Login-Sessions, die inzwischen abgelaufen sind |
| Behoben laut PostHog | auf allen betroffenen Diensten bis 6. Dezember 2026, 21:29 UTC |
| Hinweise auf Abfluss | laut PostHog keine, weder für Keys noch für Events oder andere Produktdaten |
| Folge für Kunden | zurückgesetzte Personal API Keys sind ungültig; Automationen, die sie verwenden, schlagen fehl, bis ein neuer Key hinterlegt ist |
| Nicht betroffen | der Projekt-Key (`phc_…`) im Tracking-Snippet; er ist öffentlich und nur zum Senden von Events gedacht |

## Was PostHog mitteilt

Nach der Benachrichtigung verwendet PostHog eine Open-Source-Bibliothek, um Verbindungen zu Datenbanken von Kunden aufzubauen. Ein Fehler in dieser Bibliothek erlaubte es einer vom Angreifer kontrollierten Datenbank, kleine Teile des Arbeitsspeichers der PostHog-Server zu lesen. In diesem Speicher konnten Personal API Keys und weitere Daten aus gleichzeitig verarbeiteten Anfragen liegen. PostHog hat nach eigenen Angaben die Konten des Angreifers gesperrt und setzt alle Keys zurück, die im fraglichen Zeitraum verwendet wurden. Zu jedem zurückgesetzten Key soll eine eigene E-Mail folgen.

PostHog empfiehlt drei Schritte: zurückgesetzte Keys ersetzen, Passwörter und Keys angebundener Datenquellen vorsorglich ändern und die Organisation im Activity Log auf unbekannte Änderungen prüfen.

Die Bibliothek, eine CVE-Nummer und die Zahl der betroffenen Kunden sind in der Benachrichtigung nicht genannt. Auf der Seite der Security Advisories im PostHog-Handbuch ist der Vorfall bisher nicht aufgeführt.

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

## Benachrichtigung prüfen, bevor Sie handeln

Eine E-Mail mit dem Inhalt «Sicherheitsvorfall, bitte API Keys erneuern» ist auch eine verbreitete Phishing-Vorlage. Solange der Hersteller den Vorfall nicht öffentlich bestätigt, lässt sich die Echtheit nur an der E-Mail selbst und in der Anwendung prüfen.

- **Header prüfen:** Die Absenderdomain muss `posthog.com` sein, DKIM und DMARC müssen bestehen (`dkim=pass`, `dmarc=pass` im Header `Authentication-Results`).
- **Keine Links aus der E-Mail verwenden:** Öffnen Sie PostHog über Ihr Lesezeichen (`eu.posthog.com` oder `us.posthog.com`) und melden Sie sich dort an.
- **Zustand in der Anwendung ansehen:** Unter Settings, Personal API keys ist sichtbar, welche Keys existieren und wann sie zuletzt verwendet wurden. Ein zurückgesetzter Key ist dort nicht mehr gültig.

Geben Sie einen Key oder ein Passwort nie in ein Formular ein, das Sie über einen Link aus einer E-Mail erreicht haben. Ein neuer Key wird ausschliesslich in der PostHog-Anwendung erzeugt.

## Welche Keys betroffen sind

PostHog kennt zwei Arten von Keys, die oft verwechselt werden.

| Key | Präfix | Zweck | Vom Reset betroffen |
|---|---|---|---|
| Project API Key | `phc_` | Events senden; steht im Tracking-Snippet und ist im Browser sichtbar | nein |
| Personal API Key | `phx_` | Lese- und Schreibzugriff auf die API im Namen eines Benutzers, begrenzt durch Scopes | ja, wenn er im fraglichen Zeitraum verwendet wurde |

Welcher Schaden mit einem abgeflossenen Personal API Key möglich wäre, hängt von seinen Scopes ab. Ein Key mit dem einzigen Scope `query:read` erlaubt Abfragen auf die Daten der freigegebenen Projekte, jedoch keine Änderungen an Projekten, Benutzern oder Feature Flags. Ein Key mit vollem Zugriff erlaubt alles, was der Benutzer selbst darf.

## Massnahmen

### 1. Keys inventarisieren

Suchen Sie alle Stellen, an denen ein Personal API Key hinterlegt ist: Secrets von Cloudflare Workers, GitHub-Actions-Secrets, CI-Variablen, `.env`-Dateien, Skripte auf Servern, BI-Werkzeuge. Im Code lässt sich nach dem Namen der Variablen suchen; der Wert selbst sollte nur im Secret-Speicher liegen.

```powershell
npx wrangler secret list
```

```powershell
gh secret list --repo <owner>/<repo>
```

In meinem Fall war es genau eine Stelle: ein Secret an einem Worker.

### 2. Neuen Key mit minimalem Scope anlegen

Legen Sie in PostHog unter Settings, Personal API keys einen neuen Key an. Beschränken Sie ihn auf die Scopes, die die Automation tatsächlich braucht, und auf die Projekte, die sie liest. Für eine reine Auswertung über die Query-API genügt `query:read`. PostHog zeigt den Wert nur einmal an.

Löschen Sie anschliessend alle alten Keys, die Sie nicht mehr zuordnen können.

### 3. Secret ersetzen und testen

Bei einem Cloudflare Worker wird das Secret überschrieben, ohne dass ein neues Deployment des Codes nötig ist. Wrangler fragt den Wert interaktiv ab, er erscheint damit nicht in der Shell-History.

```powershell
npx wrangler secret put POSTHOG_PERSONAL_API_KEY
```

Ob der neue Key funktioniert, zeigt eine minimale Abfrage gegen die Query-API:

```powershell
$params = @{
  Method      = "Post"
  Uri         = "https://eu.posthog.com/api/projects/<Projekt-ID>/query/"
  Headers     = @{ Authorization = "Bearer $env:POSTHOG_PERSONAL_API_KEY" }
  ContentType = "application/json"
  Body        = '{"query":{"kind":"HogQLQuery","query":"select 1"}}'
}
Invoke-RestMethod @params
```

<details class="options-details">
<summary>Optionen erklärt</summary>

| Option | Wirkung |
|---|---|
| `Method` | HTTP-Methode; die Query-API erwartet `POST` |
| `Uri` | Endpunkt der Query-API; `eu.posthog.com` für die EU-Cloud, `us.posthog.com` für die US-Cloud, dazu die numerische Projekt-ID |
| `Headers` | Der Personal API Key als Bearer-Token; hier aus einer Umgebungsvariablen gelesen, damit er nicht im Skript steht |
| `ContentType` | Die API erwartet JSON |
| `Body` | Eine HogQL-Abfrage ohne Datenzugriff (`select 1`), die nur Authentisierung und Scope prüft |

</details>

Ein gültiger Key liefert ein Ergebnis mit dem Wert `1`. Ein zurückgesetzter Key liefert den Status 401, ein Key ohne passenden Scope 403.

### 4. Activity Log und Datenquellen prüfen

Prüfen Sie im Activity Log der Organisation die Zeit seit dem 16. November 2026 auf Änderungen, die Sie nicht zuordnen können: neue Mitglieder, neue Personal API Keys, geänderte Destinations oder Exporte. Wenn Sie im Data Warehouse externe Datenquellen angebunden haben, ändern Sie deren Passwörter und Keys. Diese Zugangsdaten liegen bei PostHog und gehören zu den Daten, die in Anfragen verarbeitet werden.

## Stille Ausfälle sichtbar machen

Durch den Reset ist mir eine Schwäche in der eigenen Automation aufgefallen. Der Worker verschickt nur dann eine E-Mail, wenn die Auswertung etwas Meldenswertes enthält. Ein Fehler bei der Abfrage wurde lediglich ins Log geschrieben. Mit einem ungültigen Key hätte der Worker also keine E-Mail mehr verschickt, und das wäre von einem Tag ohne Befund nicht zu unterscheiden gewesen.

Die Änderung ist klein: Schlägt der geplante Lauf fehl, verschickt der Worker eine kurze E-Mail mit der Fehlermeldung. Bei Status 401 oder 403 steht im Betreff, dass der Key ungültig ist.

```ts
ctx.waitUntil(
  runDigest(env).catch(async (err) => {
    console.error("digest failed:", err);
    await reportFailure(env, err).catch((e) =>
      console.error("failure mail failed:", e),
    );
  }),
);
```

Das gilt für jede Automation, die im Normalfall nichts meldet: Ein Ausfall der Authentisierung braucht eine eigene Benachrichtigung. Ein Anbieter kann einen Key jederzeit widerrufen, ob wegen eines Vorfalls, eines erkannten Leaks oder eines Ablaufdatums.

## Datenschutzrechtliche Einordnung (Schweiz)

PostHog ist in dieser Konstellation Auftragsbearbeiter. Nach Art. 24 Abs. 3 des Datenschutzgesetzes (DSG) meldet der Auftragsbearbeiter dem Verantwortlichen eine Verletzung der Datensicherheit so rasch als möglich. Mit der Benachrichtigung kommt PostHog dieser Pflicht nach.

Der Verantwortliche, also der Betreiber der Website oder Anwendung, muss selbst beurteilen, ob eine Meldung an den EDÖB nötig ist. Art. 24 Abs. 1 DSG verlangt sie, wenn die Verletzung voraussichtlich zu einem hohen Risiko für die Persönlichkeit oder die Grundrechte der betroffenen Personen führt. Massgebend sind die Daten, die mit dem Key erreichbar waren, und die Frage, ob es Anzeichen für einen Zugriff gibt. Bei pseudonymen Web-Analytics-Daten ohne Hinweis auf einen Abfluss ist ein hohes Risiko in der Regel nicht gegeben. Halten Sie die Beurteilung mit Datum und Begründung schriftlich fest. Für Verantwortliche, die zusätzlich der DSGVO unterstehen, gilt Art. 33 DSGVO mit der Frist von 72 Stunden und einer tieferen Meldeschwelle.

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

10.  [Cloudflare Docs: Secrets](https://developers.cloudflare.com/workers/configuration/secrets/): Secrets an Workers setzen und auflisten.

11.  [Fedlex: Datenschutzgesetz (DSG), Art. 24](https://www.fedlex.admin.ch/eli/cc/2022/491/de#art_24): Meldung von Verletzungen der Datensicherheit.
