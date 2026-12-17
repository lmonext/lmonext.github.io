# Mini-Next (lmo-mininext)

**File:** `addon/mini-tabelle/lmo-mininext.php`
**Template directory:** `addon/mini-tabelle/templates/`
**Version:** 1.0.2 · GPL-3.0-only

## What does it do?

Shows the next (or most recently played) match of a team — with countdown, opponent, result and record of the last encounters. Ideal as a compact box for a sidebar or iframe. Additionally shows the form of the last 5 matches (win/draw/loss) as colored bars.

## Embedding

### Variant 1 – via include (recommended)

```php
<?php
$mini_liga     = 3;            // league ID (required)
$mini_a        = null;         // team ID of team A; empty = favorite team
$mini_b        = null;         // team ID of team B; empty = next opponent (auto)
$mini_template = 'mininext';  // template from /addon/mini-tabelle/templates/{name}.tpl.php
include(__DIR__ . '/addon/mini-tabelle/lmo-mininext.php');
```

### Variant 2 – via iframe / direct URL

```html
<iframe src="https://.../addon-run.php?addon=mini-tabelle&file=lmo-mininext.php&mini_liga=3"
        frameborder="0" width="220" height="420" scrolling="no"></iframe>
```

## Variables / control parameters

| Parameter | Type | Required | Default | Description |
|-----------|-----|---------|----------|-------------|
| `mini_liga` | int | **Yes** | — | League ID |
| `mini_a` | int | No | favorite team | Team ID of team A. Empty = favorite team stored in the league (league settings → Basic values) |
| `mini_b` | int | No | automatic | Team ID of team B (fixed opponent). Empty = determined automatically from the next/last match found for team A |
| `mini_template` | String | No | `'mininext'` | Template name without extension, file under `addon/mini-tabelle/templates/{name}.tpl.php` |

GET parameters always take precedence over PHP variables.

## Template placeholders

Template: `mininext.tpl.php` — uses `<!--Placeholder-->` (HTML comment style).

### Global placeholders

| Placeholder | Description |
|-------------|-------------|
| `<!--gameTxt-->` | Heading (e.g. "Next match") |
| `<!--countDown-->` | Countdown to kick-off (e.g. "in 3 days") |
| `<!--gameDate-->` | Match date |
| `<!--gameTime-->` | Kick-off time |
| `<!--homeName-->` | Home team name |
| `<!--guestName-->` | Away team name |
| `<!--imgHomeBig-->` | Home team logo (large) |
| `<!--imgGuestBig-->` | Away team logo (large) |
| `<!--homeTore-->` | Home goals |
| `<!--guestTore-->` | Away goals |
| `<!--gameNote-->` | Match note (e.g. "Postponed") |
| `<!--matchesTxt-->` | Heading of the record block |
| `<!--winCount-->` | Number of wins |
| `<!--drawCount-->` | Number of draws |
| `<!--lostCount-->` | Number of losses |
| `<!--winTxt-->` | Label "Wins" |
| `<!--drawTxt-->` | Label "Draws" |
| `<!--lostTxt-->` | Label "Losses" |
| `<!--winWidth-->` | Bar width wins (px) |
| `<!--drawWidth-->` | Bar width draws (px) |
| `<!--lostWidth-->` | Bar width losses (px) |
| `<!--ligaDatum-->` | Date of the table state (footer) |
| `<!--Copyright-->` | Copyright notice (© LMOnext, renderCopyrightNotice) |

### Block `<!-- BEGIN matches -->` / `<!-- END matches -->`

Repeated once per past encounter.

| Placeholder | Description |
|-------------|-------------|
| `<!--date-->` | Date of the encounter |
| `<!--hTore-->` | Home goals |
| `<!--gTore-->` | Away goals |
| `<!--where-->` | Venue (H/A) |
| `<!--matchingName-->` | Opponent name |
| `<!--class-->` | CSS class (`win`, `draw`, `lost`) |

### Block `<!-- BEGIN previous -->` / `<!-- END previous -->`

Shows the most recently played match if the next one is still pending. Same placeholders with the prefix `previous_`:

| Placeholder | Description |
|-------------|-------------|
| `<!--previous_gameTxt-->` | Heading "Last match" |
| `<!--previous_gameDate-->` | Date |
| `<!--previous_gameTime-->` | Time |
| `<!--previous_imgHomeSmall-->` | Home team logo (small) |
| `<!--previous_imgGuestSmall-->` | Away team logo (small) |
| `<!--previous_homeName-->` | Home team name |
| `<!--previous_guestName-->` | Away team name |
| `<!--previous_hTore-->` | Home goals |
| `<!--previous_gTore-->` | Away goals |
