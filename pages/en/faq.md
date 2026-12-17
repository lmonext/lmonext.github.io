# FAQ and troubleshooting

Here you will find solutions for typical problems. The answers refer to the chapters where the setting is described in detail.

1. [Installation and update](#1-installation-and-update)
2. [Login and users](#2-login-and-users)
3. [Leagues, tables and results](#3-leagues-tables-and-results)
4. [Teams and logos](#4-teams-and-logos)
5. [Addons](#5-addons)
6. [Backup and maintenance](#6-backup-and-maintenance)
7. [Where do I find help?](#7-where-do-i-find-help)
8. [Terms explained briefly](#8-terms-explained-briefly)

---

## 1. Installation and update

**The installer reports "LMOnext is already installed".**
A `config.php` is already in the folder. The installer deliberately aborts so that a running installation is not overwritten and nobody can reset the administrator account. For an update you do not need the installer: delete the file `install.php` from the server and replace only the other files (see [Update](#getting-started/5-update)). If you really want to reinstall, you must delete the `config.php` yourself. Back up the database first.

**The installer requires PHP 8.2 or newer, my server has an older version.**
LMOnext runs only from **PHP 8.2**. Many providers let you change the PHP version in the customer menu. You also need **MariaDB 10.2.7** or **MySQL 5.7.8** or newer as well as the PHP extensions PDO/pdo_mysql and mbstring and GD or Imagick. ZipArchive is recommended for logo upload via ZIP, logo backup and addon upload. The installer checks this and shows you what is missing (see [Getting started](#getting-started)).

**The installer reports "No write permission" for a folder.**
The installer checks whether it may write to the LMOnext directory, to `assets/img/teams/` and to `store/`. Set the permissions of the named folder to `755` (the installer mentions `chmod 755`), for example in your FTP program or in your provider's file manager. Then reload the installation page. Without write permission on `config.php` the installer cannot create the configuration; without `store/`, backups and the error log are missing (see [Getting started](#getting-started)).

**A page stays blank or shows an error.**
In the admin area, open the **Errors/warnings** list under **Administrator**. It reads the file `store/php_issues.log` and shows the latest PHP messages with file and line (see [Users and security](#users)). If that does not help, there is more in your web server's error log, which you usually find in your provider's customer menu. The text of the message is most helpful for a bug report in the forum or on GitHub (see [Where do I find help?](#7-where-do-i-find-help)).

**After the update, pages look unusual or images are missing.**
Clear the browser cache once. Also check whether you overwrote all folders with their files when uploading, not just individual files.

**My changes to the template are gone after the update.**
Bundled templates are overwritten during an update. Therefore work with a copy under a name of your own (see [Customization and templates](#customization)).

---

## 2. Login and users

**I am locked out for a few minutes when logging in.**
After too many failed login attempts, LMOnext blocks the login briefly. The message states the waiting time. Wait and then enter the correct password.

**The e-mail for resetting the password does not arrive.**
First check whether an e-mail address is stored for the user under **Administrator**, because the link is sent to this address. The server must also be allowed to send e-mails. Also look in the spam folder. The link is valid for **4 hours**. If nothing arrives anyway, another administrator can enter a new password for you (see [Users and security](#users)).

---

## 3. Leagues, tables and results

**The table is sorted differently than I expect.**
Check the **points system** and the sorting in the league's settings: **Head-to-head comparison** and **goals scored before goal difference** change the order. Some leagues only apply the head-to-head comparison at the end, for example in ice hockey. For such leagues you switch the option off. With **manual sorting** you set the order for a matchday yourself (see [Table and sorting](#leagues/6-table-and-sorting)).

**A result appears in the table but not in the fixtures (or vice versa).**
Open the matchday in the admin area and check the **status** and result of the match. The status (for example **a.e.t.** or **pens.**) determines which row of the points system applies. Notes on entering results are under [Entering results](#leagues/9-entering-results).

**A team is missing points or goals.**
Check whether **penalties or corrections** are entered for the team or whether a match was decided at the **green table** (see [Penalties, corrections and awarded results](#leagues/10-penalties-corrections-and-awarded-results)).

**I want to take over a league from the old LMO and the teams appear twice.**
During import you assign similar teams to existing ones in the **team matching**. You merge teams that were already created twice again under **Teams** (see [Teams](#teams/3-finding-and-merging-duplicates)). Further problems with the import are covered in [Problems and solutions](#import-export/9-problems-and-solutions).

**A column "D" (draw) is missing in the table.**
For sports without draws, LMOnext hides the column automatically. It can also be hidden in the league (see [Hiding the "draw" column](#leagues/6-table-and-sorting)).

---

## 4. Teams and logos

**A logo is not displayed.**
Check one after the other:

1. Is the file **SVG, JPG, PNG or GIF**? LMOnext rejects other formats.
2. Does a raster image have the required **minimum height**? The value is in the settings, `0` switches the check off.
3. Is the global setting for displaying logos in the visitor view switched on (see [Settings](#settings))?
4. For bulk upload: Is the assignment correct? The file name must match the team name (green = unique, yellow = similar or ambiguous).

**The bulk upload via ZIP does not work.**
For this the server needs the PHP extension **ZipArchive**. Alternatively, copy the logos into the inbox folder and read it in, or upload individual logos for the team (see [Logos](#teams/5-logos)).

---

## 5. Addons

**An addon cannot be installed: "Core version too low".**
The addon needs a newer LMOnext version. Update the core first (see [Update](#getting-started/5-update)).

**"Dependencies missing".**
The addon requires another addon that is not active. Activate the required addon first. For the PDF export of the team comparison, for example, this is the [Team comparison](#addon-teamvergleich) addon.

**The ZIP file cannot be uploaded.**
The limit is **7 MB**. The addon manager rejects larger packages. In demo installations, uploading and installing may be blocked.

**The "Discover" catalog or the update check reports an error or "rate limit".**
Without logging in, GitHub allows only 60 requests per hour. Store a **GitHub token** in the addon manager's settings, then it is 5,000. Under **Settings → Diagnostics** the manager also checks whether `allow_url_fopen`, cURL and ZipArchive are available on the server (see [Addon manager](#addon-manager)).

**An addon menu item or function is missing in the visitor area.**
Many addons come with an option under **Settings → Display/appearance** that makes them visible to visitors in the first place. Also check whether the addon is activated.

---

## 6. Backup and maintenance

**The backup contains no logos.**
The logos are backed up as a separate ZIP. For this the server needs the extension **ZipArchive**. If it is missing, only the database is backed up.

**The restore rejects my SQL file.**
LMOnext only accepts backups that it created itself. An export from phpMyAdmin contains no `DROP TABLE IF EXISTS` before the tables and is therefore usually rejected (see [Maintenance and backup](#maintenance)).

**Visitors see a maintenance page.**
Maintenance mode is switched on. Switch it off in the admin area under **Maintenance**. The admin area remains reachable even in maintenance mode.

---

## 7. Where do I find help?

- **Bugs and requests:** [Issues on GitHub](https://github.com/lmonext/core/issues)
- **Questions and discussion:** [Forum](https://www.liga-manager-online.org/forum/viewforum.php?f=16) or [Discussions on GitHub](https://github.com/lmonext/core/discussions)
- **What has changed?** The [CHANGELOG](https://github.com/lmonext/core/blob/main/CHANGELOG.md) lists every change per file.

For an error report, please include: LMOnext version, PHP version, what you did and the exact text of the message. In the admin area, the **activity log and error list** (see [Users and security](#users)) already shows errors that have occurred.

---

## 8. Terms explained briefly

| Term | Meaning |
|---|---|
| **Team pool** | All teams are created once globally (**Teams (global)**) and reused in all leagues and seasons. See [Teams](#teams). |
| **Medium name, short name** | Shorter forms of a team's name, for example "Bayern München" instead of "FC Bayern München". Only the name is required. |
| **League / knockout tournament** | A league plays matchdays according to a fixture list, a knockout tournament (cup) plays rounds with elimination. See [Leagues](#leagues). |
| **Match mode** | For knockout tournaments per round: single match, home and away legs, or a best-of-3, 5 or 7 series. |
| **Playoff mode** | Determines home advantage in best-of series, for example 2-2-1 or 2-3-2. |
| **Key plan** | The fixture plan following the DFB pattern that LMOnext offers when creating a league, if one exists for the number of teams. |
| **Status** | For the result: normal, **a.e.t.** (after extra time) or **pens.** (on penalties). It determines which row of the points system applies. |
| **Points system** | Points for win, draw and loss, separately for regular time, extra time and decision by penalties. |
| **Head-to-head comparison** | Teams level on points are first ordered by the matches between them (mini table). |
| **Manual sorting** | You set the table order for a matchday yourself, for example when an association decides a tie differently. |
| **Green table** | A sports court decides a match independently of the result on the pitch. |
| **Archive** | Completed seasons move into archive folders; results and tables are preserved. |
| **Maintenance mode** | Visitors see a maintenance page, the admin area remains usable. |
| **Addon** | Extension that you install and activate in the addon manager. See [Addons](#addons). |
