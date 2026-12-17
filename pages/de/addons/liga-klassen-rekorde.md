# Liga-Klassen und Rekorde

**Addon:** `lmonext_addon-liga-klassen-rekorde` · Menüpunkt **Liga-Klassen** im Adminbereich

## Was macht es?

Eine **Liga-Klasse** bündelt mehrere Saisons derselben Wettbewerbsserie, zum Beispiel „1. Fußball-Bundesliga“ über viele Jahre. Darauf aufbauend zeigt das Addon über alle Saisons einer Klasse hinweg:

- die **Meisterliste** mit Meister-Historie und einer Statistik, wer wie oft Meister war
- **Rekordspiele und Serien**, unter anderem höchster Sieg, ergebnisreichste Partien, höchste Unentschieden, Spiele ohne Gegentore oder ohne eigene Tore, längste Serie an Tabellenplatz 1, längste Siegesserien, Serien ohne Niederlage oder ohne Sieg, Niederlagenserien, Unentschieden-Serien und Serien ohne Gegentor oder ohne eigenes Tor

## Klassen anlegen

1. Öffne **Liga-Klassen** und lege mit **Neue Klasse** eine Klasse an. Du wählst **Logos anzeigen** und den **Teamnamen** für Meisterliste und Rekorde (**Kurz**, **Mittel** oder **Lang**).
2. Ordne die Saisons zu. In den Einstellungen jeder Liga gibt es dafür die Felder **Saison** (z. B. „2025/26“) und **Liga-Klasse**. Unter **Liga-Klassen** kannst du außerdem **mehrere Saisons auf einmal** speichern.
3. Unter **Vorschläge zum Gruppieren** schlägt das Addon vor, bisher nicht zugeordnete Ligen mit ähnlichem Namen als Klasse zusammenzufassen. Prüfe den Namen und übernimm den Vorschlag mit **Klasse anlegen**, oder ignoriere ihn.

Wenn du eine Klasse löschst, bleiben die zugeordneten Ligen erhalten, verlieren aber ihre Zuordnung. Pro Sportart darf ein Klassenname nur einmal vorkommen.

## Auf der Webseite einbinden

Meisterliste und Rekorde bindest du auf eigenen Seiten ein, zwei Wege:

**Per `include`:**

```php
<?php
$rk_klasse = 12;   // ID der Liga-Klasse
include('/PfadZuLMOnext/addon/liga-klassen-rekorde/lmo-rekorde.php');
?>
```

**Per `iframe`:**

```html
<iframe src="https://www.example.org/lmonext/addon-run.php?addon=liga-klassen-rekorde&file=lmo-rekorde.php&rk_klasse=12"
        width="900" height="700"></iframe>
```

Die **ID der Klasse** kopierst du in der Klassenliste mit einem Klick.

| Parameter | Bedeutung |
|---|---|
| `rk_klasse` | ID der Liga-Klasse (Pflicht) |
| `rk_view` | `meister` (Standard) oder `rekorde` |
| `rk_limit` | Anzahl der Einträge je Rekordliste (Standard: 10) |
| `rk_template` | Name des Templates (Standard: `standard`) |
