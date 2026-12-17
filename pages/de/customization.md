# Anpassung und Templates

1. [Wie Templates funktionieren](#1-wie-templates-funktionieren)
2. [Mitgelieferte Templates](#2-mitgelieferte-templates)
3. [Template wählen](#3-template-waehlen)
4. [Eigenes Template erstellen](#4-eigenes-template-erstellen)
5. [Platzhalter](#5-platzhalter)

---

## 1. Wie Templates funktionieren

Das Aussehen des Besucherbereichs steckt in **Templates**, ähnlich wie im alten LMO. Ein Template ist ein Ordner unter `template/<name>/` mit diesen Dateien:

| Datei | Inhalt |
|---|---|
| `template.json` | Name und Beschreibung für die Auswahl im Adminbereich |
| `layout.tpl.php` | HTML-Grundgerüst der ganzen Seite |
| `<seite>.tpl.php` | Inhalt einer Seite, z. B. `home.tpl.php` und `liga.tpl.php` |
| `partials/` | wiederkehrende Bausteine wie Tabellenzeilen |

Die Template-Dateien enthalten **nur HTML und CSS** sowie Platzhalter der Form `<!--Platzhalter-->`. Die Logik (Schleifen, Bedingungen, Datenbankzugriffe) liegt im Programm. Damit kannst du das Design ändern, ohne PHP zu schreiben.

---

## 2. Mitgelieferte Templates

| Template | Beschreibung |
|---|---|
| **default** | Standarddesign mit allen Seiten |
| **matchday** | eigenständiges, modernes Design im Stil einer Anzeigetafel mit eigenem Layout |
| **colored** | farbenfrohes Design ohne Kopfgrafik |
| **dark** | dunkles Design |
| **light** | helles Design |

`colored`, `dark` und `light` bringen nur ein eigenes Layout mit. Alle anderen Seiten übernehmen sie vom Standard-Template.

---

## 3. Template wählen

Unter **Einstellungen → Anzeigen/Darstellung** wählst du das **aktive Template**. Wenn du **Besuchern erlauben, das Template zu wechseln** einschaltest, erscheint für Besucher ein Dropdown. Ihre Wahl gilt nur für die eigene Sitzung.

---

## 4. Eigenes Template erstellen

> **Ohne Dateizugriff:** Das Addon [Template-Studio](#addon-template-studio) erstellt und bearbeitet Templates direkt im Browser.

1. Lege den Ordner `template/<neuer-name>/` an.
2. Lege darin die Datei `template.json` an, zum Beispiel:
   ```json
   {
     "name": "Mein Design",
     "description": "Kurze Beschreibung"
   }
   ```
3. Kopiere `layout.tpl.php`, die Seitendateien und `partials/` aus `template/default/` und ändere HTML und CSS nach Wunsch. Die Platzhalternamen bleiben gleich.
4. Das Template erscheint automatisch in der Auswahl im Adminbereich.

Fehlt in deinem Template eine Seite, wird sie vom Standard-Template übernommen. So genügt oft ein eigenes `layout.tpl.php`.

> **Tipp:** Ändere keine Dateien in `template/default/` selbst, sondern arbeite mit einer Kopie. Bei einem Update können mitgelieferte Templates überschrieben werden, eigene Änderungen daran gingen dann verloren.

---

## 5. Platzhalter

Platzhalter schreibst du als HTML-Kommentar, zum Beispiel `<!--Titel-->`. LMOnext ersetzt ihn beim Aufbau der Seite durch den fertigen Inhalt. Die Schreibweise muss exakt stimmen (Groß- und Kleinschreibung). Ein Platzhalter darf in einer Datei auch mehrfach vorkommen oder fehlen.

> **Wichtig:** Die Werte sind meist **fertiges HTML** aus anderen Bausteinen. Du kannst sie platzieren und mit CSS gestalten, aber nicht im Template berechnen. Die Tabellen von Volleyball und der vollständigen Eishockey-Ansicht erzeugt das Programm direkt. Sie nutzen deshalb nicht die Bausteine `standings_view` und `standings_row`.

Die folgenden Listen gelten für `template/default/`. Eigene Templates sollten dieselben Namen verwenden. Die Beschreibungen ergeben sich aus den Namen und der Verwendung in den Templates.

### Seitengerüst

| Datei | Platzhalter |
|---|---|
| `layout.tpl.php` | `HtmlLang` (Sprachkürzel), `Titel` (Seitentitel), `Hauptteil` (Inhalt der Seite), `Sprachauswahl`, `TemplateZeile` (Auswahl des Templates, falls erlaubt), `TippspielLink`, `PoweredBy`, `Berechnungszeit` |
| `home.tpl.php` | `UeberschriftAktiveLigen`, `AktiveLigenInhalt`, `ArchivBereich`, `TippspielCard` |
| `liga.tpl.php` | `LigaName`, `TypLabel`, `TypChipClass`, `TickerBlock`, `TabsBar`, `ViewInhalt`, `ZurueckLinkBlock` |
| `liga_not_found.tpl.php` | `NichtGefundenText`, `ZurueckLinkBlock` |
| `tippspiel.tpl.php` | `Titel`, `ViewInhalt`, `ZurueckLinkBlock` |

`HtmlLang`, `Sprachauswahl` und `Berechnungszeit` ergänzt LMOnext automatisch. Du musst sie nur ins Layout schreiben.

### Navigation und Startseite (`partials/`)

| Baustein | Platzhalter |
|---|---|
| `liga_list_item` | `LigaId`, `LigaName`, `TypeLabel`, `ChipClass` |
| `archiv_card` | `Heading`, `Tree`, `Orphans` |
| `archiv_folder` | `FolderName`, `FolderDesc`, `FolderContent` |
| `tabs_bar` | `Tabs` |
| `tab_item` | `LigaId`, `ViewKey`, `NrParam`, `Label`, `ActiveClass` |
| `spieltag_picker` | `LigaId`, `View`, `PickerLabel`, `Optionen` |
| `spieltag_option` | `Nummer`, `Label`, `SelectedAttr` |

### Tabelle

| Baustein | Platzhalter |
|---|---|
| `standings_view` | `ColPlatz`, `ColTeam`, `ColSp`, `ColS`, `ColU`, `ColN`, `ColTore`, `ColDiff`, `ColPkt`, `ColForm`, `ColTrend` (Spaltenüberschriften), `Rows`, `Fussnoten`, `SpieltagNavOben`, `SpieltagNavUnten` |
| `standings_row` | `Platz`, `Logo`, `Team`, `TeamClass`, `StrafHinweis`, `Sp`, `S`, `U`, `N`, `Tore`, `Diff`, `DiffClass`, `Pkt`, `Form`, `Trend`, `RowStyle` |
| `gt_footnote` | `Heading`, `Lines` (Fußnote zu Grüner-Tisch-Entscheidungen) |

Eine Liga ohne Unentschieden blendet die Spalte U aus, indem LMOnext die Überschrift und die Zelle aus der fertigen Tabelle entfernt. Behalte deshalb in deinem Template die Spalte `ColU` und `U` bei, auch wenn du sie optisch gestaltest.

### Ergebnisse und Spielpläne

| Baustein | Platzhalter |
|---|---|
| `results_table` | `ColDatum`, `ColHeim`, `ColErgebnis`, `ColGast`, `Zeilen` |
| `partie_row` | `Datum`, `Heim`, `HeimClass`, `Ergebnis`, `ErgebnisOffenClass`, `Gast`, `GastClass`, `CompareIcon` |
| `spielfrei_note` | `Label`, `Teams` |
| `team_schedule_view` | `Sidebar`, `Content` |
| `team_schedule_table` | `Rows` |
| `team_schedule_row` | `Nr`, `Datum`, `Heim`, `HeimClass`, `Ergebnis`, `ErgebnisOffenClass`, `Gast`, `GastClass`, `CompareIcon` |
| `team_sidebar_item` | `LigaId`, `TeamId`, `Logo`, `Kurz`, `ActiveClass` |

### Kreuztabelle, Kalender, Fieberkurve und Statistik

| Baustein | Platzhalter |
|---|---|
| `kreuz_view` | `HeaderCells`, `BodyRows` |
| `kreuz_header_cell` | `TeamId`, `Label`, `HeaderClass` |
| `kreuz_row` | `TeamId`, `Label`, `RowLabelClass`, `Cells` |
| `kreuz_cell` | `RowTeamId`, `ColTeamId`, `CellClass`, `Content` |
| `kalender_view` | `LigaId`, `MonthYear`, `PrevMonth`, `PrevYear`, `NextMonth`, `NextYear`, `TodayLabel`, `TodayMonth`, `TodayYear`, `Weekdays`, `Wochen` |
| `kalender_week` | `Tage` |
| `kalender_day` | `DayNum`, `DayClass`, `Entries` |
| `kalender_entry` | `LigaId`, `Nummer`, `Label` |
| `fieberkurve_view` | `Content` |
| `stats_block` | `StatsHeading`, `StatsLine` |
| `info_view` | `Title`, `Text1`, `Text2`, `LinkHomepage`, `LinkGithub`, `LinkForum`, `License`, `Copyright` |
| `info_row` | `Label`, `Value` |

### KO-Turniere

| Baustein | Platzhalter |
|---|---|
| `bracket_view` | `Rounds` |
| `bracket_round` | `RoundName`, `Pairings` |
| `bracket_pairing` | `Heim`, `Gast`, `Score`, `Kickoff`, `CompareIcon` |

### Tipps zum Arbeiten

- Kopiere zuerst `template/default/` oder `template/matchday/` und ändere schrittweise. Das Template **matchday** ist ein vollständiges Beispiel mit eigenem Markup für alle Bausteine.
- Der Platzhalter-Kommentar bleibt im HTML erhalten, wenn du ihn falsch schreibst. Taucht in der Seite ein `<!--…-->` auf, stimmt der Name nicht.
- Von den mitgelieferten Bausteinen kannst du Klassen wie `TeamClass` oder `DayClass` für eigenes CSS nutzen. Ihre Werte kommen aus dem Programm.
