# Ligen

1. [Liga oder KO-Turnier?](#1-liga-oder-ko-turnier)
2. [Liga erstellen](#2-liga-erstellen)
3. [Die Detailseite einer Liga](#3-die-detailseite-einer-liga)
4. [Einstellungen der Liga](#4-einstellungen-der-liga)
5. [Punktesystem](#5-punktesystem)
6. [Tabelle und Sortierung](#6-tabelle-und-sortierung)
7. [Sportarten](#7-sportarten)
8. [KO-Turniere](#8-ko-turniere)
9. [Ergebnisse eintragen](#9-ergebnisse-eintragen)
10. [Strafen, Korrekturen und Grüner Tisch](#10-strafen-korrekturen-und-gruener-tisch)

---

## 1. Liga oder KO-Turnier?

LMOnext kennt zwei Wettbewerbsformen:

- **Liga** – klassische Punktrunde mit Tabelle. Jede Mannschaft spielt gegen jede andere ein- oder mehrmals.
- **KO-Turnier / Pokal** – Runden mit Ausscheidung: Einzelspiel, Hin- und Rückspiel oder Serien nach Best of 3, 5 oder 7.

---

## 2. Liga erstellen

Das Menü **Liga erstellen** startet einen Assistenten in vier Schritten.

| Schritt | Inhalt |
|---|---|
| **1 Stammdaten** | Name der Liga (z. B. „1. Bundesliga 2025/26“), Typ (Liga oder KO-Turnier / Pokal) und Anzahl der Teams. Für Pokale gibt es zusätzlich einen UEFA-Modus mit 24 Teams. Bei KO-Turnieren zeigt der Assistent die automatisch berechnete Rundenstruktur an (Finale, Halbfinale, Viertelfinale …). |
| **2 Teams** | Namen der Teams eingeben. Der Name ist Pflicht, Mittelname und Kürzel sind optional. |
| **3 Spielplan** | Bei einer Liga wird der Spielplan automatisch erzeugt (Anzahl Spieltage und Spiele je Spieltag werden angezeigt). Zur Wahl stehen der **Schlüsselplan (DFB-Muster)**, sofern es ihn für die Teamzahl gibt, **Zufällig erstellen** oder **Kein Spielplan**. Bei einem KO-Turnier wählst du pro Runde den Spielmodus; die Paarungen werden zunächst mit Dummy-Teams angelegt und lassen sich danach anpassen. |
| **4 Speichern** | Die Liga wird angelegt. |

**Schnellstart mit Vorlage:** Im ersten Schritt kannst du eine Vorlage wählen, zum Beispiel die 1. Bundesliga mit 18 Teams oder die UEFA Champions League (Ligaphase und KO-Phase). Teams und Einstellungen sind dann vorbelegt und lassen sich anpassen.

Eine bestehende Liga aus dem alten LMO übernimmst du stattdessen über [Import und Export](#import-export).

---

## 3. Die Detailseite einer Liga

Ein Klick auf den Namen in der Ligenübersicht öffnet die Detailseite. Oben stehen die Schaltflächen:

| Schaltfläche | Funktion |
|---|---|
| **Spieltage-Übersicht** | alle Spieltage mit Anzahl der Partien und gespielten Spielen |
| **Einstellungen** | Einstellungen der Liga, siehe [Abschnitt 4](#4-einstellungen-der-liga) |
| **Teams** | Teams der Liga verwalten |
| **Ergebnisse eintragen** | Spieltag öffnen und Ergebnisse erfassen |
| **Als .l98 exportieren** | Liga im LMO-Format herunterladen |
| **Archivieren** | Liga in einen Archivordner verschieben (oder dafür einen neuen Ordner anlegen) |
| **Tabelle sortieren** | nur sichtbar, wenn die Handsortierung eingeschaltet ist, siehe [Abschnitt 6](#6-tabelle-und-sortierung) |

**Teams hinzufügen:** Du kannst Teams aus dem globalen Pool übernehmen. Suche nach dem Namen oder gib die Team-ID direkt ein. Ein noch nicht vorhandenes Team wird neu angelegt. Zu jedem Team gibt es einen Mittelnamen und ein Kürzel.

**Spieltage:** In der Liste stehen Start, Anzahl der Partien und wie viele schon gespielt sind. Das Datum eines Spieltags lässt sich ändern, und mit **Paarungen** bearbeitest du die Begegnungen. Fehlen Runden, zeigt die Seite die Schaltfläche **„n fehlende Runde(n) anlegen“**.

---

## 4. Einstellungen der Liga

Die Einstellungen enthalten unter anderem:

| Bereich | Einstellungen (Auswahl) |
|---|---|
| **Allgemein** | Name der Liga, Sportart, Lieblingsmannschaft, Kommastellen für Punkte und Tore, alternative Spaltenbezeichnungen für Punkte und Tore |
| **Spielplan und Ergebnisse** | Datumssortierung, Anstoßtermin und dessen Format, Spieltagsdatum, „Spielfrei anzeigen“, Teamvergleich, Spiel um Platz 3 und Playdown (bei Turnieren) |
| **Tabelle** | Logos anzeigen, Minuspunkte, „Spielende offen“, Spalte „Unentschieden“ verbergen, Direkter Vergleich, „erzielte Tore zählen vor Tordifferenz“, Handsortierung, Hin-/Rückrundentabellen, Heim-/Auswärtstabellen, „Ergebnisse und Tabelle auf einer Seite“ |
| **Weitere Ansichten** | Kalender, Spielpläne, Kreuztabelle, Fieberkurven, Spielerstatistik, Ligastatistik, Karte |
| **Ticker** | Ticker anzeigen und die Ticker-Art |
| **Verlinkungen** | Mannschafts-Homepages und Spielberichte verlinken |
| **Playoff-Modus** | Heimrecht bei Best-of-Serien (siehe [Abschnitt 8](#8-ko-turniere)) |
| **Punktesystem** | siehe [Abschnitt 5](#5-punktesystem) |
| **Tabellenmarkierungen** | Farben für Meister, Aufsteiger, Europapokal-Plätze, Relegation und Absteiger |

> **Achtung:** Im unteren Bereich stehen Angaben wie die Anzahl der Spieltage und der Spiele pro Spieltag. Die Seite warnt selbst davor: Falsche Werte können eine bestehende Liga unbrauchbar machen.

**Tabellenmarkierungen:** Jeder Platzbereich bekommt eine Farbe, die in der Besucheransicht als schmaler Rand links an der Tabellenzeile erscheint.

---

## 5. Punktesystem

Das Punktesystem legst du pro Liga fest. Für **Sieg (S)**, **Unentschieden (U)** und **Niederlage (N)** gibt es je eine Zeile für das Ergebnis

- nach **regulärem Ende**,
- nach **Verlängerung** und
- nach **Penalty- bzw. 11-Meter-Schießen**.

So lassen sich Systeme wie „3 Punkte für den Sieg“ oder das Eishockey-System **3-2-1-0** (Sieg in regulärer Zeit 3, nach Verlängerung oder Penaltyschießen 2, Niederlage danach 1, Niederlage in regulärer Zeit 0) abbilden. Welche Zeile für ein Spiel gilt, richtet sich nach dem Spielstatus **regulär**, **n. V.** oder **i. E.**, den du beim Eintragen des Ergebnisses angibst.

---

## 6. Tabelle und Sortierung

Standardmäßig sortiert LMOnext nach **Punkten**, dann **Tordifferenz**, dann **erzielten Toren**. Für die Reihenfolge stehen dir diese Möglichkeiten zur Verfügung.

### Erzielte Tore vor Tordifferenz

Mit **„erzielte Tore zählen vor Tordifferenz“** vertauscht du die beiden Kriterien.

### Direkter Vergleich

Mit **Direkter Vergleich** werden **punktgleiche Teams** zuerst nach der **Mini-Tabelle** aus den Spielen untereinander geordnet:

1. Punkte aus den direkten Spielen,
2. Tordifferenz aus den direkten Spielen,
3. Tore aus den direkten Spielen.

Danach entscheiden die Gesamt-Tordifferenz und die Gesamttore. Die Regel gilt nur für die **Gesamttabelle**, nicht für die Heim- und Auswärtstabellen. Sie entspricht dem Direkten Vergleich im alten LMO.

> **Achtung:** Der Direkte Vergleich steht dort **vor** der Gesamt-Tordifferenz. Manche Ligen werten ihn erst am Ende (zum Beispiel im Eishockey nach Tordifferenz und Toren). Für solche Ligen die Option nicht einschalten.

### Handsortierung

Mit **„Handsortierung der Tabelle ermöglichen“** kannst du die Reihenfolge für einen bestimmten Spieltag selbst festlegen, zum Beispiel wenn ein Verband einen Gleichstand anders entscheidet.

1. Schalte die Option in den Liga-Einstellungen ein. Danach erscheint auf der Detailseite die Schaltfläche **„Tabelle sortieren“**.
2. Wähle den Spieltag. Die Tabelle erscheint in der berechneten Reihenfolge, daneben trägst du für jedes Team den gewünschten **Platz** ein. Die Platzierungen müssen jede Zahl von 1 bis zur Teamanzahl genau einmal enthalten.
3. Speichere. Mit **Zurücksetzen** entfernst du die Handsortierung dieses Spieltags wieder.

Wichtig zu wissen:

- Die Handsortierung gilt **nur für den gewählten Spieltag**. Auf anderen Spieltagen gilt wieder die berechnete Reihenfolge.
- Sie wirkt nur in der **Gesamttabelle** und bei normalen Ligen.
- Speicherst du später **geänderte Ergebnisse** eines Spieltags, werden die Handsortierungen dieses Spieltags **und aller späteren Spieltage** automatisch gelöscht, weil sie nicht mehr zur Tabelle passen.
- Ohne gewählten Spieltag zeigt die Tabelle den **letzten Spieltag mit Ergebnis** – und damit auch dessen Handsortierung.
- Beim Export in eine `.l98`-Datei wird die Handsortierung als `HS=` je Runde gespeichert und beim Import wieder gelesen, so wie im alten LMO.

### Spalte „Unentschieden“ verbergen

Die Option **„Tabellenspalte ‚Unentschieden‘ verbergen“** blendet die Spalte U in der Tabelle aus. Bei Sportarten ohne Unentschieden (zum Beispiel Eishockey) blendet LMOnext die Spalte automatisch aus, solange kein Team ein Unentschieden hat.

### Weitere Tabellen

Mit **Heim-/Auswärtstabellen** und **Hin-/Rückrundentabellen** erscheinen für Besucher zusätzliche Umschalter. **Ergebnisse und Tabelle auf einer Seite** zeigt die Tabelle unter den Ergebnissen; der eigene Tabellen-Reiter entfällt dann.

---

## 7. Sportarten

Die Sportart wählst du in den Einstellungen der Liga. Sie bestimmt unter anderem das Ergebnisformat, ob Unentschieden möglich sind und welche Tabellenspalten angezeigt werden.

Die Tabelle zeigt, was LMOnext für jede Sportart voreinstellt. Das Punktesystem der Liga kannst du anschließend in den Ligaeinstellungen ändern (siehe [Punktesystem](#5-punktesystem)).

| Sportart | Wertung (Standard) | Unentschieden | Zusatzfelder beim Ergebnis | Besonderheiten |
|---|---|---|---|---|
| Fußball | 3-1-0 | ja | Halbzeit | Standard für jede Liga |
| Handball | 2-1-0 | ja | Halbzeit | Status **n. 7m** |
| Basketball | 2-0 | nein | Viertel, dazu Verlängerungen | Tabellenspalte **P+/:P-**; sind Viertel und Verlängerung eingetragen, müssen sie zusammen den Endstand ergeben |
| Volleyball | 3:0 und 3:1 = 3 Punkte, 3:2 = 2 Punkte (Verlierer 1) | nein | Sätze (Voreinstellung vier Felder) | Ergebnis in Sätzen; Tabelle kurz, mittel oder vollständig; Satzergebnisse müssen zu den Satzgewinnen passen |
| Badminton | 2-0 | nein | Sätze (Voreinstellung fünf Felder) | Ergebnis in gewonnenen Spielen; Tabelle kurz, mittel oder vollständig; Satzverhältnis kann als Tiebreaker dienen |
| Eishockey | 3-2-1-0 | nein | Drittel (Voreinstellung drei Felder) | Status **n. V.** und **n. P.**; Tabelle kurz oder vollständig; sind Drittel eingetragen, müssen sie den Endstand ergeben |
| Kegeln | 2-1-0 | ja | keine | „Holz“ statt „Tore“; über **Alternative für Tore** und **Alternative für Pkt.** passt du die Begriffe an |

Wenn deine Sportart nicht dabei ist, wähle die ähnlichste und benenne die Spalten über die alternativen Bezeichnungen in den Ligaeinstellungen um. Neue Sportarten werden als Profil im Programmcode ergänzt; Wünsche kannst du im Forum oder als Issue auf GitHub nennen.

### Eishockey

Für Eishockey wird das System **3-2-1-0** im Punktesystem der Liga hinterlegt. Besucher können unter der Tabelle zwischen **„kurz“** und **„vollständig“** umschalten:

- **kurz:** die normale Tabelle mit Logos, Form und Trend, ohne die Spalte U.
- **vollständig:** wie die Tabelle der Deutschen Eishockey Liga mit den Spalten **Sp, S, SnV, SnP, N, NnV, NnP, Pkt, Pkt/Sp, P%, GF, GA, Diff**. S und N zählen dort nur Spiele in regulärer Spielzeit; Siege und Niederlagen nach Verlängerung (SnV, NnV) und nach Penaltyschießen (SnP, NnP) stehen in eigenen Spalten.

---

## 8. KO-Turniere

KO-Turniere bestehen aus Runden, für die du jeweils einen **Spielmodus** festlegst:

- Einzelspiel
- Hin- und Rückspiel
- **Best of 3, 5 oder 7**

Bei Best-of-Serien bestimmt der **Playoff-Modus** in den Einstellungen, wer wann Heimrecht hat: **1-1-1-…** (abwechselnd), **2-2-1**, **2-2-1-1-1** oder **2-3-2**. Die Auswahl der nächsten Runde richtet sich nach den gewonnenen Spielen der Serie.

Weitere Optionen für Turniere sind ein **Spiel um Platz 3** und **Playdown**.

### Paarungen und Ergebnisse pflegen

Beim Anlegen eines KO-Turniers legt der Assistent alle Runden an. **Runde 1** wird mit den eingetragenen Teams paarweise besetzt (Team 1 gegen 2, Team 3 gegen 4 …). Alle weiteren Runden erhalten **Platzhalter-Paarungen**, die du ersetzt, sobald die Sieger feststehen.

1. Öffne das Turnier über **Ergebnisse eintragen**. Oben stehen alle Runden als Schnellnavigation. Die letzte Runde heißt **Finale**, bei aktivem Spiel um Platz 3 **Finale + Spiel um Platz 3**.
2. Prüfe oben den **Spielmodus dieser Runde** (Einzelspiel, Hin- und Rückspiel oder Best of 3, 5, 7).
3. Trage für jede **Paarung** die Teams ein. Du hast pro Platz drei Möglichkeiten, zwischen denen die Schaltfläche am Feld wechselt: **echtes Team** → **Platzhalter** → **Freilos**.
   - **Echtes Team:** Auswahl aus den Teams des Turniers.
   - **Platzhalter:** freier Text, zum Beispiel „Sieger R1P1“, wenn die Paarung noch offen ist.
   - **Freilos:** Der Gegner ist spielfrei, das Team kommt kampflos weiter. Das nutzt du bei Turnieren, deren Teamzahl keine Zweierpotenz ist.
4. Mit **Paarung hinzufügen** ergänzt du eine Begegnung, mit dem Symbol **Paarung entfernen** nimmst du eine weg.
5. Trage die **Ergebnisse** ein, bei Hin- und Rückspiel und Serien für jedes Spiel (**Hinspiel**, **Rückspiel** bzw. **Spiel 1 … n**). Status (n. V. / i. E.) und Anstoßzeit wählst du wie bei einer Liga (siehe [Ergebnisse eintragen](#9-ergebnisse-eintragen)).
6. **Runde speichern.** Mit **Weiter: Runde n** gehst du zur nächsten Runde.

In der nächsten Runde stehen als Auswahl **nur die Sieger der vorherigen Runde** zur Verfügung (bei Finale und Spiel um Platz 3 auch die Verlierer). Eine entschiedene **Best-of-Serie** erkennst du daran, dass das nicht mehr benötigte Spiel mit dem Hinweis „Serie bereits entschieden“ markiert ist.

**Fehlende Runden:** Fehlen einem Turnier Runden, bietet die Detailseite die Schaltfläche **„n fehlende Runde(n) anlegen“**.

---

---

## 9. Ergebnisse eintragen

Über **Ergebnisse eintragen** (oder die Spieltage-Übersicht) öffnest du einen Spieltag. Oben stehen alle Spieltage als Schnellnavigation, darunter die Pfeile zum vorherigen und nächsten Spieltag und der Link zur **Tabelle**.

Pro Spiel gibt es folgende Eingaben:

| Spalte | Bedeutung |
|---|---|
| **Heim / Gast** | die beiden Teams der Paarung |
| **Tore** | Ergebnis. Bei Volleyball gibst du stattdessen die **Sätze** ein und kannst über **Weiteren Satz hinzufügen** Satzergebnisse ergänzen. |
| **Status** | **normal**, **n. V.** (nach Verlängerung) oder **i. E.** (nach Elfmeterschießen). Bei Eishockey heißt die Option **n. P.** (nach Penaltyschießen), bei Handball **n. 7m**. Der Status bestimmt, welche Zeile des [Punktesystems](#5-punktesystem) gilt. |
| **Anstoß** | Datum und Uhrzeit im 24-Stunden-Format, z. B. `20:45`. Ohne Datum wird die Uhrzeit nicht gespeichert. |
| **Notiz** | frei wählbarer Text zum Spiel |
| **Spielbericht** | Link zum Bericht, entweder als vollständige URL (`https://…`) oder als Pfad (z. B. `berichte/spiel12.html`) |
| **Sportgericht** | Grüne-Tisch-Entscheidung, siehe [Abschnitt 10](#10-strafen-korrekturen-und-gruener-tisch) |

Mit **Alles speichern** übernimmst du den ganzen Spieltag, **Weiter: Spieltag n** springt zum nächsten.

### Paarungen und Termine nachträglich eintragen

Beim Anlegen der Liga entstehen für **alle** Spieltage Paarungen, auch für die Rückrunde. Stehen die tatsächlichen Paarungen oder Termine einer Runde erst später fest, öffnest du den Spieltag und änderst sie jederzeit, auch lange vor den Ergebnissen:

1. Wähle in **Heim** und **Gast** die richtigen Teams.
2. Trage bei **Anstoß** für **jedes Spiel** Datum und Uhrzeit ein.
3. Speichere mit **Alles speichern**.

Ein Spieltag darf sich über mehrere Tage erstrecken, denn jedes Spiel hat seinen eigenen Anstoß. In der Überschrift des Spieltags (z. B. „13. Spieltag 11.12.2026 – 13.12.2026“) steht automatisch die **Datumsspanne**. Sie wird aus dem frühesten und dem spätesten Anstoßdatum der Spiele berechnet und nicht gespeichert. Ein eigenes Enddatum musst du also nicht eintragen. Gibt es nur einen Tag, steht nur dieses Datum da.

Das **Startdatum** des Spieltags stellst du in der Spieltage-Übersicht der Liga ein (nur das Datum, ohne Uhrzeit). Es gilt als Ersatz für Spiele ohne eigenen Anstoß und bestimmt, an welchem Tag der Spieltag in der **Kalenderansicht** erscheint. Spieltage ohne Startdatum fehlen dort.

> **Hinweis:** In einer Liga kannst du auf der Ergebnisseite keine Spiele hinzufügen oder löschen, nur die Teams der vorhandenen Spiele ändern. Spiele hinzufügen und entfernen geht nur bei KO-Turnieren.

**Ticker:** Unter den spieltagsunabhängigen Einstellungen kannst du einen Tickertext eingeben und mit **Ticker anzeigen?** ein- oder ausblenden. Er gilt für die ganze Liga, nicht für einen einzelnen Spieltag.

> **Tipp:** Ändern sich Ergebnisse eines Spieltags nachträglich, werden dort gespeicherte [Handsortierungen](#handsortierung) dieses und der späteren Spieltage verworfen.

---

## 10. Strafen, Korrekturen und Grüner Tisch

Die Einstellungen der Liga sind in Reiter gegliedert: **Grundwerte, Teams, Anzeigen/Darstellung, Spielsystem, Tabelle, Strafen** und **Spieltags- und Spiel-Anzahl**. Der Reiter **Strafen** enthält alle Korrekturen, die nur in dieser Liga wirken.

### Strafen und Korrekturen pro Team

Für jedes Team der Liga kannst du Korrekturen eintragen:

- **Punkte**, **Erzielte Tore**, **Gegentore** und **Minuspunkte**
- jeweils über ein Auswahlfeld **+ oder −** und eine **positive Zahl** (ein Minuszeichen musst du nicht tippen)
- **ab Spieltag**: Die Korrektur gilt erst ab diesem Spieltag (`0` = ab Saisonbeginn). Das ist nützlich, wenn zum Beispiel ein Punktabzug mitten in der Saison verhängt wird.
- **Grund** (optional)

Sind alle Werte `0` und der Grund leer, wird ein vorhandener Eintrag wieder entfernt. Die Korrekturen wirken nur in dieser Liga, nicht in anderen Ligen oder Saisons desselben Teams.

**Beispiel Lizenzentzug:** Um ein Team auf 0 Tore, 0 Punkte und 0 Minuspunkte zu setzen, trägst du bei jedem Wert **−** und den aktuellen Wert ein.

### Alle Spiele annullieren

Mit **Annullieren** setzt du **alle** Spiele eines Teams in dieser Liga auf **nicht gewertet** – bereits gespielte und noch ausstehende. Die Spiele zählen dann für **keines** der beteiligten Teams in der Tabelle, weder bei Spielen noch bei Toren oder Punkten. Im Spielplan bleiben die Ergebnisse mit dem Hinweis „nicht gewertet“ sichtbar. Die Wirkung gilt sofort auch für alle Gegner des Teams, zum Beispiel bei einem Lizenzentzug oder Rückzug.

### Grüner Tisch

Entscheidet ein Sportgericht über ein Spiel unabhängig vom Ergebnis auf dem Platz, wählst du beim Spiel in der Spalte **Sportgericht** die Entscheidung:

- **Heimteam siegt**
- **Gastteam siegt**
- **Beide Mannschaften verlieren**

Wähle diese Option nur, wenn wirklich eine solche Entscheidung vorliegt. Optional kannst du eine Zusatzinformation zur Entscheidung eintragen.

Die **Wertung** (Tore für die siegende Mannschaft) stellst du im Reiter **Strafen** ein, getrennt für

- **Spiel fand statt**,
- **Nichtantritt** und
- **Beide verlieren** (Gegentore).

Voreingestellt ist **2:0**. Die Verbände regeln das unterschiedlich (häufig 2:0, teils 5:0), deshalb ist der Wert pro Liga frei einstellbar. Die Wertung greift nur, wenn das tatsächliche Ergebnis für die siegende Mannschaft nicht ohnehin höher war.
