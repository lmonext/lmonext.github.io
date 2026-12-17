# Team-Notizen

**Addon:** `lmonext_addon-team-notizen` · Menüpunkt **Team-Notizen** 📋 im Adminbereich

## Was macht es?

Das Addon ergänzt zu jedem Team eine **Vereinsinfo**: Gründung, Stadion, Vereinsfarben, Homepage, Erfolge, einen Beschreibungstext und die **Trainer-Historie**. Die Informationen lassen sich im Besucherbereich anzeigen.

## Pflege im Adminbereich

1. Öffne **Team-Notizen** und wähle ein **Team**.
2. Trage die **Stammdaten** ein: Gründung, Stadion, Vereinsfarben, Homepage, **Erfolge** (ein Eintrag pro Zeile) und eine **Info / Beschreibung**. Speichere mit **Stammdaten speichern**.
3. Pflege die **Trainer-Historie**: Name, **Von**, **Bis** (leer bedeutet „aktuell“) und eine optionale Notiz. Trainer lassen sich bearbeiten und löschen.

Wird ein Team gelöscht, entfernt das Addon auch dessen Notizen.

## Anzeige für Besucher

Die Team-Info ist eine eigenständige Seite, die du auf eigenen Webseiten einbindest, zwei Wege:

**Per `include`:**

```php
<?php
$team_id = 5;
include('/Pfad/zu/LMOnext/addon/team-notizen/lmo-teaminfo.php');
?>
```

**Per `iframe`:**

```html
<iframe src="https://www.example.org/lmonext/addon-run.php?addon=team-notizen&file=lmo-teaminfo.php&team_id=5"
        width="100%" height="600"></iframe>
```

Die ID eines Teams findest du in der Liste unter [Teams (global)](#teams). Die Anzeige gliedert sich in **Über den Verein**, **Erfolge** und **Trainer-Historie**. Über den Parameter `teaminfo_template` kannst du ein anderes Template für die Darstellung wählen (Standard: `standard`).
