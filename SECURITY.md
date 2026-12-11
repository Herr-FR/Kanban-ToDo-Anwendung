# Sicherheit

## Unterstützte Versionen

Sicherheitskorrekturen gibt es für die jeweils aktuelle Version auf dem Branch `main` und auf GitHub Pages.

## Sicherheitslücke melden

Bitte Sicherheitslücken **nicht** als öffentliches Issue melden. Nutze stattdessen die private Meldung über den Reiter **Security → Report a vulnerability** in diesem Repository. Beschreibe, wie sich die Lücke nachstellen lässt und welche Auswirkungen sie hat.

Du bekommst in der Regel innerhalb von 14 Tagen eine Rückmeldung.

## Hinweise zum Datenmodell

- Die App speichert alle Daten ausschließlich im `localStorage` des Browsers und sendet nichts an Server.
- Importierte Markdown- und JSON-Dateien werden nur gelesen und beim Anzeigen maskiert. Importiere trotzdem nur Dateien aus vertrauenswürdigen Quellen.
- Wer ein Gerät mit anderen teilt, sollte bedenken, dass alle Nutzer desselben Browserprofils die Aufgaben sehen können.
