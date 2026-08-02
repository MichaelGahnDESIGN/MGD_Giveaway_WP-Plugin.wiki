# Datenschutz und Sicherheit

## Rechtliche Prüfung vor Live-Nutzung

> [!WARNING]
> **⚠️ FALLSTRICK** — Laut `README.md` speichert das Plugin
> Formularanmeldungen lokal in der WordPress-Datenbank. E-Mail-Adressen und
> Formulardaten können personenbezogene Daten sein. Vor produktiver Nutzung
> müssen Datenschutzerklärung, Einwilligungstexte, Speicherfristen und
> E-Mail-Prozesse für Deutschland/EU rechtlich geprüft werden.

## DSGVO-Werkzeuge im Plugin

Laut `README.md` bringt das Plugin dafür bereits Werkzeuge mit:

- einzelner Kontakt-Export
- einzelne Kontakt-Löschung
- Datenschutz-Element mit Popup zur WordPress-Datenschutzerklärung
- optionales Double-Opt-In vor der Download-Freigabe

## Maskierte Downloads — Grenze der Maskierung

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Download-Links werden als Plugin-Link ausgegeben,
> nicht als direkter Mediathek-Pfad; das Plugin liefert eine geschützte Kopie
> aus dem Upload-Verzeichnis aus.

> [!WARNING]
> **⚠️ FALLSTRICK** — Laut `README.md` und `Dokumentation/Risiken.md` können
> bereits bekannte, direkte Upload-URLs aus der WordPress-Mediathek dadurch
> **nicht rückwirkend ungültig gemacht** werden. Wer eine solche URL schon
> kennt, kann die Datei weiterhin direkt aufrufen. Um das zu verhindern, muss
> die originale Mediathek-Datei zusätzlich entfernt oder serverseitig
> blockiert werden.

## Geprüfte Restrisiken (Sicherheitsbericht)

Laut `Dokumentation/security_best_practices_report.md` (Prüfdatum
2026-04-29, geprüfte Version 0.0.4) wurden folgende Punkte bereits behoben:
CSV-Formula-Injection beim Export, unbegrenzter CSV-Import und unvollständige
E-Mail-Validierung beim Frontend-Submit.

Als bestehende Restrisiken sind im selben Bericht dokumentiert:

- Download-Dateien aus der Mediathek sind, wenn ihre URL bekannt ist, direkt
  erreichbar (siehe Abschnitt oben).
- Das SMTP-Passwort wird in den WordPress-Optionen (Datenbank) gespeichert.
- Rechtliche Einwilligung und Datenschutz sind projektspezifisch zu klären.

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Empfehlung aus dem Sicherheitsbericht: für den
> SMTP-Versand nur dedizierte SMTP-Zugangsdaten mit minimalen Rechten
> verwenden, keine Hauptkonto-Passwörter hinterlegen.

## Lokale, datenschutzkonforme Assets

Laut `README.md` und `Dokumentation/Kosten_und_Lizenzen.md` lädt das Plugin
keine externen Schriften, Icons, Skripte oder Stylesheets. Genutzt werden
lokale Plugin-Dateien, WordPress-Core-APIs (unter anderem Dashicons) und
lokale SVG-Logos im Plugin-Ordner. Schriften werden als System-Fonts des
Endgeräts referenziert.

## Kosten und Lizenzen

| Komponente | Zweck | Lizenz |
| --- | --- | --- |
| WordPress | CMS, Plugin-API, Mediathek, Shortcodes | GPL-2.0-or-later |
| PHP | Server-Laufzeit | PHP License |
| PHPMailer | E-Mail-Versand über WordPress | LGPL-2.1-only |
| Dashicons | Backend-Icons | GPL-2.0-or-later |

Laut `Dokumentation/Kosten_und_Lizenzen.md` führt das Plugin selbst keine
kostenpflichtigen Drittanbieter ein. Hosting, Domain, SMTP-Anbieter oder der
WordPress-Betrieb können separat Kosten verursachen.

## Offene Punkte

Laut `Dokumentation/Offene_Punkte.md` sind vor produktiver Nutzung unter
anderem noch zu klären: die rechtliche Prüfung von Datenschutz,
Einwilligungstexten und E-Mail-Versand, die Speicherfristen für
Anmeldedaten sowie ein Test in einer echten WordPress-Installation mit
aktivem Theme und Mailserver.
