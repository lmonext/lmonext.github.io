# Mini-Next (lmo-mininext)

**Datei:** `addon/mini-tabelle/lmo-mininext.php`
**Template-Verzeichnis:** `addon/mini-tabelle/templates/`
**Version:** 1.0.2 · GPL-3.0-only

## Was macht es?

Zeigt das nächste (oder zuletzt gespielte) Spiel einer Mannschaft an — mit Countdown, Gegner, Ergebnis und Bilanz der letzten Begegnungen. Ideal als kompakte Box für Sidebar oder IFrame. Zeigt zusätzlich die Form der letzten 5 Spiele (Sieg/Unentschieden/Niederlage) als farbige Balken.

## Einbindung

### Variante 1 – per include (empfohlen)

```php
<?php
$mini_liga     = 3;            // Liga-ID (Pflicht)
$mini_a        = null;         // Team-ID von Team A; leer = Lieblingsmannschaft
$mini_b        = null;         // Team-ID von Team B; leer = nächster Gegner (auto)
$mini_template = 'mininext';  // Template aus /addon/mini-tabelle/templates/{name}.tpl.php
include(__DIR__ . '/addon/mini-tabelle/lmo-mininext.php');
```

### Variante 2 – per IFrame / direkter URL

```html
<iframe src="https://.../addon-run.php?addon=mini-tabelle&file=lmo-mininext.php&mini_liga=3"
        frameborder="0" width="220" height="420" scrolling="no"></iframe>
```

## Variablen / Steuerparameter

| Parameter | Typ | Pflicht | Standard | Beschreibung |
|-----------|-----|---------|----------|-------------|
| `mini_liga` | int | **Ja** | — | Liga-ID |
| `mini_a` | int | Nein | Lieblingsmannschaft | Team-ID von Team A. Leer = in der Liga hinterlegte Lieblingsmannschaft (Liga-Einstellungen → Grundwerte) |
| `mini_b` | int | Nein | automatisch | Team-ID von Team B (fester Gegner). Leer = wird automatisch aus dem gefundenen nächsten/letzten Spiel von Team A ermittelt |
| `mini_template` | String | Nein | `'mininext'` | Template-Name ohne Endung, Datei unter `addon/mini-tabelle/templates/{name}.tpl.php` |

GET-Parameter haben immer Vorrang vor PHP-Variablen.

## Template-Platzhalter

Template: `mininext.tpl.php` — nutzt `<!--Platzhalter-->` (HTML-Kommentar-Stil).

### Globale Platzhalter

| Platzhalter | Beschreibung |
|-------------|-------------|
| `<!--gameTxt-->` | Überschrift (z.B. "Nächstes Spiel") |
| `<!--countDown-->` | Countdown zum Anstoß (z.B. "noch 3 Tage") |
| `<!--gameDate-->` | Spieldatum |
| `<!--gameTime-->` | Anstoßzeit |
| `<!--homeName-->` | Heimteam-Name |
| `<!--guestName-->` | Gastteam-Name |
| `<!--imgHomeBig-->` | Heimteam-Logo (groß) |
| `<!--imgGuestBig-->` | Gastteam-Logo (groß) |
| `<!--homeTore-->` | Heim-Tore |
| `<!--guestTore-->` | Gast-Tore |
| `<!--gameNote-->` | Spiel-Hinweis (z.B. "Verlegt") |
| `<!--matchesTxt-->` | Überschrift Bilanz-Block |
| `<!--winCount-->` | Anzahl Siege |
| `<!--drawCount-->` | Anzahl Unentschieden |
| `<!--lostCount-->` | Anzahl Niederlagen |
| `<!--winTxt-->` | Label "Siege" |
| `<!--drawTxt-->` | Label "Unentschieden" |
| `<!--lostTxt-->` | Label "Niederlagen" |
| `<!--winWidth-->` | Balkenbreite Siege (px) |
| `<!--drawWidth-->` | Balkenbreite Unentschieden (px) |
| `<!--lostWidth-->` | Balkenbreite Niederlagen (px) |
| `<!--ligaDatum-->` | Datum des Tabellenstands (Footer) |
| `<!--Copyright-->` | Copyright-Hinweis (© LMOnext, renderCopyrightNotice) |

### Block `<!-- BEGIN matches -->` / `<!-- END matches -->`

Pro vergangener Begegnung einmal wiederholt.

| Platzhalter | Beschreibung |
|-------------|-------------|
| `<!--date-->` | Datum der Begegnung |
| `<!--hTore-->` | Heim-Tore |
| `<!--gTore-->` | Gast-Tore |
| `<!--where-->` | Ort (H/A) |
| `<!--matchingName-->` | Gegner-Name |
| `<!--class-->` | CSS-Klasse (`win`, `draw`, `lost`) |

### Block `<!-- BEGIN previous -->` / `<!-- END previous -->`

Zeigt das zuletzt gespielte Spiel, falls das nächste noch aussteht. Gleiche Platzhalter mit Präfix `previous_`:

| Platzhalter | Beschreibung |
|-------------|-------------|
| `<!--previous_gameTxt-->` | Überschrift "Letztes Spiel" |
| `<!--previous_gameDate-->` | Datum |
| `<!--previous_gameTime-->` | Uhrzeit |
| `<!--previous_imgHomeSmall-->` | Heimteam-Logo (klein) |
| `<!--previous_imgGuestSmall-->` | Gastteam-Logo (klein) |
| `<!--previous_homeName-->` | Heimteam-Name |
| `<!--previous_guestName-->` | Gastteam-Name |
| `<!--previous_hTore-->` | Heim-Tore |
| `<!--previous_gTore-->` | Gast-Tore |
