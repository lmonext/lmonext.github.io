# Translator (Übersetzungen)

**Addon:** `lmonext_addon-translator` · Menüpunkt **Übersetzungen** im Adminbereich

## Was macht es?

Der **Übersetzungs-Editor** bearbeitet die Sprachdateien von LMOnext und seinen Addons direkt im Adminbereich. Du siehst zwei Sprachen nebeneinander, ergänzt fehlende Texte und kannst sie optional automatisch mit **DeepL** übersetzen lassen.

## Benutzung

1. Wähle eine **Sprachdatei**, getrennt nach **Core** und **Addons**.
2. Die Tabelle zeigt **Schlüssel**, **Deutsch (DE)**, **Englisch (EN)** und einen **Status**: **OK**, **EN fehlt**, **DE fehlt** oder **Leer**. Oben stehen die Zahl der Schlüssel insgesamt und der fehlenden. **Filter** und **Nur fehlende anzeigen** helfen beim Suchen.
3. Trage Texte ein und klicke auf **Speichern**. Fehlt die englische Datei, wird sie beim Speichern neu erstellt.
4. Über **Neue Sprache** legst du eine weitere Sprache an. Der Sprachcode besteht aus 2 oder 3 Buchstaben (a bis z). Quell- und Zielsprache dürfen nicht identisch sein.

## Automatisch übersetzen mit DeepL

Hinterlege zuerst deinen **DeepL API-Key** (**API-Key speichern**). Einen kostenlosen Key bekommst du bei deepl.com (500.000 Zeichen pro Monat inklusive, Free-Keys enden auf `:fx`). Danach übersetzt **Fehlende … übersetzen** alle fehlenden Schlüssel automatisch, nach einer Rückfrage.

> **Hinweis:** Der Server muss DeepL über das Internet erreichen können. Prüfe maschinelle Übersetzungen, bevor du sie veröffentlichst.

Zum Schutz bricht das Speichern ab, wenn die neuen Werte deutlich weniger Übersetzungen enthalten als bisher. Das deutet auf einen Fehler hin, es wird dann nichts geändert.

## Eine neue Sprache nutzbar machen

Mit **Neue Sprache** legst du nur die Sprachdateien an. Damit LMOnext die Sprache auch anbietet und lädt, muss ihr Code in der Liste `AVAILABLE_LANGUAGES` in der Datei `lang/i18n.php` stehen. Ab Werk sind dort Deutsch (`de`), Englisch (`en`) und Niederländisch (`nl`) eingetragen. Das Eintragen ist eine Änderung im Code, die das Addon nicht für dich übernimmt. Die Texte der Addons werden ebenfalls nur für die Sprachen aus dieser Liste geladen. Eine vollständig übersetzte Addon-Sprachdatei bleibt also unsichtbar, solange der Sprachcode dort fehlt.

> **Update-Hinweis:** Bei einem Update des Core werden mitgelieferte Dateien überschrieben, auch `lang/i18n.php` und die Sprachdateien `de.php` und `en.php`. Sicher sind nur eigene Dateien, die im Release nicht enthalten sind. Notiere dir deshalb Änderungen an `lang/i18n.php` und prüfe sie nach jedem Update (siehe [Update](#getting-started/5-update)).
