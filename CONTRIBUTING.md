# Mitwirken

Danke, dass du dich für das Projekt interessierst! Beiträge sind willkommen, ob Fehlermeldung, Idee, Korrektur in der Dokumentation oder Code.

## Fehler melden und Ideen vorschlagen

- Schau zuerst in die [vorhandenen Issues](https://github.com/Herr-FR/Kanban-ToDo-Anwendung/issues), ob das Thema schon existiert.
- Nutze die Vorlagen **Fehler melden** oder **Funktion vorschlagen**.
- Bei Fehlern helfen: Browser und Version, Betriebssystem, Schritte zum Nachstellen, erwartetes und tatsächliches Verhalten, gegebenenfalls ein Screenshot oder eine Meldung aus der Browser-Konsole (F12).
- Bitte keine persönlichen Aufgabeninhalte oder Backups mit privaten Daten anhängen.

## Code beitragen

Die gesamte App steckt in [`index.html`](index.html). Es gibt keinen Build-Schritt und keine Abhängigkeiten.

1. Repository forken und einen Branch anlegen, z. B. `feature/wiederkehrende-aufgaben` oder `fix/import-datum`.
2. `index.html` im Browser öffnen, ändern, neu laden, testen.
3. Änderungen in [`CHANGELOG.md`](CHANGELOG.md) unter **Unveröffentlicht** eintragen.
4. Pull Request gegen `main` öffnen und die Vorlage ausfüllen.

### Richtlinien

- **Eine Datei, offline, ohne Abhängigkeiten.** Keine CDNs, Frameworks, externen Schriften oder Tracker. Die App muss per Doppelklick aus dem Dateisystem funktionieren.
- **Daten bleiben kompatibel.** Bestehende Daten im `localStorage` (Schlüssel `kanban-todo-v1`) und vorhandene JSON-Backups müssen weiter geladen werden. Neue Felder bekommen in `normalize()` einen Standardwert.
- **Deutsche Oberfläche.** Texte in der App und Kommentare im Code auf Deutsch.
- **Sicher rendern.** Nutzereingaben vor dem Einfügen ins HTML immer mit `esc()` maskieren.
- **Stil beibehalten.** Vorhandene CSS-Variablen nutzen, Einrückung mit zwei Leerzeichen, kleine und nachvollziehbare Änderungen.

### Vor dem Pull Request testen

Bitte mindestens in einem Chromium-Browser (Chrome/Edge) und in Firefox prüfen:

- Aufgabe anlegen, bearbeiten, verschieben, löschen
- Zeitstempel beim Verschieben
- Filter und Sortierung
- Export als Markdown und PDF, Import des eigenen Markdown-Exports
- Backup speichern und wieder laden
- Seite neu laden: Daten sind noch da

## Verhaltenskodex

Für alle Beiträge gilt der [Verhaltenskodex](CODE_OF_CONDUCT.md).

## Lizenz

Mit deinem Beitrag erklärst du dich einverstanden, dass er unter der [MIT-Lizenz](LICENSE) des Projekts veröffentlicht wird.
