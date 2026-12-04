---
title: "OneDrive, SharePoint und Teams bei Wiedereintritt, Namenswechsel und UPN-Änderung: Leitfaden für Admins"
navTitle: "OneDrive und Identitäten"
description: "Warum OneDrive, SharePoint und Teams nach einem Wiedereintritt oder einer Namensänderung Zugriffsfehler, Duplikate und ungültige Links zeigen, wie Sie die Fälle beheben und wie ein Offboarding aussieht, das diese Probleme verhindert."
date: "2026-12-04"
kategorie: "Microsoft 365 / Exchange"
timeToRead: "12 Min. Lesezeit"
themen:
  - "microsoft-entra"
  - "microsoft-teams"
  - "microsoft-365-exchange"
produkte:
  - "entra"
  - "teams"
protokolle:
  - "troubleshooting"
  - "powershell"
hauptthema: "microsoft-entra"
startseiteAb: "2026-12-25"
slug: "onedrive-wiedereintritt-namenswechsel"
translationId: "article-66982eba9dc63ce2"
url: "https://rafaelpfister.ch/blog/onedrive-wiedereintritt-namenswechsel"
---

# OneDrive, SharePoint und Teams bei Wiedereintritt, Namenswechsel und UPN-Änderung: Leitfaden für Admins

Kurzfazit: OneDrive und SharePoint arbeiten intern mit der ID eines Kontos, nicht mit seinem Namen. Wird ein Konto gelöscht und mit demselben Benutzernamen neu angelegt, sieht Microsoft 365 eine neue Person. Ändert sich der Benutzername, ändert sich die OneDrive-URL. Beide Fälle führen zu Zugriffsfehlern, Duplikaten und ungültigen Links. Am wirksamsten ist ein Offboarding, das Konten sperrt statt löscht, und eine UPN-Änderung nur dort, wo sie nötig ist.

Die Fragen dazu kommen in der Praxis regelmässig: Eine Mitarbeiterin kehrt nach einem Jahr zurück und hat auf keine Teams-Datei mehr Zugriff. Nach einer Heirat öffnet die OneDrive-App in der linken Leiste von Teams noch das OneDrive unter dem alten Namen, während OneDrive im Browser und im Explorer bereits die neue Adresse verwendet. Dieser Leitfaden beschreibt die Ursachen, die Behebung und die Vorbeugung für die häufigsten Fälle.

## Welche Kennungen ein Konto hat

| Kennung | Wo sie liegt | Ändert sich bei |
|---|---|---|
| Object ID | Microsoft Entra | Neuanlage des Kontos |
| PUID (NameId) | UserInfo-Liste jeder SharePoint- und OneDrive-Site | Neuanlage des Kontos |
| `userPrincipalName` (UPN) | Entra, Anmeldename | Namensänderung, Domainwechsel |
| OneDrive-URL | wird aus dem UPN abgeleitet, z. B. `/personal/anna_meier_example_com` | jeder UPN-Änderung |
| `ImmutableId` / `sourceAnchor` | Entra, aus `mS-DS-ConsistencyGuid` oder `objectGUID` im AD | Neuanlage des AD-Kontos (Hybrid) |

Daraus ergeben sich zwei Fehlerklassen. Bei einer Neuanlage bleibt der Name gleich, die IDs ändern sich jedoch. SharePoint kennt in seinen UserInfo-Listen weiterhin die alte PUID und verweigert der neuen den Zugriff. Bei einer UPN-Änderung bleiben die IDs gleich, die URL des OneDrive ändert sich jedoch. Berechtigungen bleiben erhalten, gespeicherte Links und Verknüpfungen nicht.

## Szenario 1: Austritt und Wiedereintritt

Typischer Ablauf: Beim Austritt wird das Konto gelöscht. Monate später kehrt die Person zurück und erhält ein neues Konto mit demselben UPN.

Symptome:

- «Zugriff verweigert» auf SharePoint-Sites und in Teams-Kanälen, obwohl die Person in der richtigen Gruppe ist.
- Ein neues OneDrive mit Suffix in der URL, z. B. `/personal/anna_meier_example_com1`, solange das alte OneDrive noch in der Aufbewahrung liegt.
- Auf Sites erscheint ein zweites, altes Konto mit derselben E-Mail-Adresse.
- Freigaben, die vor dem Austritt an die Person erteilt wurden, gelten für das alte Objekt.

Microsoft bezeichnet diesen Zustand als **Site User ID Mismatch**: Die UserInfo-Liste der Site enthält die alte ID, das neue Konto hat eine andere.

### Vorbeugen

Löschen Sie Konten beim Austritt nicht sofort. Sperren Sie die Anmeldung, widerrufen Sie die Sitzungen und entziehen Sie die Lizenz. Kehrt die Person zurück, aktivieren und lizenzieren Sie dasselbe Konto wieder. Object ID, PUID, OneDrive und Berechtigungen bleiben dann unverändert.

Dabei sind die Regeln für nicht lizenzierte OneDrives zu beachten: Nach 60 Tagen ohne Lizenz setzt Microsoft das OneDrive auf schreibgeschützt, nach 93 Tagen wird es archiviert. Mit aktivierter Abrechnung bleibt es kostenpflichtig im Archiv, ohne Abrechnung beginnt die Löschung. Für absehbare Rückkehrer (Mutterschaft, Sabbatical, Saisonstellen) lohnt es sich trotzdem, das Konto zu behalten. Für alle anderen ist eine Übergabe der Daten an die vorgesetzte Person vor der Löschung der sauberere Weg.

### Gelöschtes Konto wiederherstellen statt neu anlegen

Gelöschte Benutzer bleiben 30 Tage im Zustand «soft-deleted» und lassen sich mit allen Eigenschaften wiederherstellen. Danach beginnt die endgültige Löschung; ein endgültig gelöschtes Konto kann niemand wiederherstellen, auch der Microsoft-Support nicht. Liegt der Austritt weniger als 30 Tage zurück, stellen Sie das Konto wieder her, statt ein neues anzulegen:

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All"
Get-MgDirectoryDeletedItemAsUser -All |
    Where-Object UserPrincipalName -like "*anna.meier*" |
    Select-Object Id, DisplayName, UserPrincipalName, DeletedDateTime
Restore-MgDirectoryDeletedItem -DirectoryObjectId "<Id>"
```

<details class="options-details">
<summary>Optionen erklärt</summary>

| Option | Wirkung |
|---|---|
| `-Scopes "User.ReadWrite.All"` | Berechtigung, um gelöschte Benutzer zu lesen und wiederherzustellen |
| `-All` | liest alle gelöschten Benutzer, nicht nur die erste Seite |
| `Where-Object UserPrincipalName -like` | filtert auf das betroffene Konto; gelöschte UPNs tragen oft die Object ID als Präfix |
| `-DirectoryObjectId` | Object ID des gelöschten Kontos aus der Abfrage davor |

</details>

Die Wiederherstellung stellt auch die Lizenzen wieder her, die zum Zeitpunkt der Löschung zugewiesen waren, selbst wenn keine freien Lizenzen vorhanden sind. Prüfen Sie danach die Lizenzzählung. Ist inzwischen schon ein neues Konto mit demselben UPN angelegt, löschen Sie dieses zuerst; sonst schlägt die Wiederherstellung wegen des doppelten UPN fehl.

### Altes OneDrive zurückholen

Wurde bereits ein neues Konto angelegt, liegt das alte OneDrive in der Aufbewahrung für gelöschte Benutzer, standardmässig 30 Tage. Mit der SharePoint Online Management Shell lässt es sich finden und wiederherstellen:

```powershell
Get-SPODeletedSite -IncludeOnlyPersonalSite |
    Where-Object Url -like "*anna_meier*"
$alt = "https://example-my.sharepoint.com/personal/anna_meier_example_com"
Restore-SPODeletedSite -Identity $alt
Set-SPOUser -Site $alt -LoginName "admin@example.com" -IsSiteCollectionAdmin $true
```

<details class="options-details">
<summary>Optionen erklärt</summary>

| Option | Wirkung |
|---|---|
| `-IncludeOnlyPersonalSite` | listet nur gelöschte OneDrives, keine Team-Sites |
| `Restore-SPODeletedSite -Identity` | stellt die Site unter der ursprünglichen URL wieder her |
| `Set-SPOUser -Site` | Site, auf der die Berechtigung gesetzt wird |
| `-LoginName` | Konto, das Zugriff erhält, hier ein Admin-Konto |
| `-IsSiteCollectionAdmin $true` | macht das Konto zum Websitesammlungsadministrator |

</details>

Kopieren Sie die benötigten Daten anschliessend ins neue OneDrive, z. B. mit dem SharePoint Migration Tool oder Migration Manager. Microsoft untersagt Admins ausdrücklich, ein früher von einem anderen Konto besessenes OneDrive einem neuen Konto zuzuordnen. Deshalb bleibt nur das Kopieren der Daten.

### Site User ID Mismatch beheben

Microsoft stellt dafür im Microsoft 365 Admin Center die Diagnose **Site User Mismatch** bereit. Sie wird mit einem SharePoint-Administratorkonto über «Run Tests» gestartet und braucht den UPN des Kontos und die URL der betroffenen Site. Findet sie eine abweichende ID in der UserInfo-Liste, bietet sie an, den alten Eintrag zu entfernen. Danach vergeben Sie die Berechtigungen für das neue Konto neu. Die Änderung kann bis zu 24 Stunden brauchen. Für OneDrive-Sites ist die Diagnose laut Microsoft der einzige empfohlene Weg; manuelles Ändern von Besitzer oder Profileigenschaften hilft nicht.

Für einzelne SharePoint-Sites lässt sich der alte Eintrag auch per PowerShell entfernen:

```powershell
$site = "https://example.sharepoint.com/sites/Projekte"
Remove-SPOUser -Site $site -LoginName "anna.meier@example.com"
```

<details class="options-details">
<summary>Optionen erklärt</summary>

| Option | Wirkung |
|---|---|
| `-Site` | URL der Site, deren UserInfo-Liste bereinigt wird |
| `-LoginName` | UPN des Kontos; entfernt den Eintrag mit der alten ID |

</details>

Beim nächsten Zugriff legt SharePoint den Eintrag mit der neuen ID an. Bei Teams betrifft das die SharePoint-Site hinter jedem Team, in dem die Person Mitglied war. Bei vielen Sites ist die Diagnose pro Site schneller als eine Suche nach allen Einträgen.

## Szenario 2: Namensänderung (UPN-Änderung)

Ändert sich der Nachname, wird oft auch der UPN angepasst, z. B. von `anna.meier@` auf `anna.keller@`. Object ID und PUID bleiben gleich, die Berechtigungen deshalb auch. Die OneDrive-URL ändert sich jedoch. Die Änderung braucht laut Microsoft mehrere Stunden, bis sie überall angekommen ist.

Folgen der neuen OneDrive-URL:

| Bereich | Auswirkung | Massnahme |
|---|---|---|
| Geteilte OneDrive-Dateien | Links auf die alte URL sind ungültig | Dateien erneut teilen |
| OneDrive-App in Teams (linke Leiste) | verweist weiter auf die alte OneDrive-URL und zeigt «404 Files not found» oder das OneDrive unter dem alten Namen | Workaround unten |
| Sync-Client | stellt automatisch auf die neue URL um; vorübergehend Fehler «You don't have permission to sync this library» | Sync-App neu starten |
| OneNote | Notizbücher im OneDrive sind nicht erreichbar | Notizbücher schliessen und neu öffnen |
| Favoriten, Verknüpfungen, «Zuletzt verwendet» in Office | zeigen auf die alte URL | Dateien neu über OneDrive öffnen |
| Office Backstage | zeigt noch den alten UPN | in Office ab- und wieder anmelden |
| Power Automate, Power Apps, Workflows | Verweise auf die OneDrive-URL sind ungültig | URL anpassen |
| Suche, Delve | verwenden für einige Zeit noch die alte URL | abwarten |

Microsoft beschreibt Links auf die alte URL als ungültig und sieht vor, dass die Person die betroffenen Dateien neu teilt. Für alte Chat-Nachrichten gibt es keine Möglichkeit, Links gesammelt umzuschreiben.

Die OneDrive-App in der linken Leiste von Teams (Tastenkürzel Ctrl+8) ist oft die einzige Stelle, die nach der Änderung noch auf die alte URL verweist. Microsoft dokumentiert dafür folgenden Workaround: Die betroffene Person öffnet einen 1:1-Chat, hängt über «Von diesem Gerät hochladen» eine Datei an, sendet sie und öffnet danach die OneDrive-App in Teams. Dabei wird der Speicherort des OneDrive neu ermittelt. Bleibt die App auf der alten URL, hilft das Leeren des Teams-Cache. Beenden Sie Teams vollständig und löschen Sie den Inhalt dieses Ordners:

```powershell
$cache = "$env:LOCALAPPDATA\Packages\MSTeams_8wekyb3d8bbwe\LocalCache\Microsoft\MSTeams"
Remove-Item -Path "$cache\*" -Recurse -Force
```

<details class="options-details">
<summary>Optionen erklärt</summary>

| Option | Wirkung |
|---|---|
| `-Path "$cache\*"` | löscht den Inhalt des Cache-Ordners des neuen Teams-Clients, nicht den Ordner selbst |
| `-Recurse` | schliesst Unterordner ein |
| `-Force` | löscht auch versteckte und schreibgeschützte Dateien |

</details>

Microsoft rät davon ab, den Cache bei Problemen mit Chats oder Kanälen (fehlende Nachrichten, falsche Zähler) zu leeren, weil dabei die Diagnose-Logs verloren gehen. Für den Fall einer veralteten OneDrive-URL ist er jedoch geeignet.

### UPN nur ändern, wenn es nötig ist

Bei einer Namensänderung genügt es oft, den Anzeigenamen und die primäre SMTP-Adresse zu ändern. Die alte Adresse bleibt als zusätzliche Proxy-Adresse erhalten, Mails an sie werden weiterhin zugestellt. Der UPN und damit die OneDrive-URL bleiben unverändert, und kein Link wird ungültig. Der Nachteil: Die Person meldet sich weiterhin mit dem alten Namen an. Ob das akzeptabel ist, klären Sie am besten vorab mit der Person.

Wird der UPN geändert, informieren Sie die Person vorher, legen Sie die Änderung auf einen Freitagabend oder eine andere ruhige Zeit und planen Sie das erneute Teilen der wichtigsten Dateien ein. In hybriden Umgebungen ändern Sie den UPN im AD, nicht in Entra; Entra Connect übernimmt ihn beim nächsten Sync.

## Szenario 3: Domainwechsel für viele Konten

Ein neuer Firmenname oder eine Fusion ändert den UPN-Suffix vieler Konten auf einmal, z. B. von `@alt.example` auf `@neu.example`. Technisch ist das dieselbe UPN-Änderung wie in Szenario 2, nur für alle Konten gleichzeitig. Microsoft empfiehlt, die Änderungen in Gruppen auszuführen und vor einem Wochenende oder ausserhalb der Arbeitszeit zu starten.

Zusätzlich zu den Punkten aus Szenario 2 gilt:

- Erfassen Sie vorher alle Power-Automate-Flows, Power Apps und Skripte, die OneDrive-URLs enthalten.
- Teilen Sie den Benutzerinnen und Benutzern mit, dass Favoriten und Verknüpfungen auf OneDrive-Dateien ungültig werden.
- Behalten Sie die alte Domain als akzeptierte Domain und als Proxy-Adresse, damit Mails an alte Adressen zugestellt werden.

## Szenario 4: Hybrid: Konto im AD neu angelegt oder aus dem Sync-Bereich verschoben

In Umgebungen mit Entra Connect entsteht das Problem aus Szenario 1 auch ohne Löschung im Admin Center:

- **Konto im AD gelöscht und neu angelegt:** Das neue AD-Konto hat eine neue `objectGUID` und damit einen neuen `sourceAnchor`. Entra Connect legt ein neues Entra-Objekt an, das alte wird gelöscht.
- **Konto in eine nicht synchronisierte OU verschoben:** Entra Connect löscht das Entra-Objekt. Wird das Konto innerhalb von 30 Tagen zurückverschoben, stellt der Sync das alte Objekt wieder her, weil der `sourceAnchor` gleich bleibt. Nach 30 Tagen entsteht ein neues Objekt.

Deaktivieren Sie Konten im AD deshalb beim Austritt, statt sie zu löschen oder aus dem Sync-Bereich zu verschieben.

Ist ein AD-Konto bereits neu angelegt und das alte Entra-Objekt noch im Zustand «soft-deleted», lässt sich das neue AD-Konto per Hard Match mit dem alten Objekt verbinden. Dazu setzen Sie `mS-DS-ConsistencyGuid` des neuen AD-Kontos auf den Wert der alten `ImmutableId`. Vorher stellen Sie das alte Entra-Objekt wieder her und entfernen ein bereits synchronisiertes neues Entra-Objekt.

```powershell
$alt = Get-MgDirectoryDeletedItemAsUser -All -Property "Id,UserPrincipalName,OnPremisesImmutableId" |
    Where-Object UserPrincipalName -like "*anna.meier*"
$guid = [Convert]::FromBase64String($alt.OnPremisesImmutableId)
Set-ADUser -Identity "anna.meier" -Replace @{ "mS-DS-ConsistencyGuid" = $guid }
```

<details class="options-details">
<summary>Optionen erklärt</summary>

| Option | Wirkung |
|---|---|
| `-Property "…OnPremisesImmutableId"` | liest die ImmutableId des gelöschten Objekts mit; sie wird sonst nicht zurückgegeben |
| `[Convert]::FromBase64String()` | die ImmutableId ist Base64, das AD-Attribut erwartet die Bytes |
| `Set-ADUser -Identity` | `sAMAccountName` des neuen AD-Kontos |
| `-Replace @{ … }` | überschreibt `mS-DS-ConsistencyGuid` mit dem alten Wert |

</details>

Beim nächsten Sync findet Entra Connect die passende `ImmutableId` und übernimmt das alte Objekt. Die Werte aus dem AD überschreiben dabei die Werte in der Cloud. Der Weg setzt voraus, dass Entra Connect `mS-DS-ConsistencyGuid` als `sourceAnchor` verwendet, was seit Jahren der Standard ist. Seit Juli 2026 blockiert Entra einen Hard Match in bestimmten Fällen, unter anderem bei Konten mit zugewiesener oder berechtigter privilegierter Rolle und bei Konten, an denen `onPremisesObjectIdentifier` bereits gesetzt ist. Meldet der Sync danach einen Fehler, prüfen Sie diese Bedingungen anhand der Microsoft-Dokumentation zu Entra Connect.

## Szenario 5: UPN einer ehemaligen Person an eine andere Person vergeben

Erhält eine neue Mitarbeiterin mit demselben Namen den UPN einer früheren Mitarbeiterin, gelten die Probleme aus Szenario 1, zusätzlich mit einer Datenschutzfrage: Freigaben, Gruppenmitgliedschaften und Verweise in Sites waren für eine andere Person gedacht.

- Vergeben Sie den UPN einer ausgetretenen Person nicht an jemand anderen, solange das alte OneDrive in der Aufbewahrung oder im Archiv liegt.
- Verwenden Sie bei Namensgleichheit eine Unterscheidung im UPN, z. B. `anna.meier2@` oder einen zweiten Vornamen.
- Ist der UPN bereits vergeben, bereinigen Sie die alten Einträge mit der Diagnose Site User Mismatch auf allen Sites, auf denen die frühere Person Zugriff hatte.

## Sync-Client auf dem Gerät bereinigen

Nach einer Neuanlage des Kontos ist der OneDrive-Client auf dem Gerät noch mit dem alten Konto verknüpft. Typische Folgen sind Duplikate mit dem Gerätenamen als Suffix, Sync-Fehler und ein lokaler Ordner, der zum alten OneDrive gehört.

1. In OneDrive unter Einstellungen > Konto die Option «Verknüpfung dieses PCs aufheben» wählen.
2. Den lokalen Ordner `OneDrive - <Firma>` umbenennen, z. B. in `OneDrive - <Firma>_alt`.
3. In der Anmeldeinformationsverwaltung von Windows die Einträge `OneDrive Cached Credential` löschen.
4. Mit dem neuen Konto anmelden und die Synchronisierung abwarten.
5. Nur Dateien, die im neuen OneDrive fehlen, aus dem `_alt`-Ordner zurückkopieren und den Ordner danach löschen.

Bleibt der Client in einem fehlerhaften Zustand, setzt dieser Befehl ihn zurück, ohne Dateien zu löschen:

```powershell
& "$env:LOCALAPPDATA\Microsoft\OneDrive\OneDrive.exe" /reset
```

Bei einer UPN-Änderung ist dieser Schritt in der Regel nicht nötig; der Client stellt selbst auf die neue URL um. Ein Neustart der Sync-App genügt meist.

## Aufbewahrung für gelöschte OneDrives verlängern

Die Standard-Aufbewahrung von 30 Tagen ist für Wiedereintritte meist zu kurz. Sie lässt sich auf bis zu 3650 Tage verlängern, im SharePoint Admin Center unter Einstellungen > OneDrive-Aufbewahrung oder per PowerShell:

```powershell
Set-SPOTenant -OrphanedPersonalSitesRetentionPeriod 365
```

<details class="options-details">
<summary>Optionen erklärt</summary>

| Option | Wirkung |
|---|---|
| `-OrphanedPersonalSitesRetentionPeriod` | Tage, die ein OneDrive nach dem Löschen des Kontos erhalten bleibt; 30 bis 3650 |

</details>

Die Einstellung gilt auch für Konten, die bereits gelöscht und noch in der Aufbewahrung sind. Aufbewahrungsrichtlinien und Legal Holds aus Microsoft Purview haben Vorrang vor dieser Einstellung.

## Checkliste für Offboarding und Wiedereintritt

| Schritt | Offboarding | Wiedereintritt |
|---|---|---|
| Konto | Anmeldung sperren, Sitzungen widerrufen, nicht löschen | dasselbe Konto aktivieren |
| Hybrid | AD-Konto deaktivieren, in der synchronisierten OU lassen | AD-Konto aktivieren |
| Lizenz | entziehen oder für absehbare Rückkehr behalten | zuweisen |
| OneDrive | Zugriff für vorgesetzte Person einrichten, wichtige Daten übergeben | prüfen, ob die URL ohne Suffix erreichbar ist |
| Postfach | in freigegebenes Postfach umwandeln oder weiterleiten | zurückwandeln |
| Gelöschtes Konto | | innerhalb von 30 Tagen wiederherstellen, nicht neu anlegen |
| Neues Konto unvermeidbar | | altes OneDrive wiederherstellen und kopieren, Diagnose Site User Mismatch, Sync-Client bereinigen |
| Namensänderung | | Anzeigename und SMTP ändern; UPN nur wenn nötig, dann Links neu teilen |

## Quellen

1.  [Microsoft Learn: How UPN changes affect the OneDrive URL and OneDrive features](https://learn.microsoft.com/en-us/sharepoint/upn-changes): Auswirkungen einer UPN-Änderung auf OneDrive-URL, Sync-Client, OneNote, Teams und Freigaben, mit Workaround für die OneDrive-App in Teams.

2.  [Microsoft Learn: Fix site user ID mismatch in SharePoint or OneDrive](https://learn.microsoft.com/en-us/troubleshoot/sharepoint/sharing-and-permissions/fix-site-user-id-mismatch): Ursache und Symptome des ID-Mismatch nach Neuanlage eines Kontos, Ausführung der Diagnose Site User Mismatch.

3.  [Microsoft Learn: Restore or remove a recently deleted user](https://learn.microsoft.com/en-us/entra/fundamentals/users-restore): Soft-Delete-Zeitraum von 30 Tagen und Wiederherstellung gelöschter Benutzer in Microsoft Entra.

4.  [Microsoft Learn: Restore a deleted OneDrive](https://learn.microsoft.com/en-us/sharepoint/restore-deleted-onedrive): Wiederherstellung gelöschter OneDrives mit `Get-SPODeletedSite` und `Restore-SPODeletedSite`.

5.  [Microsoft Learn: Set the OneDrive retention for deleted users](https://learn.microsoft.com/en-us/sharepoint/set-retention): Aufbewahrung gelöschter OneDrives, Standard 30 Tage, einstellbar bis 3650 Tage.

6.  [Microsoft Learn: Manage unlicensed OneDrive user accounts](https://learn.microsoft.com/en-us/sharepoint/unlicensed-onedrive-accounts): Schreibschutz nach 60 und Archivierung nach 93 Tagen ohne Lizenz, Verhalten mit und ohne Abrechnung.

7.  [Microsoft Learn: Microsoft Entra Connect: When you have an existing tenant](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/how-to-connect-install-existing-tenant): Soft Match und Hard Match über `sourceAnchor` und `mS-DS-ConsistencyGuid`, Einschränkungen seit Juli 2026.

8.  [Microsoft Learn: Clear the Teams client cache](https://learn.microsoft.com/en-us/microsoftteams/troubleshoot/teams-administration/clear-teams-cache): Cache-Pfad des neuen Teams-Clients und Hinweise, wann das Leeren nicht sinnvoll ist.
