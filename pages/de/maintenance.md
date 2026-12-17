# Wartung und Backup

1. [Wartungsmodus](#1-wartungsmodus)
2. [Backup erstellen](#2-backup-erstellen)
3. [Backups verwalten](#3-backups-verwalten)
4. [Wiederherstellung](#4-wiederherstellung)

---

## 1. Wartungsmodus

Im Reiter **Wartung** schaltest du den **Wartungsmodus** ein. Besucher sehen dann statt der Liga-Seiten eine Wartungsseite. Der Adminbereich bleibt voll nutzbar. Der aktuelle Zustand steht direkt darüber („AKTIV“ oder „INAKTIV“).

Nutze den Wartungsmodus zum Beispiel bei einem Update oder einer Wiederherstellung.

---

## 2. Backup erstellen

Im Reiter **Backup** sicherst du die Datenbank. Das Archiv landet im Ordner `store/`.

| Option | Bedeutung |
|---|---|
| **Backup-Art: Komplett** | Struktur und Daten der Tabellen |
| **Backup-Art: Nur Daten** | nur die Inhalte |
| **Dateityp** | Format der Sicherung (nicht verfügbare Formate sind gekennzeichnet) |
| **Tabellen-Auswahl** | alle oder einzelne Tabellen; mit **Alle markieren** und **Alle Markierungen aufheben** schaltest du alles um |

Mit **Backup erstellen** startet die Sicherung. Hochgeladene **Team-Logos** werden automatisch als separates ZIP am gleichen Ort mitgesichert. Das setzt die PHP-Erweiterung `ZipArchive` voraus. Fehlt sie, wird die Datenbank trotzdem gesichert, nur die Logos nicht.

> **Tipp:** Lege vor Updates, vor dem Zusammenführen von Teams und vor dem Löschen von Ligen ein Backup an. Lade die Datei außerdem per FTP vom Server herunter und bewahre sie an einem anderen Ort auf.

---

## 3. Backups verwalten

Bei **Backup-Verwaltung** stellst du die **maximale Anzahl an Backups** ein. Wird sie überschritten, löscht LMOnext automatisch das älteste Backup. `0` bedeutet unbegrenzt.

Einzelne Backups löschst du mit **Backup löschen** (nach Rückfrage).

---

## 4. Wiederherstellung

Im Reiter **Wiederherstellung** wählst du eine Sicherung aus und startest mit **Wiederherstellung starten** die vollständige Wiederherstellung.

> **Achtung:** Dabei werden die vorhandenen Daten **überschrieben**. LMOnext fragt vorher nach. Lege bei Bedarf zuerst ein aktuelles Backup an.

Wichtig zu wissen:

- Wurde das Backup mit einem anderen **Tabellenprefix** erstellt, schreibt LMOnext es automatisch auf den aktuell eingestellten Prefix um und weist darauf hin.
- Gehören **Team-Logos** zum Backup, werden sie ebenfalls wiederhergestellt.
- Dateien, die nicht von LMOnext selbst erstellt wurden (zum Beispiel ein SQL-Export aus phpMyAdmin), erkennt LMOnext meist und lehnt sie ab, weil vor den Tabellen die Anweisung `DROP TABLE IF EXISTS` fehlt.
