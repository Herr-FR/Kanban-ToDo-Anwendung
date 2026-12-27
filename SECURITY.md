# Sicherheit

## Unterstützte Versionen

Sicherheitskorrekturen gibt es für die jeweils aktuelle Version auf dem Branch `main` und auf GitHub Pages.

## Sicherheitslücke melden

Bitte Sicherheitslücken **nicht** als öffentliches Issue melden. Nutze stattdessen die private Meldung über den Reiter **Security → Report a vulnerability** in diesem Repository. Beschreibe, wie sich die Lücke nachstellen lässt und welche Auswirkungen sie hat.

Du bekommst in der Regel innerhalb von 14 Tagen eine Rückmeldung.

## Hinweise zum Datenmodell

- Die App speichert alle Daten im `localStorage` des Browsers. Nur bei eingeschalteter Synchronisierung überträgt sie die Aufgaben an `api.github.com` in ein privates Gist des Nutzers.
- Der GitHub-Token für die Synchronisierung liegt im `localStorage` des jeweiligen Browsers. Er sollte nur die Berechtigung „gist“ haben.
- Importierte Markdown- und JSON-Dateien werden nur gelesen und beim Anzeigen maskiert. Importiere trotzdem nur Dateien aus vertrauenswürdigen Quellen.
- Wer ein Gerät mit anderen teilt, sollte bedenken, dass alle Nutzer desselben Browserprofils die Aufgaben sehen können.
