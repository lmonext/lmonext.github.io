# Häufige Fragen und Fehlersuche

Hier findest du Lösungen für typische Probleme. Die Antworten verweisen auf die Kapitel, in denen die Einstellung ausführlich beschrieben ist.

1. [Installation und Update](#1-installation-und-update)
2. [Anmeldung und Benutzer](#2-anmeldung-und-benutzer)
3. [Ligen, Tabellen und Ergebnisse](#3-ligen-tabellen-und-ergebnisse)
4. [Teams und Logos](#4-teams-und-logos)
5. [Addons](#5-addons)
6. [Backup und Wartung](#6-backup-und-wartung)
7. [Wo finde ich Hilfe?](#7-wo-finde-ich-hilfe)
8. [Begriffe kurz erklärt](#8-begriffe-kurz-erklaert)

---

## 1. Installation und Update

**Der Installer meldet „LMOnext ist bereits installiert“.**
Im Ordner liegt schon eine `config.php`. Der Installer bricht dann bewusst ab, damit eine laufende Installation nicht überschrieben wird und niemand den Administrator-Account neu setzen kann. Bei einem Update brauchst du den Installer nicht: Lösche die Datei `install.php` vom Server und ersetze nur die übrigen Dateien (siehe [Update](#getting-started/5-update)). Willst du wirklich neu installieren, musst du die `config.php` selbst löschen. Sichere vorher die Datenbank.

**Der Installer verlangt PHP 8.2 oder neuer, mein Server hat eine ältere Version.**
LMOnext läuft erst ab **PHP 8.2**. Viele Anbieter lassen die PHP-Version im Kundenmenü umstellen. Außerdem brauchst du **MariaDB 10.2.7** oder **MySQL 5.7.8** oder neuer sowie die PHP-Erweiterungen PDO/pdo_mysql und mbstring und GD oder Imagick. ZipArchive ist für Logo-Upload per ZIP, Logo-Backup und Addon-Upload empfohlen. Der Installer prüft das und zeigt dir, was fehlt (siehe [Erste Schritte](#getting-started)).

**Der Installer meldet „Kein Schreibrecht“ für einen Ordner.**
Der Installer prüft, ob er in das LMOnext-Verzeichnis, nach `assets/img/teams/` und nach `store/` schreiben darf. Setze für den genannten Ordner die Rechte auf `755` (der Installer nennt `chmod 755`), zum Beispiel im FTP-Programm oder im Dateimanager deines Anbieters. Lade danach die Installationsseite neu. Ohne Schreibrecht auf `config.php` kann der Installer die Konfiguration nicht anlegen, ohne `store/` fehlen Backups und das Fehlerprotokoll (siehe [Erste Schritte](#getting-started)).

**Eine Seite bleibt leer oder zeigt einen Fehler.**
Öffne im Adminbereich unter **Administrator** die Liste **Fehler/Warnungen**. Sie liest die Datei `store/php_issues.log` und zeigt die letzten PHP-Meldungen mit Datei und Zeile (siehe [Benutzer und Sicherheit](#users)). Hilft das nicht weiter, steht im Fehlerprotokoll deines Webservers mehr, das du meist im Kundenmenü des Anbieters findest. Der Text der Meldung ist für eine Fehlermeldung im Forum oder auf GitHub am hilfreichsten (siehe [Wo finde ich Hilfe?](#7-wo-finde-ich-hilfe)).

**Nach dem Update sehen Seiten ungewohnt aus oder Bilder fehlen.**
Leere einmal den Browser-Cache. Prüfe außerdem, ob du beim Hochladen alle Ordner mit ihren Dateien überschrieben hast, nicht nur einzelne Dateien.

**Meine Änderungen am Template sind nach dem Update weg.**
Mitgelieferte Templates werden bei einem Update überschrieben. Arbeite deshalb mit einer Kopie unter eigenem Namen (siehe [Anpassung und Templates](#customization)).

---

## 2. Anmeldung und Benutzer

**Ich werde bei der Anmeldung für einige Minuten gesperrt.**
Nach zu vielen fehlgeschlagenen Anmeldeversuchen sperrt LMOnext die Anmeldung kurz. Die Meldung nennt die Wartezeit. Warte ab und gib danach das richtige Passwort ein.

**Die E-Mail zum Zurücksetzen des Passworts kommt nicht an.**
Prüfe zuerst, ob beim Benutzer unter **Administrator** eine E-Mail-Adresse hinterlegt ist, denn der Link geht an diese Adresse. Der Server muss außerdem E-Mails versenden dürfen. Schau auch im Spam-Ordner nach. Der Link ist **4 Stunden** gültig. Kommt trotzdem nichts an, kann ein anderer Administrator ein neues Passwort für dich eintragen (siehe [Benutzer und Sicherheit](#users)).

---

## 3. Ligen, Tabellen und Ergebnisse

**Die Tabelle ist anders sortiert, als ich erwarte.**
Prüfe in den Einstellungen der Liga das **Punktesystem** und die Sortierung: **Direkter Vergleich** und **erzielte Tore vor Tordifferenz** ändern die Reihenfolge. Manche Ligen werten den direkten Vergleich erst am Ende, zum Beispiel im Eishockey. Für solche Ligen schaltest du die Option aus. Mit der **Handsortierung** legst du die Reihenfolge für einen Spieltag selbst fest (siehe [Tabelle und Sortierung](#leagues/6-tabelle-und-sortierung)).

**Ein Ergebnis steht in der Tabelle, aber nicht im Spielplan (oder umgekehrt).**
Öffne den Spieltag im Adminbereich und prüfe **Status** und Ergebnis der Begegnung. Der Status (zum Beispiel **n. V.** oder **i. E.**) bestimmt, welche Zeile des Punktesystems gilt. Hinweise zur Eingabe stehen unter [Ergebnisse eintragen](#leagues/9-ergebnisse-eintragen).

**Einem Team fehlen Punkte oder Tore.**
Prüfe, ob für das Team **Strafen oder Korrekturen** eingetragen sind oder ob ein Spiel am **Grünen Tisch** entschieden wurde (siehe [Strafen, Korrekturen und Grüner Tisch](#leagues/10-strafen-korrekturen-und-gruener-tisch)).

**Ich möchte eine Liga aus dem alten LMO übernehmen, und die Teams erscheinen doppelt.**
Beim Import ordnest du ähnliche Teams im **Team-Abgleich** den vorhandenen zu. Bereits doppelt angelegte Teams führst du unter **Teams** wieder zusammen (siehe [Teams](#teams/3-duplikate-finden-und-zusammenfuehren)). Weitere Probleme beim Import behandelt [Probleme und Lösungen](#import-export/9-probleme-und-loesungen).

**Eine Spalte „U“ (Unentschieden) fehlt in der Tabelle.**
Bei Sportarten ohne Unentschieden blendet LMOnext die Spalte automatisch aus. Zusätzlich lässt sie sich in der Liga verbergen (siehe [Spalte „Unentschieden“ verbergen](#leagues/6-tabelle-und-sortierung)).

---

## 4. Teams und Logos

**Ein Logo wird nicht angezeigt.**
Prüfe nacheinander:

1. Ist die Datei **SVG, JPG, PNG oder GIF**? Andere Formate lehnt LMOnext ab.
2. Hat ein Pixelbild die geforderte **Mindesthöhe**? Der Wert steht in den Einstellungen, `0` schaltet die Prüfung ab.
3. Ist die globale Einstellung zur Anzeige der Logos in der Besucheransicht eingeschaltet (siehe [Einstellungen](#settings))?
4. Beim Massen-Upload: Stimmt die Zuordnung? Der Dateiname muss zum Teamnamen passen (grün = eindeutig, gelb = ähnlich oder mehrdeutig).

**Der Massen-Upload per ZIP geht nicht.**
Dafür braucht der Server die PHP-Erweiterung **ZipArchive**. Alternativ kopierst du die Logos in den Eingangsordner und liest ihn ein, oder du lädst einzelne Logos beim Team hoch (siehe [Logos](#teams/5-logos)).

---

## 5. Addons

**Ein Addon lässt sich nicht installieren: „Core-Version zu niedrig“.**
Das Addon braucht eine neuere LMOnext-Version. Aktualisiere zuerst den Core (siehe [Update](#getting-started/5-update)).

**„Abhängigkeiten fehlen“.**
Das Addon setzt ein anderes Addon voraus, das nicht aktiv ist. Aktiviere zuerst das benötigte Addon. Beim PDF-Export des Teamvergleichs ist das zum Beispiel das Addon [Teamvergleich](#addon-teamvergleich).

**Die ZIP-Datei lässt sich nicht hochladen.**
Das Limit beträgt **7 MB**. Größere Pakete lehnt der Addon-Manager ab. In Demo-Installationen kann das Hochladen und Installieren gesperrt sein.

**Der Katalog „Entdecken“ oder die Update-Prüfung meldet einen Fehler oder „Rate-Limit“.**
GitHub erlaubt ohne Anmeldung nur 60 Anfragen pro Stunde. Hinterlege in den Einstellungen des Addon-Managers einen **GitHub-Token**, dann sind es 5.000. Unter **Einstellungen → Diagnose** prüft der Manager außerdem, ob `allow_url_fopen`, cURL und ZipArchive auf dem Server vorhanden sind (siehe [Addon-Manager](#addon-manager)).

**Ein Addon-Menüpunkt oder eine Funktion fehlt im Besucherbereich.**
Viele Addons bringen eine Option unter **Einstellungen → Anzeigen/Darstellung** mit, die sie für Besucher erst sichtbar macht. Prüfe außerdem, ob das Addon aktiviert ist.

---

## 6. Backup und Wartung

**Das Backup enthält keine Logos.**
Die Logos werden als separates ZIP gesichert. Dafür braucht der Server die Erweiterung **ZipArchive**. Fehlt sie, wird nur die Datenbank gesichert.

**Die Wiederherstellung lehnt meine SQL-Datei ab.**
LMOnext akzeptiert nur Sicherungen, die es selbst erstellt hat. Ein Export aus phpMyAdmin enthält vor den Tabellen kein `DROP TABLE IF EXISTS` und wird deshalb meist abgelehnt (siehe [Wartung und Backup](#maintenance)).

**Besucher sehen eine Wartungsseite.**
Der Wartungsmodus ist eingeschaltet. Schalte ihn im Adminbereich unter **Wartung** aus. Der Adminbereich bleibt auch im Wartungsmodus erreichbar.

---

## 7. Wo finde ich Hilfe?

- **Fehler und Wünsche:** [Issues auf GitHub](https://github.com/lmonext/core/issues)
- **Fragen und Diskussion:** [Forum](https://www.liga-manager-online.org/forum/viewforum.php?f=16) oder [Discussions auf GitHub](https://github.com/lmonext/core/discussions)
- **Was hat sich geändert?** Das [CHANGELOG](https://github.com/lmonext/core/blob/main/CHANGELOG.md) nennt jede Änderung je Datei.

Schreibe bei einer Fehlermeldung bitte dazu: LMOnext-Version, PHP-Version, was du getan hast und den genauen Text der Meldung. Im Adminbereich zeigt dir das **Aktivitätsprotokoll und die Fehlerliste** (siehe [Benutzer und Sicherheit](#users)) bereits aufgetretene Fehler.

---

## 8. Begriffe kurz erklärt

| Begriff | Bedeutung |
|---|---|
| **Team-Pool** | Alle Teams werden einmal global angelegt (**Teams (global)**) und in allen Ligen und Saisons wiederverwendet. Siehe [Teams](#teams). |
| **Mittelname, Kürzel** | Kürzere Namensformen eines Teams, zum Beispiel „Bayern München“ statt „FC Bayern München“. Nur der Name ist Pflicht. |
| **Liga / KO-Turnier** | Eine Liga spielt Spieltage nach einem Spielplan, ein KO-Turnier (Pokal) spielt Runden mit Ausscheidung. Siehe [Ligen](#leagues). |
| **Spielmodus** | Bei KO-Turnieren pro Runde: Einzelspiel, Hin- und Rückspiel oder Serie nach Best of 3, 5 oder 7. |
| **Playoff-Modus** | Regelt das Heimrecht in Best-of-Serien, zum Beispiel 2-2-1 oder 2-3-2. |
| **Schlüsselplan** | Der Spielplan nach dem DFB-Muster, den LMOnext bei der Liga-Anlage anbietet, wenn es ihn für die Teamzahl gibt. |
| **Status** | Beim Ergebnis: normal, **n. V.** (nach Verlängerung) oder **i. E.** (nach Elfmeterschießen). Er bestimmt, welche Zeile des Punktesystems gilt. |
| **Punktesystem** | Punkte für Sieg, Unentschieden und Niederlage, getrennt für reguläre Spielzeit, Verlängerung und Entscheidung vom Punkt. |
| **Direkter Vergleich** | Punktgleiche Teams werden zuerst nach den Spielen untereinander geordnet (Mini-Tabelle). |
| **Handsortierung** | Du legst die Tabellenreihenfolge für einen Spieltag selbst fest, etwa wenn ein Verband einen Gleichstand anders entscheidet. |
| **Grüner Tisch** | Ein Sportgericht entscheidet ein Spiel unabhängig vom Ergebnis auf dem Platz. |
| **Archiv** | Abgeschlossene Saisons wandern in Archivordner; Ergebnisse und Tabellen bleiben erhalten. |
| **Wartungsmodus** | Besucher sehen eine Wartungsseite, der Adminbereich bleibt nutzbar. |
| **Addon** | Erweiterung, die du im Addon-Manager installierst und aktivierst. Siehe [Addons](#addons). |
