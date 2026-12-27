# 📋 Kanban To-Do

Eine schlanke Kanban-Aufgabenverwaltung als **einzelne HTML-Datei**. Kein Server, keine Anmeldung, keine Installation: Datei öffnen und loslegen. Alle Daten bleiben lokal im Browser.

**[▶ Direkt im Browser nutzen](https://herr-fr.github.io/Kanban-ToDo-Anwendung/)** · [Anleitung](docs/ANLEITUNG.md) · [Änderungen](CHANGELOG.md) · [Mitmachen](CONTRIBUTING.md)

![Screenshot der Kanban-To-Do-App mit den Spalten Offen, In Bearbeitung und Erledigt](docs/screenshot.png)

## Funktionen

- **Drei Spalten**: Offen, In Bearbeitung, Erledigt. Karten per Ziehen oder mit den Pfeil-Knöpfen ◀ ▶ auf der Karte verschieben.
- **Automatische Zeitstempel**: Erstellt, Bearbeitungsstart und Abschluss werden beim Verschieben gesetzt, die Dauer wird berechnet. Korrekturen sind im Bearbeiten-Dialog möglich.
- **Prioritäten mit Farben**: Hoch (rot), Mittel (gelb), Niedrig (grün).
- **Fälligkeit**: Fälligkeitsdatum mit Warnhinweis bei überfälligen Aufgaben.
- **Schlagwörter** und **Unteraufgaben** mit Fortschrittsbalken.
- **Filter und Sortierung**: Volltextsuche, Priorität, Schlagwort, Fälligkeit, Erstellungszeitraum; Sortierung nach Priorität, Datum, Titel oder manuell.
- **Ansicht anpassen**: Spalten ein- und ausblenden, große oder kleine Karten.
- **Export**: als PDF (über den Druckdialog) und als Markdown, jeweils mit der aktuell gefilterten Ansicht.
- **Import**: Markdown-Listen (auch aus anderen Tools) und JSON-Backups, per Knopf oder Datei aufs Board ziehen.
- **Backup**: vollständige Sicherung und Wiederherstellung als JSON-Datei.
- **Offline-fähig**: Speicherung im `localStorage` des Browsers, mehrere Tabs bleiben synchron.
- **Geräte synchronisieren** (optional): Abgleich über ein privates GitHub Gist auf PC, Tablet und Handy, ohne eigenen Server. Siehe [Anleitung](docs/ANLEITUNG.md#geräte-synchronisieren).

## Schnellstart

**Online:** Die App unter <https://herr-fr.github.io/Kanban-ToDo-Anwendung/> öffnen. Die Aufgaben werden im eigenen Browser gespeichert, nicht auf einem Server.

**Offline:**

1. [`index.html`](index.html) herunterladen (auf der Dateiseite: „Download raw file“).
2. Datei per Doppelklick im Browser öffnen.
3. Optional als Lesezeichen speichern.

Unterstützt werden aktuelle Versionen von Chrome, Edge, Firefox und Safari.

> **Wichtig:** Ohne Synchronisierung liegen die Daten im Browser auf genau diesem Gerät. Wer den Browserverlauf samt Websitedaten löscht, löscht auch die Aufgaben. Regelmäßig über **⋯ Mehr → Backup speichern (JSON)** sichern. Die Online-Version und die heruntergeladene Datei haben getrennte Speicher; ein Umzug geht über Backup speichern und Backup laden oder über die Synchronisierung.

## Tastenkürzel

| Taste | Wirkung |
|---|---|
| `N` | Neue Aufgabe anlegen |
| `Enter` | Im Dialog speichern |
| `Strg`/`Cmd` + `Enter` | Speichern aus dem Beschreibungsfeld |
| `Esc` | Dialog oder Menü schließen |
| Doppelklick auf Karte | Aufgabe bearbeiten |

Ausführlich erklärt ist alles in der **[Anleitung](docs/ANLEITUNG.md)**.

## Datenschutz

Die App lädt keine externen Skripte, Schriften oder Tracker. Ohne Synchronisierung sendet sie keine Daten; auch auf GitHub Pages läuft alles im Browser, GitHub liefert nur die Datei aus. Wer die Synchronisierung einschaltet, speichert die Aufgaben zusätzlich in einem privaten Gist im eigenen GitHub-Konto. Die App spricht dafür direkt mit `api.github.com`, sonst mit niemandem.

## Projektstruktur

```
index.html            Die komplette App (HTML, CSS und JavaScript in einer Datei)
docs/ANLEITUNG.md     Bedienungsanleitung und Importformate
docs/screenshot.png   Screenshot für diese Seite
.github/workflows/    Automatische Veröffentlichung auf GitHub Pages
```

## Mitmachen

Fehler gefunden oder eine Idee? Gern ein [Issue](https://github.com/Herr-FR/Kanban-ToDo-Anwendung/issues) anlegen. Wie Änderungen eingereicht werden, steht in [CONTRIBUTING.md](CONTRIBUTING.md).

## Lizenz

Veröffentlicht unter der [MIT-Lizenz](LICENSE). © 2026 Herr FR.

Die App darf frei genutzt, verändert und weitergegeben werden, auch kommerziell. Bedingung ist, dass der Urheberrechtshinweis und der Lizenztext erhalten bleiben (Namensnennung).
