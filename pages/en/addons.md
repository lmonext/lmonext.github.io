# Addons

Addons extend LMOnext with additional functions. The **addon manager** in the admin area (menu **Addons**) installs official addons with one click directly from GitHub and points out updates. Details are in the chapter [Addon manager](#addon-manager).

---

## Official addons

| Addon | Function |
|---|---|
| [All-time table](#addon-ewige-tabelle) | Table across several seasons |
| [Mini table](#addon-mini-tables) | Compact table for embedding |
| [Mini-Next](#addon-mininext) | "Next match" widget for embedding |
| [Player statistics (Player)](#addon-player) | Player statistics with photo upload and import from the old LMO |
| [Relegation](#addon-relegation) | Relegation matches between leagues |
| [Table calculator](#addon-tabellenrechner) | Simulate what-if results |
| [Prediction game](#addon-tipp) | Prediction game with registration, ranking, joker and statistics |
| [Team comparison](#addon-teamvergleich) | all previous encounters of two teams across all seasons |
| [News ticker](#addon-ticker) | Scrolling banner with text or results, also for other websites |
| [League notes](#addon-liga-notizen) | Notes per league in the admin area |
| [Team notes](#addon-team-notizen) | Club info and coach history per team |
| [League classes and records](#addon-liga-klassen-rekorde) | List of champions and record matches across several seasons |
| [Translator](#addon-translator) | Edit language files, translate with DeepL |
| [PDF export](#addon-pdf-export) | PDF for results, table, fixtures and team comparison |
| [Template Studio](#addon-template-studio) | Design templates in the browser (freeware) |
| [Viewer](#addon-viewer) | Match overviews across several leagues |

---

## Embedding addons in other websites

Some addons show their content not only in LMOnext itself, but can also be built into **other websites**, for example the club website. There are two ways:

| Way | When | Principle |
|---|---|---|
| **via `include`** | PHP runs on the target page (recommended) | The target page includes the addon's PHP file via the **file path**. |
| **via `iframe`** | Target page without PHP, for example a website builder | You embed the address of the addon as a frame. |

These addons can be embedded, each with its own parameters and examples:

| Addon | Description |
|---|---|
| [All-time table](#addon-ewige-tabelle) | All-time table across several seasons |
| [Mini table](#addon-mini-tables) | small table excerpt |
| [Mini-Next](#addon-mininext) | next match of a team |
| [Relegation](#addon-relegation) | Relegation matches |
| [Viewer](#addon-viewer) | Match overview of several leagues |
| [League classes and records](#addon-liga-klassen-rekorde) | List of champions and records |
| [News ticker](#addon-ticker) | Scrolling banner for other sites |

> **Important:** Always include files via `include` using the **file path** on the server, not via an internet address (`include("https://…")`). Otherwise the addon cannot access the database. When using `iframe`, the address and its parameters must be correct; the exact form is given with each addon.

### What the iframe call looks like

The iframe call works for all the addons mentioned (and also for the table calculator and the team notes) via the central entry point `addon-run.php` in the LMOnext main folder:

```html
<iframe src="https://www.example.org/lmonext/addon-run.php?addon=mini-tabelle&file=lmo-minitab.php&mini_liga=3"
        frameborder="0" width="220" height="260" scrolling="no"></iframe>
```

- `addon` is the **folder name** of the addon under `addon/` (e.g. `mini-tabelle`, `spieltag-viewer`, `ewige-tabelle`).
- `file` is the addon's file. Only files that the addon releases in its `addon.json` under `standalone_entrypoints` are allowed.
- All further details (e.g. `mini_liga=3`) are the parameters of the respective addon.

A **direct call** of the PHP file, such as `…/addon/mini-tabelle/lmo-minitab.php?mini_liga=3`, is blocked for security reasons (the server answers with "403 Forbidden"). The addon must also be **active**.
