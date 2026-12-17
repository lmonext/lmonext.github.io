# Tippspiel

**Addon:** `lmonext_addon-tipp` · Menüpunkt **Tippspiel** 🎯 im Adminbereich und eigener Bereich für Besucher

## Was macht es?

Das Addon ergänzt ein **Tippspiel**. Besucher registrieren sich als Tipper, abonnieren eine oder mehrere Ligen, tippen die Ergebnisse und messen sich in einer Rangliste. Die Punkte werden automatisch ausgewertet. Es ist der Nachfolger des Tippspiels im alten LMO.

## Installation

Im Adminbereich unter **Addons** installieren und aktivieren (LMOnext ab 1.9.0). Danach erscheint der Menüpunkt **Tippspiel**. Für Besucher gibt es einen Link zum Tippspiel und auf der Startseite eine Karte **Jetzt mitmachen**.

## Einrichtung im Adminbereich

Der Menüpunkt **Tippspiel** hat fünf Reiter.

### Optionen

Hier legst du fest, wie das Tippspiel funktioniert. Die Optionen sind in Unterreiter gegliedert:

| Unterreiter | Einstellungen |
|---|---|
| **Punkteverteilung** | **Tippmodus** (**Ergebnis** oder **Tendenz**), Punkte für **Ergebnis richtig**, **Tendenz und Tordifferenz richtig**, **Tendenz richtig** und **eine Toranzahl richtig**, Regeln für Unentschieden-Tipps (Bonus, auch bei Entscheidung n. V. oder i. E.) und Punkte bei einer **Entscheidung am grünen Tisch** |
| **Regeltechnisches** | **Tippabgabe bis n Minuten vor dem Anpfiff**, Verhalten ohne Anstoßtermin, **maximale Anzahl Tipper je Team**, **Joker** an oder aus mit **Multiplikator**, **maximale Anzahl Spieltage im Voraus**, Warnung bei offenen Tipps kurz vor Abgabeschluss |
| **Tippabgabe** | Tippabgabe **ligenweise** (eine Liga, ein Spieltag pro Seite) und/oder **datumsweise** (alle Spiele mehrerer Ligen in einem Zeitraum). Mindestens eine Variante muss aktiv bleiben. Außerdem: Pfeile zur Ergebniseingabe, Tendenzen und Durchschnittstipps anderer Tipper als Hinweis, automatisches Aktualisieren der Tippeinsicht |
| **Anmeldung** | Adresse und Realname bei der Anmeldung abfragen, **Freischaltung** (sofort, per E-Mail-Bestätigung oder durch den Administrator), Mail an den Admin bei Anmeldung, Bestätigungsmail an den Tipper |
| **Was zählt bei Punktgleichheit** | bis zu drei Kriterien in fester Reihenfolge: höhere Quote, Anzahl getippter Spiele, richtige Ergebnistipps, richtige Tendenz- und Tordifferenztipps, richtige Tendenztipps, durch Joker gewonnene Punkte oder gewonnene Spieltagswertungen |
| **Tippbare Ligen** | **immer alle** Ligen im Ligenverzeichnis oder gezielt ausgewählte Ligen. Nur gewählte Ligen gehen in die Gesamtauswertung ein. |

> **Hinweis:** Es werden nur Ligen berücksichtigt, die im obersten Ordner der Ligenübersicht stehen.

### Auswertung

Zeigt für eine Liga und einen Spieltag (oder alle) die Zahl der Tipper, abgegebenen und ausgewerteten Tipps sowie die **Einzelwertung** und die **Teamwertung**.

### Userverwaltung

Liste aller Tipper mit Nickname, Realname, Team, letztem Tipp und den Häkchen für Newsletter und Tipp-Reminder. Du kannst Tipper **bearbeiten, löschen und neu anlegen**, einem Team zuordnen und freischalten. Mit **Tipps nachtragen** erfasst du für einen Tipper Tipps unabhängig von der Abgabefrist, zum Beispiel wenn ein Tipp rechtzeitig abgegeben, aber nicht gespeichert wurde.

### Newsletter/Reminder

Verschickt E-Mails an die Tipper:

- **Newsletter an Alle**
- **Tipp-Reminder** für alle Tipper, die in den nächsten Tagen noch Spiele zu tippen haben. Der Text kann die Platzhalter `[nick]`, `[name]` und `[spiele]` enthalten, die LMOnext pro Tipper ersetzt.
- **Persönliche E-Mail** an einen einzelnen Tipper

Der Server muss dafür E-Mails versenden können.

### Anzeigen/Darstellung

Legt fest, ob die **Tippeinsicht öffentlich** ist (also auch ohne Anmeldung sichtbar) und ob ein **Spielregeln-Reiter** mit Anleitung, Punkteverteilung und Haftungsausschluss angezeigt wird.

## Für Tipper

1. Auf der Startseite **Jetzt mitmachen** wählen und über **Registrieren** ein Konto anlegen. Je nach Einstellung ist es sofort frei, nach einer E-Mail-Bestätigung oder nach Freischaltung durch den Administrator.
2. Beim Registrieren oder später im **Konto** die Ligen auswählen, für die man tippt, und optional einem **Team** beitreten oder ein neues gründen. Dort lassen sich auch Daten und Passwort ändern, Newsletter und Erinnerungen abbestellen und das Konto löschen.
3. **Tippabgabe:** Spieltag wählen, Ergebnisse eintragen und **Tipps speichern**. Pro Spieltag kann ein **Joker** gesetzt werden, der die Punkte dieses Spiels mit dem eingestellten Faktor multipliziert. Tipps lassen sich bis zur eingestellten Zeit vor dem Anpfiff ändern.
4. **Tippeinsicht:** Tipps der Mitspieler ansehen. Standardmäßig wird ein Tipp sichtbar, sobald die Abgabefrist für dieses Spiel abgelaufen ist.
5. **Rangliste** und **Gesamtübersicht:** Platzierungen und Punkte je Spieltag. Die Rangliste zeigt unter anderem Trefferquote, Spieltagssiege, richtige Ergebnisse, Tendenzen mit Tordifferenz und Jokerpunkte.
6. **Statistik:** Diagramme zu Tipps, Punkten und Platzierungen sowie eine **Tipptabelle**, die aus den Tipps berechnet wird.
7. **Passwort vergessen?** schickt einen Link, der **1 Stunde** gültig ist.

Archivierte Ligen bleiben als **Archivierte Tippsaisons** mit ihrer Tipp-Historie einsehbar.
