# Template-Studio

**Addon:** `lmonext_addon-template-studio` · Menüpunkt **Template-Studio** 🎨 im Adminbereich · kostenlos (Freeware)

**Download:** [liga-manager-online.org/template-studio](https://www.liga-manager-online.org/template-studio)

1. [Was macht es?](#1-was-macht-es)
2. [Voraussetzungen und Installation](#2-voraussetzungen-und-installation)
3. [Die Übersicht](#3-die-uebersicht)
4. [Einsteiger: Template kopieren und Farben ändern](#4-einsteiger-template-kopieren-und-farben-aendern)
5. [Designer](#5-designer)
6. [Visuell: Elemente anklicken](#6-visuell-elemente-anklicken)
7. [Profis: Dateien bearbeiten](#7-profis-dateien-bearbeiten)
8. [Prüfung: Was ist erlaubt?](#8-pruefung-was-ist-erlaubt)
9. [Vorschau](#9-vorschau)
10. [Aktivieren und Löschen](#10-aktivieren-und-loeschen)
11. [Frühere Versionen](#11-fruehere-versionen)
12. [Export und Import](#12-export-und-import)
13. [Wo liegen die Dateien?](#13-wo-liegen-die-dateien)
14. [Probleme und Lösungen](#14-probleme-und-loesungen)
15. [Demo-Modus](#15-demo-modus)
16. [Lizenz](#16-lizenz)

---

## 1. Was macht es?

Mit dem Template-Studio erstellst und bearbeitest du die **Templates** (das Design der Besucherseiten) direkt im Browser. Du brauchst dafür keinen FTP-Zugang. Wie Templates aufgebaut sind und welche Platzhalter es gibt, steht unter [Anpassung und Templates](#customization).

Es gibt drei Arbeitsweisen, je nach Vorkenntnissen:

| Reiter | Für wen | Was du tust |
|---|---|---|
| **Designer** | Einsteiger | Farben, Eckenrundung, Schrift und maximale Seitenbreite per Formular ändern. Eine **Live-Vorschau** daneben zeigt jede Änderung sofort. |
| **Visuell** | Einsteiger und Fortgeschrittene | In der Vorschau ein Element anklicken und rechts Farben, Schrift, Abstände und Rahmen ändern. |
| **Dateien (Profi)** | Profis | HTML und CSS der Template-Dateien direkt bearbeiten. |

Weitere Reiter sind **Übersicht**, **Vorschau** und **Export**.

Templates gelten **für die ganze Installation**. Besucher können sie nur wechseln, wenn du das in den [Einstellungen](#settings) erlaubt hast.

---

## 2. Voraussetzungen und Installation

- LMOnext ab Version 1.9.0.
- Der Ordner `template/` muss für den Webserver **beschreibbar** sein, ebenso `store/` (dort liegen die Sicherungen).
- Für Export und Import braucht der Server die PHP-Erweiterung **zip**.
- Die ZIP-Datei lädst du im Adminbereich unter **Addons** hoch und aktivierst sie (siehe [Addon-Manager](#addon-addon-manager)). Danach erscheint **Template-Studio** im Menü.

Ist `template/` nicht beschreibbar, zeigt das Studio einen Hinweis. Neue Templates und Änderungen sind dann erst nach dem Setzen der Schreibrechte möglich.

---

## 3. Die Übersicht

Die Übersicht listet alle Templates mit Name, Beschreibung und **Art**:

| Art | Bedeutung | Bearbeiten |
|---|---|---|
| **Mitgeliefert** | die Templates des Kerns (`default`, `light`, `dark`, `colored`, `matchday`) | nein, **schreibgeschützt**, nur **Ansehen** und **Kopie anlegen** |
| **Eigenes (Studio)** | im Studio angelegt oder importiert | ja |
| **Manuell hinterlegt** | per FTP in `template/` abgelegt | nein, nur ansehen und kopieren |

Das aktive Template ist mit **aktiv** markiert. Bei Kopien steht darunter, worauf sie basieren.

**Neues Template anlegen:** Wähle eine **Vorlage**, vergib einen **Anzeigenamen** und optional einen **Ordnernamen** und eine **Beschreibung**. Das neue Template startet als Kopie der Vorlage. Der **Ordnername** besteht aus 2 bis 40 Zeichen (`a–z`, `0–9`, `-` und `_`). Lässt du ihn leer, bildet das Studio ihn aus dem Anzeigenamen, Umlaute werden dabei umschrieben.

In der Übersicht eines eigenen Templates änderst du außerdem **Anzeigename** und **Beschreibung**.

---

## 4. Einsteiger: Template kopieren und Farben ändern

1. Öffne **Template-Studio → Übersicht**. Lege mit **Kopie anlegen** eine eigene Kopie eines mitgelieferten Templates an.
2. Das Studio öffnet die Kopie im Reiter **Designer**.
3. Ändere die **Farben**, zum Beispiel Seitenhintergrund, Karten, Textfarbe, Akzentfarbe und Tabellenkopf. Unter **Form und Schrift** stellst du Eckenrundung, Schriftart und **maximale Seitenbreite** ein.
4. Mit **Speichern** übernimmst du die Änderungen. Vorher legt das Studio automatisch eine Sicherung an.
5. Mit **Als aktives Template setzen** machst du das Template für alle Besucher sichtbar (siehe [Aktivieren und Löschen](#10-aktivieren-und-loeschen)).

Du kannst das aktive Template auch unter **Einstellungen** wählen.

---

## 5. Designer

Der Designer ändert die Farbvariablen im Layout des Templates. Links steht das Formular, rechts die **Live-Vorschau** mit Seitenwahl und Geräteknöpfen. Jede Eingabe erscheint sofort, **gespeichert** wird erst mit **Speichern**. **Speichern & Vorschau** speichert und wechselt in den Reiter Vorschau.

| Gruppe | Inhalt |
|---|---|
| **Farben** | Seitenhintergrund, Karten und Flächen, Rahmenlinien, Textfarbe, gedämpfter Text, Akzentfarbe (Links, Buttons), Grün (Sieg, Erfolg), Gelb (Hinweis), Rot, Abwärts und Niederlage, Etiketten, Tabellenkopf, Tippspiel-Tabellenkopf, Button-Schrift und die Farben des PDF-Buttons |
| **Form und Schrift** | Eckenrundung, Schriftart, **maximale Seitenbreite** in Pixel |
| **Weitere Farben im Layout** | Farben, die fest im Layout stehen und nicht als Variable angelegt sind. Eine Änderung ersetzt die Farbe **überall**, wo sie vorkommt. Daneben steht, wie oft sie verwendet wird. |
| **Eigenes CSS** | zusätzliche CSS-Regeln, die nach dem Standard-Design gelten |

Welche Variablen es gibt, hängt vom Layout ab. Enthält ein Layout keinen `:root`-Block mit Farbvariablen, weist dich der Designer darauf hin. Nutze dann das eigene CSS oder den Datei-Editor.

**Eigenes CSS:** Tippe nur CSS-Regeln ohne HTML ein. `@import` ist nicht erlaubt, und die Klammern `{` und `}` müssen paarweise vorkommen, sonst lehnt das Studio das Speichern ab. Abgeleitete Farben gehen mit relativer Farbsyntax, zum Beispiel eine Komplementärfarbe mit `hsl(from var(--yellow) calc(h + 180) s l)` oder eine halbtransparente mit `rgb(from var(--accent) r g b / .5)`.

**Werte der Variablen:** Zulässig sind Buchstaben, Ziffern und die Zeichen `# % . , ( ) ' " _ / -` bis 200 Zeichen. `url(...)`, `expression` und `javascript` sind ausgeschlossen.

---

## 6. Visuell: Elemente anklicken

Im Reiter **Visuell** klickst du in der Vorschau auf ein Element, zum Beispiel den Tabellenkopf, eine Tabellenzeile oder einen Button. Rechts erscheinen die Einstellungen. **Speichern** übernimmt die Anpassung.

| Gruppe | Eigenschaften |
|---|---|
| **Schrift** | Schriftfarbe, Schriftart, Schriftgröße, Schriftstärke, Schriftstil, Ausrichtung, Groß-/Kleinschreibung, Unterstreichung, Zeichenabstand, Zeilenhöhe |
| **Hintergrund** | Hintergrundfarbe |
| **Abstände** | Innenabstand, Außenabstand (wahlweise **alle Seiten gleich** oder oben, rechts, unten, links einzeln) |
| **Rahmen** | Breite, Art, Farbe, Rundung |
| **Effekte** | Schatten (leicht, mittel, stark), Deckkraft, Sichtbarkeit |
| **Größe** | Breite, maximale Breite |

- **Gilt für:** Das Studio zeigt, auf welche Elemente sich die Auswahl bezieht und wie oft sie auf der Seite vorkommt. Wirkt sie auf sehr viele Elemente, wählst du besser eine **Klasse**. Bei einer Auswahl nach Elementart, etwa allen `<td>`, gilt die Anpassung im **ganzen Template**, nicht nur auf der angezeigten Seite. Über **Übergeordnete Elemente** änderst du die Auswahl.
- **Zustand:** Du gestaltest ein Element im Normalzustand oder **beim Überfahren mit der Maus**.
- **Bildschirm:** Du beschränkst eine Anpassung auf einen Bereich:

  | Auswahl | Gilt für |
  |---|---|
  | alle Größen | jede Bildschirmgröße (ersetzt auch die Werte des Templates für Tablet und Handy) |
  | nur Desktop | ab 1025 px |
  | Tablet und Handy | bis 1024 px |
  | nur Tablet | 601 bis 1024 px |
  | nur Handy | bis 600 px |

  Ein Klick auf **Desktop**, **Tablet** oder **Handy** oben in der Leiste wechselt die Vorschau und stellt den Bildschirm passend ein. So gelten deine Änderungen für die Größe, die du gerade siehst. Die Desktop-Ansicht wird auch bei schmalem Platz in voller Breite gerendert und verkleinert angezeigt.
- **Farben des Templates:** Eine Palette bietet die Farben, die das Template schon verwendet.
- **Auswählen: an / aus:** Ist die Auswahl aus, sind Links in der Vorschau wieder klickbar, und du kannst auf andere Seiten wechseln. Enthält ein Element Links, behalten sie ihre eigene Farbe. **Links darin bearbeiten** wählt sie gezielt aus.
- **Vorher** blendet alle Anpassungen kurz aus, damit du mit dem ursprünglichen Template vergleichst.
- **Rückgängig** und **Verwerfen** nehmen Änderungen zurück, solange sie nicht gespeichert sind. Gespeicherte Anpassungen findest du unter **Gespeicherte Anpassungen** und entfernst sie dort einzeln. **Wert entfernen** setzt eine einzelne Eigenschaft auf „wie im Template“ zurück.
- **Im Code öffnen** springt zur zuständigen Datei im Profi-Editor.

Die Anpassungen haben Vorrang vor dem CSS des Templates, auch auf dem Handy. Sie werden in der Datei `layout.tpl.php` in einem eigenen Bereich gespeichert. Das Studio zeigt „nicht gespeicherte Änderungen“ an, solange du nicht gespeichert hast.

---

## 7. Profis: Dateien bearbeiten

Im Reiter **Dateien (Profi)** bearbeitest du die Dateien des Templates:

| Gruppe | Dateien |
|---|---|
| **Grundgerüst** | `layout.tpl.php` |
| **Seiten** | `home.tpl.php`, `liga.tpl.php`, `liga_not_found.tpl.php`, `tippspiel.tpl.php` |
| **Bausteine** | alle Dateien im Unterordner `partials/`, zum Beispiel Tabellen, Spielplan, Kalender, KO-Baum und Archiv |

Es lassen sich nur diese bekannten Dateien bearbeiten, keine frei gewählten Pfade. Dateien, die du noch nicht angepasst hast, sind als **geerbt vom Standard-Template** markiert. Beim ersten Speichern entsteht eine eigene Datei.

- Du schreibst nur **HTML und CSS** mit Platzhaltern der Form `<!--Platzhalter-->`. **PHP und JavaScript** sind nicht erlaubt (siehe [Platzhalter](#customization/5-platzhalter)).
- Tippst du `<!--`, schlägt der Editor die passenden Platzhalter vor. Eine Liste zeigt, welche Platzhalter die Datei kennt, welche du verwendest, welche **nicht verwendet** sind und welche als **Pflicht fehlen**. Ein Klick fügt den Platzhalter an der Cursorposition ein.
- **Prüfen** zeigt Fehler und Warnungen, ohne zu speichern.
- **Strg+S** speichert.
- **Auf Vorlage zurücksetzen** stellt die Ausgangsdatei wieder her. Bei einem Baustein, den das Template nur geerbt hat, entfernt es die eigene Datei.

Zeilenenden (Windows oder Linux) passt das Studio an die vorhandene Datei an. Ein Byte-Order-Mark am Dateianfang wird entfernt.

---

## 8. Prüfung: Was ist erlaubt?

Jede Datei wird beim Speichern, beim **Prüfen**, beim Import und vor dem Aktivieren nach denselben Regeln geprüft. Das schützt deine Seite: Selbst ein fehlerhaftes oder eingeschleustes Template kann keinen Programmcode ausführen.

**Fehler** verhindern das Speichern:

| Regel | Beschreibung |
|---|---|
| Größe und Zeichensatz | höchstens **400 KB** je Datei, gültiges UTF-8 ohne Nullbytes |
| PHP | keine PHP-Tags (`<?`, `<%`) |
| JavaScript | keine `<script>`-Blöcke und keine Ereignis-Attribute wie `onclick`. Ausgenommen sind Blöcke, die **zeichengenau** in den mitgelieferten Templates vorkommen. Nur so lassen sich diese Templates kopieren. |
| Gefährliche Adressen | `javascript:`, `vbscript:` und `data:` (auch HTML-kodiert) |
| Unzulässige Elemente | `<iframe>`, `<object>`, `<embed>`, `<applet>`, `<base>`, `<frame>`, `<frameset>` und `<meta http-equiv="refresh">` |
| Gefährliches CSS | `expression()`, `behavior`, `-moz-binding` und `@import` |
| Pflicht-Platzhalter | siehe Tabelle unten |

**Pflicht-Platzhalter** (ohne sie fehlt der Inhalt):

| Datei | Platzhalter |
|---|---|
| `layout.tpl.php` | `<!--Hauptteil-->` |
| `home.tpl.php` | `<!--AktiveLigenInhalt-->` |
| `liga.tpl.php`, `tippspiel.tpl.php` | `<!--ViewInhalt-->` |
| Bausteine | je Baustein ein Platzhalter für den Hauptinhalt, zum Beispiel `<!--Tabs-->`, `<!--Zeilen-->`, `<!--Rows-->`, `<!--Wochen-->`, `<!--Rounds-->` oder `<!--Optionen-->`. Die Liste der Platzhalter der geöffneten Datei zeigt, welche Pflicht sind. |

**Hinweise** (Warnungen) verhindern das Speichern nicht:

| Hinweis | Bedeutung |
|---|---|
| **Unbekannter Platzhalter** | Der Platzhalter ist nicht bekannt und wird nicht ersetzt. Meist ein Tippfehler. |
| **Lädt Inhalte von einer externen Adresse** | `<link>`, `<img>`, `<source>`, `<video>`, `<audio>`, `<track>` oder `url()` im CSS verweisen auf einen fremden Server, zum Beispiel für Schriftarten oder Bilder. Das kann **datenschutzrelevant** sein, weil Besucher dann Daten an den Drittanbieter übertragen. Normale Links (`<a href>`) zählen nicht. |

Für deine Seite bedeutet der zweite Hinweis: Binde Schriftarten und Bilder möglichst von deinem eigenen Server ein, oder kläre die Einbindung in deiner Datenschutzerklärung.

---

## 9. Vorschau

Der Reiter **Vorschau** zeigt die **echten Besucherseiten** mit dem gewählten Template, ohne das aktive Template zu ändern. Oben wählst du:

- **Seite:** Startseite, Liga-Seite oder die Seite „Liga nicht gefunden“,
- **Liga**, **Reiter** und **Spieltag** (bei der Liga-Seite),
- **Breite:** Desktop, Tablet oder Handy,
- **In neuem Tab öffnen** zeigt dieselbe Seite in einem eigenen Fenster.

Die Auswahl folgt auch, wenn du in der Vorschau selbst weiterklickst. Die Vorschau ist nur für Administratoren gedacht: Sie öffnet sich über einen **signierten Link**, der **sechs Stunden** gültig ist, und wird nicht von Suchmaschinen indexiert. Zeigt die Vorschau „Link ungültig oder abgelaufen“, öffne sie im Studio erneut.

---

## 10. Aktivieren und Löschen

**Aktivieren:** **Als aktives Template setzen** zeigt das Template allen Besuchern. Bevor ein **eigenes** Template aktiv wird, prüft das Studio es:

- Das Template muss ein Layout haben.
- Alle eigenen Dateien müssen die Prüfung aus Abschnitt 8 bestehen.

Gibt es einen Fehler, bleibt das bisherige Template aktiv. Die Meldung nennt die betroffene Datei, und das Studio öffnet sie im Editor. So bleiben die Besucherseiten auch dann heil, wenn ein Template per FTP verändert wurde. Die mitgelieferten Templates sind geprüft und lassen sich ohne weitere Prüfung aktivieren.

**Löschen:** **Template löschen** entfernt ein eigenes Template **samt allen Sicherungen** unwiderruflich. Das **aktive Template** kann nicht gelöscht werden. Aktiviere zuerst ein anderes.

---

## 11. Frühere Versionen

Bei jedem Speichern, Zurücksetzen und Wiederherstellen legt das Studio vorher die aktuelle Version ab. Die **letzten 20 Versionen jeder Datei** bleiben erhalten, ältere werden automatisch entfernt. Im Profi-Editor siehst du sie unter **Frühere Versionen** mit Zeitpunkt und Größe. **Wiederherstellen** holt eine Version zurück. Die Version wird dabei geprüft wie beim Speichern, und die aktuelle wird vorher ebenfalls gesichert.

---

## 12. Export und Import

**Export:** Der Reiter **Export** lädt das Template mit **Als ZIP herunterladen** herunter. Das ZIP enthält die `template.json` und alle **eigenen** Dateien des Templates. Es lässt sich in jeder LMOnext-Installation wieder einspielen.

**Import:** Unter **Template aus ZIP importieren** wählst du eine ZIP-Datei und gibst optional einen Ordnernamen an.

- Das ZIP braucht eine gültige `template.json`. Liegen alle Dateien in einem gemeinsamen Ordner im ZIP, erkennt das Studio ihn.
- Es werden nur **bekannte Template-Dateien** übernommen. Alle anderen werden **ignoriert**, die Meldung nennt die ersten Dateinamen. So fällt zum Beispiel ein Tippfehler im Namen eines Bausteins auf.
- Jede Datei wird wie beim Speichern geprüft. Dateien mit PHP oder JavaScript führen zur Ablehnung des **ganzen** ZIP.
- Ist der Ordnername schon vergeben, hängt das Studio eine Zahl an (`-2`, `-3` …). Ein Name, der einem mitgelieferten Template gehört, wird ebenfalls abgewandelt.
- Grenzen: **4 MB** je ZIP, **80** Einträge, **400 KB** je Datei.

> **Wichtig:** Exportiere deine eigenen Templates regelmäßig. Wenn du bei einem Update den Core-Ordner `template/` austauschst, können eigene Templates überschrieben werden (siehe [Update](#getting-started/5-update)).

---

## 13. Wo liegen die Dateien?

| Was | Wo |
|---|---|
| Eigene Templates | `template/<ordnername>/` mit `template.json`, den Dateien und `partials/` |
| Sicherungen | `store/template_studio/<ordnername>/` |
| Aktives Template | als Einstellung in der Datenbank (`active_template`) |

Das Studio legt in jedem Template-Ordner eine `.htaccess` an, damit die Dateien nicht direkt per Adresse aufgerufen werden können. Die Sicherungen unter `store/` sind **nicht** Teil eines LMOnext-Backups der Datenbank. Wichtige Templates gehören deshalb in den Export.

---

## 14. Probleme und Lösungen

| Problem | Ursache und Lösung |
|---|---|
| Hinweis „Ordner template/ ist nicht beschreibbar“ | Setze die Schreibrechte für `template/` (siehe [Erste Schritte](#getting-started)). |
| „Dieses Template ist schreibgeschützt“ | Mitgelieferte und manuell abgelegte Templates lassen sich nicht ändern. Lege eine Kopie an. |
| Speichern wird abgelehnt | Die Datei enthält einen Fehler aus Abschnitt 8. Der Editor zeigt die Zeile. Dein Text bleibt im Editor erhalten. |
| Ein Pflicht-Platzhalter fehlt | Füge ihn ein, die Liste „Platzhalter dieser Datei“ zeigt ihn als **Pflicht – fehlt**. |
| Meine Schrift oder mein Bild wird von einem fremden Server geladen (Hinweis) | Der Hinweis ist nur eine Warnung. Prüfe den Datenschutz oder binde die Datei von deinem Server ein. |
| „Das Template kann nicht aktiviert werden“ | Eine Datei enthält einen Fehler oder das Layout fehlt. Öffne die genannte Datei und korrigiere sie, oder setze sie auf die Vorlage zurück. |
| Der Designer zeigt keine Farben | Das Layout hat keinen `:root`-Block mit Farbvariablen. Nutze das eigene CSS oder den Datei-Editor. |
| Import schlägt fehl | Prüfe `template.json`, die Dateinamen und die Größe. Die Meldung nennt die ersten Probleme. Ohne die PHP-Erweiterung **zip** sind Import und Export nicht möglich. |
| Die Vorschau meldet „Link ungültig oder abgelaufen“ | Der Vorschau-Link gilt sechs Stunden. Öffne die Vorschau im Studio neu. |
| Meine Anpassung wirkt nicht | Im Reiter **Visuell** prüfe den Bildschirm (zum Beispiel „nur Handy“ gilt nicht auf dem Desktop) und den Zustand. Bei sehr allgemeinen Auswahlen eine Klasse wählen. |
| Nach dem Update fehlt mein Template | Der Ordner `template/` wurde überschrieben. Spiele den letzten Export ein. |

---

## 15. Demo-Modus

Mit `define('DEMO_MODE', true);` in der Datei `config.php` lässt sich das Studio ausprobieren, ohne etwas zu verändern. Alle Reiter funktionieren, Änderungen erscheinen sofort in der Vorschau, **gespeichert wird aber nichts**. Auch Anlegen, Aktivieren, Umbenennen, Löschen, Export und Import sind gesperrt. **Prüfen** im Datei-Editor bleibt nutzbar.

---

## 16. Lizenz

Das Template-Studio ist **Freeware**. Du darfst es für deine eigenen Webseiten kostenlos nutzen. Der Programmcode darf **nicht verändert** werden, die Software darf **nicht weitergegeben** oder an anderer Stelle zum Download angeboten werden, und jede **kommerzielle Verwertung** ist untersagt, auch die entgeltliche Einrichtung für Dritte. Der Download ist nur über die offizielle Webseite erlaubt. Die Templates, die du damit erstellst, gehören dir und dürfen frei verändert und weitergegeben werden. Verbindlich ist die mitgelieferte Datei `LICENSE.md`.
