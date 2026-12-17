# Import and export

1. [The .l98 file format](#1-the-l98-file-format)
2. [Importing leagues](#2-importing-leagues)
3. [Team matching during import](#3-team-matching-during-import)
4. [Procedure: taking over a league from the old LMO](#4-procedure-taking-over-a-league-from-the-old-lmo)
5. [Updating an existing league](#5-updating-an-existing-league)
6. [Taking over results into an existing league](#6-taking-over-results-into-an-existing-league)
7. [Second half without pairings](#7-second-half-without-pairings)
8. [Checking after the import](#8-checking-after-the-import)
9. [Problems and solutions](#9-problems-and-solutions)
10. [Exporting a league](#10-exporting-a-league)

---

## 1. The .l98 file format

LMOnext reads and writes the league format of the old Liga Manager Online (**`.l98`**). With it you can

- take over existing leagues from the old LMO,
- exchange leagues between several LMOnext installations and
- download individual leagues as a backup or for passing on.

An `.l98` file is a text file. It contains the league's **settings**, the **teams** (with penalty points and corrections) and all **matchdays** with pairings, results, dates, match reports and notes. Special features such as the [manual sorting](#leagues/6-table-and-sorting) of the table are also stored in the format and read again during import.

---

## 2. Importing leagues

In the **Import (.l98)** menu you find two tabs:

| Tab | Use |
|---|---|
| **Multiple .l98** | select and upload one or more `.l98` files |
| **ZIP archive** | pack any number of `.l98` files into a ZIP file and upload it. All `.l98` files in the ZIP are imported, including those in subfolders. |

Many servers limit the number of files per upload. LMOnext shows you the limit. For larger quantities use the ZIP import. For this, the PHP extension `ZipArchive` must be available on the server.

After the import, an overview shows which files were successful ("x of y files"), with name, ID, number of teams and rounds of the new league.

**Important – same name:** LMOnext recognizes a league by its **name** (line `Name=` in the file). If a league with exactly this name already exists, **no second league** is created. The import writes into the existing league instead (see [section 5](#5-updating-an-existing-league)).

---

## 3. Team matching during import

If a team in the file resembles a team that is already in the [global team pool](#teams) but is not named exactly the same, LMOnext stops the import and shows the **team matching**. You decide for each team:

- **Use team from the DB**: The existing entry is used. This way no duplicates arise.
- **No matching team – create new team**: The team is created anew with the name from the file.

There you also choose the league's **sport**. A recognized sport is preselected. With **Continue import** the import proceeds, with **Cancel** nothing is taken over.

If a team is named **exactly** like an existing one, LMOnext takes the existing team without asking and leaves its name, short name and medium name unchanged.

---

## 4. Procedure: taking over a league from the old LMO

This is the safest way to take over a league:

1. **Provide the file:** Take the league's `.l98` file from the `ligen` folder of the old LMO. Pack several leagues into a ZIP.
2. **Back up:** Create a [backup](#maintenance) beforehand, especially if leagues are already running in LMOnext.
3. **Import:** Menu **Import (.l98)** and upload the file.
4. **Team matching:** Assign similar teams to existing ones and choose the **sport**.
5. **Check:** Go through the list in [section 8](#8-checking-after-the-import). **Head-to-head comparison** and **manual sorting** are particularly important.
6. **Logos and details:** Team logos are not part of the `.l98` file. Upload them afterwards if needed (Teams menu). You can adjust a league's settings at any time in the league settings.

---

## 5. Updating an existing league

If a league continues in the old LMO and you want to bring the new state into LMOnext, there are two ways:

| | **Import the file again** (Import menu) | **Take over into existing league** |
|---|---|---|
| When | The file should **replace** the league (the file is authoritative) | You want to **only add results and dates** |
| League settings | are **overwritten** from the file | stay unchanged |
| Manual sorting | old values are deleted, only those of the file apply | stays unchanged |
| Results of existing matches | are **overwritten** with those from the file (also with "empty") | are only entered if none exists yet (overwriting selectable) |
| Team assignment | automatic via the name | set by you |
| Preview, undo | no | yes |

**Importing the file again** is a complete overwrite and fits if LMOnext has so far only held the league as a copy of the old LMO. If you entered results in LMOnext itself that are not in the file, they are lost, because the values of the file overwrite those of the existing matches. Matches that are **not** in the file are preserved, as are the teams and the penalty points of other teams.

**Take over into existing league** is the gentle way if LMOnext leads the league or you are not sure. It has a preview, and you can undo it afterwards. The steps are in the next section.

> **Tip:** When in doubt, first create a [backup](#maintenance) and choose the **Take over into existing league** way.

---

## 6. Taking over results into an existing league

With **Take over into existing league …** (on the import page) you enter the results of an `.l98` file into an **already existing** league, for example an export from another LMOnext installation. This also works for knockout tournaments (a KO file into a knockout tournament).

1. Choose the **target league** and the `.l98` file.
2. Optional: **Overwrite results already entered** (default: skip). You can also have matches removed that are not in the file. This affects only matches without a result. Matches with a result are always preserved.
3. **Continue to team assignment:** Assign each team of the file to a team of the target league, create it as a new team or skip its matches.
4. **Preview:** shows what would happen. Nothing is saved.
5. **Take over now:** writes the data into the league.

Existing matches receive the result, missing matchdays and matches are created, everything else stays unchanged.

### Reading the preview

The summary lists numbers that you check before taking over:

| Number | Meaning |
|---|---|
| Results newly entered | The match already existed, the result was still empty |
| Results overwritten | An existing result was replaced (only with the "overwrite" option) |
| Differing results skipped | A different result is already in the league |
| Unchanged | Identical or without a result |
| Matches newly created | The pairing did not yet exist in the target league |
| Matchdays newly created | The matchday was missing in the target league |
| Dates added | The kick-off was empty and comes from the file |
| Home/away swapped | The pairing exists with swapped sides, it was not changed |
| Matches without team assignment skipped | A team of the file was not assigned to any team of the league |

> **Caution with "Matches newly created":** If these pairings already exist in the league, the team assignment is probably wrong. Check it before you take over.

### Undoing

Right after taking over, the results page shows **Undo takeover**. This deletes newly created matches and resets changed ones. This works only in the same session. After logging out or restarting the browser, the option is gone.

> **Note:** A file with a league can only be taken over into a league, not into a knockout tournament, and vice versa.

---

## 7. Second half without pairings

In the old LMO, matches without teams are marked with `0`. This is common when the pairings of the second half are not yet fixed. LMOnext takes over such matches as **open matches** with the placeholder **"___"**, so that you can fill the matchdays later:

- With the normal import and with **Take over into existing league**, the open matches are created for all matchdays in which the file contains them. In the preview they appear as "➕ ___ – ___".
- The matchdays are there immediately. In the matchday you later choose **home** and **away** and the **kick-off** for each match. See [Entering pairings and dates later](#leagues/entering-pairings-and-dates-later).
- Importing again does **not** create open matches twice.
- Open matches have no result and therefore do not enter the table.

> **Note:** Creating open matches exists only after version 1.11.8. In older versions the empty matches of the second half are missing, and no matches can be added in a normal league.

---

## 8. Checking after the import

The settings come from the file. Check in the **league settings**:

- **Head-to-head comparison:** In the old LMO this option was usually **off**. If it is on in LMOnext, the calculated table can differ from that of the old LMO. See [Head-to-head comparison](#leagues/head-to-head-comparison).
- **Manual sorting:** Stored manual sortings refer to the **calculated** order. If this changes (for example through head-to-head comparison), table and manual sorting differ. Check the **Sort table** page.
- **Points system and goals:** Win, draw and loss points as well as the options "Goals before difference" and "Penalty points" from the file.
- **Sport:** Recognized during import or chosen by you.
- **Penalty points and corrections:** They are taken over from the team sections of the file and are shown on the league's detail page.
- **Current matchday** and **dates:** They come from the file.

Finally, compare the table with that of the old LMO. If it differs, it is almost always due to one of the options mentioned above.

---

## 9. Problems and solutions

| Problem | Cause and solution |
|---|---|
| The table differs from that of the old LMO | Usually **head-to-head comparison** is active. Switch it off in the league settings and check the manual sorting. |
| The second half has no matches | The file contains matches with `0` there. With version 1.11.8 or older they are missing after the import. With newer versions open matches ("___") are created. |
| The league shows "Team 01" instead of "___" | Display error of older versions for open matches. Newer versions show "___". |
| Importing again overwrote my results | **Import the file again** replaces the values of existing matches. To add results, use **Take over into existing league** and switch overwriting off. |
| Matches were created twice | The team assignment is wrong. Undo the takeover and assign the teams again. |
| The import aborts or shows "Import error" | The error message is in the overview. Often the ZIP extension is missing or the file is not a valid `.l98`. |
| Team logos are missing | Logos are not part of the `.l98` file and are uploaded separately. |
| A team was created twice | "No matching team" was chosen during team matching or the name differs. A team can be merged or renamed in the Teams menu. |

---

## 10. Exporting a league

On the league's detail page, **Export as .l98** downloads the league as a file. You can import this file again in LMOnext or in the old LMO.

For a **complete backup** of the database, use [Maintenance](#maintenance) instead.
