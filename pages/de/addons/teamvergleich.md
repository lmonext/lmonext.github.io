# Teamvergleich

**Addon:** `lmonext_addon-teamvergleich`

## Was macht es?

Das Addon zeigt bei jeder Begegnung ein anklickbares **Vergleichs-Symbol**. Ein Klick öffnet ein Fenster mit **allen bisherigen direkten Duellen** der beiden Teams, **ligaübergreifend und über alle Saisons** hinweg. Es gibt die Bilanz mit **Siegen** beider Teams und **Unentschieden** sowie die einzelnen Spiele. Gab es noch keine Begegnung, steht dort ein entsprechender Hinweis.

Umbenennungen, Fusionen und Abspaltungen berücksichtigt es über die [Team-Verknüpfungen](#teams): Spiele unter allen verknüpften Namen erscheinen gemeinsam, und der heutige Name wird als solcher gekennzeichnet.

## Installation und Einstellung

Im Adminbereich unter **Addons** installieren und aktivieren. Danach erscheint unter **Einstellungen → Anzeigen/Darstellung** die Option **Teamvergleich (Direkter Vergleich) für Besucher anzeigen**. Schaltest du sie aus, verschwindet das Symbol bei allen Begegnungen (Ergebnisse, Spielpläne, KO-Baum).

### Pro Liga abschalten

Zusätzlich gibt es in den **Einstellungen einer Liga** die Option **Teamvergleich**. Sie erscheint nur, solange das Addon aktiv ist, und ist standardmäßig eingeschaltet. Schaltest du sie für eine Liga aus, zeigt nur diese Liga kein Vergleichs-Symbol mehr. Die anderen Ligen bleiben unverändert (siehe [Ligen](#leagues)).

## Was zeigt das Fenster?

- Oben stehen die beiden Teams („Heim vs Gast“).
- Dann folgt die **Bilanz** mit **Siegen** je Team und **Unentschieden** (Abkürzung „Unent.“).
- Darunter stehen die einzelnen Begegnungen mit Liga, Spieltag oder Runde und Ergebnis.
- Hat ein Team früher anders geheißen, steht beim Namen ein Zusatz mit **„heute“** und dem aktuellen Namen.
- Gab es noch kein Spiel, steht dort „Bisher noch keine Begegnungen zwischen diesen beiden Mannschaften.“
- Mit **Schließen** schließt du das Fenster.

## Zusammenspiel mit dem PDF-Export

Ist auch das Addon [PDF-Export](#addon-pdf-export) aktiv, lässt sich der Teamvergleich als PDF herunterladen.

> **Nicht verwechseln:** Der **Direkte Vergleich** als Sortierkriterium in der Tabelle ist eine Einstellung der Liga (siehe [Ligen](#leagues)) und unabhängig von diesem Addon.
