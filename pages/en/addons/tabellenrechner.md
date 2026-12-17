# Table calculator (lmo-tabellenrechner)

**File:** `addon/tabellenrechner/lmo-tabellenrechner.php`
**Template directory:** `addon/tabellenrechner/templates/`
**Version:** 1.0.6 · GPL-3.0-only

## What does it do?

A "what-if" tool: Shows the selected matchday with all pairings and the current table below it. The visitor can enter results (without saving), and the table is recalculated live via AJAX. When switching the matchday, results already entered are preserved (JS cache, no page reload). Up/down arrows next to each input field allow convenient incrementing with a mouse click.

## Embedding

### Variant 1 – via include (recommended)

```php
<?php
$tr_liga = 3;       // league ID (required)
$tr_nr   = 15;       // optional: matchday number (default: last matchday with results)
$tr_template = 'standard';  // optional: template name (default: "standard")
include(__DIR__ . '/addon/tabellenrechner/lmo-tabellenrechner.php');
```

### Variant 2 – via direct URL / iframe

```html
<iframe src="https://.../addon-run.php?addon=tabellenrechner&file=lmo-tabellenrechner.php&tr_liga=3"
        frameborder="0" width="860" height="700" scrolling="auto"></iframe>
```

```
.../lmo-tabellenrechner.php?tr_liga=3&tr_nr=15&tr_template=standard
```

## Variables / control parameters

| Parameter | Type | Required | Default | Description |
|-----------|-----|---------|----------|-------------|
| `tr_liga` | int | **Yes** | — | League ID |
| `tr_nr` | int | No | last matchday with results | Matchday number |
| `tr_template` | String | No | `'standard'` | Template name (without extension), the file must be under `addon/tabellenrechner/templates/{name}.tpl.php` |

GET parameters always take precedence over PHP variables.

## AJAX endpoints

The addon uses two internal AJAX endpoints (same file, controlled via `?ajax=`):

| Endpoint | Parameters | Return |
|----------|-----------|----------|
| `?ajax=recalc` | `tr_liga`, matchday + results as POST | Recalculated table (HTML) |
| `?ajax=spieltag` | `tr_liga`, `tr_nr` | Pairings of the matchday (HTML) |

## Template placeholders

Template: `standard.tpl.php` — uses `{PLACEHOLDER}` (curly braces, no HTML comments).

### Global placeholders

| Placeholder | Description |
|-------------|-------------|
| `{LIGA_NAME}` | Name of the league |
| `{TR_INFO}` | Info text (matchday, date etc.) |
| `{SPIELTAG_NAV}` | Matchday navigation (dropdown or arrows) |
| `{RESET_LABEL}` | Label of the reset button |
| `{COPYRIGHT}` | Copyright notice (© LMOnext) |

### Block `<!-- BEGIN PARTIEN -->` / `<!-- END PARTIEN -->`

Repeated once per pairing.

| Placeholder | Description |
|-------------|-------------|
| `{PARTIE_ID}` | Pairing ID (data attribute) |
| `{DATUM}` | Match date |
| `{HEIM}` | Home team name |
| `{HEIM_CLASS}` | CSS class for the home team (e.g. bold on a home win) |
| `{H_TORE}` | Home goals (current value in the input field) |
| `{G_TORE}` | Away goals (current value in the input field) |
| `{GAST}` | Away team name |
| `{GAST_CLASS}` | CSS class for the away team |

### Block `<!-- BEGIN INHALT -->` / `<!-- END INHALT -->`

Repeated once per table row.

| Placeholder | Description |
|-------------|-------------|
| `{PLATZ}` | Table place |
| `{TREND}` | Trend arrow (up/down/equal) |
| `{LOGO}` | Team logo `<img>` |
| `{TEAM}` | Team name |
| `{STRAF_HINWEIS}` | Note on penalty points (if any) |
| `{TEAM_CLASS}` | CSS class (e.g. relegation zone) |
| `{SP}` | Number of matches |
| `{S}` | Wins |
| `{U}` | Draws |
| `{N}` | Losses |
| `{TORE}` | Goal ratio (scored:conceded) |
| `{DIFF}` | Goal difference |
| `{DIFF_CLASS}` | CSS class (positive/negative) |
| `{PKT}` | Points |
| `{ROW_STYLE}` | Inline style (e.g. highlight) |
| `{FUSSNOTEN}` | Table footnotes (outside the block) |
