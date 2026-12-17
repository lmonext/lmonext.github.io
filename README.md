# LMOnext-Hilfe

**Hilfe ansehen:** [https://lmonext.github.io/](https://lmonext.github.io/)

Statische, mehrsprachig vorbereitete Hilfe für [LMOnext](https://github.com/lmonext/core). `index.html` lädt die Seiten als Markdown aus `pages/<sprache>/` und rendert sie im Browser (Aufbau wie die LMO-Hilfe).

**Wichtig:** Die Seiten werden per `fetch` geladen. Auf einem Webserver funktioniert das, beim Öffnen per Doppelklick (`file://`) nicht.
Lokal testen: `python3 -m http.server` im Ordner starten und `http://localhost:8000/` öffnen.

## Stand

Deutsch ist die Hauptsprache. Englisch ist in der Oberfläche vorbereitet; fehlende englische Seiten werden mit Hinweis auf Deutsch angezeigt.

| Kapitel | Stand |
|---|---|
| Home, Inhaltsverzeichnis, Erste Schritte | geschrieben |
| Addons (Übersicht, Ewige Tabelle, Mini-Tabelle, Mini-Next, Spielerstatistik, Relegation, Tabellenrechner, Viewer) | geschrieben |
| Adminbereich | geschrieben |
| Ligen | geschrieben |
| Teams | geschrieben |
| Import/Export, Archiv | geschrieben |
| Benutzer, Wartung, Einstellungen, Anpassung | geschrieben |
| Update (in „Erste Schritte“), Häufige Fragen, Addons entwickeln | geschrieben (nur Deutsch) |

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
