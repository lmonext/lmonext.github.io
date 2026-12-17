# Team notes

**Addon:** `lmonext_addon-team-notizen` · Menu item **Team notes** 📋 in the admin area

## What does it do?

The addon adds **club info** to each team: founding, stadium, club colors, homepage, honors, a description text and the **coach history**. The information can be displayed in the visitor area.

## Maintenance in the admin area

1. Open **Team notes** and choose a **team**.
2. Enter the **master data**: founding, stadium, club colors, homepage, **honors** (one entry per line) and an **info / description**. Save with **Save master data**.
3. Maintain the **coach history**: name, **From**, **To** (empty means "current") and an optional note. Coaches can be edited and deleted.

If a team is deleted, the addon also removes its notes.

## Display for visitors

The team info is a standalone page that you embed on your own websites, in two ways:

**Via `include`:**

```php
<?php
$team_id = 5;
include('/path/to/LMOnext/addon/team-notizen/lmo-teaminfo.php');
?>
```

**Via `iframe`:**

```html
<iframe src="https://www.example.org/lmonext/addon-run.php?addon=team-notizen&file=lmo-teaminfo.php&team_id=5"
        width="100%" height="600"></iframe>
```

You find a team's ID in the list under [Teams (global)](#teams). The display is divided into **About the club**, **Honors** and **Coach history**. With the parameter `teaminfo_template` you can choose a different template for the display (default: `standard`).
