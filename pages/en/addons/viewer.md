# Matchday viewer (lmo-viewer)

**File:** `addon/spieltag-viewer/lmo-viewer.php`
**Template directory:** `addon/spieltag-viewer/templates/`
**Version:** 3.0.0 · GPL-3.0-only

## What does it do?

Shows match overviews across several leagues in a freely selectable period. Two variants:

- **Variant 1 – period (template `standard`):** Lists all matches of the selected leagues in a date range (from/to). One block per league with the pairings (date, time, home, result, away, logos).
- **Variant 2 – day tiles (template `kacheln`):** Seven day tiles as navigation, below them the matches of the selected day. Arrows left/right page 7 days forward/back. Preloaded via JS, no page reload when changing the day.

## Embedding

### Variant 1 – via include (recommended)

```php
<?php
$vw_ligen    = '3,7,12';        // league IDs, comma-separated (required)
$vw_von      = '01.03.2026';     // optional, default: today-7 days
$vw_bis      = '31.03.2026';     // optional, default: today+7 days
$vw_template = 'standard';      // optional, default: "standard"
include(__DIR__ . '/addon/spieltag-viewer/lmo-viewer.php');
```

### Variant 2 – tiles via include

```php
<?php
$vw_ligen    = '3,7,12';
$vw_template = 'kacheln';
$vw_start    = '09.03.2026';     // optional: start date of the tile week (default: current Sunday)
$vw_tag      = '11.03.2026';     // optional: day selected initially (default: today)
include(__DIR__ . '/addon/spieltag-viewer/lmo-viewer.php');
```

### Via URL / iframe

```
Variant 1: .../lmo-viewer.php?vw_ligen=3,7&vw_von=01.03.2026&vw_bis=31.03.2026
Variant 2: .../lmo-viewer.php?vw_ligen=3,7&vw_template=kacheln
```

```html
<iframe src="https://.../addon-run.php?addon=spieltag-viewer&file=lmo-viewer.php&vw_ligen=3,7&vw_template=kacheln"
        width="100%" height="600" frameborder="0" scrolling="auto"></iframe>
```

## Variables / control parameters

| Parameter | Type | Required | Default | Description |
|-----------|-----|---------|----------|-------------|
| `vw_ligen` | String (comma-separated) or array | **Yes** | — | League IDs, e.g. `'3,7,12'` |
| `vw_template` | String | No | `'standard'` | Template name: `'standard'` or `'kacheln'` |
| `vw_von` | String `dd.mm.yyyy` | No | today-7 | Variant 1 only: start date of the period |
| `vw_bis` | String `dd.mm.yyyy` | No | today+7 | Variant 1 only: end date of the period |
| `vw_start` | String `dd.mm.yyyy` | No | current Sunday | Variant 2 only: start date of the tile week |
| `vw_tag` | String `dd.mm.yyyy` | No | today | Variant 2 only: day selected initially |

GET parameters always take precedence over PHP variables.

## Template placeholders

### Template `standard.tpl.php`

| Placeholder | Description |
|-------------|-------------|
| `{VON}` | Start date formatted |
| `{BIS}` | End date formatted |
| `{LIGA_NAME}` | Name of the league (in the repeating block `LIGA`) |
| `{DATUM}` | Match date (in the block `SPIEL`) |
| `{ZEIT}` | Kick-off time |
| `{HEIM}` | Home team name |
| `{HEIM_LOGO}` | Home team logo `<img>` |
| `{ERGEBNIS}` | Result (e.g. `2:1` or `–:–`) |
| `{ZUSATZ}` | Status suffix (e.g. "a.e.t.") |
| `{GAST}` | Away team name |
| `{GAST_LOGO}` | Away team logo `<img>` |
| `{COPYRIGHT}` | Copyright notice (© LMOnext) |

Repeating blocks: `<!-- BEGIN LIGA -->` / `<!-- END LIGA -->` and `<!-- BEGIN SPIEL -->` / `<!-- END SPIEL -->`

### Template `kacheln.tpl.php`

| Placeholder | Description |
|-------------|-------------|
| `{LEFT_URL}` | URL for the back arrow (7 days earlier) |
| `{RIGHT_URL}` | URL for the forward arrow (7 days later) |
| `{TILES}` | 7 day tiles (weekday + date) |
| `{DAY_BLOCKS}` | Preloaded match blocks per day (JS makes them visible) |
| `{LIGA_NAME}` | League name (in the block `LIGA`) |
| `{DATUM}` | Match date (in the block `SPIEL`) |
| `{ZEIT}` | Kick-off time |
| `{HEIM}` / `{GAST}` | Team names |
| `{HEIM_LOGO}` / `{GAST_LOGO}` | Team logos |
| `{ERGEBNIS}` | Result |
| `{ZUSATZ}` | Status suffix |
| `{COPYRIGHT}` | Copyright notice |
