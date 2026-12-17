# Erste Schritte

1. [Einleitung](#1-einleitung)
2. [Systemvoraussetzungen](#2-systemvoraussetzungen)
3. [Installation](#3-installation)
4. [Anmeldung](#4-anmeldung)
5. [Update](#5-update)
6. [Rechtliches](#6-rechtliches)

---

## 1. Einleitung

LMOnext verwaltet Sportligen und KO-Turniere in einer Datenbank. Du pflegst die Daten im **Adminbereich** (`admin.php`), deine Besucher sehen die Ergebnisse im **Besucherbereich** (`home.php`, Aufruf einer einzelnen Liga über `liga.php`). Der Aufruf von `index.php` leitet automatisch auf `home.php` weiter.

Leg dir ein Lesezeichen für `admin.php` an – im Besucherbereich gibt es keinen Link dorthin.

---

## 2. Systemvoraussetzungen

**Erforderlich** (der Installer prüft das und bricht sonst ab):

- **PHP:** Version **8.2 oder höher**
- **PHP-Erweiterungen:** `PDO` und `pdo_mysql`
- **Datenbank:** **MariaDB ab 10.2.7** oder **MySQL ab 5.7.8** (wegen des JSON-Spaltentyps, den z. B. die Sport-Profile nutzen)
- **Schreibrechte** im LMOnext-Verzeichnis, damit der Installer die Datei `config.php` anlegen kann
- Die Datei `admin.php` muss im selben Verzeichnis liegen wie `install.php`

**Empfohlen** (der Installer weist darauf hin, die Installation läuft auch ohne):

| Erweiterung / Recht | Wofür? |
|---|---|
| `mbstring` | Erkennung doppelter Teamnamen mit Umlauten; ohne die Erweiterung gibt es einen einfacheren Ersatz |
| `GD` | Bildverarbeitung für Team-Logos |
| Imagick oder `rsvg-convert` | SVG-Logos in Rastergrafiken umwandeln |
| `ZIP` (`ZipArchive`) | Team-Logo-Backup |
| `bzip2` | zusätzliche Kompressionsart für Datenbank-Backups (gzip steht meist ohnehin zur Verfügung) |
| Schreibrecht auf `assets/img/teams/` | Team-Logos hochladen |
| Schreibrecht auf `store/` | Backups ablegen |

Außerdem zeigt der Installer an, ob du die Seite über **HTTPS** aufgerufen hast. Das ist nur ein Hinweis und blockiert die Installation nicht. Composer ist optional – LMOnext funktioniert auch ganz ohne.

---

## 3. Installation

Die Einrichtung läuft komplett im Browser.

1. Lade das Release-ZIP von [GitHub](https://github.com/lmonext/core/releases) herunter, entpacke es und lade den **gesamten Inhalt** unter Beibehaltung der Verzeichnisstruktur auf deinen Server.
2. Lege in deinem Hosting-Kontrollzentrum eine leere Datenbank samt Benutzer an. Das ist bei den meisten Webhostern nötig, weil der Datenbankbenutzer die Datenbank nicht selbst anlegen darf.
3. Rufe `install.php` im Browser auf.
4. **Schritt 1 – Systemprüfung:** Der Installer zeigt jede Voraussetzung mit Status an. Rot markierte Pflichtpunkte musst du beheben, bevor es weitergeht.
5. **Schritt 2 – Konfiguration und Installation:** Trage die folgenden Angaben ein.

   | Bereich | Feld | Hinweis |
   |---|---|---|
   | Datenbank | Host, Port | bei den meisten Hostern `localhost` und `3306` |
   | Datenbank | Datenbankname | wird angelegt, falls noch nicht vorhanden; nur Buchstaben, Ziffern und Unterstriche |
   | Datenbank | Tabellen-Präfix | z. B. `lmonext_`; so können mehrere Installationen eine Datenbank teilen |
   | Datenbank | Benutzer, Passwort | Zugangsdaten der Datenbank |
   | Administrator | Benutzername, Passwort | Passwort mindestens 8 Zeichen, zur Sicherheit zweimal eingeben |
   | Administrator | Zeitzone | gilt für alle Datums- und Zeitangaben, später unter Einstellungen änderbar |
   | Administrator | E-Mail-Adresse | optional, nur für „Passwort vergessen“ |
   | Anwendung | Seitentitel | erscheint im Browser-Tab und in der Seitenleiste |

6. Klicke auf **„Jetzt installieren“**. Der Installer legt alle Tabellen an, erstellt den ersten Administrator, schreibt die `config.php` und **löscht sich anschließend selbst**. Danach leitet er dich zur Anmeldeseite weiter.

> **Wichtig:** Findet der Installer unter dem angegebenen Host, Datenbanknamen und Präfix bereits eine Installation mit Administrator, musst du das ausdrücklich bestätigen („Ja, ich möchte trotzdem fortfahren“). Das ist zum Beispiel nützlich, um den Admin-Zugang zurückzusetzen.

> **Sicherheitshinweis:** Liegt `install.php` nach der Installation noch auf dem Server (zum Beispiel, weil sie bei einem späteren Hochladen wieder mitkopiert wurde), zeigt der Adminbereich eine Warnung mit der Schaltfläche **„Jetzt löschen“**. Lösche die Datei in jedem Fall.

---

## 4. Anmeldung

Rufe `admin.php` im Browser auf und melde dich mit dem Administrator-Konto an, das du bei der Installation angelegt hast. Rechts oben im Adminbereich meldest du dich mit **Logout** wieder ab.

Wenn du das Passwort vergessen hast und beim Installieren eine E-Mail-Adresse angegeben hast, kannst du es über die Funktion „Passwort vergessen“ zurücksetzen. Zum Schutz gegen Ausprobieren begrenzt LMOnext außerdem die Anzahl fehlgeschlagener Anmeldeversuche.

Weitere Administratoren legst du im Menü **Administrator** an (siehe [Benutzer und Sicherheit](#users)).

---

## 5. Update

Eine neuere Version meldet LMOnext im Adminbereich mit dem Hinweis **„Update auf X verfügbar“** in der Seitenleiste. Ein Klick darauf öffnet die Ankündigung der neuen Version. Die installierte Version steht in der Copyright-Zeile am Seitenende. Ein automatischer Updater für den Core ist derzeit nicht vorhanden: Du ersetzt die Dateien selbst. Addons aktualisierst du dagegen im Adminbereich unter **Addons**.

### Was beim Update erhalten bleibt

| Was | Wo | Update |
|---|---|---|
| Ligen, Teams, Benutzer, Einstellungen | Datenbank | bleibt unverändert |
| Datenbank-Zugangsdaten | `config.php` (bei Composer-Installation `.env`) | **nicht überschreiben** |
| Team-Logos | `assets/img/teams/` | Ordner nicht löschen |
| Backups | `store/` | Ordner nicht löschen |
| Installierte Addons | `addon/` | Ordner nicht löschen, nur Dateien überschreiben |
| Eigene Templates | eigener Ordner unter `template/` | bleibt erhalten |
| Mitgelieferte Templates (Default, Colored, Dark, Light, Matchday) | `template/` | werden **überschrieben**, eigene Änderungen darin gehen verloren |

> **Tipp:** Willst du ein mitgeliefertes Template anpassen, kopiere es unter einem eigenen Namen und ändere die Kopie (siehe [Anpassung und Templates](#customization)). Dann überlebt deine Anpassung jedes Update.

### Schritt für Schritt

1. **Ankündigung lesen.** Die Hinweise zur neuen Version stehen auf der Release-Seite des Projekts bei GitHub und im `CHANGELOG.md`. Prüfe dort, ob neue Mindestanforderungen genannt werden.
2. **Backup anlegen.** Sichere die Datenbank unter **Wartung → Backup** (siehe [Wartung und Backup](#maintenance)). Die Team-Logos werden dabei als ZIP mitgesichert. Lade die Sicherung zusätzlich per FTP auf deinen Rechner.
3. **Wartungsmodus einschalten.** Besucher sehen dann die Wartungsseite, während du Dateien ersetzt.
4. **Release herunterladen.** Nimm das ZIP des **Releases**. Verwende niemals den Entwicklungsstand (`main`), er ist nicht für den Betrieb gedacht und enthält unfertige Änderungen.
5. **Dateien hochladen.** Entpacke das ZIP und kopiere den Inhalt per FTP über deine Installation. Bestätige das Überschreiben vorhandener Dateien. Lösche vorher nichts und überschreibe `config.php` nicht.
6. **`install.php` entfernen.** Enthält das Paket die Datei `install.php`, lösche sie wieder vom Server. Bei einer bestehenden Installation verweigert sie den Dienst, weil eine `config.php` vorhanden ist, sie soll aber nicht liegen bleiben.
7. **Adminbereich öffnen und prüfen.** Melde dich an. Fehlende Datenbankspalten, die eine neue Version braucht, ergänzt LMOnext in der Regel beim Aufruf des Adminbereichs selbst. Rufe danach eine Liga und die Startseite auf und prüfe Tabelle, Spielplan und Logos.
8. **Addons prüfen.** Öffne **Addons** und aktualisiere Addons, bei denen ein Update angezeigt wird. Manche Addons verlangen eine Mindestversion des Core und lassen sich sonst nicht installieren oder aktualisieren.
9. **Wartungsmodus ausschalten.** Leere bei Darstellungsproblemen einmal den Browser-Cache, denn Stylesheets und Bilder können noch aus dem Zwischenspeicher kommen.

### Wenn etwas schiefgeht

Aktiviere den Wartungsmodus, spiele die alten Dateien wieder ein und stelle bei Bedarf die Datenbank aus dem Backup von Schritt 2 wieder her (siehe [Wartung und Backup](#maintenance)). Hebe dir deshalb bis zum erfolgreichen Test eine Kopie der alten Installation auf.

---

## 6. Rechtliches

LMOnext steht unter der **GNU General Public License, Version 3** (GPL-3.0-only). Du darfst die Software frei nutzen, ändern und weitergeben. Den vollständigen Lizenztext findest du in der Datei `LICENSE`.
