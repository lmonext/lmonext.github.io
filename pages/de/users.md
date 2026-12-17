# Benutzer und Sicherheit

1. [Administratoren verwalten](#1-administratoren-verwalten)
2. [Anmeldung und Passwort](#2-anmeldung-und-passwort)
3. [Aktivitätsprotokoll und Fehlerliste](#3-aktivitaetsprotokoll-und-fehlerliste)
4. [Sicherheitshinweise](#4-sicherheitshinweise)
5. [Datenschutz und externe Verbindungen](#5-datenschutz-und-externe-verbindungen)

---

## 1. Administratoren verwalten

Unter **Administrator** im Menü legst du weitere Benutzer für den Adminbereich an. Der Reiter **Userverwaltung** enthält:

- **Neuen Benutzer anlegen:** Benutzername, **Passwort (mindestens 8 Zeichen)** und E-Mail-Adresse.
- **Vorhandene Benutzer:** Liste mit dem Zeitpunkt des **letzten Logins**. Dein eigener Eintrag ist mit **Ich** markiert.
- **Bearbeiten:** Benutzername und E-Mail ändern. Ein **neues Passwort** trägst du zweimal ein. Bleibt das Feld leer, bleibt das Passwort unverändert.
- **Löschen:** nach einer Rückfrage.

Die E-Mail-Adresse wird für das Zurücksetzen des Passworts gebraucht. Trage sie deshalb für jeden Benutzer ein.

---

## 2. Anmeldung und Passwort

Die Anmeldung erfolgt über `admin.php` mit Benutzername und Passwort.

**Passwort vergessen?** Auf der Anmeldeseite fordert **Passwort vergessen?** einen Link an. Du gibst die hinterlegte E-Mail-Adresse ein und bekommst einen Link zum Zurücksetzen, der **4 Stunden** gültig ist. Dafür muss der Server E-Mails versenden können.

**Passwort ändern:** Unter **Einstellungen** gibt es den Bereich **Passwort ändern** mit dem aktuellen Passwort und zweimal dem neuen.

**Anmeldesperre:** Nach zu vielen fehlgeschlagenen Anmeldeversuchen sperrt LMOnext die Anmeldung für einige Minuten. Die Meldung nennt die Wartezeit.

---

## 3. Aktivitätsprotokoll und Fehlerliste

Der Reiter **Log** zeigt das **Aktivitätsprotokoll** mit Zeitpunkt, Benutzer, Aktion, Details und IP-Adresse. Protokolliert werden unter anderem:

- Login und Logout
- Liga gelöscht
- Backup erstellt, wiederhergestellt oder gelöscht
- Benutzer angelegt, bearbeitet oder gelöscht
- Einstellungen geändert
- `.l98`-Import

Darunter steht die Liste **Fehler/Warnungen** mit den letzten PHP-Meldungen, neueste zuerst. Sie stammt aus der Datei `store/php_issues.log`. Bei Problemen lohnt sich ein Blick hierhin, bevor du Hilfe suchst.

---

## 4. Sicherheitshinweise

- **SSL/HTTPS:** Unter **Einstellungen → Info** zeigt LMOnext, ob die Seite verschlüsselt läuft. Ohne SSL werden Passwörter und Sitzungs-Cookies unverschlüsselt übertragen. Aktiviere bei deinem Hoster so bald wie möglich ein Zertifikat.
- **`install.php`** muss nach der Installation vom Server verschwinden (siehe [Erste Schritte](#getting-started)).
- **Ordner `store`:** Dort liegen Backups und Protokolle. Er sollte nicht öffentlich abrufbar sein.
- Verwende für jeden Administrator ein eigenes, langes Passwort und lege nur Konten für Personen an, die sie wirklich brauchen.

---

## 5. Datenschutz und externe Verbindungen

Diese Übersicht hilft dir, die Datenschutzerklärung deiner Seite zu schreiben. Sie ersetzt keine Rechtsberatung. Wer die Seite betreibt, ist für die Erklärung verantwortlich.

### Gespeicherte Daten

| Was | Wo | Inhalt |
|---|---|---|
| **Administrator-Konten** | Datenbank | Benutzername, E-Mail-Adresse, Passwort (nur als Hash gespeichert, nicht lesbar), Zeitpunkt des letzten Logins |
| **Aktivitätsprotokoll** | Datenbank | Zeitpunkt, Benutzer, Aktion, Details und **IP-Adresse** (siehe [Abschnitt 3](#3-aktivitaetsprotokoll-und-fehlerliste)) |
| **Anmeldesperre** | Datenbank (Tabelle `login_attempts`) | Zählt fehlgeschlagene Anmeldeversuche anhand der IP-Adresse |
| **Fehlerliste** | `store/php_issues.log` | letzte PHP-Meldungen |
| **Backups** | `store/` | vollständige Kopien der Datenbank, also auch aller oben genannten Daten |

Besucher ohne Konto müssen sich nicht anmelden. Ligen, Teams und Ergebnisse sind Sportdaten. Prüfe selbst, ob bei Namen von Spielern oder Mannschaften (zum Beispiel in Spielerstatistiken oder Notizen) personenbezogene Daten vorkommen. Das Addon **Tippspiel** legt zusätzlich Konten für Tippspieler an, je nach Einstellung mit Realname und Adresse. Die **Spielerstatistik** speichert Namen und Fotos von Spielern.

### Cookies

LMOnext setzt **Sitzungs-Cookies**. Der Adminbereich verwendet das Cookie `lmonext_admin`, der Besucherbereich das Cookie `lmonext_frontend`. Sie sind **HttpOnly** und **SameSite=Lax**, bei HTTPS-Betrieb zusätzlich **Secure**. Im Cookie steht nur die Sitzungskennung. Dort merkt sich LMOnext auch die gewählte Sprache. Ein Werbe- oder Tracking-Cookie setzt der Core nicht.

### Externe Verbindungen

Der Core lädt Schriften und Skripte aus dem eigenen Installationsordner. Der **Server** (nicht der Besucher) baut in diesen Fällen eine Verbindung nach außen auf:

| Wann | Ziel | Zweck |
|---|---|---|
| Aufruf des Adminbereichs, höchstens einmal pro Tag | `www.liga-manager-online.org` | Prüft, ob eine neuere LMOnext-Version vorliegt. Gesendet werden die Versionsnummer von LMOnext im Kennzeichen (User-Agent) der Anfrage und, wie bei jeder Anfrage, die IP-Adresse deines Servers. |
| Addon-Manager: Update-Prüfung, Installation aus GitHub | `github.com`, `api.github.com` | Findet und lädt Addons und prüft Updates. Mit einem GitHub-Token wird dieser mitgesendet. |
| Translator: **Automatisch übersetzen** | `api.deepl.com` oder `api-free.deepl.com` | Die zu übersetzenden Texte gehen an DeepL. Das geschieht nur, wenn du es auslöst. |

Weitere Addons rufen die jeweils beschriebenen Webseiten ab, wenn du sie benutzt.

