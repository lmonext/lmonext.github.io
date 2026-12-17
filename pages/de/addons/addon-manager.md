# Addon-Manager

**Menüpunkt:** **Addons** 🧩 im Adminbereich · gehört zum Core, du musst ihn nicht installieren

## Was macht er?

Der Addon-Manager verwaltet alle Addons: Er zeigt die installierten Addons, aktiviert und deaktiviert sie, installiert neue (aus dem Katalog, von GitHub oder per ZIP) und prüft auf Updates. Eine Übersicht der offiziellen Addons findest du unter [Addons](#addons).

Jedes Addon liegt im Ordner `addon/` und enthält eine Datei `addon.json` mit Name, Version, Beschreibung und benötigter Core-Version. Der Manager erkennt Addons daran automatisch. Beim Aktivieren registriert er die Funktionen des Addons (Menüpunkte, Seiten, Hooks), beim Deaktivieren entfernt er sie wieder, **ohne Dateien zu löschen**.

## Die Übersicht

Oben stehen die Zähler **Addons gesamt**, **Aktiviert** und **Deaktiviert**. Die Reiter filtern nach Typ:

| Reiter | Inhalt |
|---|---|
| **Alle** | alle installierten Addons |
| **Admin** | Addons mit Funktionen im Adminbereich |
| **Frontend** | Addons mit Funktionen für Besucher |
| **Admin + Frontend** | Addons mit beidem, zum Beispiel das [Tippspiel](#addon-tipp) |
| **Standalone** | Addons mit eigenständig aufrufbaren Dateien, zum Beispiel für die Einbindung auf anderen Seiten |
| **Einstellungen** | Installation per ZIP oder URL, GitHub-Token und Diagnose |
| **Entdecken** | Katalog der offiziellen Addons |

Zu jedem Addon stehen **Typ**, **Version**, **Beschreibung** und **Status** in der Tabelle. Über das Detail siehst du die **minimale Core-Version**, die **Datenbanktabellen** des Addons und die **Abhängigkeiten**.

## Addons aktivieren und deaktivieren

Mit **Aktivieren** und **Deaktivieren** schaltest du ein Addon ein oder aus. Das Deaktivieren fragt vorher nach, weil dann die Funktionen im Admin- und Besucherbereich entfallen.

Es kann sein, dass etwas nicht geht:

- **Core-Version zu niedrig:** Das Addon braucht eine neuere LMOnext-Version.
- **Abhängigkeiten fehlen:** Das Addon setzt ein anderes Addon voraus, das nicht aktiv ist.
- **Ein aktives Addon hängt davon ab:** Ein Addon lässt sich nicht deaktivieren, solange ein aktiviertes Addon es benötigt.

## Neue Addons installieren

### Aus dem Katalog (Entdecken)

Im Reiter **Entdecken** stehen alle offiziellen Addons. **Installieren** lädt das **neueste veröffentlichte Release** direkt vom GitHub-Repository des Addons. Schon installierte Addons sind markiert.

### Von einer GitHub-URL

Unter **Einstellungen → Addon von GitHub-URL installieren** gibst du die Adresse eines **öffentlichen** GitHub-Repositorys ein, zum Beispiel `https://github.com/owner/repo`. Das Repository muss mindestens ein **veröffentlichtes Release** mit einer gültigen `addon.json` haben. Ein reiner Branch oder Commit genügt nicht.

### Per ZIP-Datei

Unter **Einstellungen → Addon per ZIP installieren** lädst du eine ZIP-Datei hoch (höchstens 7 MB). Die `addon.json` darf direkt im Hauptordner oder in einem Unterordner liegen, wie es bei GitHub-Archiven üblich ist. Existiert das Addon schon, legt der Manager vorher eine Sicherung an.

### Sicherheitsprüfung

Jede Installation und jedes Update läuft durch dieselben Prüfungen. Eine Installation wird abgelehnt, wenn

- die ZIP-Datei unzulässige Dateipfade enthält,
- sie Dateitypen enthält, die nicht erlaubt sind (erlaubt sind `php`, `json`, `md`, `txt`, `png`, `jpg`, `jpeg`, `gif`, `svg`, `ico`, `webp`, `css`, `js`),
- eine PHP-Datei keinen gültigen PHP-Code enthält oder
- eine Datei verdächtige Aufrufe enthält, zum Beispiel Shell-Ausführung oder dynamische Codeausführung.

Installiere trotzdem nur Addons aus Quellen, denen du vertraust.

## Updates

**Updates prüfen** fragt für jedes Addon mit GitHub-Adresse das neueste Release ab. Gibt es eine neuere Version, steht sie in der Versionsspalte, und **Update installieren** spielt sie ein. Die bisherigen Dateien werden vorher automatisch als ZIP gesichert. Eine Tabelle **Update-Check-Ergebnisse** zeigt für jedes Addon die aktuelle und die neueste Version sowie den Grund, wenn eine Prüfung nicht möglich war (zum Beispiel „kein GitHub-Repo“, „kein Release“ oder „Rate-Limit“).

Ein Update gelingt nur, wenn

- in der `homepage` des Addons ein GitHub-Repository eingetragen ist,
- dort ein Release liegt,
- der Server GitHub erreicht und die PHP-Erweiterung **ZipArchive** hat und
- der Addon-Name im Release mit dem lokalen Addon übereinstimmt.

Die Prüfergebnisse werden **60 Minuten** zwischengespeichert. Zusätzlich zeigt der Manager einen Hinweis, wenn Updates verfügbar sind.

### GitHub-Token (optional)

GitHub erlaubt ohne Anmeldung nur **60 Anfragen pro Stunde**. Erreichst du das Limit, meldet der Manager „Rate-Limit“. Ein **Personal Access Token** erhöht es auf **5.000 Anfragen pro Stunde**:

1. Öffne bei GitHub **Settings → Developer settings → Personal access tokens**.
2. Wähle **Generate new token (classic)**.
3. Hake den Scope `public_repo` an. Das genügt für öffentliche Repositories.
4. Kopiere den Token und füge ihn unter **Einstellungen** im Addon-Manager ein.
5. Klicke auf **Token speichern**. Der Token wird in der Datenbank abgelegt.

Mit **Token löschen** gehst du zurück zum Standardlimit. Ein abgelaufener oder widerrufener Token wird in der Diagnose als „Ungültig“ angezeigt. Die Prüfung läuft dann anonym weiter.

## Diagnose

Unter **Einstellungen → Diagnose** prüft der Manager, was für Installation und Updates nötig ist: ob `allow_url_fopen` an ist, ob die **cURL**-Erweiterung vorhanden ist (als Ersatz für HTTP-Aufrufe), ob **ZipArchive** vorhanden ist, ob ein **GitHub-Token** gesetzt und gültig ist, wie alt der **Update-Cache** ist und welche **PHP-Version** läuft. Fehlt sowohl `allow_url_fopen` als auch cURL, kann der Server nichts von GitHub laden.

## Daten eines Addons löschen

Manche Addons legen eigene Tabellen in der Datenbank an. Beim Deaktivieren bleiben sie erhalten. Bei einem **deaktivierten** Addon löscht **Daten löschen** diese Tabellen **unwiderruflich**. Der Code des Addons bleibt erhalten, und du kannst es später wieder aktivieren, dann aber ohne die alten Daten. Das Löschen fragt vorher nach und nennt die betroffenen Tabellen.

> **Tipp:** Lege vor dem Löschen eine Sicherung an (siehe [Wartung und Backup](#maintenance)).

## Demo-Instanzen

Auf einer Demo-Instanz kann der Betreiber das Installieren und Aktualisieren von Addon-Code sperren. Aktivieren und Deaktivieren bereits installierter Addons bleibt dann möglich.
