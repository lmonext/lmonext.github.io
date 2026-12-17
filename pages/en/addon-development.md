# Developing addons

This page is aimed at developers who write their own addon for LMOnext. You need PHP knowledge. If you only want to use addons, read the [Addon manager](#addon-manager).

1. [Structure of an addon](#1-structure-of-an-addon)
2. [The file addon.json](#2-the-file-addon-json)
3. [Language files](#3-language-files)
4. [Hooks](#4-hooks)
5. [Database tables](#5-database-tables)
6. [A minimal example](#6-a-minimal-example)
7. [Packaging and installing](#7-packaging-and-installing)
8. [Standalone entry points](#8-standalone-entry-points)

> **Model:** The [League notes](#addon-liga-notizen) addon is expressly meant as a simple example. Its source code (`lmonext_addon-liga-notizen` on GitHub) shows manifest, handler, view, language files and a hook in a small space.

---

## 1. Structure of an addon

Each addon lives in its own folder under `addon/`. The folder name corresponds to the addon's name. The addon manager searches `addon/` and recognizes every subfolder with a valid `addon.json` as an addon.

```
addon/
└── my-addon/
    ├── addon.json          manifest (required)
    ├── handler_my.php      actions and hook functions
    ├── view_my.php         view in the admin area
    ├── lang/
    │   ├── de.php
    │   └── en.php
    └── CHANGELOG.md        optional
```

The **name** may only consist of lowercase letters, digits, hyphen and underscore (`a-z`, `0-9`, `-`, `_`). The manager rejects other names during installation.

---

## 2. The file addon.json

The manifest describes the addon. The manager reads it on every call.

| Field | Meaning |
|---|---|
| `name` | unique name (required) |
| `version` | version of the addon, format `X.X.X` |
| `type` | `admin` (admin area only), `frontend` (visitor area only), `both` (both) or `standalone` for an addon with its own entry point (see [section 8](#8-standalone-entry-points)). Without a value, `both` applies. |
| `description` | description per language, for example `{ "de": "…", "en": "…" }` |
| `author`, `license`, `homepage`, `icon` | Details for display in the manager. The `homepage` on GitHub (`github.com/owner/repository`) is also used for the update check. |
| `min_core_version` | smallest LMOnext version with which the addon runs. If the core is older, the addon cannot be installed. |
| `dependencies` | list of addons that must be active |
| `admin_handlers` | PHP files that are loaded in the admin area |
| `admin_views` | mapping action → view file, for example `{ "notes": "view_notes.php" }` |
| `admin_nav` | Menu items in the admin area: `action`, `icon`, `label_key` (key from the language file) and `position` (small number = further up) |
| `frontend_handlers`, `frontend_views` | the same for the visitor area |
| `templates_dir` | Folder with the addon's own template files |
| `lang_dir` | Folder of the language files, default `lang/` |
| `db_tables` | Tables of the addon without prefix, see [section 5](#5-database-tables) |
| `hooks` | Hook points into the core, see [section 4](#4-hooks) |
| `standalone_entrypoints` | PHP files that may be called individually |

On **activation**, LMOnext first loads the language files and templates of **all** active addons, then the handler files, and only last registers the hooks. Therefore a hook may point to a function that is in a handler file of the same addon.

---

## 3. Language files

For each language there is a file `lang/de.php`, `lang/en.php` and so on in the addon. Each file returns an array with keys and texts:

```php
<?php
return [
    'nav_my'   => 'My addon',
    'my_title' => 'My addon',
];
```

All languages that LMOnext supports overall are loaded. In the admin area you get a text with `t('key')`, in the visitor area with `tf('key')`. You write placeholders in curly braces (`{liga}`) and fill them via an array.

> **Tip:** Start every key with a prefix of your own (for example `notes_`). If a key is the same, texts of the core take precedence. You can maintain new languages with the [Translator](#addon-translator) addon.

---

## 4. Hooks

Hooks allow your addon to intervene at certain places in the core without the core having to know the addon. In the manifest you enter the event name, the name of a function and optionally a priority:

```json
"hooks": [
    { "event": "liga.deleted", "handler": "myOnLigaDeleted", "priority": 10 }
]
```

The function receives an array and returns it (modified). Handlers with a small priority run first. A hook whose function does not exist is skipped. As a developer you can also register hooks in code with `registerHook()`.

Currently the core offers these hooks:

| Event | Where | Data |
|---|---|---|
| `liga.view_order` | Visitor area, tabs of a league | `order`: list of tabs, add your own names |
| `liga.view_render` | Visitor area | `view`, `liga_id`; return the content of your tab in `inhalt` |
| `liga.tab_labels` | Visitor area | `labels`, `liga_id`: adjust the labels of the tabs |
| `liga.ticker_block` | Visitor area, above the tabs | `liga_id`; output in `html` |
| `liga.compare_icon` | Visitor area, per match | Teams; icon in `html` |
| `liga.compare_modal_assets` | Visitor area | `liga_id`; additional HTML in `html` |
| `liga.h2h_matches`, `liga.h2h_payload` | Visitor area | Data of the team comparison |
| `frontend.home_cards` | Start page | List of cards, each with `html` |
| `admin.spieltag_partie_row` | Admin area, matchday | `partie_id`, `liga_id`, `heim_id`, `gast_id`; own link in `html` |
| `admin.footer` | Admin area | `action` |
| `liga.deleted` | after a league is deleted | `liga_id`, `liga_name` |
| `team.deleted` | after a team is deleted | `team_id` |

With `liga.deleted` and `team.deleted` you clean up your own data that is attached to a league or a team.

---

## 5. Database tables

An addon creates its own tables itself, most simply with `CREATE TABLE IF NOT EXISTS` on first call. You compose the table name with the system's prefix (function `tbl('name')`). Enter the name **without** prefix under `db_tables` in the manifest. The manager then displays the tables, and for a deactivated addon the button appears that deletes this data permanently.

For these names only letters, digits and underscore are allowed. Use prepared statements (`prepare`/`execute`) for all queries.

---

## 6. A minimal example

**addon.json**

```json
{
    "name": "my-addon",
    "version": "1.0.0",
    "type": "admin",
    "description": { "de": "Beispiel", "en": "Example" },
    "author": "Your name",
    "license": "GPL-3.0-only",
    "min_core_version": "1.9.2",
    "dependencies": [],
    "admin_handlers": ["handler_my.php"],
    "admin_views": { "my": "view_my.php" },
    "admin_nav": [
        { "action": "my", "icon": "🧩", "label_key": "nav_my", "position": 60 }
    ],
    "lang_dir": "lang/",
    "db_tables": [],
    "hooks": []
}
```

**view_my.php** (the view that is shown for the action `my`)

```php
<h2><?php echo h(t('my_title')); ?></h2>
```

After copying the folder to `addon/`, the addon appears in the [Addon manager](#addon-manager). After **activating**, the new menu item appears in the admin area.

---

## 7. Packaging and installing

To pass it on, you pack the folder as a ZIP file. Note:

- The `addon.json` may be directly in the main folder or in a subfolder, as with GitHub archives.
- The ZIP may be at most **7 MB** in size.
- Only the file extensions `php`, `json`, `md`, `txt`, `png`, `jpg`, `jpeg`, `gif`, `svg`, `ico`, `webp`, `css` and `js` are allowed, as well as common text files such as `LICENSE` or `README`. Paths with `../` are forbidden.
- During installation, LMOnext checks the content. It rejects packages whose PHP files have syntax errors or contain calls such as `eval`, `exec`, `system`, `shell_exec`, `passthru`, `proc_open` or `popen`. Files under `.github/` with the extension `.yml` or `.yaml` are also not allowed.
- If you replace an existing addon, LMOnext backs up the old version as a ZIP beforehand.
- For **updates via GitHub**, enter the address of your repository under `homepage` and publish versions as a **release**. The manager compares the release version with the installed one.

You can install the package via ZIP upload or from a GitHub address (see [Addon manager](#addon-manager)).

---

## 8. Standalone entry points

Some addons provide files that are also called outside of LMOnext, for example a ticker for external websites. You enter such files under `standalone_entrypoints` in the manifest. Only files listed there can be reached via `addon-run.php?addon=<name>&file=<file>.php`. `addon-run.php` rejects all other files.
