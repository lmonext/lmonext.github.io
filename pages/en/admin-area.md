# Admin area

1. [Access and layout](#1-access-and-layout)
2. [The menu](#2-the-menu)
3. [The league overview](#3-the-league-overview)

---

## 1. Access and layout

You open the admin area with `admin.php` (see [Logging in](#getting-started/4-logging-in)). The **menu** is on the left. At the top is the bar with the language selection, date and time, the name of the logged-in administrator, the **User view** button and **Logout**. On small screens the menu can be collapsed and expanded.

If a newer LMOnext version is available, the notice **"Update to X available"** appears at the top of the menu.

If the file `install.php` is still on the server, the admin area shows a security warning with the **"Delete now"** button.

---

## 2. The menu

| Menu item | What you do there | Chapter |
|---|---|---|
| **Leagues** | Overview of all leagues and tournaments | [Leagues](#leagues) |
| **Create league** | Wizard for a new league or knockout tournament | [Leagues](#leagues/2-creating-a-league) |
| **Import (.l98)** | Take over leagues from the old LMO or from files | [Import and export](#import-export) |
| **Archive** | Store completed leagues in folders | [Archive](#archive) |
| **Teams (global)** | Central team pool | [Teams](#teams) |
| **Administrator** | Create and manage users | [Users and security](#users) |
| **Maintenance** | Back up and maintain the database | [Maintenance and backup](#maintenance) |
| **Settings** | Global settings | [Settings](#settings) |

Active **addons** add their own menu items when needed, for example for the prediction game or player statistics. Which addons exist and how to install them is described under [Addons](#addons).

---

## 3. The league overview

Under **Leagues** you see all leagues with name, type (**League** or **Knockout tournament**), ID and the time of the last save. Behind each league you see how many results are still **open**. The **Missing results** button shows all matches without a result.

At the top are counters for the leagues (active and archived), the teams in the global pool and the total number of matches. Clicking a counter takes you to the respective management page.

**Archiving several leagues at once:** Tick the leagues you want, choose an archive folder and click **Archive**. With **Clear selection** you remove all ticks again.

**Deleting a league:** The **Delete** button asks for confirmation first. To be safe, create a backup before deleting (see [Maintenance and backup](#maintenance)).

Clicking the name opens the league's detail page (see [Leagues](#leagues/3-the-detail-page-of-a-league)).
