# Formular-Builder

Der Formular-Editor im WordPress-Backend ist laut `README.md` und
`readme.txt` als moderner Builder mit Tabs, Element-Palette, Canvas,
Drag & Drop und Feld-Inspector aufgebaut.

## Tabs im Editor

Laut Changelog in `mgd-giveaway/readme.txt` (Version 0.0.7) ist der
Formular-Editor in folgende Tabs aufgeteilt:

- Felder
- Formular
- Download
- E-Mail
- Vorschau

## Feldtypen

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Verfügbare Feldtypen laut
> `mgd-giveaway/includes/class-mgd-giveaway-plugin.php`:
>
> | Feldtyp | Bezeichnung im Backend | Beschreibung |
> | --- | --- | --- |
> | `text` | Text | Einzeilige Eingabe |
> | `email` | E-Mail | E-Mail-Adresse |
> | `number` | Zahl | Numerischer Wert |
> | `date` | Datum | Datumsauswahl |
> | `checkbox` | Checkbox | Ja/Nein-Auswahl |
> | `textarea` | Mehrzeilig | Langer Text |
> | `privacy` | Datenschutz | DSGVO-Hinweis |

Felder werden laut README per Klick oder Drag & Drop aus der Element-Palette
in die Canvas gezogen und über den Feld-Inspector konfiguriert.

## Datenschutz-Element

Das Datenschutz-Feld zeigt im Frontend einen Link zur Datenschutzerklärung
und öffnet sie in einem Popup. Laut `mgd-giveaway/readme.txt` (Version 0.0.18)
ist dafür im Formular-Editor eine eigene URL zur Datenschutzerklärung
hinterlegbar; das Popup zeigt strikt den Inhalt dieser eingetragenen URL.

## Spam-Schutz

Das Plugin nutzt laut `README.md` einen Honeypot sowie eine Zeitprüfung als
Spam-Schutz beim Absenden.

## Design pro Formular

Formular-Design und E-Mail-Design lassen sich laut `README.md` und
`mgd-giveaway/readme.txt` (Versionen 0.0.9 und 0.0.33) pro Formular getrennt
einstellen. Für das E-Mail-Design steht zusätzlich eine E-Mail-Vorschau im
Formular-Backend zur Verfügung (Version 0.0.34).

## Downloads maskieren

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Laut `README.md` werden Download-Links als
> Plugin-Link ausgegeben, nicht als direkter Mediathek-Pfad. Beim Speichern
> eines Formulars legt das Plugin eine geschützte Kopie im
> Upload-Verzeichnis an und liefert diese Kopie aus.

Details zu den rechtlichen und sicherheitsrelevanten Aspekten stehen auf der
Seite [Datenschutz-und-Sicherheit](Datenschutz-und-Sicherheit).
