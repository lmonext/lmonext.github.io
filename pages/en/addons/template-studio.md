# Template Studio

**Addon:** `lmonext_addon-template-studio` · Menu item **Template Studio** 🎨 in the admin area · free (freeware)

**Download:** [liga-manager-online.org/template-studio](https://www.liga-manager-online.org/template-studio)

1. [What does it do?](#1-what-does-it-do)
2. [Requirements and installation](#2-requirements-and-installation)
3. [The overview](#3-the-overview)
4. [Beginners: copy a template and change colors](#4-beginners-copy-a-template-and-change-colors)
5. [Designer](#5-designer)
6. [Visual: clicking elements](#6-visual-clicking-elements)
7. [Professionals: editing files](#7-professionals-editing-files)
8. [Validation: what is allowed?](#8-validation-what-is-allowed)
9. [Preview](#9-preview)
10. [Activating and deleting](#10-activating-and-deleting)
11. [Earlier versions](#11-earlier-versions)
12. [Export and import](#12-export-and-import)
13. [Where are the files?](#13-where-are-the-files)
14. [Problems and solutions](#14-problems-and-solutions)
15. [Demo mode](#15-demo-mode)
16. [License](#16-license)

---

## 1. What does it do?

With Template Studio you create and edit the **templates** (the design of the visitor pages) directly in the browser. You do not need FTP access for this. How templates are structured and which placeholders exist is described under [Customization and templates](#customization).

There are three ways of working, depending on your prior knowledge:

| Tab | For whom | What you do |
|---|---|---|
| **Designer** | Beginners | Change colors, corner rounding, font and maximum page width via a form. A **live preview** next to it shows every change immediately. |
| **Visual** | Beginners and advanced users | Click an element in the preview and change colors, font, spacing and borders on the right. |
| **Files (Pro)** | Professionals | Edit the HTML and CSS of the template files directly. |

Further tabs are **Overview**, **Preview** and **Export**.

Templates apply **to the whole installation**. Visitors can only switch them if you have allowed this in the [Settings](#settings).

---

## 2. Requirements and installation

- LMOnext from version 1.9.0.
- The folder `template/` must be **writable** for the web server, as must `store/` (the backups are stored there).
- For export and import, the server needs the PHP extension **zip**.
- You upload the ZIP file in the admin area under **Addons** and activate it (see [Addon manager](#addon-manager)). Afterwards **Template Studio** appears in the menu.

If `template/` is not writable, the Studio shows a notice. New templates and changes are then only possible after the write permissions have been set.

---

## 3. The overview

The overview lists all templates with name, description and **type**:

| Type | Meaning | Editing |
|---|---|---|
| **Bundled** | the templates of the core (`default`, `light`, `dark`, `colored`, `matchday`) | no, **read-only**, only **View** and **Create copy** |
| **Own (Studio)** | created or imported in the Studio | yes |
| **Placed manually** | placed in `template/` via FTP | no, only view and copy |

The active template is marked **active**. For copies, it says below what they are based on.

**Creating a new template:** Choose a **base template**, assign a **display name** and optionally a **folder name** and a **description**. The new template starts as a copy of the base template. The **folder name** consists of 2 to 40 characters (`a–z`, `0–9`, `-` and `_`). If you leave it empty, the Studio forms it from the display name, with umlauts being transcribed.

In the overview of your own template you can also change the **display name** and **description**.

---

## 4. Beginners: copy a template and change colors

1. Open **Template Studio → Overview**. With **Create copy** create your own copy of a bundled template.
2. The Studio opens the copy in the **Designer** tab.
3. Change the **colors**, for example page background, cards, text color, accent color and table header. Under **Shape and font** you set corner rounding, font and **maximum page width**.
4. With **Save** you take over the changes. Before that, the Studio automatically creates a backup.
5. With **Set as active template** you make the template visible to all visitors (see [Activating and deleting](#10-activating-and-deleting)).

You can also choose the active template under **Settings**.

---

## 5. Designer

The Designer changes the color variables in the template's layout. On the left is the form, on the right the **live preview** with page selection and device buttons. Every input appears immediately, but it is only **saved** with **Save**. **Save & preview** saves and switches to the Preview tab.

| Group | Content |
|---|---|
| **Colors** | Page background, cards and surfaces, border lines, text color, muted text, accent color (links, buttons), green (win, success), yellow (note), red, down and loss, labels, table header, prediction game table header, button font and the colors of the PDF button |
| **Shape and font** | Corner rounding, font, **maximum page width** in pixels |
| **More colors in the layout** | Colors that are fixed in the layout and not defined as a variable. A change replaces the color **everywhere** it occurs. Next to it, you see how often it is used. |
| **Custom CSS** | additional CSS rules that apply after the default design |

Which variables exist depends on the layout. If a layout contains no `:root` block with color variables, the Designer points this out. Then use the custom CSS or the file editor.

**Custom CSS:** Type only CSS rules without HTML. `@import` is not allowed, and the braces `{` and `}` must occur in pairs, otherwise the Studio refuses to save. Derived colors work with relative color syntax, for example a complementary color with `hsl(from var(--yellow) calc(h + 180) s l)` or a semi-transparent one with `rgb(from var(--accent) r g b / .5)`.

**Values of the variables:** Letters, digits and the characters `# % . , ( ) ' " _ / -` are permitted, up to 200 characters. `url(...)`, `expression` and `javascript` are excluded.

---

## 6. Visual: clicking elements

In the **Visual** tab you click an element in the preview, for example the table header, a table row or a button. The settings appear on the right. **Save** takes over the adjustment.

| Group | Properties |
|---|---|
| **Font** | Font color, typeface, font size, font weight, font style, alignment, capitalization, underline, letter spacing, line height |
| **Background** | Background color |
| **Spacing** | Padding, margin (either **all sides equal** or top, right, bottom, left individually) |
| **Border** | Width, style, color, rounding |
| **Effects** | Shadow (light, medium, strong), opacity, visibility |
| **Size** | Width, maximum width |

- **Applies to:** The Studio shows which elements the selection refers to and how often it occurs on the page. If it affects very many elements, it is better to choose a **class**. For a selection by element type, such as all `<td>`, the adjustment applies in the **whole template**, not only on the displayed page. With **Parent elements** you change the selection.
- **State:** You style an element in its normal state or **on mouse hover**.
- **Screen:** You limit an adjustment to a range:

  | Selection | Applies to |
  |---|---|
  | all sizes | every screen size (also replaces the template's values for tablet and phone) |
  | desktop only | from 1025 px |
  | tablet and phone | up to 1024 px |
  | tablet only | 601 to 1024 px |
  | phone only | up to 600 px |

  A click on **Desktop**, **Tablet** or **Phone** in the bar at the top switches the preview and sets the screen accordingly. This way your changes apply to the size you are currently seeing. The desktop view is rendered at full width and shown scaled down even when space is narrow.
- **Colors of the template:** A palette offers the colors the template already uses.
- **Select: on / off:** If selection is off, links in the preview are clickable again and you can switch to other pages. If an element contains links, they keep their own color. **Edit links inside** selects them specifically.
- **Before** briefly hides all adjustments so you can compare with the original template.
- **Undo** and **Discard** take back changes as long as they are not saved. You find saved adjustments under **Saved adjustments** and remove them there one by one. **Remove value** resets a single property to "as in the template".
- **Open in code** jumps to the responsible file in the Pro editor.

The adjustments take precedence over the template's CSS, also on the phone. They are saved in the file `layout.tpl.php` in a separate area. The Studio shows "unsaved changes" as long as you have not saved.

---

## 7. Professionals: editing files

In the **Files (Pro)** tab you edit the template's files:

| Group | Files |
|---|---|
| **Skeleton** | `layout.tpl.php` |
| **Pages** | `home.tpl.php`, `liga.tpl.php`, `liga_not_found.tpl.php`, `tippspiel.tpl.php` |
| **Building blocks** | all files in the subfolder `partials/`, for example tables, fixtures, calendar, knockout bracket and archive |

Only these known files can be edited, no freely chosen paths. Files that you have not yet adjusted are marked as **inherited from the default template**. On first saving, a file of your own is created.

- You write only **HTML and CSS** with placeholders of the form `<!--Placeholder-->`. **PHP and JavaScript** are not allowed (see [Placeholders](#customization/5-placeholders)).
- If you type `<!--`, the editor suggests the matching placeholders. A list shows which placeholders the file knows, which you use, which are **not used** and which are **missing as required**. A click inserts the placeholder at the cursor position.
- **Check** shows errors and warnings without saving.
- **Ctrl+S** saves.
- **Reset to base template** restores the original file. For a building block that the template has only inherited, it removes your own file.

The Studio adapts line endings (Windows or Linux) to the existing file. A byte order mark at the start of the file is removed.

---

## 8. Validation: what is allowed?

Every file is checked by the same rules when saving, when **checking**, when importing and before activating. This protects your site: Even a faulty or smuggled-in template cannot execute program code.

**Errors** prevent saving:

| Rule | Description |
|---|---|
| Size and character set | at most **400 KB** per file, valid UTF-8 without null bytes |
| PHP | no PHP tags (`<?`, `<%`) |
| JavaScript | no `<script>` blocks and no event attributes such as `onclick`. Exempt are blocks that occur **character for character** in the bundled templates. Only this makes it possible to copy these templates. |
| Dangerous addresses | `javascript:`, `vbscript:` and `data:` (also HTML-encoded) |
| Inadmissible elements | `<iframe>`, `<object>`, `<embed>`, `<applet>`, `<base>`, `<frame>`, `<frameset>` and `<meta http-equiv="refresh">` |
| Dangerous CSS | `expression()`, `behavior`, `-moz-binding` and `@import` |
| Required placeholders | see table below |

**Required placeholders** (without them the content is missing):

| File | Placeholder |
|---|---|
| `layout.tpl.php` | `<!--Hauptteil-->` |
| `home.tpl.php` | `<!--AktiveLigenInhalt-->` |
| `liga.tpl.php`, `tippspiel.tpl.php` | `<!--ViewInhalt-->` |
| Building blocks | one placeholder per building block for the main content, for example `<!--Tabs-->`, `<!--Zeilen-->`, `<!--Rows-->`, `<!--Wochen-->`, `<!--Rounds-->` or `<!--Optionen-->`. The placeholder list of the opened file shows which are required. |

**Notes** (warnings) do not prevent saving:

| Note | Meaning |
|---|---|
| **Unknown placeholder** | The placeholder is not known and is not replaced. Usually a typo. |
| **Loads content from an external address** | `<link>`, `<img>`, `<source>`, `<video>`, `<audio>`, `<track>` or `url()` in CSS point to a foreign server, for example for fonts or images. This can be **relevant for data protection**, because visitors then transmit data to the third-party provider. Normal links (`<a href>`) do not count. |

For your site, the second note means: Embed fonts and images from your own server where possible, or clarify the embedding in your privacy policy.

---

## 9. Preview

The **Preview** tab shows the **real visitor pages** with the chosen template, without changing the active template. At the top you choose:

- **Page:** start page, league page or the page "League not found",
- **League**, **tab** and **matchday** (for the league page),
- **Width:** desktop, tablet or phone,
- **Open in new tab** shows the same page in a window of its own.

The selection also follows when you click on within the preview itself. The preview is meant for administrators only: It opens via a **signed link** that is valid for **six hours** and is not indexed by search engines. If the preview shows "Link invalid or expired", open it again in the Studio.

---

## 10. Activating and deleting

**Activating:** **Set as active template** shows the template to all visitors. Before a **custom** template becomes active, the Studio checks it:

- The template must have a layout.
- All your own files must pass the validation from section 8.

If there is an error, the previous template stays active. The message names the affected file, and the Studio opens it in the editor. This keeps the visitor pages intact even if a template was changed via FTP. The bundled templates are verified and can be activated without further checks.

**Deleting:** **Delete template** removes a custom template **including all backups** irrevocably. The **active template** cannot be deleted. Activate another one first.

---

## 11. Earlier versions

On every save, reset and restore, the Studio first stores the current version. The **last 20 versions of each file** are kept, older ones are removed automatically. In the Pro editor you see them under **Earlier versions** with time and size. **Restore** brings a version back. The version is checked as when saving, and the current one is backed up beforehand as well.

---

## 12. Export and import

**Export:** The **Export** tab downloads the template with **Download as ZIP**. The ZIP contains the `template.json` and all **custom** files of the template. It can be imported again in any LMOnext installation.

**Import:** Under **Import template from ZIP** you choose a ZIP file and optionally specify a folder name.

- The ZIP needs a valid `template.json`. If all files are in a common folder in the ZIP, the Studio recognizes it.
- Only **known template files** are taken over. All others are **ignored**, the message names the first file names. This way, for example, a typo in the name of a building block stands out.
- Every file is checked as when saving. Files with PHP or JavaScript lead to the rejection of the **whole** ZIP.
- If the folder name is already taken, the Studio appends a number (`-2`, `-3` …). A name that belongs to a bundled template is also modified.
- Limits: **4 MB** per ZIP, **80** entries, **400 KB** per file.

> **Important:** Export your own templates regularly. If you replace the core folder `template/` during an update, your own templates may be overwritten (see [Update](#getting-started/5-update)).

---

## 13. Where are the files?

| What | Where |
|---|---|
| Custom templates | `template/<folder-name>/` with `template.json`, the files and `partials/` |
| Backups | `store/template_studio/<folder-name>/` |
| Active template | as a setting in the database (`active_template`) |

The Studio creates a `.htaccess` in every template folder so that the files cannot be called directly via address. The backups under `store/` are **not** part of an LMOnext database backup. Important templates therefore belong in the export.

---

## 14. Problems and solutions

| Problem | Cause and solution |
|---|---|
| Notice "Folder template/ is not writable" | Set the write permissions for `template/` (see [Getting started](#getting-started)). |
| "This template is read-only" | Bundled and manually placed templates cannot be changed. Create a copy. |
| Saving is rejected | The file contains an error from section 8. The editor shows the line. Your text is preserved in the editor. |
| A required placeholder is missing | Insert it, the list "Placeholders of this file" shows it as **Required – missing**. |
| My font or image is loaded from a foreign server (note) | The note is only a warning. Check data protection or embed the file from your server. |
| "The template cannot be activated" | A file contains an error or the layout is missing. Open the named file and correct it, or reset it to the base template. |
| The Designer shows no colors | The layout has no `:root` block with color variables. Use the custom CSS or the file editor. |
| Import fails | Check `template.json`, the file names and the size. The message names the first problems. Without the PHP extension **zip**, import and export are not possible. |
| The preview reports "Link invalid or expired" | The preview link is valid for six hours. Open the preview again in the Studio. |
| My adjustment has no effect | In the **Visual** tab check the screen (for example "phone only" does not apply on the desktop) and the state. For very general selections choose a class. |
| After the update my template is missing | The folder `template/` was overwritten. Import the last export. |

---

## 15. Demo mode

With `define('DEMO_MODE', true);` in the file `config.php`, the Studio can be tried out without changing anything. All tabs work, changes appear immediately in the preview, but **nothing is saved**. Creating, activating, renaming, deleting, export and import are also blocked. **Check** in the file editor remains usable.

---

## 16. License

Template Studio is **freeware**. You may use it free of charge for your own websites. The program code **must not be modified**, the software **must not be passed on** or offered for download elsewhere, and any **commercial exploitation** is prohibited, including paid setup for third parties. Downloading is only permitted via the official website. The templates you create with it belong to you and may be freely changed and passed on. The bundled file `LICENSE.md` is binding.
