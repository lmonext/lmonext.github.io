# Einstellungen

Das Menü **Einstellungen** hat drei Reiter: **Optionen**, **Anzeigen/Darstellung** und **Info**. Einstellungen einer einzelnen Liga stehen dagegen bei der Liga selbst (siehe [Ligen](#leagues)).

1. [Optionen](#1-optionen)
2. [Anzeigen/Darstellung](#2-anzeigen-darstellung)
3. [Info](#3-info)

---

## 1. Optionen

| Einstellung | Bedeutung |
|---|---|
| **Standardsprache** | Sprache für neue Besucher und Sitzungen dieses Adminbereichs |
| **Zeitzone** | gilt für die ganze Anwendung: Datumsanzeigen sowie `.l98`-Import und -Export. Die aktuelle Zeit in der gewählten Zone wird angezeigt. |
| **Passwort ändern** | aktuelles Passwort und zweimal das neue Passwort |

---

## 2. Anzeigen/Darstellung

Diese Einstellungen gelten für den **Besucherbereich** aller Ligen:

| Einstellung | Wirkung |
|---|---|
| **Aktives Template** | das Design, das Besucher sehen (siehe [Anpassung und Templates](#customization)) |
| **Besuchern erlauben, das Template zu wechseln** | Besucher bekommen ein Dropdown und können ein anderes Design wählen, nur für ihre eigene Sitzung |
| **PDF-Export für Besucher anzeigen** | blendet die PDF-Schaltflächen in Ergebnissen, Tabelle, Spielplänen und Teamvergleich ein oder aus, bei Ligen und KO-Turnieren |
| **Teamvergleich (Direkter Vergleich) für Besucher anzeigen** | blendet das Vergleichs-Symbol bei allen Begegnungen ein oder aus |
| **Sprachauswahl anzeigen** | blendet die Sprachauswahl für Besucher ein oder aus |
| **Liga-Übersicht anzeigen** | bei „nein“ verschwinden der Link „← Zur Übersicht“ und die Liga-Auswahl auf der Startseite (aktive Ligen und Archiv). Ligen sind dann nur noch direkt über `liga.php?id=LIGA_ID` erreichbar. Das ist gedacht für Betreiber, die nur eine einzelne Liga einbinden. |
| **Mannschaftslogos anzeigen** | gilt für alle Ligen und Pokale. Ersetzt die frühere Einstellung „Logo anzeigen“ in den einzelnen Ligen. |
| **Mindesthöhe für Team-Logos (Pixel)** | gilt für Einzel- und Massen-Upload. Kleinere Pixelbilder werden abgelehnt, `0` schaltet die Prüfung ab. |

---

## 3. Info

Der Reiter **Info** zeigt dir den Zustand der Installation:

- **PHP-Version** und die benötigten **PHP-Erweiterungen** mit Status (erforderlich, geladen, nicht geladen)
- die **Datenbankverbindung** mit Serverversion. Die Verbindungsparameter änderst du in der Datei `config.php`.
- die **Verbindungssicherheit (SSL/HTTPS)**. Läuft die Seite nur über `http://`, zeigt LMOnext eine Warnung.

Bei Problemen schaust du hier zuerst nach, ob eine erforderliche Erweiterung fehlt.
