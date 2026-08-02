# Mail-Liste und Log

## Mail-Liste

Neue Anmeldungen werden laut `README.md` und `Dokumentation/Projektueberblick.md`
in einer Mail-Liste im Backend gespeichert und können per Suche gefunden
werden. Zusätzlich wird bei jeder neuen Anmeldung eine E-Mail an die in den
Einstellungen festgelegte Empfängeradresse verschickt.

## CSV-Import

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Laut `README.md` erwartet der Import eine
> CSV-Datei mit Kopfzeile. Mindestens die Spalte `email` muss vorhanden sein;
> weitere Spalten werden als Daten gespeichert.
>
> - maximale Dateigröße: 2 MB
> - maximale Zeilenanzahl: 5000 Zeilen

> [!WARNING]
> **⚠️ FALLSTRICK** — Laut `Dokumentation/Risiken.md` können CSV-Importe
> personenbezogene Daten enthalten. Importlisten müssen aus rechtmäßiger
> Quelle stammen; die Herkunft sollte vor dem Import geprüft werden.

## CSV-Export

Laut `README.md` enthält der Export die Spalten `id`, `form_id`, `email`,
`data` und `created_at`.

> [!WARNING]
> **⚠️ FALLSTRICK** — Werte, die in Tabellenkalkulationen als Formel
> interpretiert werden könnten (laut Sicherheitsbericht z. B. Werte, die mit
> `=`, `+`, `-` oder `@` beginnen), werden beim Export entschärft. Das schützt
> vor sogenannter CSV-Formula-Injection beim Öffnen der Exportdatei in Excel
> oder ähnlichen Programmen.

## Log-Reiter

Laut `README.md` bietet der Log-Reiter im Backend:

- Suche
- Level-Filter
- CSV-Export
- Speicheranzeige
- Leeren-Button

> [!NOTE]
> **👤 FÜR ENTWICKLER** — Laut `Dokumentation/Risiken.md` können Logs
> technische Kontextdaten enthalten und sollten regelmäßig gelöscht werden.
> Der Leeren-Button im Log-Reiter dient genau dazu.

## E-Mail-Versand

E-Mails können laut `README.md` über WordPress/PHP-Mail oder über SMTP
versendet werden. Weitere Sicherheitshinweise zu SMTP-Zugangsdaten stehen auf
der Seite [Datenschutz-und-Sicherheit](Datenschutz-und-Sicherheit).
