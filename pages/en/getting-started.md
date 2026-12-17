# Getting started

1. [Introduction](#1-introduction)
2. [System requirements](#2-system-requirements)
3. [Installation](#3-installation)
4. [Logging in](#4-logging-in)
5. [Update](#5-update)
6. [Legal](#6-legal)

---

## 1. Introduction

LMOnext manages sports leagues and knockout tournaments in a database. You maintain the data in the **admin area** (`admin.php`), your visitors see the results in the **visitor area** (`home.php`, a single league is opened via `liga.php`). Opening `index.php` automatically redirects to `home.php`.

Bookmark `admin.php` – there is no link to it in the visitor area.

---

## 2. System requirements

**Required** (the installer checks this and aborts otherwise):

- **PHP:** version **8.2 or higher**
- **PHP extensions:** `PDO` and `pdo_mysql`
- **Database:** **MariaDB 10.2.7 or later** or **MySQL 5.7.8 or later** (because of the JSON column type used, for example, by the sport profiles)
- **Write permission** in the LMOnext directory so that the installer can create the file `config.php`
- The file `admin.php` must be in the same directory as `install.php`

**Recommended** (the installer points them out, the installation also works without them):

| Extension / permission | What for? |
|---|---|
| `mbstring` | Detection of duplicate team names with umlauts; without the extension there is a simpler substitute |
| `GD` | Image processing for team logos |
| Imagick or `rsvg-convert` | Converting SVG logos to raster images |
| `ZIP` (`ZipArchive`) | Team logo backup |
| `bzip2` | additional compression type for database backups (gzip is usually available anyway) |
| Write permission on `assets/img/teams/` | Uploading team logos |
| Write permission on `store/` | Storing backups |

The installer also shows whether you opened the site via **HTTPS**. This is only a notice and does not block the installation. Composer is optional – LMOnext also works without it.

---

## 3. Installation

The setup runs entirely in the browser.

1. Download the release ZIP from [GitHub](https://github.com/lmonext/core/releases), unpack it and upload the **entire contents** to your server, keeping the directory structure.
2. In your hosting control panel, create an empty database including a user. With most web hosts this is necessary because the database user is not allowed to create the database itself.
3. Open `install.php` in the browser.
4. **Step 1 – System check:** The installer shows each requirement with its status. You must fix mandatory items marked red before you can continue.
5. **Step 2 – Configuration and installation:** Enter the following details.

   | Area | Field | Note |
   |---|---|---|
   | Database | Host, port | `localhost` and `3306` with most hosts |
   | Database | Database name | is created if it does not exist yet; letters, digits and underscores only |
   | Database | Table prefix | e.g. `lmonext_`; this lets several installations share one database |
   | Database | User, password | Database credentials |
   | Administrator | User name, password | Password at least 8 characters, enter it twice for safety |
   | Administrator | Time zone | applies to all date and time values, can be changed later under Settings |
   | Administrator | E-mail address | optional, only for "Forgot password" |
   | Application | Site title | appears in the browser tab and in the sidebar |

6. Click **"Install now"**. The installer creates all tables, creates the first administrator, writes the `config.php` and **then deletes itself**. Afterwards it redirects you to the login page.

> **Important:** If the installer finds an existing installation with an administrator under the given host, database name and prefix, you must explicitly confirm ("Yes, I want to continue anyway"). This is useful, for example, to reset admin access.

> **Security notice:** If `install.php` is still on the server after installation (for example because it was copied along again during a later upload), the admin area shows a warning with the **"Delete now"** button. Delete the file in any case.

---

## 4. Logging in

Open `admin.php` in the browser and log in with the administrator account you created during installation. At the top right of the admin area you log out again with **Logout**.

If you forgot the password and entered an e-mail address during installation, you can reset it with the "Forgot password" function. To protect against guessing, LMOnext also limits the number of failed login attempts.

You create further administrators in the **Administrator** menu (see [Users and security](#users)).

---

## 5. Update

LMOnext reports a newer version in the admin area with the notice **"Update to X available"** in the sidebar. Clicking it opens the announcement of the new version. The installed version is shown in the copyright line at the bottom of the page. There is currently no automatic updater for the core: you replace the files yourself. Addons, on the other hand, you update in the admin area under **Addons**.

### What is preserved during an update

| What | Where | Update |
|---|---|---|
| Leagues, teams, users, settings | Database | stays unchanged |
| Database credentials | `config.php` (`.env` for a Composer installation) | **do not overwrite** |
| Team logos | `assets/img/teams/` | do not delete the folder |
| Backups | `store/` | do not delete the folder |
| Installed addons | `addon/` | do not delete the folder, only overwrite files |
| Your own templates | own folder under `template/` | is preserved |
| Bundled templates (Default, Colored, Dark, Light, Matchday) | `template/` | are **overwritten**, your own changes in them are lost |

> **Tip:** If you want to customize a bundled template, copy it under a name of your own and change the copy (see [Customization and templates](#customization)). Then your customization survives every update.

### Step by step

1. **Read the announcement.** The notes on the new version are on the project's release page on GitHub and in the `CHANGELOG.md`. Check there whether new minimum requirements are mentioned.
2. **Create a backup.** Back up the database under **Maintenance → Backup** (see [Maintenance and backup](#maintenance)). The team logos are backed up as a ZIP at the same time. Also download the backup to your computer via FTP.
3. **Switch on maintenance mode.** Visitors then see the maintenance page while you replace files.
4. **Download the release.** Take the ZIP of the **release**. Never use the development version (`main`); it is not meant for production and contains unfinished changes.
5. **Upload the files.** Unpack the ZIP and copy the contents over your installation via FTP. Confirm overwriting existing files. Do not delete anything beforehand and do not overwrite `config.php`.
6. **Remove `install.php`.** If the package contains the file `install.php`, delete it from the server again. On an existing installation it refuses to run because a `config.php` exists, but it should not stay there.
7. **Open the admin area and check.** Log in. Missing database columns that a new version needs are usually added by LMOnext itself when you open the admin area. Then open a league and the start page and check the table, fixtures and logos.
8. **Check addons.** Open **Addons** and update addons for which an update is shown. Some addons require a minimum version of the core and otherwise cannot be installed or updated.
9. **Switch off maintenance mode.** If there are display problems, clear the browser cache once, because stylesheets and images may still come from the cache.

### If something goes wrong

Activate maintenance mode, restore the old files and, if necessary, restore the database from the backup of step 2 (see [Maintenance and backup](#maintenance)). Therefore keep a copy of the old installation until the test has been successful.

---

## 6. Legal

LMOnext is licensed under the **GNU General Public License, version 3** (GPL-3.0-only). You may freely use, modify and distribute the software. You will find the full license text in the file `LICENSE`.
