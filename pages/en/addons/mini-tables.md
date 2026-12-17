# Mini table (lmo-minitab)

**File:** `addon/mini-tabelle/lmo-minitab.php`
**Template directory:** `addon/mini-tabelle/templates/`
**Version:** 1.2.2 · GPL-3.0-only

## What does it do?

Shows a small table excerpt (excerpt around a certain place or the favorite team). Ideal as a narrow box for a sidebar or iframe embedding. Completely without JavaScript, pure HTML/CSS.

## Embedding

### Variant 1 – via include (recommended)

```php
<?php
$mini_liga     = 3;          // league ID (required)
$mini_platz    = null;       // center of the excerpt; empty = favorite team
$mini_ueber    = 3;          // places above the center
$mini_unter    = 2;          // places below the center
$mini_template = 'standard'; // template from /addon/mini-tabelle/templates/{name}.tpl.php
include(__DIR__ . '/addon/mini-tabelle/lmo-minitab.php');
```

### Variant 2 – via iframe / direct URL

```html
<iframe src="https://.../addon-run.php?addon=mini-tabelle&file=lmo-minitab.php&mini_liga=3&mini_ueber=3&mini_unter=2"
        frameborder="0" width="220" height="260" scrolling="no"></iframe>
```

## Variables / control parameters

| Parameter | Type | Required | Default | Description |
|-----------|-----|---------|----------|-------------|
| `mini_liga` | int | **Yes** | — | League ID |
| `mini_platz` | int | No | favorite team | Table place around which the excerpt is centered. Empty/0 = center around the league's favorite team |
| `mini_ueber` | int | No | `2` | Number of places above the center |
| `mini_unter` | int | No | `2` | Number of places below the center |
| `mini_template` | String | No | `'standard'` | Template name without extension, file under `addon/mini-tabelle/templates/{name}.tpl.php` |

GET parameters always take precedence over PHP variables.

## Template placeholders

Template: `standard.tpl.php` — uses `<!--Placeholder-->` (HTML comment style).

Repeating block: `<!-- BEGIN Inhalt -->` / `<!-- END Inhalt -->`

| Placeholder | Description |
|-------------|-------------|
| `<!--Platz-->` | Table place |
| `<!--Logo-->` | Team logo `<img>` |
| `<!--Team-->` | Team name (short) |
| `<!--TeamLang-->` | Team name (long, in the `title` attribute) |
| `<!--Tordifferenz-->` | Goal difference |
| `<!--Punkte-->` | Points |
| `<!--Class-->` | CSS class of the row (e.g. `mini-fav` for the favorite team) |
| `<!--Style-->` | Inline style (e.g. highlight) |
| `<!--Link-->` | Link to the full table (in the caption) |
| `<!--Tabelle-->` | League name (in the caption) |
| `<!--ligaDatum-->` | Date of the table state (footer) |
| `<!--Copyright-->` | Copyright notice (© LMOnext, renderCopyrightNotice) |
