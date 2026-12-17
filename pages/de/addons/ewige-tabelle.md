# Ewige Tabelle (lmo-ewigetab)

**Datei:** `addon/ewige-tabelle/lmo-ewigetab.php`
**Service:** `src/Liga/Eternal/EternalTableService.php`
**Template-Verzeichnis:** `addon/ewige-tabelle/templates/`
**Version:** 1.0.1 · GPL-3.0-only

## Was macht es?

Zwei Ansichten in einem Addon:

- **`eternal` (Ewige Tabelle):** Summiert über alle Spieltage der gewählten Ligen hinweg Sp/U/N/Tore/Punkte je globalem Team. Sortierbar nach historischen Original-Punkten (`pkt`), immer 2-Punkte-System (`pkt2`) oder immer 3-Punkte-System (`pkt3`). Teams mit Strafpunkten bekommen Fußnoten.
- **`verlauf` (Mehrjahres-Vergleich):** Matrix mit einer Spalte pro Saison — zeigt pro Team die Platzierung/Punkte je Spielzeit.

## Einbindung

### Variante 1 – per include (empfohlen)

```php
<?php
$ewige_ligas    = '3,5,7';       // Liga-IDs (Pflicht), Komma oder Array
$ewige_view     = 'eternal';     // 'eternal' (Summe) oder 'verlauf' (Matrix)
$ewige_template = 'standard';    // optional, Standard je nach view
$wertung        = 'pkt2';        // optional, nur für 'eternal': 'pkt'|'pkt2'|'pkt3'
include(__DIR__ . '/addon/ewige-tabelle/lmo-ewigetab.php');
```

### Variante 2 – per IFrame / direkter URL

```html
<iframe src="https://.../addon-run.php?addon=ewige-tabelle&file=lmo-ewigetab.php&ewige_ligas=3,5,7&ewige_view=eternal"
        frameborder="0" width="860" height="600" scrolling="auto"></iframe>
```

```
.../lmo-ewigetab.php?ewige_ligas=3,5,7&ewige_view=eternal&wertung=pkt2
.../lmo-ewigetab.php?ewige_ligas=3,5,7&ewige_view=verlauf
```

## Variablen / Steuerparameter

| Parameter | Typ | Pflicht | Standard | Beschreibung |
|-----------|-----|---------|----------|-------------|
| `ewige_ligas` | String (Komma) oder Array | **Ja** | — | Liga-IDs, z.B. `'3,5,7'` |
| `ewige_view` | String | Nein | `'eternal'` | `'eternal'` = Ewige Tabelle (Summe), `'verlauf'` = Matrix pro Saison |
| `ewige_template` | String | Nein | view-abhängig | Template-Name ohne Endung. Standard: `'standard'` (eternal) bzw. `'matrix'` (verlauf). Datei unter `addon/ewige-tabelle/templates/{name}.tpl.php` |
| `wertung` | String | Nein | `'pkt'` | Nur bei `ewige_view='eternal'`: `'pkt'` = historische Original-Punkte, `'pkt2'` = immer 2-Punkte-System, `'pkt3'` = immer 3-Punkte-System |

GET/REQUEST-Parameter haben immer Vorrang vor PHP-Variablen.

## Sortierung (nur `eternal`)

Bei gleicher Punktezahl wird tie-breakend sortiert nach:
1. Tordifferenz (höher zuerst)
2. Geschossene Tore (höher zuerst)
3. Team-Name alphabetisch

## Template-Platzhalter

### Template `standard.tpl.php` (view = eternal)

Wiederholungsblock: `<!-- BEGIN Inhalt -->` / `<!-- END Inhalt -->`

| Platzhalter | Beschreibung |
|-------------|-------------|
| `{RANG}` | Tabellenplatz |
| `{LOGO}` | Team-Logo `<img>` |
| `{TEAM}` | Team-Name |
| `{STRAF_HINWEIS}` | Fußnote bei Strafpunkten |
| `{SP}` | Spiele gesamt |
| `{S}` | Siege gesamt |
| `{U}` | Unentschieden gesamt |
| `{N}` | Niederlagen gesamt |
| `{TORE}` | Torverhältnis (geschossen:erhalten) |
| `{DIFF}` | Tordifferenz |
| `{PKT}` | Punkte (historisch, Original-System je Saison) |
| `{PKT2}` | Punkte (immer 2-Punkte-System) |
| `{PKT3}` | Punkte (immer 3-Punkte-System) |
| `{FUSSNOTEN}` | Strafpunkt-Fußnoten (außerhalb des Blocks) |
| `{COPYRIGHT}` | Copyright-Hinweis (© LMOnext, renderCopyrightNotice) |

### Template `matrix.tpl.php` (view = verlauf)

Pro Zeile ein Team, pro Spalte eine Saison.

| Platzhalter | Beschreibung |
|-------------|-------------|
| `{TEAM}` | Team-Name |
| `{LOGO}` | Team-Logo |
| `{SAISON_SPALTE}` | Platzierung/Punkte je Saison (pro Spalte) |
| `{COPYRIGHT}` | Copyright-Hinweis (© LMOnext, renderCopyrightNotice) |

## Hinweise

- **Globale Team-ID:** Funktioniert nur, wenn Teams über mehrere Ligen/Saisons dieselbe globale Team-ID haben.
- **Strafpunkte:** Werden aus den Liga-Einstellungen übernommen und als Fußnote angezeigt. Bei der ewigen Tabelle greifen Strafen immer (auch rückwirkend).
- **Template-Fallback:** Fällt zurück auf das Standard-Template für die jeweilige View, wenn das gewählte nicht gefunden wird.
