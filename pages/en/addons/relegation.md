# Relegation (lmo-relegation)

**File:** `addon/relegation/lmo-relegation.php`
**Template directory:** `addon/relegation/templates/`
**Version:** 1.0.0 · GPL-3.0-only

## What does it do?

Shows the current table situation around a relegation play-off between two leagues: in the upper league the places around the relegation play-off position, in the lower league the places around the promotion play-off position, and in between two notice banners with the teams concerned.

A pure snapshot based on the current table standings — the result of a real play-off match that may already have been played or is still to come is not taken into account (the system has no concept of a relegation match), hence the deliberately neutral wording ("plays a play-off for …").

## Embedding

### Variant 1 – via include (recommended)

```php
<?php
$rl_ligen = '3,7';       // league IDs: "upper league,lower league" (required)
$rl_rang_oben  = 16;       // optional: relegation play-off position in the upper league
$rl_rang_unten = 3;        // optional: promotion play-off position in the lower league
$rl_count      = 2;        // optional: number of places above/below the position
$rl_template   = 'standard';  // optional: template name (default: "standard")
include(__DIR__ . '/addon/relegation/lmo-relegation.php');
```

### Variant 2 – via direct URL / iframe

```html
<iframe src="https://.../addon-run.php?addon=relegation&file=lmo-relegation.php&rl_ligen=3,7"
        frameborder="0" width="900" height="900" scrolling="auto"></iframe>
```

```
.../lmo-relegation.php?rl_ligen=3,7&rl_rang_oben=16&rl_rang_unten=3&rl_count=2
```

## Variables / control parameters

| Parameter | Type | Required | Default | Description |
|-----------|-----|---------|----------|-------------|
| `rl_ligen` | String (comma-separated) | **Yes** | — | Two league IDs: `"upper league,lower league"`, e.g. `'3,7'` (league 3 = higher tier, league 7 = lower tier) |
| `rl_rang_oben` | int | No | automatic | Table position in the upper league for the relegation play-off. If omitted: position = total teams − AB (Admin → League settings → Table, field "AB" = fixed relegated teams). Example: 18 teams, AB=2 → position 16 |
| `rl_rang_unten` | int | No | automatic | Table position in the lower league for the promotion play-off. If omitted: position = CL+1 (field "CL" = direct promoted teams). Example: CL=2 → position 3 |
| `rl_count` | int | No | `2` | Number of places that are additionally shown above/below the respective play-off position |
| `rl_template` | String | No | `'standard'` | Template name (without extension), the file must be under `addon/relegation/templates/{name}.tpl.php` |

GET/REQUEST parameters always take precedence over PHP variables.

## Automatic position determination

If `rl_rang_oben` or `rl_rang_unten` are not set, the positions are determined from the league settings:

- **Upper league (`rl_rang_oben`):** position = total teams − AB. The place directly above the fixed relegated teams. Example: 18 teams, AB=2 → play-off position 16 (places 17 and 18 are relegated directly).
- **Lower league (`rl_rang_unten`):** position = CL+1. The place directly after the directly promoted teams. Example: CL=2 → play-off position 3 (places 1 and 2 are promoted directly).

## Template placeholders

Template: `standard.tpl.php`

### Global placeholders

| Placeholder | Description |
|-------------|-------------|
| `{LIGA_OBEN_NAME}` | Name of the upper league |
| `{LIGA_UNTEN_NAME}` | Name of the lower league |
| `{BANNER_ABSTIEG}` | Notice banner relegation play-off (which team plays the play-off) |
| `{BANNER_AUFSTIEG}` | Notice banner promotion play-off (which team plays the play-off) |
| `{COPYRIGHT}` | Copyright notice (© LMOnext) |

### Block `<!-- BEGIN BOX_OBEN -->` / `<!-- END BOX_OBEN -->`

Repeated once per table place in the upper league (position ± `rl_count`).

| Placeholder | Description |
|-------------|-------------|
| `{PLATZ}` | Table place |
| `{PLATZ_LABEL}` | Label ("Place" / "Rank") |
| `{BOX_CLASS}` | CSS class (e.g. `rl-relegation` for the play-off position) |
| `{HEADER_STYLE}` | Inline style for the header row (highlight) |
| `{LOGO}` | Team logo `<img>` |
| `{ARROW}` | Arrow indicator (up/down/play-off) |
| `{TEAM}` | Team name |
| `{PKT}` | Points |

### Block `<!-- BEGIN BOX_UNTEN -->` / `<!-- END BOX_UNTEN -->`

Repeated once per table place in the lower league (position ± `rl_count`).

Same placeholders as `BOX_OBEN`.
