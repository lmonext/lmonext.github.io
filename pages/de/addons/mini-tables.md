# Mini-Tabelle (lmo-minitab)

**Datei:** `addon/mini-tabelle/lmo-minitab.php`
**Template-Verzeichnis:** `addon/mini-tabelle/templates/`
**Version:** 1.2.2 · GPL-3.0-only

## Was macht es?

Zeigt einen kleinen Tabellenausschnitt (Ausschnitt um einen bestimmten Platz oder die Lieblingsmannschaft). Ideal als schmale Box für eine Sidebar oder IFrame-Einbindung. Komplett ohne JavaScript, reines HTML/CSS.

## Einbindung

### Variante 1 – per include (empfohlen)

```php
<?php
$mini_liga     = 3;          // Liga-ID (Pflicht)
$mini_platz    = null;       // Zentrum des Ausschnitts; leer = Lieblingsmannschaft
$mini_ueber    = 3;          // Plätze über dem Zentrum
$mini_unter    = 2;          // Plätze unter dem Zentrum
$mini_template = 'standard'; // Template aus /addon/mini-tabelle/templates/{name}.tpl.php
include(__DIR__ . '/addon/mini-tabelle/lmo-minitab.php');
```

### Variante 2 – per IFrame / direkter URL

```html
<iframe src="https://.../addon-run.php?addon=mini-tabelle&file=lmo-minitab.php&mini_liga=3&mini_ueber=3&mini_unter=2"
        frameborder="0" width="220" height="260" scrolling="no"></iframe>
```

## Variablen / Steuerparameter

| Parameter | Typ | Pflicht | Standard | Beschreibung |
|-----------|-----|---------|----------|-------------|
| `mini_liga` | int | **Ja** | — | Liga-ID |
| `mini_platz` | int | Nein | Lieblingsmannschaft | Tabellenplatz, um den herum der Ausschnitt zentriert wird. Leer/0 = um die Lieblingsmannschaft der Liga zentrieren |
| `mini_ueber` | int | Nein | `2` | Anzahl Plätze oberhalb des Zentrums |
| `mini_unter` | int | Nein | `2` | Anzahl Plätze unterhalb des Zentrums |
| `mini_template` | String | Nein | `'standard'` | Template-Name ohne Endung, Datei unter `addon/mini-tabelle/templates/{name}.tpl.php` |

GET-Parameter haben immer Vorrang vor PHP-Variablen.

## Template-Platzhalter

Template: `standard.tpl.php` — nutzt `<!--Platzhalter-->` (HTML-Kommentar-Stil).

Wiederholungsblock: `<!-- BEGIN Inhalt -->` / `<!-- END Inhalt -->`

| Platzhalter | Beschreibung |
|-------------|-------------|
| `<!--Platz-->` | Tabellenplatz |
| `<!--Logo-->` | Team-Logo `<img>` |
| `<!--Team-->` | Team-Name (kurz) |
| `<!--TeamLang-->` | Team-Name (lang, im `title`-Attribut) |
| `<!--Tordifferenz-->` | Tordifferenz |
| `<!--Punkte-->` | Punkte |
| `<!--Class-->` | CSS-Klasse der Zeile (z.B. `mini-fav` für Lieblingsmannschaft) |
| `<!--Style-->` | Inline-Style (z.B. Highlight) |
| `<!--Link-->` | Link zur vollen Tabelle (in der Caption) |
| `<!--Tabelle-->` | Liga-Name (in der Caption) |
| `<!--ligaDatum-->` | Datum des Tabellenstands (Footer) |
| `<!--Copyright-->` | Copyright-Hinweis (© LMOnext, renderCopyrightNotice) |
