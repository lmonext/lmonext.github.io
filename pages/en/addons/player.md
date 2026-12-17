# Player statistics (Player)

**Addon:** `lmonext_addon-player` · GPL-3.0-only

## What does it do?

**Player** adds a freely configurable **player statistic per league** to LMOnext (top scorers, cards, appearances, scorer points, etc.). You decide which columns exist and which values you maintain. Visitors see the statistic as a separate tab of the league.

The addon used to be part of the core package and is the successor of the old LMO addon "Player statistics".

## Installation

Install and activate it in the admin area under **Addons**. The addon creates the database tables itself on first call. When uninstalling, you can have the addon's data deleted as well.

For the **link label as tab name**, the core must call the hook `liga.tab_labels` (core from `RenderViewsTrait.php` 1.42.0). With older cores everything else works, only the tab name stays "Player statistics".

## Usage

1. Open a league and click **Player statistics** (only visible while the addon is active).
2. **Create columns**, e.g. *Club*, *Goals*, *Matches*, *Goals/match*.
3. **Add players** and **enter values**. Formula columns are recalculated after every change.
4. Under **Configuration** set sorting, page size and display.

## Column types and roles

| Type | Meaning |
|---|---|
| Numbers | numeric value, sortable |
| Text | free text |
| Formula | calculated from other columns, e.g. `Tore/Spiele` or `ROUND(Tore/Spiele,2)` |

Formulas support `+ − * /`, parentheses, numbers, column names as well as `MIN`, `MAX` and `ROUND`. A division by 0 gives 0. `eval()` is not used.

Each column also has a **role**: *normal*, *club* (assignment to a team of the league) or *player link* (link to an external player profile).

## Configuration per league

- **Display per page** (0 = all)
- **Link label** – replaces the tab name (default: "Player statistics")
- **Pre-sorting** for visitors (column) and **sort direction** (descending or ascending)
- Show or hide **zero values**
- **Display by club** with club filter
- **Extra sort column**

In the visitor view the columns can be sorted; with many players, results are paged over several pages.

## Photos and column headings as graphics

For a player you can upload a **photo** (JPG, PNG, GIF, SVG). If the folder `assets/addon/player/` contains a graphic with exactly the name of a column (e.g. `Tore.png`), it is displayed in the visitor view instead of the column text.

## Import from the old LMO

An old statistic (`.stat` file, optionally with the associated `.cfg`) can be imported. The separators `§`, `|` and `#` are recognized automatically. Club names that only resemble an existing team are assigned in a review view.

> **Caution:** The import is only possible into a league for which no column has been created yet. It replaces the complete existing player statistic of this league.
