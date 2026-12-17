# Spielerstatistik (Player)

**Addon:** `lmonext_addon-player` · GPL-3.0-only

## Was macht es?

**Player** ergänzt LMOnext um eine frei konfigurierbare **Spielerstatistik pro Liga** (Torschützenliste, Karten, Einsätze, Scorer-Punkte usw.). Du legst selbst fest, welche Spalten es gibt und welche Werte du pflegst. Besucher sehen die Statistik als eigenen Reiter der Liga.

Das Addon war früher Teil des Core-Pakets und ist der Nachfolger des alten LMO-Addons „Spielerstatistik“.

## Installation

Im Adminbereich unter **Addons** installieren und aktivieren. Die Datenbanktabellen legt das Addon beim ersten Aufruf selbst an. Beim Deinstallieren kannst du die Daten des Addons mit löschen lassen.

Für die **Linkbezeichnung als Reitername** muss der Core den Hook `liga.tab_labels` aufrufen (Core ab `RenderViewsTrait.php` 1.42.0). Bei älteren Cores funktioniert alles andere, nur der Reitername bleibt „Spielerstatistik“.

## Benutzung

1. Liga öffnen und auf **Spielerstatistik** klicken (nur sichtbar, solange das Addon aktiv ist).
2. **Spalten anlegen**, z. B. *Verein*, *Tore*, *Spiele*, *Tore/Spiel*.
3. **Spieler hinzufügen** und **Werte eintragen**. Formelspalten werden nach jeder Änderung neu berechnet.
4. Unter **Konfiguration** Sortierung, Seitengröße und Anzeige festlegen.

## Spaltentypen und Rollen

| Typ | Bedeutung |
|---|---|
| Zahlen | numerischer Wert, sortierbar |
| Text | freier Text |
| Formel | berechnet aus anderen Spalten, z. B. `Tore/Spiele` oder `ROUND(Tore/Spiele,2)` |

Formeln unterstützen `+ − * /`, Klammern, Zahlen, Spaltennamen sowie `MIN`, `MAX` und `ROUND`. Eine Division durch 0 ergibt 0. Es wird kein `eval()` verwendet.

Jede Spalte hat außerdem eine **Rolle**: *normal*, *Verein* (Zuordnung zu einem Team der Liga) oder *Spielerlink* (Link auf ein externes Spielerprofil).

## Konfiguration pro Liga

- **Anzeige pro Seite** (0 = alle)
- **Linkbezeichnung** – ersetzt den Reiternamen (Standard: „Spielerstatistik“)
- **Vorsortierung** für Besucher (Spalte) und **Sortierrichtung** (absteigend oder aufsteigend)
- **Nullwerte** ein- oder ausblenden
- **Vereinsweise Anzeige** mit Vereinsfilter
- **Extra Sortierspalte**

In der Besucheransicht lassen sich die Spalten sortieren, bei vielen Spielern wird über mehrere Seiten geblättert.

## Fotos und Spaltenüberschriften als Grafik

Beim Spieler kannst du ein **Foto** hochladen (JPG, PNG, GIF, SVG). Liegt im Ordner `assets/addon/player/` eine Grafik mit genau dem Namen einer Spalte (z. B. `Tore.png`), wird sie in der Besucheransicht statt des Spaltentextes angezeigt.

## Import aus dem alten LMO

Eine alte Statistik (`.stat`-Datei, optional mit der zugehörigen `.cfg`) lässt sich importieren. Die Trennzeichen `§`, `|` und `#` werden automatisch erkannt. Vereinsnamen, die einem vorhandenen Team nur ähneln, ordnest du in einer Prüfansicht zu.

> **Achtung:** Der Import ist nur in eine Liga möglich, für die noch keine Spalte angelegt wurde. Er ersetzt die komplette bestehende Spielerstatistik dieser Liga.
