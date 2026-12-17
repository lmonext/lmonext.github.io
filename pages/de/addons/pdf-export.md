# PDF-Export

**Addon:** `lmonext_addon-pdf-export`

1. [Was macht es?](#1-was-macht-es)
2. [Installation und Einstellung](#2-installation-und-einstellung)
3. [Welche PDFs gibt es?](#3-welche-pdfs-gibt-es)
4. [Aussehen der PDF-Dateien](#4-aussehen-der-pdf-dateien)
5. [Probleme und Lösungen](#5-probleme-und-loesungen)

---

## 1. Was macht es?

Das Addon erzeugt PDF-Dateien für **Ergebnisse, Tabelle, Spielplan und Teamvergleich**. Besucher bekommen dafür Schaltflächen in der jeweiligen Ansicht. Die PDF-Erzeugung ist vollständig im Addon enthalten und braucht keine externe Bibliothek und kein Kommandozeilenwerkzeug.

---

## 2. Installation und Einstellung

Im Adminbereich unter **Addons** installieren und aktivieren. Danach erscheint unter **Einstellungen → Anzeigen/Darstellung** die Option **PDF-Export für Besucher anzeigen**. Mit ihr blendest du die PDF-Schaltflächen für Besucher ein oder aus, bei Ligen und KO-Turnieren gleichermaßen. Ist die Option aus, verschwinden die Schaltflächen, und auch der Aufruf einer PDF-Adresse liefert kein PDF mehr.

Der Export des Teamvergleichs setzt zusätzlich das Addon [Teamvergleich](#addon-teamvergleich) voraus.

---

## 3. Welche PDFs gibt es?

Die Schaltfläche heißt **PDF** (Tooltip „Als PDF exportieren“) und steht unter der jeweiligen Ansicht. Das PDF zeigt das, was der Besucher gerade vor sich hat.

| Ansicht | Inhalt des PDFs |
|---|---|
| **Ergebnisse** | der angezeigte **Spieltag** oder die angezeigte **Runde** eines KO-Turniers. Beim Finale mit Spiel um Platz 3 erscheinen beide Begegnungen als getrennte Abschnitte mit eigenem Datum. |
| **Tabelle** | die angezeigte Tabelle mit der gewählten Ansicht (zum Beispiel Gesamt, Heim oder Gast) und, bei Sportarten mit mehreren Darstellungen wie Volleyball, mit derselben Spaltenauswahl (kurz, mittel oder vollständig) |
| **Spielpläne** | der Spielplan des **gewählten Teams** (nur bei Ligen, nicht bei KO-Turnieren) |
| **Teamvergleich** | die direkten Duelle zweier Teams (nur mit aktivem Addon [Teamvergleich](#addon-teamvergleich)) |

Der Dateiname setzt sich aus dem Namen der Liga und dem Inhalt zusammen, Sonderzeichen werden zu Unterstrichen, zum Beispiel `Bundesliga_Tabelle.pdf`. Der Browser lädt die Datei als Download herunter.

---

## 4. Aussehen der PDF-Dateien

- **Format:** A4 im Hochformat. Tabellen mit sehr vielen Spalten (ab zwölf, zum Beispiel die vollständige Volleyball-Tabelle) erscheinen im **Querformat**.
- **Kopf:** Name der Liga und das LMOnext-Logo.
- **Team-Logos:** Sie erscheinen im PDF nur, wenn Logos in der Besucheransicht angezeigt werden (siehe [Einstellungen](#settings) und [Teams](#teams)). Auch SVG-Logos lassen sich einbinden. Dafür braucht der Server die PHP-Erweiterung **Imagick** mit SVG-Unterstützung.
- **Fuß:** ein Copyright-Hinweis mit der LMOnext-Version.

---

## 5. Probleme und Lösungen

**Die PDF-Schaltfläche fehlt.**
Prüfe, ob das Addon aktiv ist und ob unter **Einstellungen → Anzeigen/Darstellung** die Option **PDF-Export für Besucher anzeigen** eingeschaltet ist.

**Beim Teamvergleich fehlt die PDF-Schaltfläche.**
Dafür müssen beide Addons, [PDF-Export](#addon-pdf-export) und [Teamvergleich](#addon-teamvergleich), aktiv sein.

**Im PDF fehlen Team-Logos.**
Logos erscheinen nur, wenn die Anzeige der Logos für Besucher eingeschaltet ist. SVG-Logos brauchen Imagick mit SVG-Unterstützung auf dem Server. Als Ausweg lädst du die Logos als PNG, JPG oder GIF hoch.

> **Hinweis:** Das Addon stammt ursprünglich aus dem Core und wurde als eigenes Addon ausgegliedert, damit du es installationsweit aktivieren oder deaktivieren kannst.
