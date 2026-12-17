# Spieltag-Viewer (lmo-viewer)

**Datei:** `addon/spieltag-viewer/lmo-viewer.php`
**Template-Verzeichnis:** `addon/spieltag-viewer/templates/`
**Version:** 3.0.0 · GPL-3.0-only

## Was macht es?

Zeigt Spielübersichten über mehrere Ligen hinweg in einem frei wählbaren Zeitraum an. Zwei Varianten:

- **Variante 1 – Zeitraum (Template `standard`):** Listet alle Spiele der gewählten Ligen in einem Datumsbereich (von/bis) auf. Pro Liga ein Block mit den Spielpaarungen (Datum, Uhrzeit, Heim, Ergebnis, Gast, Logos).
- **Variante 2 – Tages-Kacheln (Template `kacheln`):** Sieben Tages-Kacheln als Navigation, darunter die Spiele des ausgewählten Tages. Pfeile links/rechts blättern um 7 Tage vor/zurück. Per JS vor-geladen, kein Page-Reload beim Tageswechsel.

## Einbindung

### Variante 1 – per include (empfohlen)

```php
<?php
$vw_ligen    = '3,7,12';        // Liga-IDs, Komma-getrennt (Pflicht)
$vw_von      = '01.03.2026';     // optional, Standard: heute-7 Tage
$vw_bis      = '31.03.2026';     // optional, Standard: heute+7 Tage
$vw_template = 'standard';      // optional, Standard: "standard"
include(__DIR__ . '/addon/spieltag-viewer/lmo-viewer.php');
```

### Variante 2 – Kacheln per include

```php
<?php
$vw_ligen    = '3,7,12';
$vw_template = 'kacheln';
$vw_start    = '09.03.2026';     // optional: Startdatum der Kachel-Woche (Standard: aktueller Sonntag)
$vw_tag      = '11.03.2026';     // optional: anfangs ausgewählter Tag (Standard: heute)
include(__DIR__ . '/addon/spieltag-viewer/lmo-viewer.php');
```

### Per URL / IFrame

```
Variante 1: .../lmo-viewer.php?vw_ligen=3,7&vw_von=01.03.2026&vw_bis=31.03.2026
Variante 2: .../lmo-viewer.php?vw_ligen=3,7&vw_template=kacheln
```

```html
<iframe src="https://.../addon-run.php?addon=spieltag-viewer&file=lmo-viewer.php&vw_ligen=3,7&vw_template=kacheln"
        width="100%" height="600" frameborder="0" scrolling="auto"></iframe>
```

## Variablen / Steuerparameter

| Parameter | Typ | Pflicht | Standard | Beschreibung |
|-----------|-----|---------|----------|-------------|
| `vw_ligen` | String (Komma-getrennt) oder Array | **Ja** | — | Liga-IDs, z.B. `'3,7,12'` |
| `vw_template` | String | Nein | `'standard'` | Template-Name: `'standard'` oder `'kacheln'` |
| `vw_von` | String `dd.mm.yyyy` | Nein | heute-7 | Nur Variante 1: Startdatum des Zeitraums |
| `vw_bis` | String `dd.mm.yyyy` | Nein | heute+7 | Nur Variante 1: Enddatum des Zeitraums |
| `vw_start` | String `dd.mm.yyyy` | Nein | aktueller Sonntag | Nur Variante 2: Startdatum der Kachel-Woche |
| `vw_tag` | String `dd.mm.yyyy` | Nein | heute | Nur Variante 2: anfangs ausgewählter Tag |

GET-Parameter haben immer Vorrang vor PHP-Variablen.

## Template-Platzhalter

### Template `standard.tpl.php`

| Platzhalter | Beschreibung |
|-------------|-------------|
| `{VON}` | Startdatum formatiert |
| `{BIS}` | Enddatum formatiert |
| `{LIGA_NAME}` | Name der Liga (im Wiederholungsblock `LIGA`) |
| `{DATUM}` | Spieldatum (im Block `SPIEL`) |
| `{ZEIT}` | Anstoßzeit |
| `{HEIM}` | Heimteam-Name |
| `{HEIM_LOGO}` | Heimteam-Logo `<img>` |
| `{ERGEBNIS}` | Ergebnis (z.B. `2:1` oder `–:–`) |
| `{ZUSATZ}` | Status-Suffix (z.B. "i.V.", "n.V.") |
| `{GAST}` | Gastteam-Name |
| `{GAST_LOGO}` | Gastteam-Logo `<img>` |
| `{COPYRIGHT}` | Copyright-Hinweis (© LMOnext) |

Wiederholungsblöcke: `<!-- BEGIN LIGA -->` / `<!-- END LIGA -->` und `<!-- BEGIN SPIEL -->` / `<!-- END SPIEL -->`

### Template `kacheln.tpl.php`

| Platzhalter | Beschreibung |
|-------------|-------------|
| `{LEFT_URL}` | URL für Pfeil zurück (7 Tage früher) |
| `{RIGHT_URL}` | URL für Pfeil vor (7 Tage später) |
| `{TILES}` | 7 Tages-Kacheln (Wochentag + Datum) |
| `{DAY_BLOCKS}` | Vor-geladene Spielblöcke pro Tag (JS schaltet sichtbar) |
| `{LIGA_NAME}` | Liga-Name (im Block `LIGA`) |
| `{DATUM}` | Spieldatum (im Block `SPIEL`) |
| `{ZEIT}` | Anstoßzeit |
| `{HEIM}` / `{GAST}` | Team-Namen |
| `{HEIM_LOGO}` / `{GAST_LOGO}` | Team-Logos |
| `{ERGEBNIS}` | Ergebnis |
| `{ZUSATZ}` | Status-Suffix |
| `{COPYRIGHT}` | Copyright-Hinweis |
