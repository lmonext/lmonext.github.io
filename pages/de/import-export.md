# Import und Export

1. [Das Dateiformat .l98](#1-das-dateiformat-l98)
2. [Ligen importieren](#2-ligen-importieren)
3. [Team-Abgleich beim Import](#3-team-abgleich-beim-import)
4. [Ablauf: Liga aus dem alten LMO übernehmen](#4-ablauf-liga-aus-dem-alten-lmo-uebernehmen)
5. [Eine vorhandene Liga aktualisieren](#5-eine-vorhandene-liga-aktualisieren)
6. [Ergebnisse in eine vorhandene Liga übernehmen](#6-ergebnisse-in-eine-vorhandene-liga-uebernehmen)
7. [Rückrunde ohne Paarungen](#7-rueckrunde-ohne-paarungen)
8. [Nach dem Import prüfen](#8-nach-dem-import-pruefen)
9. [Probleme und Lösungen](#9-probleme-und-loesungen)
10. [Liga exportieren](#10-liga-exportieren)

---

## 1. Das Dateiformat .l98

LMOnext liest und schreibt das Ligaformat des alten Liga Managers Online (**`.l98`**). Damit kannst du

- bestehende Ligen aus dem alten LMO übernehmen,
- Ligen zwischen mehreren LMOnext-Installationen austauschen und
- einzelne Ligen als Sicherung oder zur Weitergabe herunterladen.

Eine `.l98`-Datei ist eine Textdatei. Sie enthält die **Einstellungen** der Liga, die **Teams** (mit Strafpunkten und Korrekturen) und alle **Spieltage** mit Paarungen, Ergebnissen, Terminen, Spielberichten und Notizen. Auch Besonderheiten wie die [Handsortierung](#leagues/6-tabelle-und-sortierung) der Tabelle werden im Format gespeichert und beim Import wieder gelesen.

---

## 2. Ligen importieren

Im Menü **Import (.l98)** findest du zwei Reiter:

| Reiter | Verwendung |
|---|---|
| **Mehrere .l98** | eine oder mehrere `.l98`-Dateien auswählen und hochladen |
| **ZIP-Archiv** | beliebig viele `.l98`-Dateien in eine ZIP-Datei packen und hochladen. Es werden alle `.l98`-Dateien im ZIP importiert, auch in Unterordnern. |

Viele Server begrenzen die Anzahl der Dateien pro Upload. LMOnext zeigt dir das Limit an. Bei größeren Mengen nimmst du den ZIP-Import. Dafür muss die PHP-Erweiterung `ZipArchive` auf dem Server vorhanden sein.

Nach dem Import zeigt eine Übersicht, welche Dateien erfolgreich waren („x von y Dateien“), mit Name, ID, Anzahl der Teams und Runden der neuen Liga.

**Wichtig – gleicher Name:** LMOnext erkennt eine Liga am **Namen** (Zeile `Name=` in der Datei). Gibt es schon eine Liga mit genau diesem Namen, wird **keine zweite Liga** angelegt. Der Import schreibt stattdessen in die vorhandene Liga (siehe [Abschnitt 5](#5-eine-vorhandene-liga-aktualisieren)).

---

## 3. Team-Abgleich beim Import

Ähnelt ein Team der Datei einem Team, das schon im [globalen Team-Pool](#teams) steht, aber nicht exakt gleich heißt, hält LMOnext den Import an und zeigt den **Team-Abgleich**. Du entscheidest für jedes Team:

- **Team aus der DB übernehmen**: Der vorhandene Eintrag wird verwendet. So entstehen keine Duplikate.
- **Kein passendes Team – neues Team anlegen**: Das Team wird mit dem Namen aus der Datei neu angelegt.

Dort wählst du auch die **Sportart** der Liga aus. Eine erkannte Sportart ist vorbelegt. Mit **Import fortsetzen** läuft der Import weiter, mit **Abbrechen** wird nichts übernommen.

Heißt ein Team **exakt** wie ein vorhandenes, nimmt LMOnext das vorhandene Team ohne Rückfrage und lässt dessen Namen, Kurz- und Mittelnamen unverändert.

---

## 4. Ablauf: Liga aus dem alten LMO übernehmen

So übernimmst du eine Liga am sichersten:

1. **Datei bereitstellen:** Nimm die `.l98`-Datei der Liga aus dem Ordner `ligen` des alten LMO. Mehrere Ligen packst du in ein ZIP.
2. **Sichern:** Erstelle vorher ein [Backup](#maintenance), vor allem, wenn schon Ligen in LMOnext laufen.
3. **Importieren:** Menü **Import (.l98)** und die Datei hochladen.
4. **Team-Abgleich:** Ordne ähnliche Teams den vorhandenen zu und wähle die **Sportart**.
5. **Prüfen:** Gehe die Liste in [Abschnitt 8](#8-nach-dem-import-pruefen) durch. Besonders wichtig sind **Direkter Vergleich** und **Handsortierung**.
6. **Logos und Feinheiten:** Team-Logos sind nicht Teil der `.l98`-Datei. Lade sie bei Bedarf nach (Menü Teams). Die Einstellungen einer Liga kannst du jederzeit in den Liga-Einstellungen anpassen.

---

## 5. Eine vorhandene Liga aktualisieren

Läuft eine Liga im alten LMO weiter und du willst den neuen Stand nach LMOnext holen, gibt es zwei Wege:

| | **Datei erneut importieren** (Menü Import) | **In vorhandene Liga übernehmen** |
|---|---|---|
| Wann | Die Datei soll die Liga **ersetzen** (die Datei ist maßgeblich) | Du willst **nur Ergebnisse und Termine nachtragen** |
| Einstellungen der Liga | werden aus der Datei **überschrieben** | bleiben unverändert |
| Handsortierung | alte Werte werden gelöscht, nur die der Datei gelten | bleibt unverändert |
| Ergebnisse vorhandener Begegnungen | werden mit denen aus der Datei **überschrieben** (auch mit „leer“) | werden nur eingetragen, wenn noch keins da ist (Überschreiben wählbar) |
| Team-Zuordnung | automatisch über den Namen | von dir festgelegt |
| Vorschau, Rückgängig | nein | ja |

**Datei erneut importieren** ist ein vollständiges Überschreiben und passt, wenn LMOnext die Liga bisher nur als Kopie des alten LMO hält. Hast du in LMOnext selbst Ergebnisse eingetragen, die nicht in der Datei stehen, gehen sie dabei verloren, denn die Werte der Datei überschreiben die der vorhandenen Begegnungen. Begegnungen, die **nicht** in der Datei stehen, bleiben erhalten, ebenso die Teams und die Strafpunkte anderer Teams.

**In vorhandene Liga übernehmen** ist der schonende Weg, wenn LMOnext die Liga führt oder du nicht sicher bist. Er hat eine Vorschau, und du kannst ihn danach rückgängig machen. Die Schritte stehen im nächsten Abschnitt.

> **Tipp:** Im Zweifel erst ein [Backup](#maintenance) anlegen und den Weg **In vorhandene Liga übernehmen** wählen.

---

## 6. Ergebnisse in eine vorhandene Liga übernehmen

Mit **In vorhandene Liga übernehmen …** (auf der Importseite) trägst du die Ergebnisse einer `.l98`-Datei in eine **bereits vorhandene** Liga ein, zum Beispiel einen Export aus einer anderen LMOnext-Installation. Das geht auch für KO-Turniere (KO-Datei in ein KO-Turnier).

1. Wähle die **Ziel-Liga** und die `.l98`-Datei.
2. Optional: **Bereits eingetragene Ergebnisse überschreiben** (Standard: überspringen). Außerdem kannst du Begegnungen entfernen lassen, die nicht in der Datei stehen. Das betrifft nur Begegnungen ohne Ergebnis. Begegnungen mit Ergebnis bleiben immer erhalten.
3. **Weiter zur Team-Zuordnung:** Ordne jedes Team der Datei einem Team der Ziel-Liga zu, lege es als neues Team an oder überspringe seine Spiele.
4. **Vorschau:** zeigt, was passieren würde. Dabei wird nichts gespeichert.
5. **Jetzt übernehmen:** schreibt die Daten in die Liga.

Vorhandene Begegnungen bekommen das Ergebnis, fehlende Spieltage und Begegnungen werden angelegt, alles andere bleibt unverändert.

### Die Vorschau lesen

Die Zusammenfassung nennt Zahlen, die du vor dem Übernehmen prüfst:

| Zahl | Bedeutung |
|---|---|
| Ergebnisse neu eingetragen | Die Begegnung gab es schon, das Ergebnis war noch leer |
| Ergebnisse überschrieben | Ein vorhandenes Ergebnis wurde ersetzt (nur mit der Option „überschreiben“) |
| Abweichende Ergebnisse übersprungen | Es steht schon ein anderes Ergebnis in der Liga |
| Unverändert | Identisch oder ohne Ergebnis |
| Begegnungen neu angelegt | Die Paarung gab es in der Ziel-Liga noch nicht |
| Spieltage neu angelegt | Der Spieltag fehlte in der Ziel-Liga |
| Termine ergänzt | Der Anstoß war leer und kommt aus der Datei |
| Heim/Gast vertauscht | Die Paarung gibt es mit vertauschten Seiten, sie wurde nicht geändert |
| Begegnungen ohne Team-Zuordnung übersprungen | Ein Team der Datei wurde keinem Team der Liga zugeordnet |

> **Achtung bei „Begegnungen neu angelegt“:** Gibt es diese Paarungen in der Liga schon, ist vermutlich die Team-Zuordnung falsch. Prüfe sie, bevor du übernimmst.

### Rückgängig machen

Direkt nach dem Übernehmen steht auf der Ergebnisseite **Übernahme rückgängig machen**. Damit werden neu angelegte Begegnungen gelöscht und geänderte zurückgesetzt. Das geht nur in derselben Sitzung. Nach der Abmeldung oder einem Neustart des Browsers ist die Möglichkeit weg.

> **Hinweis:** Eine Datei mit einer Liga lässt sich nur in eine Liga übernehmen, nicht in ein KO-Turnier, und umgekehrt.

---

## 7. Rückrunde ohne Paarungen

Im alten LMO sind Begegnungen ohne Teams mit `0` gekennzeichnet. Das ist üblich, wenn die Paarungen der Rückrunde noch nicht feststehen. LMOnext übernimmt solche Begegnungen als **offene Begegnungen** mit dem Platzhalter **„___“**, damit du die Spieltage später füllen kannst:

- Beim normalen Import und bei **In vorhandene Liga übernehmen** entstehen die offenen Begegnungen für alle Spieltage, in denen die Datei sie enthält. In der Vorschau erscheinen sie als „➕ ___ – ___“.
- Die Spieltage sind sofort da. Im Spieltag wählst du später pro Begegnung **Heim** und **Gast** sowie den **Anstoß**. Siehe [Paarungen und Termine nachträglich eintragen](#leagues/paarungen-und-termine-nachtraeglich-eintragen).
- Ein erneuter Import legt offene Begegnungen **nicht doppelt** an.
- Offene Begegnungen haben kein Ergebnis und gehen deshalb nicht in die Tabelle ein.

> **Hinweis:** Das Anlegen offener Begegnungen gibt es erst nach Version 1.11.8. Bei älteren Versionen fehlen die leeren Begegnungen der Rückrunde, und in einer normalen Liga lassen sich keine Begegnungen hinzufügen.

---

## 8. Nach dem Import prüfen

Die Einstellungen kommen aus der Datei. Prüfe in den **Liga-Einstellungen**:

- **Direkter Vergleich:** Im alten LMO war diese Option meist **aus**. Steht sie in LMOnext an, kann sich die berechnete Tabelle von der des alten LMO unterscheiden. Siehe [Direkter Vergleich](#leagues/direkter-vergleich).
- **Handsortierung:** Gespeicherte Handsortierungen beziehen sich auf die **berechnete** Reihenfolge. Ändert sich diese (etwa durch den direkten Vergleich), weichen Tabelle und Handsortierung voneinander ab. Prüfe die Seite **Tabelle sortieren**.
- **Punktesystem und Tore:** Sieg-, Unentschieden- und Niederlagenpunkte sowie die Optionen „Tore vor Differenz“ und „Minuspunkte“ aus der Datei.
- **Sportart:** Beim Import erkannt oder von dir gewählt.
- **Strafpunkte und Korrekturen:** Sie werden aus den Team-Abschnitten der Datei übernommen und stehen auf der Detailseite der Liga.
- **Aktueller Spieltag** und **Termine:** Sie kommen aus der Datei.

Vergleiche zum Schluss die Tabelle mit der des alten LMO. Weicht sie ab, liegt es fast immer an einer der oben genannten Optionen.

---

## 9. Probleme und Lösungen

| Problem | Ursache und Lösung |
|---|---|
| Die Tabelle weicht von der des alten LMO ab | Meist ist **Direkter Vergleich** aktiv. In den Liga-Einstellungen ausschalten und die Handsortierung prüfen. |
| Die Rückrunde hat keine Begegnungen | Die Datei enthält dort Begegnungen mit `0`. Mit Version 1.11.8 oder älter fehlen sie nach dem Import. Mit neueren Versionen entstehen offene Begegnungen („___“). |
| In der Liga steht „Team 01“ statt „___“ | Anzeigefehler älterer Versionen bei offenen Begegnungen. Mit neueren Versionen steht „___“. |
| Ein erneuter Import hat meine Ergebnisse überschrieben | **Datei erneut importieren** ersetzt die Werte vorhandener Begegnungen. Für das Nachtragen nutze **In vorhandene Liga übernehmen** und stelle das Überschreiben aus. |
| Begegnungen wurden doppelt angelegt | Die Team-Zuordnung stimmt nicht. Mach die Übernahme rückgängig und ordne die Teams neu zu. |
| Der Import bricht ab oder zeigt „Importfehler“ | Die Fehlermeldung steht in der Übersicht. Häufig fehlt die ZIP-Erweiterung oder die Datei ist keine gültige `.l98`. |
| Team-Logos fehlen | Logos sind nicht Teil der `.l98`-Datei und werden separat hochgeladen. |
| Ein Team wurde doppelt angelegt | Beim Team-Abgleich „Kein passendes Team“ gewählt oder der Name weicht ab. Ein Team lässt sich im Menü Teams zusammenführen oder umbenennen. |

---

## 10. Liga exportieren

Auf der Detailseite der Liga lädt **Als .l98 exportieren** die Liga als Datei herunter. Diese Datei kannst du in LMOnext oder im alten LMO wieder importieren.

Für eine **vollständige Sicherung** der Datenbank nutzt du stattdessen die [Wartung](#maintenance).
