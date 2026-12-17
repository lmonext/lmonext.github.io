# Settings

The **Settings** menu has three tabs: **Options**, **Display/appearance** and **Info**. Settings of an individual league, on the other hand, are found with the league itself (see [Leagues](#leagues)).

1. [Options](#1-options)
2. [Display/appearance](#2-display-appearance)
3. [Info](#3-info)

---

## 1. Options

| Setting | Meaning |
|---|---|
| **Default language** | Language for new visitors and sessions of this admin area |
| **Time zone** | applies to the whole application: date displays as well as `.l98` import and export. The current time in the selected zone is shown. |
| **Change password** | current password and the new password twice |

---

## 2. Display/appearance

These settings apply to the **visitor area** of all leagues:

| Setting | Effect |
|---|---|
| **Active template** | the design that visitors see (see [Customization and templates](#customization)) |
| **Allow visitors to switch the template** | visitors get a dropdown and can choose a different design, for their own session only |
| **Show PDF export for visitors** | shows or hides the PDF buttons in results, table, fixtures and team comparison, for leagues and knockout tournaments |
| **Show team comparison (head-to-head) for visitors** | shows or hides the comparison icon on all matches |
| **Show language selection** | shows or hides the language selection for visitors |
| **Show league overview** | with "no", the link "← Back to overview" and the league selection on the start page (active leagues and archive) disappear. Leagues can then only be reached directly via `liga.php?id=LIGA_ID`. This is intended for operators who embed only a single league. |
| **Show team logos** | applies to all leagues and cups. Replaces the former "Show logo" setting in the individual leagues. |
| **Minimum height for team logos (pixels)** | applies to single and bulk upload. Smaller pixel images are rejected, `0` switches the check off. |

---

## 3. Info

The **Info** tab shows you the state of the installation:

- **PHP version** and the required **PHP extensions** with status (required, loaded, not loaded)
- the **database connection** with server version. You change the connection parameters in the file `config.php`.
- the **connection security (SSL/HTTPS)**. If the site is only served via `http://`, LMOnext shows a warning.

If you have problems, check here first whether a required extension is missing.
