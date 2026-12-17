# Teams (global)

1. [Der Team-Pool](#1-der-team-pool)
2. [Team anlegen und bearbeiten](#2-team-anlegen-und-bearbeiten)
3. [Duplikate finden und zusammenführen](#3-duplikate-finden-und-zusammenfuehren)
4. [Team-Verknüpfungen](#4-team-verknuepfungen)
5. [Logos](#5-logos)

---

## 1. Der Team-Pool

Alle Mannschaften liegen in einem **globalen Pool**. Eine Liga verwendet Teams aus diesem Pool; dasselbe Team kann in mehreren Ligen und Saisons vorkommen, ohne dass du es mehrfach anlegen musst. Das ist auch die Grundlage für Auswertungen über mehrere Saisons, etwa die [Ewige Tabelle](#addon-ewige-tabelle).

Der Menüpunkt **Teams (global)** zeigt alle Teams mit **ID, Name, Mittelname, Kürzel** und der Anzahl der **Ligen**, in denen das Team spielt. Ein Klick auf die Zahl zeigt diese Ligen. Oben stehen die Gesamtzahl der Teams, ein Filterfeld (Name, Mittelname oder Kürzel) und eine Buchstabenleiste (**Alle, A, B, …**).

---

## 2. Team anlegen und bearbeiten

| Feld | Bedeutung |
|---|---|
| **Name** (Pflicht) | vollständiger Name, z. B. „FC Bayern München“ |
| **Mittelname** | mittellange Form, z. B. „Bayern München“ |
| **Kürzel** | Kurzform für enge Tabellen, z. B. „FCB“ |
| **Vereins-/Team-Website** | Link, der in der Besucheransicht hinterlegt werden kann (siehe Einstellung „Verlinkungen“ der Liga) |
| **Typ** | **Team** oder **Freilos** |
| **Logo** | Bilddatei, siehe [Abschnitt 5](#5-logos) |

**Freilos** ist ein Platzhalter-Team für KO-Turniere mit weniger Teams als Plätzen. Freilose werden zum Beispiel in der Ewigen Tabelle ausgeblendet.

Teams kannst du auch direkt beim Anlegen einer Liga oder auf der Detailseite der Liga erfassen. Sie landen automatisch im Pool.

**Team löschen:** Vor dem Löschen fragt LMOnext nach. Ein Team, das in Ligen verwendet wird, solltest du nicht löschen, sondern bei Doppelanlage lieber [zusammenführen](#3-duplikate-finden-und-zusammenfuehren).

---

## 3. Duplikate finden und zusammenführen

Mit **Mögliche Duplikate anzeigen (n)** markiert LMOnext Teams mit gleichem oder ähnlichem Namen gelb. Dabei werden auch Umlautvarianten wie ü/ue oder ß/ss erkannt.

Über **Zusammenführen** fasst du zwei Teams zu einem zusammen:

1. Wähle das Team, das du **behalten** möchtest.
2. Wähle das Team, das **gelöscht** wird.
3. Bestätige. Alle Verknüpfungen (Ligen und Partien) werden auf das behaltene Team übertragen.

> **Achtung:** Das Zusammenführen lässt sich nicht rückgängig machen. Lege vorher eine Sicherung an (siehe [Wartung und Backup](#maintenance)).

---

## 4. Team-Verknüpfungen

Vereine werden umbenannt, fusionieren oder spalten sich ab. Mit **Team-Verknüpfungen** verbindest du solche Teams, **ohne** sie zusammenzuführen. Beide bleiben eigenständig erhalten, aber beim **Teamvergleich** werden die Spiele unter allen verknüpften Namen gemeinsam angezeigt.

Du wählst das Team, die **Art der Verknüpfung** (**Umbenennung, Fusion, Abspaltung, Sonstige**) und kannst eine Notiz ergänzen, zum Beispiel „ab 2009 umbenannt“. Mit **Wer ist der heutige/aktuelle Name?** legst du fest, welcher Name im Teamvergleich als der heutige angezeigt wird.

---

## 5. Logos

Erlaubt sind **SVG, JPG, PNG und GIF**. Pixelgrafiken müssen eine **Mindesthöhe** haben (Vorgabe siehe Einstellungen, Wert 0 schaltet die Prüfung ab). Ob die Logos in der Besucheransicht erscheinen, bestimmt die globale Einstellung **Mannschaftslogos anzeigen?** und gilt für alle Ligen und Pokale.

**Einzelnes Logo:** Beim Bearbeiten des Teams lädst du die Datei hoch oder entfernst das Logo mit **Logo entfernen**.

**Massen-Upload:** Über **Logos per Massen-Upload …** lädst du viele Logos auf einmal hoch. Die Zuordnung zum Team erfolgt über den **Dateinamen**, wie im alten LMO: Dateiname = Teamname, meist ohne Leer- und Sonderzeichen, z. B. `FCBayernMuenchen.png`.

Du hast drei Wege:

- **ZIP-Datei hochladen** (empfohlen bei vielen Logos). Unterordner spielen keine Rolle, es zählen nur die Dateinamen.
- **Mehrere Dateien auswählen.** Manche Server begrenzen die Anzahl der Dateien pro Upload.
- **Eingangsordner:** Logos per FTP oder Dateimanager in den Ordner kopieren und danach **Eingangsordner einlesen**.

Anschließend prüfst du die **Zuordnung**: **Grün** bedeutet einen eindeutigen Treffer über den Namen, **gelb** einen ähnlichen oder mehrdeutigen Namen. Das Team kannst du dort ändern, indem du den Teamnamen eintippst und aus der Liste wählst. Teams, die schon ein Logo haben, werden standardmäßig übersprungen. Mit **Vorhandene Logos überschreiben** ersetzt du sie. Zum Schluss übernimmst du die Auswahl mit **Logos übernehmen**.

> **Hinweis:** Für das ZIP-Verfahren und für die Sicherung der Logos muss die PHP-Erweiterung `ZipArchive` auf dem Server vorhanden sein.
