# Relegation (lmo-relegation)

**Datei:** `addon/relegation/lmo-relegation.php`
**Template-Verzeichnis:** `addon/relegation/templates/`
**Version:** 1.0.0 · GPL-3.0-only

## Was macht es?

Zeigt die aktuelle Tabellensituation rund um eine Relegation zwischen zwei Ligen: In der Oberliga die Plätze rund um den Abstiegsrelegationsrang, in der Unterliga die Plätze rund um den Aufstiegsrelegationsrang, dazwischen zwei Hinweisbanner mit den jeweils betroffenen Teams.

Reine Momentaufnahme auf Basis der aktuellen Tabellenstände — das Ergebnis eines eventuell schon gespielten oder noch bevorstehenden echten Relegationsspiels wird nicht berücksichtigt (das System kennt kein Relegationsspiel-Konzept), daher bewusst neutrale Formulierung ("spielt Relegation um …").

## Einbindung

### Variante 1 – per include (empfohlen)

```php
<?php
$rl_ligen = '3,7';       // Liga-IDs: "Oberliga,Unterliga" (Pflicht)
$rl_rang_oben  = 16;       // optional: Abstiegsrelegationsrang in der Oberliga
$rl_rang_unten = 3;        // optional: Aufstiegsrelegationsrang in der Unterliga
$rl_count      = 2;        // optional: Anzahl Plätze ober-/unterhalb des Rangs
$rl_template   = 'standard';  // optional: Template-Name (Standard: "standard")
include(__DIR__ . '/addon/relegation/lmo-relegation.php');
```

### Variante 2 – per direkter URL / IFrame

```html
<iframe src="https://.../addon-run.php?addon=relegation&file=lmo-relegation.php&rl_ligen=3,7"
        frameborder="0" width="900" height="900" scrolling="auto"></iframe>
```

```
.../lmo-relegation.php?rl_ligen=3,7&rl_rang_oben=16&rl_rang_unten=3&rl_count=2
```

## Variablen / Steuerparameter

| Parameter | Typ | Pflicht | Standard | Beschreibung |
|-----------|-----|---------|----------|-------------|
| `rl_ligen` | String (Komma-getrennt) | **Ja** | — | Zwei Liga-IDs: `"Oberliga,Unterliga"`, z.B. `'3,7'` (Liga 3 = höherklassig, Liga 7 = niederklassig) |
| `rl_rang_oben` | int | Nein | automatisch | Tabellenrang in der Oberliga für Abstiegsrelegation. Ohne Angabe: Rang = Gesamtteams − AB (Admin → Liga-Einstellungen → Tabelle, Feld "AB" = feststehende Absteiger). Bsp: 18 Teams, AB=2 → Rang 16 |
| `rl_rang_unten` | int | Nein | automatisch | Tabellenrang in der Unterliga für Aufstiegsrelegation. Ohne Angabe: Rang = CL+1 (Feld "CL" = direkte Aufsteiger). Bsp: CL=2 → Rang 3 |
| `rl_count` | int | Nein | `2` | Anzahl der Plätze, die oberhalb/unterhalb des jeweiligen Relegationsrangs zusätzlich angezeigt werden |
| `rl_template` | String | Nein | `'standard'` | Template-Name (ohne Endung), Datei muss unter `addon/relegation/templates/{name}.tpl.php` liegen |

GET/REQUEST-Parameter haben immer Vorrang vor PHP-Variablen.

## Automatische Rang-Ermittlung

Wenn `rl_rang_oben` oder `rl_rang_unten` nicht gesetzt sind, werden die Ränge aus den Liga-Einstellungen ermittelt:

- **Oberliga (`rl_rang_oben`):** Rang = Gesamtteams − AB. Der Platz direkt über den festen Absteigern. Beispiel: 18 Teams, AB=2 → Relegationsrang 16 (Platz 17 und 18 steigen direkt ab).
- **Unterliga (`rl_rang_unten`):** Rang = CL+1. Der Platz direkt nach den direkten Aufsteigern. Beispiel: CL=2 → Relegationsrang 3 (Platz 1 und 2 steigen direkt auf).

## Template-Platzhalter

Template: `standard.tpl.php`

### Globale Platzhalter

| Platzhalter | Beschreibung |
|-------------|-------------|
| `{LIGA_OBEN_NAME}` | Name der Oberliga |
| `{LIGA_UNTEN_NAME}` | Name der Unterliga |
| `{BANNER_ABSTIEG}` | Hinweisbanner Abstiegsrelegation (welches Team spielt Relegation) |
| `{BANNER_AUFSTIEG}` | Hinweisbanner Aufstiegsrelegation (welches Team spielt Relegation) |
| `{COPYRIGHT}` | Copyright-Hinweis (© LMOnext) |

### Block `<!-- BEGIN BOX_OBEN -->` / `<!-- END BOX_OBEN -->`

Pro Tabellenplatz in der Oberliga einmal wiederholt (Rang ± `rl_count`).

| Platzhalter | Beschreibung |
|-------------|-------------|
| `{PLATZ}` | Tabellenplatz |
| `{PLATZ_LABEL}` | Label ("Platz" / "Rank") |
| `{BOX_CLASS}` | CSS-Klasse (z.B. `rl-relegation` für den Relegationsrang) |
| `{HEADER_STYLE}` | Inline-Style für Kopfzeile (Hervorhebung) |
| `{LOGO}` | Team-Logo `<img>` |
| `{ARROW}` | Pfeil-Indikator (auf/ab/Relegation) |
| `{TEAM}` | Team-Name |
| `{PKT}` | Punkte |

### Block `<!-- BEGIN BOX_UNTEN -->` / `<!-- END BOX_UNTEN -->`

Pro Tabellenplatz in der Unterliga einmal wiederholt (Rang ± `rl_count`).

Gleiche Platzhalter wie `BOX_OBEN`.
