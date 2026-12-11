# Anleitung

Diese Anleitung erklärt alle Funktionen der Kanban-To-Do-App. Zurück zur [Startseite](../README.md).

**Inhalt:** [Starten](#starten) · [Aufgaben anlegen](#aufgaben-anlegen-und-bearbeiten) · [Verschieben und Zeitstempel](#verschieben-und-zeitstempel) · [Unteraufgaben](#unteraufgaben) · [Filtern und Sortieren](#filtern-und-sortieren) · [Ansicht](#ansicht-anpassen) · [Export](#exportieren) · [Import](#importieren) · [Backup](#backup-und-gerätewechsel) · [Löschen](#aufräumen-und-löschen) · [Tastenkürzel](#tastenkürzel) · [Häufige Fragen](#häufige-fragen)

## Starten

- **Online:** <https://herr-fr.github.io/Kanban-ToDo-Anwendung/> aufrufen.
- **Offline:** [`index.html`](../index.html) herunterladen und per Doppelklick im Browser öffnen.

Beim allerersten Start zeigt die App drei Beispielkarten. Sie können gelöscht werden.

Die Aufgaben werden automatisch im Browser gespeichert (`localStorage`). Erscheint oben ein gelber Hinweis, kann der Browser in dieser Umgebung nicht dauerhaft speichern, etwa in einer eingebetteten Vorschau oder im privaten Modus. Dann die Datei herunterladen und lokal öffnen oder vor dem Schließen ein Backup speichern.

## Aufgaben anlegen und bearbeiten

- **＋ Neue Aufgabe** oben links oder die Taste `N` öffnet den Dialog.
- Das **＋** im Kopf einer Spalte legt die Aufgabe direkt in dieser Spalte an.
- **Doppelklick** auf eine Karte oder das ✏️-Symbol öffnet sie zum Bearbeiten.

Felder im Dialog:

| Feld | Bedeutung |
|---|---|
| Titel | Pflichtfeld, bis 200 Zeichen |
| Beschreibung | beliebiger Text, mehrzeilig |
| Priorität | Hoch (rot), Mittel (gelb, Standard), Niedrig (grün) |
| Spalte | Offen, In Bearbeitung, Erledigt |
| Fällig am | optionales Datum; überfällige Aufgaben werden rot markiert |
| Schlagwörter | mit Komma trennen, z. B. `Unterricht, Korrektur` |
| Unteraufgaben | siehe [Unteraufgaben](#unteraufgaben) |
| Zeitstempel | aufklappbar; werden automatisch gesetzt und lassen sich hier korrigieren |

Mit **Speichern** oder `Enter` übernehmen, mit **Abbrechen** oder `Esc` verwerfen. Im Beschreibungsfeld erzeugt `Enter` einen Zeilenumbruch; dort speichert `Strg`/`Cmd` + `Enter`.

## Verschieben und Zeitstempel

Karten lassen sich auf drei Wegen verschieben:

1. mit der Maus in eine andere Spalte **ziehen**,
2. mit den Knöpfen **◀** und **▶** auf der Karte,
3. über das Feld **Spalte** im Bearbeiten-Dialog.

Dabei setzt die App die Zeitstempel automatisch:

| Wechsel nach | Wirkung |
|---|---|
| Offen | Bearbeitungsstart und Abschluss werden entfernt |
| In Bearbeitung | Bearbeitungsstart wird gesetzt (falls noch leer), Abschluss entfernt |
| Erledigt | Abschlussdatum wird gesetzt (falls noch leer) |

Erledigte Karten zeigen zusätzlich die **Dauer** vom Bearbeitungsstart (oder, falls keiner gesetzt ist, vom Erstellen) bis zum Abschluss.

Ist **Sortieren nach: Manuell (Ziehen)** gewählt, bestimmt die Position beim Ablegen die Reihenfolge innerhalb der Spalte.

## Unteraufgaben

- Im Dialog unter **Unteraufgaben** einen Text eingeben und `Enter` drücken oder **＋ Hinzufügen** klicken.
- Mit **▲** nach oben schieben, mit **✕** entfernen.
- Auf der Karte lassen sich Unteraufgaben direkt abhaken. Ein Zähler (z. B. ☑ 1/3) und ein Fortschrittsbalken zeigen den Stand.

## Filtern und Sortieren

Die Leiste unter dem Kopf filtert die Anzeige:

- **Suche** durchsucht Titel, Beschreibung, Schlagwörter und Unteraufgaben.
- **Priorität**: Häkchen bei den Stufen, die angezeigt werden sollen.
- **Schlagwort**: nur Karten mit diesem Schlagwort.
- **Fälligkeit**: Überfällig, Heute fällig, Nächste 7 Tage, Ohne Fälligkeit.
- **Erstellt ab / bis**: Zeitraum des Erstellungsdatums.

**Sortieren nach** Manuell, Priorität, Erstellungsdatum, Bearbeitungsstart, Abschlussdatum, Fälligkeit oder Titel, jeweils auf- oder absteigend. **↺ Zurücksetzen** hebt alle Filter auf.

Rechts steht, wie viele Aufgaben angezeigt werden und wie viel Prozent erledigt sind. Die Spaltenzähler zeigen bei aktivem Filter „Treffer / Gesamt“. Sortierung und Ansicht werden gespeichert, Filter nicht.

## Ansicht anpassen

- **Spalten:** einzelne Spalten aus- und einblenden. Mindestens eine bleibt sichtbar; eine einzelne Spalte wird mittig und breiter angezeigt.
- **Karten:** **Groß** zeigt alle Details, **Klein** nur das Wichtigste, damit mehr auf den Bildschirm passt.

## Exportieren

Beide Exporte enthalten die **aktuell gefilterte** Ansicht. Für einen vollständigen Export vorher die Filter zurücksetzen.

- **📄 PDF** öffnet den Druckdialog mit einer Tabelle je Spalte. Als Drucker „Als PDF speichern“ wählen.
- **⬇ Markdown** lädt eine `.md`-Datei herunter, gegliedert nach Spalten, mit Zeitstempeln, Fälligkeit, Schlagwörtern und Unteraufgaben. Diese Datei lässt sich später wieder importieren.

## Importieren

**⬆ Importieren** (oder **⋯ Mehr → Markdown importieren**) öffnet die Dateiauswahl. Alternativ eine oder mehrere Dateien einfach **auf das Board ziehen**. Erkannt werden `.md`, `.markdown`, `.txt` und `.json`.

### Markdown

Markdown-Importe werden zu den vorhandenen Aufgaben **hinzugefügt**. Aufgaben mit gleichem Titel und gleicher Erstellungszeit werden als Duplikat übersprungen.

Die App versteht ihren eigenen Export und auch einfache Listen aus anderen Programmen:

```markdown
## Offen
- [ ] Elternbrief schreiben [hoch] #Organisation 📅 15.01.2027
  > Termin für den Elternabend ankündigen
  - [ ] Entwurf
  - [ ] Korrekturlesen

## In Bearbeitung
- Klassenarbeit korrigieren — Priorität: Hoch
  - Fällig: 2027-01-10
  - Schlagwörter: Korrektur, 10b

## Erledigt
- [x] Raum buchen
```

Regeln im Überblick:

| Element | Erkannt als |
|---|---|
| Überschrift mit „Offen“, „To-do“, „Backlog“, „Geplant“ … | Spalte Offen |
| Überschrift mit „In Bearbeitung“, „In Arbeit“, „Doing“, „WIP“ … | Spalte In Bearbeitung |
| Überschrift mit „Erledigt“, „Done“, „Fertig“, „Abgeschlossen“ … | Spalte Erledigt |
| Listenpunkt am Zeilenanfang (`-`, `*`, `+`, `1.`) | neue Aufgabe |
| `[x]` ohne passende Überschrift | Erledigt; `[-]`, `[/]` oder `[~]` = In Bearbeitung |
| `Priorität: Hoch`, `[hoch]`, `!hoch`, 🔴 🟡 🟢 | Priorität |
| `#Schlagwort` im Titel | Schlagwort |
| `📅 15.01.2027`, `fällig: 2027-01-15` | Fälligkeit |
| eingerückte Zeile mit `>` | Beschreibung |
| eingerücktes `- [ ]` / `- [x]` | Unteraufgabe |
| eingerücktes `Erstellt:`, `Begonnen:`, `Abgeschlossen:`, `Fällig:`, `Priorität:`, `Schlagwörter:`, `Status:` | entsprechendes Feld |
| andere eingerückte Zeilen | Beschreibung |

Datumsangaben im Format `TT.MM.JJJJ` (optional mit Uhrzeit `HH:MM`) oder `JJJJ-MM-TT` werden erkannt. Fehlende Zeitstempel ergänzt die App so, als wäre die Karte gerade verschoben worden.

### JSON

Eine JSON-Datei wird als Backup behandelt; siehe nächster Abschnitt.

## Backup und Gerätewechsel

- **⋯ Mehr → Backup speichern (JSON)** lädt alle Aufgaben (unabhängig vom Filter) als `Kanban_Backup_JJJJ-MM-TT.json` herunter.
- **⋯ Mehr → Backup laden (JSON)** stellt ein Backup wieder her. Sind bereits Aufgaben vorhanden, fragt die App nach; die vorhandenen Aufgaben werden dabei **ersetzt**.

So zieht man auf ein anderes Gerät oder in einen anderen Browser um: auf dem alten Gerät ein Backup speichern, die Datei übertragen und auf dem neuen Gerät laden. Dasselbe gilt für den Wechsel zwischen Online-Version und heruntergeladener Datei, die getrennte Speicher haben.

Aufbau der Backup-Datei:

```json
{
  "app": "kanban-todo",
  "version": 1,
  "exportedAt": "2026-12-11T10:00:00.000Z",
  "tasks": [
    {
      "id": "lq3x9ab1c2",
      "title": "Klassenarbeit korrigieren",
      "description": "",
      "priority": "hoch",
      "status": "inArbeit",
      "tags": ["Korrektur"],
      "dueDate": "2026-12-12",
      "subtasks": [{ "id": "lq3xa0d4e5", "text": "Gruppe A", "done": true }],
      "createdAt": "2026-12-10T08:00:00.000Z",
      "startedAt": "2026-12-11T07:30:00.000Z",
      "doneAt": null,
      "order": 0
    }
  ]
}
```

`priority` ist `hoch`, `mittel` oder `niedrig`; `status` ist `offen`, `inArbeit` oder `erledigt`. Eine reine Liste von Aufgaben ohne umschließendes Objekt wird ebenfalls akzeptiert.

## Aufräumen und Löschen

- 🗑 auf einer Karte (oder **Löschen** im Dialog) löscht eine Aufgabe nach Rückfrage.
- **⋯ Mehr → Alle erledigten Aufgaben löschen** räumt die Spalte Erledigt auf.
- **⋯ Mehr → Alle Aufgaben löschen** leert das Board.

Gelöschtes lässt sich nicht rückgängig machen, nur über ein vorher gespeichertes Backup wiederherstellen.

## Tastenkürzel

| Taste | Wirkung |
|---|---|
| `N` | Neue Aufgabe (wenn kein Eingabefeld aktiv ist) |
| `Enter` | Dialog speichern; im Unteraufgaben-Feld: Unteraufgabe hinzufügen |
| `Strg`/`Cmd` + `Enter` | Speichern aus dem Beschreibungsfeld |
| `Esc` | Dialog, Rückfrage oder Menü schließen |

## Häufige Fragen

**Wo liegen meine Daten?**
Im `localStorage` des Browsers auf diesem Gerät, unter dem Schlüssel `kanban-todo-v1`. Es werden keine Daten verschickt.

**Meine Aufgaben sind weg.**
Wahrscheinlich wurden die Websitedaten gelöscht, es ist ein anderer Browser oder ein privates Fenster, oder die Datei wurde von einem anderen Ort geöffnet (jeder Speicherort hat einen eigenen Speicher). Ein Backup stellt die Daten wieder her.

**Kann ich die App auf dem Handy nutzen?**
Ja, die Online-Version läuft im mobilen Browser. Drag-and-drop ist auf Touch-Geräten eingeschränkt; dort zum Verschieben die Knöpfe ◀ ▶ nutzen.

**Kann ich mehrere Boards haben?**
Nicht direkt. Möglich ist, Boards als Backup zu speichern und bei Bedarf zu laden, oder mehrere Kopien der Datei in verschiedenen Ordnern zu verwenden.

**Synchronisiert die App zwischen Geräten?**
Nein. Zwischen Tabs desselben Browsers schon, zwischen Geräten nur per Backup-Datei.
