# All-time table (lmo-ewigetab)

**File:** `addon/ewige-tabelle/lmo-ewigetab.php`
**Service:** `src/Liga/Eternal/EternalTableService.php`
**Template directory:** `addon/ewige-tabelle/templates/`
**Version:** 1.0.1 · GPL-3.0-only

## What does it do?

Two views in one addon:

- **`eternal` (All-time table):** Adds up P/D/L/goals/points per global team across all matchdays of the selected leagues. Sortable by historical original points (`pkt`), always the 2-point system (`pkt2`) or always the 3-point system (`pkt3`). Teams with penalty points get footnotes.
- **`verlauf` (multi-year comparison):** Matrix with one column per season — shows for each team the place/points per season.

## Embedding

### Variant 1 – via include (recommended)

```php
<?php
$ewige_ligas    = '3,5,7';       // league IDs (required), comma or array
$ewige_view     = 'eternal';     // 'eternal' (sum) or 'verlauf' (matrix)
$ewige_template = 'standard';    // optional, default depends on view
$wertung        = 'pkt2';        // optional, only for 'eternal': 'pkt'|'pkt2'|'pkt3'
include(__DIR__ . '/addon/ewige-tabelle/lmo-ewigetab.php');
```

### Variant 2 – via iframe / direct URL

```html
<iframe src="https://.../addon-run.php?addon=ewige-tabelle&file=lmo-ewigetab.php&ewige_ligas=3,5,7&ewige_view=eternal"
        frameborder="0" width="860" height="600" scrolling="auto"></iframe>
```

```
.../lmo-ewigetab.php?ewige_ligas=3,5,7&ewige_view=eternal&wertung=pkt2
.../lmo-ewigetab.php?ewige_ligas=3,5,7&ewige_view=verlauf
```

## Variables / control parameters

| Parameter | Type | Required | Default | Description |
|-----------|-----|---------|----------|-------------|
| `ewige_ligas` | String (comma) or array | **Yes** | — | League IDs, e.g. `'3,5,7'` |
| `ewige_view` | String | No | `'eternal'` | `'eternal'` = All-time table (sum), `'verlauf'` = matrix per season |
| `ewige_template` | String | No | depends on view | Template name without extension. Default: `'standard'` (eternal) or `'matrix'` (verlauf). File under `addon/ewige-tabelle/templates/{name}.tpl.php` |
| `wertung` | String | No | `'pkt'` | Only with `ewige_view='eternal'`: `'pkt'` = historical original points, `'pkt2'` = always 2-point system, `'pkt3'` = always 3-point system |

GET/REQUEST parameters always take precedence over PHP variables.

## Sorting (`eternal` only)

With equal points, ties are broken by:
1. Goal difference (higher first)
2. Goals scored (higher first)
3. Team name alphabetically

## Template placeholders

### Template `standard.tpl.php` (view = eternal)

Repeating block: `<!-- BEGIN Inhalt -->` / `<!-- END Inhalt -->`

| Placeholder | Description |
|-------------|-------------|
| `{RANG}` | Table place |
| `{LOGO}` | Team logo `<img>` |
| `{TEAM}` | Team name |
| `{STRAF_HINWEIS}` | Footnote for penalty points |
| `{SP}` | Total matches |
| `{S}` | Total wins |
| `{U}` | Total draws |
| `{N}` | Total losses |
| `{TORE}` | Goal ratio (scored:conceded) |
| `{DIFF}` | Goal difference |
| `{PKT}` | Points (historical, original system per season) |
| `{PKT2}` | Points (always 2-point system) |
| `{PKT3}` | Points (always 3-point system) |
| `{FUSSNOTEN}` | Penalty point footnotes (outside the block) |
| `{COPYRIGHT}` | Copyright notice (© LMOnext, renderCopyrightNotice) |

### Template `matrix.tpl.php` (view = verlauf)

One team per row, one season per column.

| Placeholder | Description |
|-------------|-------------|
| `{TEAM}` | Team name |
| `{LOGO}` | Team logo |
| `{SAISON_SPALTE}` | Place/points per season (per column) |
| `{COPYRIGHT}` | Copyright notice (© LMOnext, renderCopyrightNotice) |

## Notes

- **Global team ID:** Only works if teams have the same global team ID across several leagues/seasons.
- **Penalty points:** Are taken from the league settings and shown as a footnote. In the all-time table, penalties always apply (also retroactively).
- **Template fallback:** Falls back to the default template for the respective view if the chosen one is not found.
