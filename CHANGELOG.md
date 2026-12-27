# Änderungsprotokoll

Alle nennenswerten Änderungen an diesem Projekt werden hier festgehalten.

Das Format folgt [Keep a Changelog](https://keepachangelog.com/de/1.1.0/), die Versionsnummern folgen [Semantic Versioning](https://semver.org/lang/de/).

## [Unveröffentlicht]

## [1.1.0] – 2026-12-27

### Hinzugefügt

- Synchronisierung zwischen Geräten über ein privates GitHub Gist (Knopf **☁ Sync**): Abgleich je Aufgabe, Löschungen werden übertragen, automatischer Abgleich bei Änderungen, beim Zurückkehren zur App und jede Minute
- Jede Aufgabe speichert jetzt den Zeitpunkt ihrer letzten Änderung (`updatedAt`)

### Behoben

- Gespeicherte Aufgaben oder Unteraufgaben ohne ID (z. B. aus von Hand bearbeiteten Daten) führten beim Start zu einem leeren Board

## [1.0.0] – 2026-12-11

Erste öffentliche Version.

### Hinzugefügt

- Kanban-Board mit den Spalten Offen, In Bearbeitung und Erledigt
- Verschieben per Drag-and-drop und über Pfeil-Knöpfe auf der Karte, manuelle Reihenfolge
- Automatische Zeitstempel (Erstellt, Bearbeitungsstart, Abgeschlossen) mit Dauerberechnung, im Dialog korrigierbar
- Prioritäten Hoch, Mittel und Niedrig mit Farbcodierung
- Fälligkeitsdatum mit Hinweis auf überfällige Aufgaben
- Schlagwörter und Unteraufgaben mit Fortschrittsanzeige
- Suche, Filter (Priorität, Schlagwort, Fälligkeit, Erstellungszeitraum) und Sortierung
- Spalten ein- und ausblenden, Kartengröße Klein/Groß
- Export als PDF (Druckdialog) und als Markdown
- Import von Markdown-Listen und JSON-Backups, auch per Drag-and-drop von Dateien
- JSON-Backup und -Wiederherstellung
- Speicherung im `localStorage`, Synchronisation zwischen Browser-Tabs
- Tastenkürzel `N`, `Enter`, `Strg+Enter`, `Esc`
- Dokumentation, MIT-Lizenz und Veröffentlichung auf GitHub Pages

[Unveröffentlicht]: https://github.com/Herr-FR/Kanban-ToDo-Anwendung/compare/v1.1.0...HEAD
[1.1.0]: https://github.com/Herr-FR/Kanban-ToDo-Anwendung/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/Herr-FR/Kanban-ToDo-Anwendung/releases/tag/v1.0.0
