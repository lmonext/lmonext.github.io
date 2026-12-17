# Addons entwickeln

Diese Seite richtet sich an Entwickler, die ein eigenes Addon für LMOnext schreiben. Du brauchst PHP-Kenntnisse. Wer nur Addons einsetzen will, liest den [Addon-Manager](#addon-manager).

1. [Aufbau eines Addons](#1-aufbau-eines-addons)
2. [Die Datei addon.json](#2-die-datei-addon-json)
3. [Sprachdateien](#3-sprachdateien)
4. [Hooks](#4-hooks)
5. [Datenbanktabellen](#5-datenbanktabellen)
6. [Ein minimales Beispiel](#6-ein-minimales-beispiel)
7. [Paketieren und Installieren](#7-paketieren-und-installieren)
8. [Eigenständige Einstiegspunkte](#8-eigenstaendige-einstiegspunkte)

> **Vorbild:** Das Addon [Liga-Notizen](#addon-liga-notizen) ist ausdrücklich als einfaches Beispiel gedacht. Sein Quelltext (`lmonext_addon-liga-notizen` auf GitHub) zeigt Manifest, Handler, Ansicht, Sprachdateien und einen Hook auf kleinem Raum.

---

## 1. Aufbau eines Addons

Jedes Addon liegt in einem eigenen Ordner unter `addon/`. Der Ordnername entspricht dem Namen des Addons. Der Addon-Manager durchsucht `addon/` und erkennt jeden Unterordner mit einer gültigen `addon.json` als Addon.

```
addon/
└── mein-addon/
    ├── addon.json          Manifest (Pflicht)
    ├── handler_mein.php    Aktionen und Hook-Funktionen
    ├── view_mein.php       Ansicht im Adminbereich
    ├── lang/
    │   ├── de.php
    │   └── en.php
    └── CHANGELOG.md        optional
```

Der **Name** darf nur aus Kleinbuchstaben, Ziffern, Bindestrich und Unterstrich bestehen (`a-z`, `0-9`, `-`, `_`). Andere Namen lehnt der Manager bei der Installation ab.

---

## 2. Die Datei addon.json

Das Manifest beschreibt das Addon. Der Manager liest es bei jedem Aufruf.

| Feld | Bedeutung |
|---|---|
| `name` | eindeutiger Name (Pflicht) |
| `version` | Version des Addons, Format `X.X.X` |
| `type` | `admin` (nur Adminbereich), `frontend` (nur Besucherbereich), `both` (beides) oder `standalone` für ein Addon mit eigenem Einstiegspunkt (siehe [Abschnitt 8](#8-eigenstaendige-einstiegspunkte)). Ohne Angabe gilt `both`. |
| `description` | Beschreibung je Sprache, zum Beispiel `{ "de": "…", "en": "…" }` |
| `author`, `license`, `homepage`, `icon` | Angaben für die Anzeige im Manager. Die `homepage` auf GitHub (`github.com/Besitzer/Repository`) wird auch für die Update-Prüfung benutzt. |
| `min_core_version` | kleinste LMOnext-Version, mit der das Addon läuft. Ist der Core älter, lässt sich das Addon nicht installieren. |
| `dependencies` | Liste von Addons, die aktiv sein müssen |
| `admin_handlers` | PHP-Dateien, die im Adminbereich geladen werden |
| `admin_views` | Zuordnung Aktion → Ansichtsdatei, zum Beispiel `{ "notizen": "view_notizen.php" }` |
| `admin_nav` | Menüpunkte im Adminbereich: `action`, `icon`, `label_key` (Schlüssel aus der Sprachdatei) und `position` (kleine Zahl = weiter oben) |
| `frontend_handlers`, `frontend_views` | dasselbe für den Besucherbereich |
| `templates_dir` | Ordner mit eigenen Template-Dateien des Addons |
| `lang_dir` | Ordner der Sprachdateien, Vorgabe `lang/` |
| `db_tables` | Tabellen des Addons ohne Präfix, siehe [Abschnitt 5](#5-datenbanktabellen) |
| `hooks` | Einhängepunkte in den Core, siehe [Abschnitt 4](#4-hooks) |
| `standalone_entrypoints` | PHP-Dateien, die einzeln aufrufbar sein dürfen |

Beim **Aktivieren** lädt LMOnext zuerst die Sprachdateien und Templates **aller** aktiven Addons, danach die Handler-Dateien und erst zuletzt registriert es die Hooks. Deshalb darf ein Hook auf eine Funktion zeigen, die in einer Handler-Datei desselben Addons steht.

---

## 3. Sprachdateien

Pro Sprache liegt eine Datei `lang/de.php`, `lang/en.php` und so weiter im Addon. Jede Datei liefert ein Array mit Schlüsseln und Texten:

```php
<?php
return [
    'nav_mein'   => 'Mein Addon',
    'mein_title' => 'Mein Addon',
];
```

Geladen werden alle Sprachen, die LMOnext insgesamt unterstützt. Im Adminbereich holst du einen Text mit `t('schluessel')`, im Besucherbereich mit `tf('schluessel')`. Platzhalter schreibst du in geschweiften Klammern (`{liga}`) und füllst sie über ein Array.

> **Tipp:** Beginne jeden Schlüssel mit einem eigenen Präfix (zum Beispiel `notizen_`). Bei einem gleichen Schlüssel haben Texte des Core Vorrang. Neue Sprachen kannst du mit dem Addon [Translator](#addon-translator) pflegen.

---

## 4. Hooks

Hooks erlauben es, dass dein Addon an bestimmten Stellen des Core eingreift, ohne dass der Core das Addon kennen muss. Du trägst im Manifest den Ereignisnamen, den Namen einer Funktion und optional eine Priorität ein:

```json
"hooks": [
    { "event": "liga.deleted", "handler": "meinOnLigaDeleted", "priority": 10 }
]
```

Die Funktion bekommt ein Array und gibt es (verändert) zurück. Handler mit kleiner Priorität laufen zuerst. Ein Hook, dessen Funktion nicht existiert, wird übersprungen. Als Entwickler kannst du Hooks auch im Code mit `registerHook()` eintragen.

Aktuell bietet der Core diese Hooks:

| Ereignis | Wo | Daten |
|---|---|---|
| `liga.view_order` | Besucherbereich, Reiter einer Liga | `order`: Liste der Reiter, ergänze eigene Namen |
| `liga.view_render` | Besucherbereich | `view`, `liga_id`; liefere den Inhalt deines Reiters in `inhalt` |
| `liga.tab_labels` | Besucherbereich | `labels`, `liga_id`: Beschriftungen der Reiter anpassen |
| `liga.ticker_block` | Besucherbereich, über den Reitern | `liga_id`; Ausgabe in `html` |
| `liga.compare_icon` | Besucherbereich, je Begegnung | Teams; Symbol in `html` |
| `liga.compare_modal_assets` | Besucherbereich | `liga_id`; Zusatz-HTML in `html` |
| `liga.h2h_matches`, `liga.h2h_payload` | Besucherbereich | Daten des Teamvergleichs |
| `frontend.home_cards` | Startseite | Liste von Karten, jede mit `html` |
| `admin.spieltag_partie_row` | Adminbereich, Spieltag | `partie_id`, `liga_id`, `heim_id`, `gast_id`; eigener Link in `html` |
| `admin.footer` | Adminbereich | `action` |
| `liga.deleted` | nach dem Löschen einer Liga | `liga_id`, `liga_name` |
| `team.deleted` | nach dem Löschen eines Teams | `team_id` |

Mit `liga.deleted` und `team.deleted` räumst du eigene Daten auf, die an einer Liga oder einem Team hängen.

---

## 5. Datenbanktabellen

Eigene Tabellen legt ein Addon selbst an, am einfachsten mit `CREATE TABLE IF NOT EXISTS` beim ersten Aufruf. Den Tabellennamen setzt du mit dem Präfix des Systems zusammen (Funktion `tbl('name')`). Trage den Namen **ohne** Präfix unter `db_tables` im Manifest ein. Dann zeigt der Manager die Tabellen an, und bei einem deaktivierten Addon erscheint die Schaltfläche, die diese Daten endgültig löscht.

Erlaubt sind für diese Namen nur Buchstaben, Ziffern und Unterstrich. Nutze für alle Abfragen vorbereitete Statements (`prepare`/`execute`).

---

## 6. Ein minimales Beispiel

**addon.json**

```json
{
    "name": "mein-addon",
    "version": "1.0.0",
    "type": "admin",
    "description": { "de": "Beispiel", "en": "Example" },
    "author": "Dein Name",
    "license": "GPL-3.0-only",
    "min_core_version": "1.9.2",
    "dependencies": [],
    "admin_handlers": ["handler_mein.php"],
    "admin_views": { "mein": "view_mein.php" },
    "admin_nav": [
        { "action": "mein", "icon": "🧩", "label_key": "nav_mein", "position": 60 }
    ],
    "lang_dir": "lang/",
    "db_tables": [],
    "hooks": []
}
```

**view_mein.php** (die Ansicht, die für die Aktion `mein` angezeigt wird)

```php
<h2><?php echo h(t('mein_title')); ?></h2>
```

Nach dem Kopieren des Ordners nach `addon/` erscheint das Addon im [Addon-Manager](#addon-manager). Nach dem **Aktivieren** erscheint der neue Menüpunkt im Adminbereich.

---

## 7. Paketieren und Installieren

Zum Weitergeben packst du den Ordner als ZIP-Datei. Beachte:

- Die `addon.json` darf direkt im Hauptordner oder in einem Unterordner liegen, wie bei GitHub-Archiven.
- Das ZIP darf höchstens **7 MB** groß sein.
- Erlaubt sind nur die Dateiendungen `php`, `json`, `md`, `txt`, `png`, `jpg`, `jpeg`, `gif`, `svg`, `ico`, `webp`, `css` und `js` sowie übliche Textdateien wie `LICENSE` oder `README`. Pfade mit `../` sind verboten.
- Beim Installieren prüft LMOnext den Inhalt. Es lehnt Pakete ab, deren PHP-Dateien Syntaxfehler haben oder Aufrufe wie `eval`, `exec`, `system`, `shell_exec`, `passthru`, `proc_open` oder `popen` enthalten. Auch Dateien unter `.github/` mit der Endung `.yml` oder `.yaml` sind nicht erlaubt.
- Ersetzt du ein vorhandenes Addon, sichert LMOnext die alte Version vorher als ZIP.
- Für **Updates über GitHub** trägst du bei `homepage` die Adresse deines Repositories ein und veröffentlichst Versionen als **Release**. Der Manager vergleicht die Release-Version mit der installierten.

Installieren lässt sich das Paket per ZIP-Upload oder aus einer GitHub-Adresse (siehe [Addon-Manager](#addon-manager)).

---

## 8. Eigenständige Einstiegspunkte

Manche Addons liefern Dateien, die auch außerhalb von LMOnext aufgerufen werden, zum Beispiel ein Ticker für fremde Webseiten. Solche Dateien trägst du unter `standalone_entrypoints` im Manifest ein. Nur dort aufgeführte Dateien sind über `addon-run.php?addon=<name>&file=<datei>.php` erreichbar. Alle anderen Dateien lehnt `addon-run.php` ab.
