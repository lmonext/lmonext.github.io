# Leagues

1. [League or knockout tournament?](#1-league-or-knockout-tournament)
2. [Creating a league](#2-creating-a-league)
3. [The detail page of a league](#3-the-detail-page-of-a-league)
4. [League settings](#4-league-settings)
5. [Points system](#5-points-system)
6. [Table and sorting](#6-table-and-sorting)
7. [Sports](#7-sports)
8. [Knockout tournaments](#8-knockout-tournaments)
9. [Entering results](#9-entering-results)
10. [Penalties, corrections and awarded results](#10-penalties-corrections-and-awarded-results)

---

## 1. League or knockout tournament?

LMOnext knows two forms of competition:

- **League** – classic points round with a table. Each team plays every other team once or several times.
- **Knockout tournament / cup** – rounds with elimination: single match, home and away legs or series of best of 3, 5 or 7.

---

## 2. Creating a league

The **Create league** menu starts a wizard in four steps.

| Step | Content |
|---|---|
| **1 Master data** | Name of the league (e.g. "1. Bundesliga 2025/26"), type (league or knockout tournament / cup) and number of teams. For cups there is also a UEFA mode with 24 teams. For knockout tournaments the wizard shows the automatically calculated round structure (final, semi-final, quarter-final …). |
| **2 Teams** | Enter the names of the teams. The name is required, medium name and short name are optional. |
| **3 Fixtures** | For a league the fixture list is generated automatically (number of matchdays and matches per matchday are shown). You can choose the **key plan (DFB pattern)**, if one exists for the number of teams, **Create randomly** or **No fixture list**. For a knockout tournament you choose the match mode per round; the pairings are first created with dummy teams and can be adjusted afterwards. |
| **4 Save** | The league is created. |

**Quick start with a template:** In the first step you can choose a template, for example the 1. Bundesliga with 18 teams or the UEFA Champions League (league phase and knockout phase). Teams and settings are then preset and can be adjusted.

You take over an existing league from the old LMO via [Import and export](#import-export) instead.

---

## 3. The detail page of a league

Clicking the name in the league overview opens the detail page. At the top are the buttons:

| Button | Function |
|---|---|
| **Matchday overview** | all matchdays with the number of matches and matches played |
| **Settings** | league settings, see [section 4](#4-league-settings) |
| **Teams** | manage the teams of the league |
| **Enter results** | open a matchday and record results |
| **Export as .l98** | download the league in LMO format |
| **Archive** | move the league to an archive folder (or create a new folder for it) |
| **Sort table** | only visible when manual sorting is switched on, see [section 6](#6-table-and-sorting) |

**Adding teams:** You can take over teams from the global pool. Search by name or enter the team ID directly. A team that does not exist yet is created. Each team has a medium name and a short name.

**Matchdays:** The list shows the start, the number of matches and how many have been played. The date of a matchday can be changed, and with **Pairings** you edit the matches. If rounds are missing, the page shows the button **"Create n missing round(s)"**.

---

## 4. League settings

The settings include, among others:

| Area | Settings (selection) |
|---|---|
| **General** | Name of the league, sport, favorite team, decimal places for points and goals, alternative column names for points and goals |
| **Fixtures and results** | Date sorting, kick-off time and its format, matchday date, "Show bye", team comparison, third-place match and playdown (for tournaments) |
| **Table** | Show logos, penalty points, "Open-ended match", hide "draw" column, head-to-head comparison, "goals scored count before goal difference", manual sorting, first-half/second-half tables, home/away tables, "Results and table on one page" |
| **Further views** | Calendar, fixtures, cross table, form curves, player statistics, league statistics, map |
| **Ticker** | Show ticker and the ticker type |
| **Links** | Link team homepages and match reports |
| **Playoff mode** | Home advantage in best-of series (see [section 8](#8-knockout-tournaments)) |
| **Points system** | see [section 5](#5-points-system) |
| **Table markings** | Colors for champion, promotion, European cup places, relegation play-off and relegation |

> **Caution:** In the lower area are details such as the number of matchdays and matches per matchday. The page itself warns about this: Wrong values can make an existing league unusable.

**Table markings:** Each range of places gets a color, which appears in the visitor view as a narrow border on the left of the table row.

---

## 5. Points system

You set the points system per league. For **win (W)**, **draw (D)** and **loss (L)** there is one row each for the result

- after **regular time**,
- after **extra time** and
- after a **penalty or shoot-out**.

This allows systems such as "3 points for a win" or the ice hockey system **3-2-1-0** (win in regular time 3, after extra time or penalty shoot-out 2, loss after that 1, loss in regular time 0). Which row applies to a match depends on the match status **regular**, **a.e.t.** or **pens.**, which you specify when entering the result.

---

## 6. Table and sorting

By default, LMOnext sorts by **points**, then **goal difference**, then **goals scored**. You have these options for the order.

### Goals scored before goal difference

With **"goals scored count before goal difference"** you swap the two criteria.

### Head-to-head comparison

With **Head-to-head comparison**, **teams level on points** are first ordered by the **mini table** of the matches between them:

1. Points from the direct matches,
2. goal difference from the direct matches,
3. goals from the direct matches.

After that the overall goal difference and the total goals decide. The rule applies only to the **overall table**, not to the home and away tables. It corresponds to the head-to-head comparison in the old LMO.

> **Caution:** There the head-to-head comparison comes **before** the overall goal difference. Some leagues apply it only at the end (for example in ice hockey after goal difference and goals). For such leagues do not switch the option on.

### Manual sorting

With **"Enable manual table sorting"** you can set the order for a specific matchday yourself, for example when an association decides a tie differently.

1. Switch the option on in the league settings. Afterwards the button **"Sort table"** appears on the detail page.
2. Choose the matchday. The table appears in the calculated order, next to it you enter the desired **place** for each team. The places must contain every number from 1 up to the number of teams exactly once.
3. Save. With **Reset** you remove the manual sorting of this matchday again.

Good to know:

- Manual sorting applies **only to the chosen matchday**. On other matchdays the calculated order applies again.
- It only works in the **overall table** and for normal leagues.
- If you later save **changed results** of a matchday, the manual sortings of this matchday **and of all later matchdays** are deleted automatically because they no longer match the table.
- Without a chosen matchday the table shows the **last matchday with a result** – and thus also its manual sorting.
- When exporting to an `.l98` file, the manual sorting is stored as `HS=` per round and read again during import, just as in the old LMO.

### Hiding the "draw" column

The option **"Hide 'draws' table column"** hides the column D in the table. For sports without draws (for example ice hockey), LMOnext hides the column automatically as long as no team has a draw.

### Further tables

With **Home/away tables** and **First/second half tables**, additional switches appear for visitors. **Results and table on one page** shows the table below the results; the separate table tab is then omitted.

---

## 7. Sports

You choose the sport in the league settings. Among other things it determines the result format, whether draws are possible and which table columns are shown.

The table shows what LMOnext presets for each sport. You can then change the league's points system in the league settings (see [Points system](#5-points-system)).

| Sport | Scoring (default) | Draw | Additional result fields | Special features |
|---|---|---|---|---|
| Football | 3-1-0 | yes | Half-time | Default for every league |
| Handball | 2-1-0 | yes | Half-time | Status **After 7m throws** |
| Basketball | 2-0 | no | Quarters, plus overtimes | Table column **P+/:P-**; if quarters and overtime are entered, together they must add up to the final score |
| Volleyball | 3:0 and 3:1 = 3 points, 3:2 = 2 points (loser 1) | no | Sets (default four fields) | Result in sets; table short, medium or full; set scores must match the sets won |
| Badminton | 2-0 | no | Sets (default five fields) | Result in games won; table short, medium or full; set ratio can serve as tiebreaker |
| Ice hockey | 3-2-1-0 | no | Periods (default three fields) | Status **a.e.t.** and **Shootout**; table short or full; if periods are entered, they must add up to the final score |
| Bowling (skittles) | 2-1-0 | yes | none | "Pins" instead of "goals"; with **Alternative for goals** and **Alternative for pts.** you adapt the terms |

If your sport is not listed, choose the most similar one and rename the columns via the alternative names in the league settings. New sports are added as a profile in the program code; you can state requests in the forum or as an issue on GitHub.

### Ice hockey

For ice hockey the system **3-2-1-0** is stored in the league's points system. Visitors can switch between **"short"** and **"full"** below the table:

- **short:** the normal table with logos, form and trend, without the column D.
- **full:** like the table of the Deutsche Eishockey Liga with the columns **GP, W, WOT, WSO, L, LOT, LSO, Pts, Pts/GP, P%, GF, GA, Diff**. W and L count only matches in regular time there; wins and losses after overtime (WOT, LOT) and after a penalty shoot-out (WSO, LSO) are in separate columns.

---

## 8. Knockout tournaments

Knockout tournaments consist of rounds, for each of which you set a **match mode**:

- Single match
- Home and away legs
- **Best of 3, 5 or 7**

For best-of series, the **playoff mode** in the settings determines who has home advantage when: **1-1-1-…** (alternating), **2-2-1**, **2-2-1-1-1** or **2-3-2**. The selection of the next round depends on the matches won in the series.

Further options for tournaments are a **third-place match** and **playdown**.

### Maintaining pairings and results

When creating a knockout tournament, the wizard creates all rounds. **Round 1** is filled with the entered teams in pairs (team 1 against 2, team 3 against 4 …). All further rounds receive **placeholder pairings**, which you replace as soon as the winners are known.

1. Open the tournament via **Enter results**. At the top all rounds are shown as quick navigation. The last round is called **Final**, with an active third-place match **Final + third-place match**.
2. At the top, check the **match mode of this round** (single match, home and away legs or best of 3, 5, 7).
3. For each **pairing**, enter the teams. For each slot you have three options, between which the button at the field switches: **real team** → **placeholder** → **bye**.
   - **Real team:** Selection from the teams of the tournament.
   - **Placeholder:** free text, for example "Winner R1P1", while the pairing is still open.
   - **Bye:** The opponent has a bye, the team advances without playing. You use this for tournaments whose number of teams is not a power of two.
4. With **Add pairing** you add a match, with the **Remove pairing** icon you remove one.
5. Enter the **results**, for home and away legs and series for each match (**first leg**, **second leg** or **match 1 … n**). You choose status (a.e.t. / pens.) and kick-off time as for a league (see [Entering results](#9-entering-results)).
6. **Save round.** With **Next: round n** you go to the next round.

In the next round, **only the winners of the previous round** are available for selection (for the final and the third-place match also the losers). You recognize a decided **best-of series** by the match that is no longer needed being marked with the note "Series already decided".

**Missing rounds:** If rounds are missing in a tournament, the detail page offers the button **"Create n missing round(s)"**.

---

## 9. Entering results

Via **Enter results** (or the matchday overview) you open a matchday. At the top all matchdays are shown as quick navigation, below them the arrows to the previous and next matchday and the link to the **table**.

For each match there are the following inputs:

| Column | Meaning |
|---|---|
| **Home / Away** | the two teams of the pairing |
| **Goals** | result. For volleyball you enter the **sets** instead and can add set scores with **Add another set**. |
| **Status** | **normal**, **a.e.t.** (after extra time) or **pens.** (on penalties). For ice hockey the option is called **Shootout** (short **SO**), for handball **After 7m throws** (short **7m**). The status determines which row of the [points system](#5-points-system) applies. |
| **Kick-off** | Date and time in 24-hour format, e.g. `20:45`. Without a date the time is not saved. |
| **Note** | free text about the match |
| **Match report** | Link to the report, either as a full URL (`https://…`) or as a path (e.g. `berichte/spiel12.html`) |
| **Sports court** | Green-table decision, see [section 10](#10-penalties-corrections-and-awarded-results) |

With **Save all** you take over the whole matchday, **Next: matchday n** jumps to the next one.

### Entering pairings and dates later

When the league is created, pairings are generated for **all** matchdays, including the second half. If the actual pairings or dates of a round are only fixed later, you open the matchday and change them at any time, even long before the results:

1. Choose the right teams in **Home** and **Away**.
2. Enter date and time under **Kick-off** for **each match**.
3. Save with **Save all**.

A matchday may span several days, because each match has its own kick-off. In the heading of the matchday (e.g. "Matchday 13 11.12.2026 – 13.12.2026") the **date range** appears automatically. It is calculated from the earliest and the latest kick-off date of the matches and is not saved. So you do not have to enter an end date yourself. If there is only one day, only this date is shown.

You set the **start date** of the matchday in the league's matchday overview (only the date, without time). It serves as a substitute for matches without their own kick-off and determines on which day the matchday appears in the **calendar view**. Matchdays without a start date are missing there.

> **Note:** In a league you cannot add or delete matches on the results page, only change the teams of the existing matches. Adding and removing matches works only for knockout tournaments.

**Ticker:** Under the settings that are independent of the matchday you can enter a ticker text and show or hide it with **Show ticker?**. It applies to the whole league, not to a single matchday.

> **Tip:** If results of a matchday change afterwards, [manual sortings](#manual-sorting) saved for this and later matchdays are discarded.

---

## 10. Penalties, corrections and awarded results

The league settings are divided into tabs: **Basic values, Teams, Display/appearance, Game system, Table, Penalties** and **Number of matchdays and matches**. The **Penalties** tab contains all corrections that apply only in this league.

### Penalties and corrections per team

For each team of the league you can enter corrections:

- **Points**, **Goals scored**, **Goals against** and **Penalty points**
- each via a selection field **+ or −** and a **positive number** (you do not have to type a minus sign)
- **from matchday**: The correction applies only from this matchday (`0` = from the start of the season). This is useful if, for example, a points deduction is imposed in the middle of the season.
- **Reason** (optional)

If all values are `0` and the reason is empty, an existing entry is removed again. The corrections apply only in this league, not in other leagues or seasons of the same team.

**Example license withdrawal:** To set a team to 0 goals, 0 points and 0 minus points, enter **−** and the current value for each value.

### Annulling all matches

With **Annul** you set **all** matches of a team in this league to **not counted** – both already played and still outstanding. The matches then count for **none** of the teams involved in the table, neither for matches nor for goals or points. In the fixtures the results remain visible with the note "not counted". The effect also applies immediately to all opponents of the team, for example in case of a license withdrawal or withdrawal from the league.

### Green table (awarded results)

If a sports court decides a match independently of the result on the pitch, you choose the decision for the match in the **Sports court** column:

- **Home team wins**
- **Away team wins**
- **Both teams lose**

Choose this option only if such a decision actually exists. Optionally you can enter additional information about the decision.

You set the **scoring** (goals for the winning team) in the **Penalties** tab, separately for

- **Match took place**,
- **Walkover** and
- **Both lose** (goals against).

The default is **2:0**. Associations regulate this differently (often 2:0, sometimes 5:0), so the value can be set freely per league. The scoring only applies if the actual result was not already higher for the winning team.
