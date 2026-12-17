# Newsticker

**Addon:** `lmonext_addon-ticker`

## Was macht es?

Der Newsticker zeigt ein **Laufband** oberhalb der Reiter auf der Liga-Seite. Es läuft entweder mit einem frei eingegebenen Text oder mit den **letzten Ergebnissen** der Liga. Zusätzlich gibt es einen eigenständigen Ticker, den du auf **beliebigen Webseiten** einbinden kannst, auch mit mehreren Ligen gleichzeitig. Das entspricht dem Newsticker-Addon des alten LMO.

## Einstellungen pro Liga

Nach der Aktivierung erscheint in den Einstellungen der Liga im Reiter **Anzeigen/Darstellung** der Bereich **Ticker**:

| Einstellung | Bedeutung |
|---|---|
| **Ticker anzeigen** | schaltet das Laufband für diese Liga ein oder aus |
| **Ticker-Art** | **Freier Text**, **Ergebnisticker** (die letzten Ergebnisse laufen durch) oder **Ergebnisticker nur für die Lieblingsmannschaft** |
| **Spielnotizen anzeigen** | zeigt hinter dem Ergebnis die zum Spiel hinterlegte Notiz an (nur beim Ergebnisticker) |
| **Breite (Buchstaben)** | `0` = volle Breite. Ein Wert größer 0 begrenzt den sichtbaren Ausschnitt auf diese Zeichenzahl. |
| **Geschwindigkeit (Zeichen/Minute)** | Lesegeschwindigkeit des Laufbands. Sie bleibt bei jeder Textlänge gleich, ein langer Text läuft also länger durch, statt schneller zu scrollen. |

Den **Tickertext** für die Art „Freier Text“ trägst du beim Eingeben der Ergebnisse unter **Spieltagsunabhängige Einstellungen** ein und speicherst ihn mit **Ticker speichern**.

## Ticker auf anderen Webseiten einbinden

Der Ticker lässt sich auf Seiten außerhalb von LMOnext einbinden, auf zwei Wegen:

**1. Per `include` (bevorzugt, wenn auf der Zielseite PHP läuft):**

```php
<?php
$ticker_ligen = "1,5,12";          // Liga-IDs, mehrere durch Komma getrennt
$ticker_tickerart = "ergebnisse";  // optional: text, ergebnisse, ergebnisse_favorit
$ticker_notizanzeigen = "1";       // optional: Spielnotizen anzeigen
$ticker_breite = "80";             // optional: Zeichen, 0 oder leer = volle Breite
$ticker_geschwindigkeit = "900";   // optional: Zeichen pro Minute
include("PfadZumLMOnext/addon/ticker/ticker.php");
?>
```

**2. Per `iframe` (wenn PHP auf der Zielseite nicht läuft):**

```html
<iframe src="https://www.example.org/lmonext/addon-run.php?addon=ticker&file=ticker.php&ligen=1,5,12&tickerart=ergebnisse&breite=80&geschwindigkeit=900"
        frameborder="0" width="100%" height="40" scrolling="no"></iframe>
```

Mehrere Ligen werden zu **einem** gemeinsamen Laufband zusammengefügt, getrennt durch ` +++ `. Eine Liga ohne anzeigbaren Inhalt wird übersprungen. Breite und Geschwindigkeit gelten für das gesamte Laufband. Eine angegebene Ticker-Art und die Notizanzeige gelten für jede genannte Liga.

> **Wichtig:** Binde den Ticker **nie** per `include` über eine URL (`include("http://…")`) ein, sondern immer über den Dateipfad. Sonst funktioniert der Zugriff auf die Datenbank nicht. Eine direkte Adresse auf die Datei im Ordner `addon/` funktioniert beim `iframe` nicht, nutze immer `addon-run.php`.
