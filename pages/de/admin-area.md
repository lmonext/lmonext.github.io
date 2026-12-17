# Adminbereich

1. [Aufruf und Aufbau](#1-aufruf-und-aufbau)
2. [Das Menü](#2-das-menue)
3. [Die Ligenübersicht](#3-die-ligenuebersicht)

---

## 1. Aufruf und Aufbau

Den Adminbereich rufst du mit `admin.php` auf (siehe [Anmeldung](#getting-started/4-anmeldung)). Links steht das **Menü**, oben die Leiste mit Sprachauswahl, Datum und Uhrzeit, dem Namen des angemeldeten Administrators, der Schaltfläche **Benutzeransicht** und **Logout**. Auf kleinen Bildschirmen lässt sich das Menü ein- und ausklappen.

Ist eine neuere LMOnext-Version verfügbar, erscheint oben im Menü der Hinweis **„Update auf X verfügbar“**.

Liegt die Datei `install.php` noch auf dem Server, zeigt der Adminbereich eine Sicherheitswarnung mit der Schaltfläche **„Jetzt löschen“** an.

---

## 2. Das Menü

| Menüpunkt | Was du dort tust | Kapitel |
|---|---|---|
| **Ligen** | Übersicht aller Ligen und Turniere | [Ligen](#leagues) |
| **Liga erstellen** | Assistent für eine neue Liga oder ein KO-Turnier | [Ligen](#leagues/2-liga-erstellen) |
| **Import (.l98)** | Ligen aus dem alten LMO oder aus Dateien übernehmen | [Import und Export](#import-export) |
| **Archiv** | Abgeschlossene Ligen in Ordnern ablegen | [Archiv](#archive) |
| **Teams (global)** | Zentraler Team-Pool | [Teams](#teams) |
| **Administrator** | Benutzer anlegen und verwalten | [Benutzer und Sicherheit](#users) |
| **Wartung** | Datenbank sichern und pflegen | [Wartung und Backup](#maintenance) |
| **Einstellungen** | Globale Einstellungen | [Einstellungen](#settings) |

Aktive **Addons** tragen sich bei Bedarf mit eigenen Menüpunkten ein, zum Beispiel für Tippspiel oder Spielerstatistik. Welche Addons es gibt und wie du sie installierst, steht unter [Addons](#addons).

---

## 3. Die Ligenübersicht

Unter **Ligen** siehst du alle Ligen mit Name, Typ (**Liga** oder **KO-Turnier**), ID und dem Zeitpunkt der letzten Speicherung. Hinter jeder Liga steht, wie viele Ergebnisse noch **offen** sind. Der Button **Fehlende Ergebnisse** zeigt dir alle Spiele ohne Ergebnis.

Oben stehen Zähler für die Ligen (aktiv und archiviert), die Teams im globalen Pool und die Partien insgesamt. Ein Klick auf die Zähler führt zur jeweiligen Verwaltung.

**Mehrere Ligen auf einmal archivieren:** Setze bei den gewünschten Ligen ein Häkchen, wähle einen Archivordner und klicke auf **Archivieren**. Mit **Auswahl aufheben** nimmst du alle Häkchen wieder heraus.

**Liga löschen:** Die Schaltfläche **Löschen** fragt vorher nach. Lege vor dem Löschen sicherheitshalber eine Sicherung an (siehe [Wartung und Backup](#maintenance)).

Ein Klick auf den Namen öffnet die Detailseite der Liga (siehe [Ligen](#leagues/3-die-detailseite-einer-liga)).
