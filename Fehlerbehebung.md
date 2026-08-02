# Fehlerbehebung

Diese Seite sammelt Einschränkungen und Prüfpunkte, die im Repository
tatsächlich dokumentiert sind — aus `Dokumentation/Deployment.md`, dem
Changelog in `mgd-giveaway/readme.txt` und dem Sicherheitsbericht.

## Formular sendet auf gecachten Seiten nicht ab

> [!WARNING]
> **⚠️ FALLSTRICK** — Seiten-Caching kann das Absenden des Frontend-Formulars
> beeinflussen. Laut Changelog (`mgd-giveaway/readme.txt`, Version 0.0.23 und
> 0.0.26) wurde das Absenden bereits „cache-toleranter“ und robuster gegen
> Theme-/Builder-Skripte gemacht, inklusive JavaScript-Fallback und
> sichtbarer Fehlermeldung. Trotzdem gehört „Absenden auf gecachten
> Frontend-Seiten“ laut `Dokumentation/Deployment.md` weiterhin zu den
> Punkten, die vor einem produktiven Release manuell geprüft werden sollen.

## Absenden-Button landet im DOM außerhalb des Formulars

> [!WARNING]
> **⚠️ FALLSTRICK** — Laut Changelog (Version 0.0.29) können Seitenbaukästen
> wie Elementor oder der Browser den Absenden-Button im DOM außerhalb des
> `<form>`-Elements einsortieren. Ohne explizite Verknüpfung wird dann beim
> Klick nichts abgesendet. Das Plugin verknüpft den Button seit Version 0.0.29
> fest über die Formular-ID mit dem zugehörigen Formular.

## Direkte Mediathek-URLs bleiben nach Aktivierung der Maskierung erreichbar

Siehe Abschnitt „Maskierte Downloads — Grenze der Maskierung“ auf der Seite
[Datenschutz-und-Sicherheit](Datenschutz-und-Sicherheit): bereits bekannte
direkte Upload-URLs werden durch die geschützte Kopie nicht rückwirkend
ungültig.

## Vor einem produktiven Release prüfen

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Prüfliste laut `Dokumentation/Deployment.md`:
>
> - Plugin-Aktivierung
> - Formular-Erstellung und Shortcode-Ausgabe
> - Download nach Anmeldung und Inline-Erfolgsmeldung
> - Maskierter Download-Link und geschützte Download-Kopie
> - Optionales Double-Opt-In
> - Design-Einstellungen im Frontend
> - Absenden auf gecachten Frontend-Seiten
> - Einzelner Kontakt-Export und Kontakt-Löschung
> - E-Mail-Versand mit PHP-Mail und/oder SMTP
> - Mail-Liste Import/Export
> - Log Suche, Filter, Export und Leeren-Funktion
> - Datenschutz- und Rechtstexte

## Kein vollständiger WordPress-Runtime-Test im Sicherheitsbericht

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Laut
> `Dokumentation/security_best_practices_report.md` konnte der letzte
> dokumentierte Sicherheitsreview keinen vollständigen WordPress-Runtime-Test
> durchführen, da keine WordPress-Testinstallation, kein WP-CLI, kein Docker
> und kein lokaler MySQL-Server verfügbar waren. Ein eigener Test in einer
> echten WordPress-Umgebung vor dem Live-Gang wird empfohlen (siehe auch
> `Dokumentation/Offene_Punkte.md`).
