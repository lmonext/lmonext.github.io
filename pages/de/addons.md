# Addons

Addons erweitern LMOnext um zusätzliche Funktionen. Der **Addon-Manager** im Adminbereich (Menü **Addons**) installiert offizielle Addons mit einem Klick direkt von GitHub und weist auf Updates hin. Details stehen im Kapitel [Addon-Manager](#addon-manager).

---

## Offizielle Addons

| Addon | Funktion |
|---|---|
| [Ewige Tabelle](#addon-ewige-tabelle) | Tabelle über mehrere Saisons hinweg |
| [Mini-Tabelle](#addon-mini-tables) | Kompakte Tabelle zum Einbinden |
| [Mini-Next](#addon-mininext) | „Nächstes Spiel“-Widget zum Einbinden |
| [Spielerstatistik (Player)](#addon-player) | Spielerstatistiken mit Foto-Upload und Import aus dem alten LMO |
| [Relegation](#addon-relegation) | Relegationsspiele zwischen Ligen |
| [Tabellenrechner](#addon-tabellenrechner) | Was-wäre-wenn-Ergebnisse simulieren |
| [Tippspiel](#addon-tipp) | Tippspiel mit Anmeldung, Rangliste, Joker und Statistik |
| [Teamvergleich](#addon-teamvergleich) | alle bisherigen Duelle zweier Teams über alle Saisons |
| [Newsticker](#addon-ticker) | Laufband mit Text oder Ergebnissen, auch für andere Webseiten |
| [Liga-Notizen](#addon-liga-notizen) | Notizen pro Liga im Adminbereich |
| [Team-Notizen](#addon-team-notizen) | Vereinsinfo und Trainer-Historie pro Team |
| [Liga-Klassen und Rekorde](#addon-liga-klassen-rekorde) | Meisterliste und Rekordspiele über mehrere Saisons |
| [Translator](#addon-translator) | Sprachdateien bearbeiten, mit DeepL übersetzen |
| [PDF-Export](#addon-pdf-export) | PDF für Ergebnisse, Tabelle, Spielplan und Teamvergleich |
| [Template-Studio](#addon-template-studio) | Templates im Browser gestalten (Freeware) |
| [Viewer](#addon-viewer) | Spielübersichten über mehrere Ligen hinweg |

---

## Addons in andere Webseiten einbinden

Einige Addons zeigen ihre Inhalte nicht nur in LMOnext selbst, sondern lassen sich auch in **andere Webseiten** einbauen, zum Beispiel in die Vereinsseite. Es gibt zwei Wege:

| Weg | Wann | Prinzip |
|---|---|---|
| **per `include`** | auf der Zielseite läuft PHP (empfohlen) | Die Zielseite bindet die PHP-Datei des Addons über den **Dateipfad** ein. |
| **per `iframe`** | Zielseite ohne PHP, zum Beispiel ein Baukasten | Du bindest die Adresse des Addons als Rahmen ein. |

Diese Addons lassen sich einbinden, jeweils mit eigenen Parametern und Beispielen:

| Addon | Beschreibung |
|---|---|
| [Ewige Tabelle](#addon-ewige-tabelle) | Ewige Tabelle über mehrere Saisons |
| [Mini-Tabelle](#addon-mini-tables) | kleiner Tabellenausschnitt |
| [Mini-Next](#addon-mininext) | nächstes Spiel einer Mannschaft |
| [Relegation](#addon-relegation) | Relegationsspiele |
| [Viewer](#addon-viewer) | Spielübersicht mehrerer Ligen |
| [Liga-Klassen und Rekorde](#addon-liga-klassen-rekorde) | Meisterliste und Rekorde |
| [Newsticker](#addon-ticker) | Laufband für andere Seiten |

> **Wichtig:** Binde Dateien per `include` immer über den **Dateipfad** auf dem Server ein, nicht über eine Internetadresse (`include("https://…")`). Sonst kann das Addon nicht auf die Datenbank zugreifen. Beim Weg über `iframe` müssen die Adresse und ihre Parameter stimmen, die genaue Form steht bei jedem Addon.

### So sieht der iframe-Aufruf aus

Der Aufruf per iframe läuft bei allen genannten Addons (und außerdem beim Tabellenrechner und bei den Team-Notizen) über den zentralen Einstieg `addon-run.php` im LMOnext-Hauptordner:

```html
<iframe src="https://www.example.org/lmonext/addon-run.php?addon=mini-tabelle&file=lmo-minitab.php&mini_liga=3"
        frameborder="0" width="220" height="260" scrolling="no"></iframe>
```

- `addon` ist der **Ordnername** des Addons unter `addon/` (z. B. `mini-tabelle`, `spieltag-viewer`, `ewige-tabelle`).
- `file` ist die Datei des Addons. Erlaubt sind nur Dateien, die das Addon in seiner `addon.json` unter `standalone_entrypoints` freigibt.
- Alle weiteren Angaben (z. B. `mini_liga=3`) sind die Parameter des jeweiligen Addons.

Ein **direkter Aufruf** der PHP-Datei, etwa `…/addon/mini-tabelle/lmo-minitab.php?mini_liga=3`, ist aus Sicherheitsgründen gesperrt (der Server antwortet mit „403 Forbidden“). Das Addon muss außerdem **aktiv** sein.
