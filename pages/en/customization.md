# Customization and templates

1. [How templates work](#1-how-templates-work)
2. [Bundled templates](#2-bundled-templates)
3. [Choosing a template](#3-choosing-a-template)
4. [Creating your own template](#4-creating-your-own-template)
5. [Placeholders](#5-placeholders)

---

## 1. How templates work

The appearance of the visitor area is contained in **templates**, similar to the old LMO. A template is a folder under `template/<name>/` with these files:

| File | Content |
|---|---|
| `template.json` | Name and description for the selection in the admin area |
| `layout.tpl.php` | HTML skeleton of the whole page |
| `<page>.tpl.php` | Content of a page, e.g. `home.tpl.php` and `liga.tpl.php` |
| `partials/` | recurring building blocks such as table rows |

The template files contain **only HTML and CSS** plus placeholders of the form `<!--Placeholder-->`. The logic (loops, conditions, database access) is in the program. This lets you change the design without writing PHP.

---

## 2. Bundled templates

| Template | Description |
|---|---|
| **default** | Standard design with all pages |
| **matchday** | independent, modern design in the style of a scoreboard with its own layout |
| **colored** | colorful design without a header graphic |
| **dark** | dark design |
| **light** | light design |

`colored`, `dark` and `light` only bring their own layout. All other pages are taken from the default template.

---

## 3. Choosing a template

Under **Settings → Display/appearance** you choose the **active template**. If you switch on **Allow visitors to switch the template**, a dropdown appears for visitors. Their choice applies only to their own session.

---

## 4. Creating your own template

> **Without file access:** The [Template Studio](#addon-template-studio) addon creates and edits templates directly in the browser.

1. Create the folder `template/<new-name>/`.
2. Create the file `template.json` in it, for example:
   ```json
   {
     "name": "My design",
     "description": "Short description"
   }
   ```
3. Copy `layout.tpl.php`, the page files and `partials/` from `template/default/` and change HTML and CSS as you like. The placeholder names stay the same.
4. The template automatically appears in the selection in the admin area.

If a page is missing in your template, it is taken from the default template. So often your own `layout.tpl.php` is enough.

> **Tip:** Do not change files in `template/default/` itself, but work with a copy. During an update, bundled templates may be overwritten, and your own changes to them would then be lost.

---

## 5. Placeholders

You write placeholders as an HTML comment, for example `<!--Titel-->`. LMOnext replaces it with the finished content when building the page. The spelling must be exact (upper and lower case). A placeholder may also appear several times in a file or be absent.

> **Important:** The values are mostly **finished HTML** from other building blocks. You can place them and style them with CSS, but not calculate them in the template. The tables for volleyball and for the full ice hockey view are generated directly by the program. They therefore do not use the building blocks `standings_view` and `standings_row`.

The following lists apply to `template/default/`. Your own templates should use the same names. The descriptions follow from the names and their use in the templates.

### Page skeleton

| File | Placeholders |
|---|---|
| `layout.tpl.php` | `HtmlLang` (language code), `Titel` (page title), `Hauptteil` (page content), `Sprachauswahl` (language selection), `TemplateZeile` (template selection, if allowed), `TippspielLink` (prediction game link), `PoweredBy`, `Berechnungszeit` (calculation time) |
| `home.tpl.php` | `UeberschriftAktiveLigen`, `AktiveLigenInhalt`, `ArchivBereich`, `TippspielCard` |
| `liga.tpl.php` | `LigaName`, `TypLabel`, `TypChipClass`, `TickerBlock`, `TabsBar`, `ViewInhalt`, `ZurueckLinkBlock` |
| `liga_not_found.tpl.php` | `NichtGefundenText`, `ZurueckLinkBlock` |
| `tippspiel.tpl.php` | `Titel`, `ViewInhalt`, `ZurueckLinkBlock` |

LMOnext adds `HtmlLang`, `Sprachauswahl` and `Berechnungszeit` automatically. You only have to write them into the layout.

### Navigation and start page (`partials/`)

| Building block | Placeholders |
|---|---|
| `liga_list_item` | `LigaId`, `LigaName`, `TypeLabel`, `ChipClass` |
| `archiv_card` | `Heading`, `Tree`, `Orphans` |
| `archiv_folder` | `FolderName`, `FolderDesc`, `FolderContent` |
| `tabs_bar` | `Tabs` |
| `tab_item` | `LigaId`, `ViewKey`, `NrParam`, `Label`, `ActiveClass` |
| `spieltag_picker` | `LigaId`, `View`, `PickerLabel`, `Optionen` |
| `spieltag_option` | `Nummer`, `Label`, `SelectedAttr` |

### Table

| Building block | Placeholders |
|---|---|
| `standings_view` | `ColPlatz`, `ColTeam`, `ColSp`, `ColS`, `ColU`, `ColN`, `ColTore`, `ColDiff`, `ColPkt`, `ColForm`, `ColTrend` (column headings), `Rows`, `Fussnoten`, `SpieltagNavOben`, `SpieltagNavUnten` |
| `standings_row` | `Platz`, `Logo`, `Team`, `TeamClass`, `StrafHinweis`, `Sp`, `S`, `U`, `N`, `Tore`, `Diff`, `DiffClass`, `Pkt`, `Form`, `Trend`, `RowStyle` |
| `gt_footnote` | `Heading`, `Lines` (footnote on green-table decisions) |

A league without draws hides the column U by LMOnext removing the heading and the cell from the finished table. Therefore keep the column `ColU` and `U` in your template, even if you restyle it.

### Results and fixtures

| Building block | Placeholders |
|---|---|
| `results_table` | `ColDatum`, `ColHeim`, `ColErgebnis`, `ColGast`, `Zeilen` |
| `partie_row` | `Datum`, `Heim`, `HeimClass`, `Ergebnis`, `ErgebnisOffenClass`, `Gast`, `GastClass`, `CompareIcon` |
| `spielfrei_note` | `Label`, `Teams` |
| `team_schedule_view` | `Sidebar`, `Content` |
| `team_schedule_table` | `Rows` |
| `team_schedule_row` | `Nr`, `Datum`, `Heim`, `HeimClass`, `Ergebnis`, `ErgebnisOffenClass`, `Gast`, `GastClass`, `CompareIcon` |
| `team_sidebar_item` | `LigaId`, `TeamId`, `Logo`, `Kurz`, `ActiveClass` |

### Cross table, calendar, form curve and statistics

| Building block | Placeholders |
|---|---|
| `kreuz_view` | `HeaderCells`, `BodyRows` |
| `kreuz_header_cell` | `TeamId`, `Label`, `HeaderClass` |
| `kreuz_row` | `TeamId`, `Label`, `RowLabelClass`, `Cells` |
| `kreuz_cell` | `RowTeamId`, `ColTeamId`, `CellClass`, `Content` |
| `kalender_view` | `LigaId`, `MonthYear`, `PrevMonth`, `PrevYear`, `NextMonth`, `NextYear`, `TodayLabel`, `TodayMonth`, `TodayYear`, `Weekdays`, `Wochen` |
| `kalender_week` | `Tage` |
| `kalender_day` | `DayNum`, `DayClass`, `Entries` |
| `kalender_entry` | `LigaId`, `Nummer`, `Label` |
| `fieberkurve_view` | `Content` |
| `stats_block` | `StatsHeading`, `StatsLine` |
| `info_view` | `Title`, `Text1`, `Text2`, `LinkHomepage`, `LinkGithub`, `LinkForum`, `License`, `Copyright` |
| `info_row` | `Label`, `Value` |

### Knockout tournaments

| Building block | Placeholders |
|---|---|
| `bracket_view` | `Rounds` |
| `bracket_round` | `RoundName`, `Pairings` |
| `bracket_pairing` | `Heim`, `Gast`, `Score`, `Kickoff`, `CompareIcon` |

### Tips for working

- First copy `template/default/` or `template/matchday/` and change things step by step. The **matchday** template is a complete example with its own markup for all building blocks.
- The placeholder comment stays in the HTML if you misspell it. If a `<!--…-->` appears in the page, the name is wrong.
- From the bundled building blocks you can use classes such as `TeamClass` or `DayClass` for your own CSS. Their values come from the program.
