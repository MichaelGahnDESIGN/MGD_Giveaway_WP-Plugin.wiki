# Schnellstart

## Installation

Laut `README.md`, `readme.txt` und `Dokumentation/Setup.md`:

> [!NOTE]
> **👤 FÜR ENTWICKLER**
>
> 1. ZIP-Datei aus `dist/mgd-giveaway-v0.0.34.zip` in WordPress hochladen
>    (oder den Ordner `mgd-giveaway` direkt nach `wp-content/plugins/`
>    kopieren).
> 2. Plugin im WordPress-Backend aktivieren.
> 3. Im Menüpunkt „MGD Giveaway“ ein neues Formular anlegen.
> 4. Eine Datei aus der WordPress-Mediathek als Download hinterlegen.
> 5. Den angezeigten Shortcode in eine Seite oder einen Beitrag einfügen.

## Shortcode

Das Formular wird über einen Shortcode mit der jeweiligen Formular-ID
eingebunden:

```text
[mgd_giveaway id="123"]
```

Nach erfolgreicher Anmeldung zeigt das Plugin den Download-Button direkt
anstelle des Formulars an — es gibt keine separate Erfolgsseite.

> [!WARNING]
> **⚠️ FALLSTRICK** — Laut `Dokumentation/Deployment.md` gehört „Absenden auf
> gecachten Frontend-Seiten“ zu den Punkten, die vor einem produktiven
> Release geprüft werden sollen. Seiten-Caching kann das Absenden des
> Formulars beeinflussen; vor dem Live-Schalten testen, ob das Formular auch
> bei aktivem Seiten-Cache funktioniert.

## Voraussetzungen

Laut Plugin-Header (`mgd-giveaway/mgd-giveaway.php`) und `readme.txt`:

| Anforderung | Wert |
| --- | --- |
| WordPress | ab Version 6.0 (getestet bis 6.5) |
| PHP | ab Version 7.4 |
| Lizenz | GPL-2.0-or-later |

Weiter geht es mit dem [Formular-Builder](Formular-Builder) für die
Formulargestaltung oder direkt mit
[Datenschutz-und-Sicherheit](Datenschutz-und-Sicherheit) für die rechtliche
Prüfung vor dem Live-Gang.
