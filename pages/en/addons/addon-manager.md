# Addon manager

**Menu item:** **Addons** 🧩 in the admin area · part of the core, you do not have to install it

## What does it do?

The addon manager manages all addons: It shows the installed addons, activates and deactivates them, installs new ones (from the catalog, from GitHub or via ZIP) and checks for updates. An overview of the official addons is under [Addons](#addons).

Each addon lives in the folder `addon/` and contains a file `addon.json` with name, version, description and required core version. The manager recognizes addons by this automatically. On activation it registers the addon's functions (menu items, pages, hooks), on deactivation it removes them again, **without deleting files**.

## The overview

At the top are the counters **Total addons**, **Activated** and **Deactivated**. The tabs filter by type:

| Tab | Content |
|---|---|
| **All** | all installed addons |
| **Admin** | addons with functions in the admin area |
| **Frontend** | addons with functions for visitors |
| **Admin + Frontend** | addons with both, for example the [Prediction game](#addon-tipp) |
| **Standalone** | addons with files that can be called on their own, for example for embedding on other sites |
| **Settings** | Installation via ZIP or URL, GitHub token and diagnostics |
| **Discover** | Catalog of the official addons |

For each addon the table shows **type**, **version**, **description** and **status**. In the detail you see the **minimum core version**, the addon's **database tables** and the **dependencies**.

## Activating and deactivating addons

With **Activate** and **Deactivate** you switch an addon on or off. Deactivating asks for confirmation first, because the functions in the admin and visitor area then no longer apply.

Something may not work:

- **Core version too low:** The addon needs a newer LMOnext version.
- **Dependencies missing:** The addon requires another addon that is not active.
- **An active addon depends on it:** An addon cannot be deactivated as long as an activated addon needs it.

## Installing new addons

### From the catalog (Discover)

In the **Discover** tab are all official addons. **Install** downloads the **latest published release** directly from the addon's GitHub repository. Addons that are already installed are marked.

### From a GitHub URL

Under **Settings → Install addon from GitHub URL** you enter the address of a **public** GitHub repository, for example `https://github.com/owner/repo`. The repository must have at least one **published release** with a valid `addon.json`. A mere branch or commit is not enough.

### Via ZIP file

Under **Settings → Install addon via ZIP** you upload a ZIP file (at most 7 MB). The `addon.json` may be directly in the main folder or in a subfolder, as is usual with GitHub archives. If the addon already exists, the manager creates a backup first.

### Security check

Every installation and every update goes through the same checks. An installation is rejected if

- the ZIP file contains inadmissible file paths,
- it contains file types that are not allowed (allowed are `php`, `json`, `md`, `txt`, `png`, `jpg`, `jpeg`, `gif`, `svg`, `ico`, `webp`, `css`, `js`),
- a PHP file does not contain valid PHP code or
- a file contains suspicious calls, for example shell execution or dynamic code execution.

Even so, only install addons from sources you trust.

## Updates

**Check for updates** queries the latest release for each addon with a GitHub address. If there is a newer version, it appears in the version column, and **Install update** applies it. The previous files are automatically backed up as a ZIP beforehand. A table **Update check results** shows for each addon the current and the latest version as well as the reason if a check was not possible (for example "no GitHub repo", "no release" or "rate limit").

An update only succeeds if

- a GitHub repository is entered in the addon's `homepage`,
- a release exists there,
- the server reaches GitHub and has the PHP extension **ZipArchive** and
- the addon name in the release matches the local addon.

The check results are cached for **60 minutes**. In addition, the manager shows a notice when updates are available.

### GitHub token (optional)

Without logging in, GitHub allows only **60 requests per hour**. If you reach the limit, the manager reports "rate limit". A **personal access token** raises it to **5,000 requests per hour**:

1. In GitHub open **Settings → Developer settings → Personal access tokens**.
2. Choose **Generate new token (classic)**.
3. Tick the scope `public_repo`. This is enough for public repositories.
4. Copy the token and paste it under **Settings** in the addon manager.
5. Click **Save token**. The token is stored in the database.

With **Delete token** you return to the default limit. An expired or revoked token is shown as "Invalid" in the diagnostics. The check then continues anonymously.

## Diagnostics

Under **Settings → Diagnostics** the manager checks what is needed for installation and updates: whether `allow_url_fopen` is on, whether the **cURL** extension is available (as a substitute for HTTP calls), whether **ZipArchive** is available, whether a **GitHub token** is set and valid, how old the **update cache** is and which **PHP version** is running. If both `allow_url_fopen` and cURL are missing, the server cannot load anything from GitHub.

## Deleting an addon's data

Some addons create their own tables in the database. They are preserved on deactivation. For a **deactivated** addon, **Delete data** deletes these tables **irrevocably**. The addon's code is preserved, and you can activate it again later, but then without the old data. Deleting asks for confirmation first and names the affected tables.

> **Tip:** Create a backup before deleting (see [Maintenance and backup](#maintenance)).

## Demo instances

On a demo instance the operator can block installing and updating addon code. Activating and deactivating already installed addons then remains possible.
