# Anleitung

Diese Anleitung erklärt alle Funktionen der Kanban-To-Do-App. Zurück zur [Startseite](../README.md).

**Inhalt:** [Starten](#starten) · [Aufgaben anlegen](#aufgaben-anlegen-und-bearbeiten) · [Verschieben und Zeitstempel](#verschieben-und-zeitstempel) · [Unteraufgaben](#unteraufgaben) · [Filtern und Sortieren](#filtern-und-sortieren) · [Ansicht](#ansicht-anpassen) · [Export](#exportieren) · [Import](#importieren) · [Backup](#backup-und-gerätewechsel) · [Synchronisieren](#geräte-synchronisieren) · [Löschen](#aufräumen-und-löschen) · [Tastenkürzel](#tastenkürzel) · [Häufige Fragen](#häufige-fragen)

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
      "order": 0,
      "updatedAt": "2026-12-11T07:30:00.000Z"
    }
  ]
}
```

`priority` ist `hoch`, `mittel` oder `niedrig`; `status` ist `offen`, `inArbeit` oder `erledigt`. Eine reine Liste von Aufgaben ohne umschließendes Objekt wird ebenfalls akzeptiert.

## Geräte synchronisieren

Mit der Synchronisierung sind die Aufgaben auf allen Geräten gleich, egal ob PC, Laptop, Tablet oder Handy. Die Aufgaben werden dazu in einem **privaten GitHub Gist** im eigenen GitHub-Konto gespeichert. Es gibt keinen weiteren Server.

### Einrichten (einmalig)

1. **Token erstellen:** Bei GitHub anmelden und [diesen Link](https://github.com/settings/tokens/new?scopes=gist&description=Kanban%20To-Do%20Sync) öffnen. Nur das Häkchen bei **gist** setzen, ein Ablaufdatum wählen (z. B. „No expiration“ oder ein Jahr) und **Generate token** klicken. Den angezeigten Token (beginnt mit `ghp_`) kopieren; GitHub zeigt ihn nur einmal an, also an einem sicheren Ort ablegen, etwa im Passwortmanager.
2. **Erstes Gerät:** In der App oben auf **☁ Sync** klicken, den Token einfügen und **Verbinden** klicken. Die App legt das Gist an und lädt die Aufgaben hoch. Der Knopf zeigt danach **Sync ✓**.
3. **Jedes weitere Gerät:** Die App öffnen (am einfachsten die [Online-Version](https://herr-fr.github.io/Kanban-ToDo-Anwendung/)), **☁ Sync** klicken, denselben Token einfügen. Bei „Erster Abgleich auf diesem Gerät“ ist **Aufgaben aus dem Gist übernehmen** voreingestellt; das verwirft die Beispielkarten bzw. alten Aufgaben dieses Geräts. Wer auf dem Gerät eigene Aufgaben hat, die erhalten bleiben sollen, wählt **Zusammenführen**. Dann **Verbinden** klicken.

Die Gist-ID muss nicht eingetragen werden; die App findet ihr Gist („Kanban To-Do Sync“) selbst.

### Wie der Abgleich funktioniert

- Die App gleicht ab, wenn sie geöffnet wird, wenn du zum Fenster oder Tab zurückkehrst, wenige Sekunden nach jeder Änderung und jede Minute, solange sie sichtbar ist. Über **☁ Sync → Jetzt synchronisieren** geht es auch sofort.
- Jede Aufgabe wird einzeln abgeglichen. Wird dieselbe Aufgabe auf zwei Geräten geändert, gewinnt die zuletzt gespeicherte Änderung. Änderungen an verschiedenen Aufgaben gehen nicht verloren.
- Gelöschte Aufgaben werden auch auf den anderen Geräten gelöscht. Die App merkt sich Löschungen 90 Tage lang.
- Offline arbeitet die App normal weiter und gleicht beim nächsten Kontakt ab.
- Der Knopf zeigt den Zustand: **Sync** (aus), **Sync ✓** (abgeglichen), **Sync …** (läuft), **Sync ⚠** (Fehler; Details im Dialog).

### Trennen und Sicherheit

- **☁ Sync → Trennen** beendet die Synchronisierung auf diesem Gerät. Die Aufgaben bleiben lokal erhalten, das Gist bleibt bei GitHub.
- Der Token wird nur im Browser des jeweiligen Geräts gespeichert. Er erlaubt ausschließlich den Zugriff auf deine Gists, nicht auf Repositories. Auf fremden oder gemeinsam genutzten Geräten die Synchronisierung nicht einrichten oder danach trennen.
- Geht ein Token verloren, kann er unter [github.com/settings/tokens](https://github.com/settings/tokens) jederzeit gelöscht und durch einen neuen ersetzt werden.
- Private Gists sind nicht öffentlich auffindbar, aber für jeden lesbar, der den genauen Link kennt. Den Gist-Link also nicht weitergeben.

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
Im `localStorage` des Browsers auf diesem Gerät, unter dem Schlüssel `kanban-todo-v1`. Mit eingeschalteter Synchronisierung zusätzlich in einem privaten Gist in deinem GitHub-Konto. Andere Daten werden nicht verschickt.

**Meine Aufgaben sind weg.**
Wahrscheinlich wurden die Websitedaten gelöscht, es ist ein anderer Browser oder ein privates Fenster, oder die Datei wurde von einem anderen Ort geöffnet (jeder Speicherort hat einen eigenen Speicher). Ein Backup stellt die Daten wieder her.

**Kann ich die App auf dem Handy nutzen?**
Ja, die Online-Version läuft im mobilen Browser. Drag-and-drop ist auf Touch-Geräten eingeschränkt; dort zum Verschieben die Knöpfe ◀ ▶ nutzen.

**Kann ich mehrere Boards haben?**
Nicht direkt. Möglich ist, Boards als Backup zu speichern und bei Bedarf zu laden, oder mehrere Kopien der Datei in verschiedenen Ordnern zu verwenden.

**Synchronisiert die App zwischen Geräten?**
Ja, wenn du die [Synchronisierung](#geräte-synchronisieren) einrichtest. Ohne sie gleichen sich nur Tabs desselben Browsers ab, und zwischen Geräten geht es per Backup-Datei.
