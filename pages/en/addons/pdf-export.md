# PDF export

**Addon:** `lmonext_addon-pdf-export`

1. [What does it do?](#1-what-does-it-do)
2. [Installation and setting](#2-installation-and-setting)
3. [Which PDFs are there?](#3-which-pdfs-are-there)
4. [Appearance of the PDF files](#4-appearance-of-the-pdf-files)
5. [Problems and solutions](#5-problems-and-solutions)

---

## 1. What does it do?

The addon creates PDF files for **results, table, fixtures and team comparison**. Visitors get buttons for this in the respective view. The PDF generation is completely contained in the addon and needs no external library and no command-line tool.

---

## 2. Installation and setting

Install and activate it in the admin area under **Addons**. Afterwards the option **Show PDF export for visitors** appears under **Settings → Display/appearance**. With it you show or hide the PDF buttons for visitors, for leagues and knockout tournaments alike. If the option is off, the buttons disappear, and even calling a PDF address no longer delivers a PDF.

The team comparison export additionally requires the [Team comparison](#addon-teamvergleich) addon.

---

## 3. Which PDFs are there?

The button is called **PDF** (tooltip "Export as PDF") and is below the respective view. The PDF shows what the visitor currently sees.

| View | Content of the PDF |
|---|---|
| **Results** | the displayed **matchday** or the displayed **round** of a knockout tournament. For the final with a third-place match, both matches appear as separate sections with their own date. |
| **Table** | the displayed table with the selected view (for example overall, home or away) and, for sports with several displays such as volleyball, with the same column selection (short, medium or full) |
| **Fixtures** | the fixtures of the **selected team** (leagues only, not knockout tournaments) |
| **Team comparison** | the direct encounters of two teams (only with the [Team comparison](#addon-teamvergleich) addon active) |

The file name is composed of the league name and the content, special characters become underscores, for example `Bundesliga_Tabelle.pdf`. The browser downloads the file.

---

## 4. Appearance of the PDF files

- **Format:** A4 portrait. Tables with very many columns (from twelve, for example the full volleyball table) appear in **landscape**.
- **Header:** Name of the league and the LMOnext logo.
- **Team logos:** They appear in the PDF only if logos are shown in the visitor view (see [Settings](#settings) and [Teams](#teams)). SVG logos can also be included. For this the server needs the PHP extension **Imagick** with SVG support.
- **Footer:** a copyright notice with the LMOnext version.

---

## 5. Problems and solutions

**The PDF button is missing.**
Check whether the addon is active and whether the option **Show PDF export for visitors** is switched on under **Settings → Display/appearance**.

**The PDF button is missing in the team comparison.**
For this, both addons, [PDF export](#addon-pdf-export) and [Team comparison](#addon-teamvergleich), must be active.

**Team logos are missing in the PDF.**
Logos appear only if displaying logos for visitors is switched on. SVG logos need Imagick with SVG support on the server. As a workaround, upload the logos as PNG, JPG or GIF.

> **Note:** The addon originally comes from the core and was split off as its own addon so that you can activate or deactivate it installation-wide.
