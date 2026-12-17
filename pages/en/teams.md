# Teams (global)

1. [The team pool](#1-the-team-pool)
2. [Creating and editing a team](#2-creating-and-editing-a-team)
3. [Finding and merging duplicates](#3-finding-and-merging-duplicates)
4. [Team links](#4-team-links)
5. [Logos](#5-logos)

---

## 1. The team pool

All teams live in a **global pool**. A league uses teams from this pool; the same team can appear in several leagues and seasons without you having to create it more than once. This is also the basis for evaluations across several seasons, such as the [All-time table](#addon-ewige-tabelle).

The **Teams (global)** menu item shows all teams with **ID, name, medium name, short name** and the number of **leagues** the team plays in. Clicking the number shows these leagues. At the top are the total number of teams, a filter field (name, medium name or short name) and a letter bar (**All, A, B, …**).

---

## 2. Creating and editing a team

| Field | Meaning |
|---|---|
| **Name** (required) | full name, e.g. "FC Bayern München" |
| **Medium name** | medium-length form, e.g. "Bayern München" |
| **Short name** | short form for narrow tables, e.g. "FCB" |
| **Club/team website** | link that can be attached in the visitor view (see the league setting "Links") |
| **Type** | **Team** or **Bye** |
| **Logo** | image file, see [section 5](#5-logos) |

A **bye** is a placeholder team for knockout tournaments with fewer teams than places. Byes are hidden in the All-time table, for example.

You can also create teams directly when creating a league or on the league's detail page. They end up in the pool automatically.

**Deleting a team:** LMOnext asks for confirmation before deleting. You should not delete a team that is used in leagues; if it was created twice, [merge](#3-finding-and-merging-duplicates) it instead.

---

## 3. Finding and merging duplicates

With **Show possible duplicates (n)**, LMOnext marks teams with the same or similar names in yellow. Umlaut variants such as ü/ue or ß/ss are also recognized.

With **Merge** you combine two teams into one:

1. Select the team you want to **keep**.
2. Select the team that will be **deleted**.
3. Confirm. All links (leagues and matches) are transferred to the team you kept.

> **Caution:** Merging cannot be undone. Create a backup beforehand (see [Maintenance and backup](#maintenance)).

---

## 4. Team links

Clubs are renamed, merge or split. With **Team links** you connect such teams **without** merging them. Both remain independent, but the **team comparison** shows the matches under all linked names together.

You select the team and the **type of link** (**Renaming, Merger, Split, Other**) and can add a note, for example "renamed in 2009". With **Which is the current name?** you determine which name is shown as the current one in the team comparison.

---

## 5. Logos

**SVG, JPG, PNG and GIF** are allowed. Raster images must have a **minimum height** (default see Settings, a value of 0 switches the check off). Whether the logos appear in the visitor view is determined by the global setting **Show team logos?** and applies to all leagues and cups.

**Single logo:** When editing the team, you upload the file or remove the logo with **Remove logo**.

**Bulk upload:** With **Logos via bulk upload …** you upload many logos at once. The assignment to the team is made via the **file name**, as in the old LMO: file name = team name, usually without spaces and special characters, e.g. `FCBayernMuenchen.png`.

You have three ways:

- **Upload a ZIP file** (recommended for many logos). Subfolders do not matter, only the file names count.
- **Select several files.** Some servers limit the number of files per upload.
- **Inbox folder:** Copy the logos into the folder via FTP or file manager and then click **Read inbox folder**.

Then you check the **assignment**: **Green** means a unique match by name, **yellow** a similar or ambiguous name. You can change the team there by typing the team name and choosing from the list. Teams that already have a logo are skipped by default. With **Overwrite existing logos** you replace them. Finally, you apply the selection with **Apply logos**.

> **Note:** For the ZIP method and for backing up the logos, the PHP extension `ZipArchive` must be available on the server.
