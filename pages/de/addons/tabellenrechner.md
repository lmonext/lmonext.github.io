# Tabellenrechner (lmo-tabellenrechner)

**Datei:** `addon/tabellenrechner/lmo-tabellenrechner.php`
**Template-Verzeichnis:** `addon/tabellenrechner/templates/`
**Version:** 1.0.6 · GPL-3.0-only

## Was macht es?

Ein "Was-wäre-wenn"-Werkzeug: Zeigt den gewählten Spieltag mit allen Paarungen und die aktuelle Tabelle darunter. Der Besucher kann Ergebnisse eintragen (ohne Speichern), und die Tabelle wird per AJAX live neu berechnet. Beim Wechsel des Spieltags bleiben bereits eingegebene Ergebnisse erhalten (JS-Cache, kein Page-Reload). Hoch/Runter-Pfeile neben jedem Eingabefeld erlauben komfortables Inkrementieren per Mausklick.

## Einbindung

### Variante 1 – per include (empfohlen)

```php
<?php
$tr_liga = 3;       // Liga-ID (Pflicht)
$tr_nr   = 15;       // optional: Spieltag-Nummer (Standard: letzter Spieltag mit Ergebnissen)
$tr_template = 'standard';  // optional: Template-Name (Standard: "standard")
include(__DIR__ . '/addon/tabellenrechner/lmo-tabellenrechner.php');
```

### Variante 2 – per direkter URL / IFrame

```html
<iframe src="https://.../addon-run.php?addon=tabellenrechner&file=lmo-tabellenrechner.php&tr_liga=3"
        frameborder="0" width="860" height="700" scrolling="auto"></iframe>
```

```
.../lmo-tabellenrechner.php?tr_liga=3&tr_nr=15&tr_template=standard
```

## Variablen / Steuerparameter

| Parameter | Typ | Pflicht | Standard | Beschreibung |
|-----------|-----|---------|----------|-------------|
| `tr_liga` | int | **Ja** | — | Liga-ID |
| `tr_nr` | int | Nein | letzter Spieltag mit Ergebnissen | Spieltag-Nummer |
| `tr_template` | String | Nein | `'standard'` | Template-Name (ohne Endung), Datei muss unter `addon/tabellenrechner/templates/{name}.tpl.php` liegen |

GET-Parameter haben immer Vorrang vor PHP-Variablen.

## AJAX-Endpunkte

Das Addon nutzt zwei interne AJAX-Endpunkte (gleiche Datei, per `?ajax=` gesteuert):

| Endpunkt | Parameter | Rückgabe |
|----------|-----------|----------|
| `?ajax=recalc` | `tr_liga`, Spieltag + Ergebnisse als POST | Neu berechnete Tabelle (HTML) |
| `?ajax=spieltag` | `tr_liga`, `tr_nr` | Paarungen des Spieltags (HTML) |

## Template-Platzhalter

Template: `standard.tpl.php` — nutzt `{PLATZHALTER}` (geschweifte Klammern, keine HTML-Kommentare).

### Globale Platzhalter

| Platzhalter | Beschreibung |
|-------------|-------------|
| `{LIGA_NAME}` | Name der Liga |
| `{TR_INFO}` | Info-Text (Spieltag, Datum etc.) |
| `{SPIELTAG_NAV}` | Spieltag-Navigation (Dropdown oder Pfeile) |
| `{RESET_LABEL}` | Beschriftung des Reset-Buttons |
| `{COPYRIGHT}` | Copyright-Hinweis (© LMOnext) |

### Block `<!-- BEGIN PARTIEN -->` / `<!-- END PARTIEN -->`

Pro Paarung einmal wiederholt.

| Platzhalter | Beschreibung |
|-------------|-------------|
| `{PARTIE_ID}` | Paarungs-ID (data-Attribut) |
| `{DATUM}` | Spieldatum |
| `{HEIM}` | Heimteam-Name |
| `{HEIM_CLASS}` | CSS-Klasse für Heimteam (z.B. fett bei Heimsieg) |
| `{H_TORE}` | Heim-Tore (aktueller Wert im Input-Feld) |
| `{G_TORE}` | Gast-Tore (aktueller Wert im Input-Feld) |
| `{GAST}` | Gastteam-Name |
| `{GAST_CLASS}` | CSS-Klasse für Gastteam |

### Block `<!-- BEGIN INHALT -->` / `<!-- END INHALT -->`

Pro Tabellenzeile einmal wiederholt.

| Platzhalter | Beschreibung |
|-------------|-------------|
| `{PLATZ}` | Tabellenplatz |
| `{TREND}` | Trend-Pfeil (auf/ab/gleich) |
| `{LOGO}` | Team-Logo `<img>` |
| `{TEAM}` | Team-Name |
| `{STRAF_HINWEIS}` | Hinweis auf Strafpunkte (falls vorhanden) |
| `{TEAM_CLASS}` | CSS-Klasse (z.B. Relegationszone) |
| `{SP}` | Anzahl Spiele |
| `{S}` | Siege |
| `{U}` | Unentschieden |
| `{N}` | Niederlagen |
| `{TORE}` | Torverhältnis (geschossen:erhalten) |
| `{DIFF}` | Tordifferenz |
| `{DIFF_CLASS}` | CSS-Klasse (positiv/negativ) |
| `{PKT}` | Punkte |
| `{ROW_STYLE}` | Inline-Style (z.B. Highlight) |
| `{FUSSNOTEN}` | Tabellen-Fußnoten (außerhalb des Blocks) |
