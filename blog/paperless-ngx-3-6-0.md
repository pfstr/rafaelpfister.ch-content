---
title: "Paperless-ngx 3.5.1 und 3.6.0: OCR Templates, Secure-Cookies und Suchindex-Update"
navTitle: "Paperless-ngx 3.6.0"
description: "Paperless-ngx 3.6.0 führt OCR Templates und die Option PAPERLESS_COOKIE_SECURE ein, baut den Suchindex mit tantivy 0.27 neu auf und behebt Fehler bei Sperren, Uploads und API-Aufrufen. Aktualisieren Sie auf 3.6.0, prüfen Sie die Cookie-Option bei ausschliesslichem HTTPS-Zugriff und planen Sie den erforderlichen Reindex ein."
date: "2026-12-11"
kategorie: "Paperless-ngx"
timeToRead: "6 Min. Lesezeit"
themen:
  - "paperless-ngx"
produkte:
  - "paperless-ngx"
protokolle:
  - "releases"
slug: "paperless-ngx-3-6-0"
translationId: article-5e7eaf764beff600
url: https://rafaelpfister.ch/blog/paperless-ngx-3-6-0
---

# Paperless-ngx 3.5.1 und 3.6.0: OCR Templates, Secure-Cookies und Suchindex-Update

Paperless-ngx 3.5.1 erschien am 18. November 2026, Version 3.6.0 am 11. Dezember 2026. Das Patch-Release behebt Fehler im AI-Chat, in Tasks ohne Audit-Log und bei der Bulk-Bearbeitung. 3.6.0 ergänzt OCR Templates, kann Session-, CSRF- und Sprach-Cookies als Secure markieren und enthält einen erzwungenen Reindex nach dem Update von tantivy. Ausserdem behebt die Version unter anderem Deadlocks bei gleichzeitiger Dokumentbearbeitung und Verarbeitung. Die Updates richten sich an Betreiber von Paperless-ngx 3.x. Der vorherige Stand ist im Artikel [Paperless-ngx 3.4.1, 3.4.2 und 3.5.0: strengere ALLOWED_HOSTS, korrigierte OIDC-2FA, asynchrone Bulk-Operationen](/blog/paperless-ngx-3-5-0) beschrieben.

## Die Versionen im Überblick

| Version | Datum | Art | Kernpunkte |
|---|---|---|---|
| 3.5.1 | 18.11.2026 | Bugfix-Release | Anpassung des Chat-Streamings, Fix für Tasks ohne Audit-Log, Auswahl bei eingereihter Bulk-Bearbeitung bleibt erhalten |
| 3.6.0 | 11.12.2026 | Feature-Release | OCR Templates, `PAPERLESS_COOKIE_SECURE`, tantivy 0.27 mit Reindex, Fixes für Sperren, Uploads, Redis-Cache und API |

## 3.5.1: Chat und Bulk-Bearbeitung

Version 3.5.1 passt das Timing des Chat-Streamings an und behebt das Streaming von AI-Chat-Antworten unter ASGI. Ein weiterer Fix verhindert, dass Tasks bei deaktiviertem Audit-Log `set_actor` verwenden. Nach dem Einreihen einer Bulk-Operation bleibt die Auswahl in der Bulk-Bearbeitung erhalten. Die Release Notes nennen keine Sicherheitsmeldung und keine Known Issues.

## 3.6.0: OCR Templates für gleichartige Dokumente

OCR Templates lesen Text aus festgelegten Bereichen eines Dokuments und schreiben das Ergebnis in ein Custom Field, den Titel, die Archivseriennummer oder das Erstellungsdatum. Jedes Template besitzt einen Abgleichmechanismus, der anhand des Dokumentinhalts entscheidet, ob es automatisch angewendet wird. Für einen ausschliesslich manuellen Einsatz ist als Abgleich `None` vorgesehen.

Die Bereiche beziehen sich auf die Seite des Beispieldokuments. Templates passen deshalb vor allem zu Dokumenten mit identischem Layout. Treffen mehrere Templates zu, füllt das alphabetisch erste einen Wert; spätere Templates überschreiben diesen nicht. Manuell oder per Bulk gestartete Bereichs-OCR überschreibt die Felder, die sie füllt. Liefert ein Bereich keinen Wert, bleibt das Feld unverändert. Zum Verwalten sind die Berechtigungen für OCR Templates erforderlich; zum Ausführen benötigt ein Benutzer die Berechtigung, die jeweiligen Dokumente zu ändern und das Template zu sehen.

## 3.6.0: Secure-Cookies und Proxy-Konfiguration

Mit `PAPERLESS_COOKIE_SECURE=<bool>` lassen sich Session-, CSRF- und Sprach-Cookies gemeinsam mit dem Secure-Attribut versehen. Browser senden diese Cookies dann nur über HTTPS. Paperless-ngx empfiehlt die Einstellung, wenn der Zugriff ausschliesslich über HTTPS erfolgt, etwa hinter einem Reverse Proxy mit TLS-Terminierung. Aktivieren Sie die Option nicht, solange Paperless-ngx auch per HTTP erreichbar sein muss, da Browser die so markierten Cookies dort nicht senden.

Die Konfigurationsdokumentation präzisiert zudem `PAPERLESS_ALLAUTH_TRUSTED_PROXY_COUNT`: Der Wert steht für die Anzahl vertrauenswürdiger Proxy-Hops in jedem `X-Forwarded-For`-Header, nicht für die Anzahl der IP-Adressen. Ein `X-Forwarded-For`-Header darf nur berücksichtigt werden, wenn nicht vertrauenswürdige Clients Paperless-ngx nicht direkt erreichen können. Der Wert beeinflusst auch, welche Adresse Django REST Framework für die API-Token-Drosselung verwendet.

Bei gesetzter `PAPERLESS_URL` akzeptiert Paperless-ngx jetzt zusätzlich zu deren Hostnamen die Loopback-Hosts `localhost`, `127.0.0.1` und `[::1]`. Weitere Hosts lassen sich weiterhin mit `PAPERLESS_ALLOWED_HOSTS` ergänzen. Der Wert `*` erlaubt jeden Host.

## 3.6.0: Suchindex, Sperren und weitere Fixes

Paperless-ngx aktualisiert tantivy auf 0.27 und baut den Suchindex neu auf. Der neue Stemmer erzeugt für einzelne Wörter andere Wortstämme. Deshalb erhöht das Projekt die Schema-Version, damit beim nächsten Start ein Reindex erforderlich wird. Prüfen Sie nach dem Update den Indexstatus und führen Sie bei Bedarf den dokumentierten Reindex aus.

Ein Fix verhindert Deadlocks zwischen Datenbank-Sperren und der globalen Dateisystem-Sperre. Sie konnten bei ausreichend vielen gleichzeitigen Dokumentänderungen oder Einzügen auf Datenbanken mit Row Locks auftreten. In diesem Zustand warteten nachfolgende Speichervorgänge hinter der Dateisystem-Sperre bis zum Neustart. Die Änderung verschiebt Dateibewegungen hinter das Ende der Datenbanktransaktion.

Weitere für den Betrieb relevante Fixes sind:

- Uploads werden in das Scratch-Verzeichnis gestreamt, statt sie vollständig in den Speicher zu lesen.
- Cache-Einträge werden signiert, damit in Redis platzierte Werte nicht deserialisiert werden.
- Nicht passende API-URLs und nicht numerische Dokument-IDs liefern JSON-404-Antworten; eine TOTP-Aktivierung ohne Secret oder Code liefert HTTP 400.
- Die Autocomplete-Grenze wird begrenzt, damit ein sehr hoher Wert den Prozess nicht abbricht.
- Die Passwortliste wird nur noch an Zeilenumbrüchen getrennt. Das behebt Probleme beim Entfernen von PDF-Passwörtern mit Komma.
- Der Fix für die Token-Drosselung hinter vertrauenswürdigen Proxies ergänzt die oben beschriebene Proxy-Konfiguration.

Die Release Notes nennen ausserdem aktualisierte Abhängigkeiten mit offenen Security Advisories. Sie ordnen diesen Updates keine CVE-Nummern, CVSS-Werte oder betroffenen Versionen zu. Eine Sicherheitsbewertung dieser einzelnen Abhängigkeitsupdates ist deshalb mit Stand 11. Dezember 2026 offen.

## Bekannte Probleme

- **Lokale 2FA bei OIDC trotz AMR `mfa` (3.4.0 bis 3.4.2):** Der im vorherigen Artikel dokumentierte Fehler ist seit 3.5.0 behoben.
- **Known Issues:** Die Release Notes zu 3.5.1 und 3.6.0 nennen keine Known Issues (Stand 11. Dezember 2026).
- **GHSA-c8f3-pqr2-rr24:** Das Advisory betrifft die Versionen 3.0 bis 3.3.2 und ist ab 3.3.2 behoben. Es hat keinen CVE-Eintrag und einen CVSS-Wert von 4.3 (Moderate). Version 3.6.0 ist nicht betroffen.

## Empfohlenes Vorgehen

Aktualisieren Sie auf 3.6.0. Erstellen Sie davor mit dem Document Exporter ein Backup; API-Tokens sind darin nicht enthalten und müssen nach einem Import neu erstellt werden. Bei einer Docker-Installation stoppen Sie den Stack, laden das Image mit `docker compose pull` und starten ihn wieder. `docker compose up` führt neue Datenbankmigrationen aus. Bei einer Bare-Metal-Installation verlangt die Dokumentation vor dem Entpacken einer neuen Version das Entfernen des bisherigen Source Trees mit Ausnahme der persistenten Verzeichnisse und der Konfiguration; anschliessend aktualisieren Sie die Python-Abhängigkeiten. Führen Sie den Reindex bei Bedarf mit `python3 manage.py document_index reindex --if-needed` im Verzeichnis `src` aus. Prüfen Sie vor dem Neustart, ob `PAPERLESS_COOKIE_SECURE` zum HTTPS-Zugriff passt und ob die Anzahl vertrauenswürdiger Proxy-Hops korrekt gesetzt ist.

## Quellen

1.  [GitHub: Paperless-ngx Release v3.5.1](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.5.1): Release Notes zu Chat-Streaming, Audit-Log und Bulk-Bearbeitung.

2.  [GitHub: Paperless-ngx Release v3.6.0](https://github.com/paperless-ngx/paperless-ngx/releases/tag/v3.6.0): Features, Fehlerbehebungen und Abhängigkeitsupdates.

3.  [GitHub API: Release v3.5.1](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases/tags/v3.5.1): Veröffentlichungsdatum und vollständiger Release-Text.

4.  [GitHub API: Release v3.6.0](https://api.github.com/repos/paperless-ngx/paperless-ngx/releases/tags/v3.6.0): Veröffentlichungsdatum und Release-Text.

5.  [Paperless-ngx: Konfigurationsdokumentation 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/configuration.md): `PAPERLESS_COOKIE_SECURE`, erlaubte Hosts und Proxy-Hops.

6.  [Paperless-ngx: Nutzungsdokumentation 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/usage.md): Funktionsweise, Abgleich und Berechtigungen von OCR Templates.

7.  [GitHub: Pull Request #14989](https://github.com/paperless-ngx/paperless-ngx/pull/14989): tantivy 0.27, geänderte Wortstämme und erzwungener Reindex.

8.  [GitHub: Pull Request #14765](https://github.com/paperless-ngx/paperless-ngx/pull/14765): Ursache und Fix für Deadlocks bei gleichzeitiger Bearbeitung und Verarbeitung.

9.  [Paperless-ngx: Administrationsdokumentation 3.6.0](https://raw.githubusercontent.com/paperless-ngx/paperless-ngx/v3.6.0/docs/administration.md): Backup, Docker-Update, Bare-Metal-Update und Reindex.

10.  [GitHub Security Advisory GHSA-c8f3-pqr2-rr24](https://github.com/paperless-ngx/paperless-ngx/security/advisories/GHSA-c8f3-pqr2-rr24): Betroffene und behobene Versionen sowie CVSS-Wert.
