# LMOnext-Hilfe

*[English version below](#lmonext-help)*

**Hilfe ansehen:** [https://lmonext.github.io/](https://lmonext.github.io/)

Statische, mehrsprachig vorbereitete Hilfe für [LMOnext](https://github.com/lmonext/core). `index.html` lädt die Seiten als Markdown aus `pages/<sprache>/` und rendert sie im Browser (Aufbau wie die LMO-Hilfe).

**Wichtig:** Die Seiten werden per `fetch` geladen. Auf einem Webserver funktioniert das, beim Öffnen per Doppelklick (`file://`) nicht.
Lokal testen: `python3 -m http.server` im Ordner starten und `http://localhost:8000/` öffnen.

## Stand

Deutsch ist die Hauptsprache. Alle Seiten gibt es auch auf Englisch (`pages/en/`). Fehlt einmal eine englische Seite, wird sie mit Hinweis auf Deutsch angezeigt.

| Kapitel | Stand |
|---|---|
| Home, Inhaltsverzeichnis, Erste Schritte | geschrieben |
| Addons (Übersicht, Ewige Tabelle, Mini-Tabelle, Mini-Next, Spielerstatistik, Relegation, Tabellenrechner, Viewer) | geschrieben |
| Adminbereich | geschrieben |
| Ligen | geschrieben |
| Teams | geschrieben |
| Import/Export, Archiv | geschrieben |
| Benutzer, Wartung, Einstellungen, Anpassung | geschrieben |
| Update (in „Erste Schritte“), Häufige Fragen, Addons entwickeln | geschrieben |

## Neue Seite hinzufügen

1. Markdown-Datei in `pages/de/` anlegen (Addon-Seiten in `pages/de/addons/`).
2. Seite in `assets/js/app.js` eintragen (`pages`, `pageSlugMap`; bei Addons zusätzlich `addonPages`, `addonSlugMap`).
3. Menüeinträge in `index.html` (oben im Dropdown und in der Seitenleiste) und Beschriftung in `i18n/de.json` bzw. `i18n/en.json` ergänzen.

## Links in den Markdown-Seiten

- Andere Seite: `[Text](#leagues)`
- Abschnitt einer anderen Seite: `[Text](#getting-started/3-installation)`
- Abschnitt der aktuellen Seite: `[Text](#1-einleitung)`
- Anker = Überschrift in Kleinbuchstaben, ä/ö/ü/ß → ae/oe/ue/ss, alles andere → `-`.

## Bibliotheken (lokal in `assets/vendor/`)

Bootstrap 5.3.3, Bootstrap Icons 1.11.3, marked 14.1.4, flag-icons 7.2.3. Es werden keine externen CDNs geladen.

---

# LMOnext Help

**View the help:** [https://lmonext.github.io/](https://lmonext.github.io/)

Static help for [LMOnext](https://github.com/lmonext/core), prepared for several languages. `index.html` loads the pages as Markdown from `pages/<language>/` and renders them in the browser (same structure as the LMO help).

**Important:** The pages are loaded with `fetch`. This works on a web server, but not when opening the file by double-click (`file://`).
To test locally, start `python3 -m http.server` in the folder and open `http://localhost:8000/`.

## Status

German is the main language. All pages are also available in English (`pages/en/`). If an English page is ever missing, it is shown in German with a notice.

| Chapter | Status |
|---|---|
| Home, table of contents, getting started | written |
| Addons (overview, All-time table, Mini table, Mini-Next, Player statistics, Relegation, Table calculator, Viewer) | written |
| Admin area | written |
| Leagues | written |
| Teams | written |
| Import/export, archive | written |
| Users, maintenance, settings, customization | written |
| Update (in "Getting started"), FAQ, developing addons | written |

## Adding a new page

1. Create a Markdown file in `pages/de/` (addon pages in `pages/de/addons/`).
2. Register the page in `assets/js/app.js` (`pages`, `pageSlugMap`; for addons also `addonPages`, `addonSlugMap`).
3. Add the menu entries in `index.html` (top dropdown and sidebar) and the labels in `i18n/de.json` and `i18n/en.json`.

## Links in the Markdown pages

- Another page: `[Text](#leagues)`
- Section of another page: `[Text](#getting-started/3-installation)`
- Section of the current page: `[Text](#1-einleitung)`
- Anchor = heading in lowercase, ä/ö/ü/ß → ae/oe/ue/ss, everything else → `-`.

## Libraries (local in `assets/vendor/`)

Bootstrap 5.3.3, Bootstrap Icons 1.11.3, marked 14.1.4, flag-icons 7.2.3. No external CDNs are loaded.
