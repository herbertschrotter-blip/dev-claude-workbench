# Seiten- und Datenliste im Code-Ablauf

Gehört zu `../SKILL.md#Ablauf`. Gilt, wenn das Skill-Profil die Felder führt (Seitenliste: `Mockup.Ablage` und
`Mockup.Seitenliste` nicht `none`; Datenliste: `Mockup.Datenliste` nicht `none`) oder wenn sie fehlen (Abschnitt „Vor
dem Bau“, „Felder fehlen“); `none` heißt ausgenommen. Format und Pflege der Listen:
`skills/mockup-erstellen/references/seitenliste.md`.

## Vor dem Bau

- **Seitenliste:** Bei UI-Änderungen zuerst die Quelldatei lesen: Seite, Versionen, Mockup, Verbindungen, Bausteine. Das
  sind Prüfliste und Impact Check. Weicht das Mockup vom Auftrag ab oder ist es älter als der Code und greift
  `Code.Mockup-Policy`, an **mockup-erstellen** geben (Mockup-Hook). Gebaut werden nur abgenommene Stände.
- **Felder fehlen:** Fehlen die Felder `Mockup.Seitenliste`, `Mockup.Theme`, `Mockup.Beziehungen`, `Mockup.Pruefung`,
  `Mockup.Datenliste` oder ihre Dateien, sagen, was fehlt, und per Auswahlfrage „Jetzt anlegen (Empfehlung)“ / „Nach
  dieser Aufgabe anlegen“ / „Dieses Projekt ausnehmen“ (Felder werden `none`). Eine laufende kleine Aufgabe wird nicht
  blockiert. Ablauf und Format: `skills/mockup-erstellen/references/seitenliste.md#Prüfen und nachträglich anlegen`.
- **Datenliste:** Bei Änderungen an Daten zuerst die Datenliste lesen und die betroffenen Seiten nennen.

## Beim Bau

- Eine neue Seite im Code bekommt im selben Commit eine Zeile in der Quelldatei der Seitenliste.
- Bei einer Stiländerung den Befehl aus `Mockup.Theme` ausführen; die erzeugten Dateien kommen in denselben Commit.
- Ändert sich das Schema, den Befehl aus `Mockup.Datenliste` ausführen; die Doku kommt in denselben Commit. Eine neue
  Tabelle bekommt dabei ihren Eintrag; ohne ihn ist der Abgleich rot.

## Nach der Auslieferung

Läuft auch ohne `Code.Auslieferung`, dann direkt nach dem Commit. Die Seitenliste aktualisieren
(`skills/mockup-erstellen/references/seitenliste.md#Aktualisieren`):

- Jede Änderung an einer Seite ist eine neue Version.
- Setzt der Code einen abgenommenen Stand um, zieht `version_code` auf `version_abgenommen` nach, nie niedriger als
  bisher.
- Ein Fix ohne Änderung des Aussehens bekommt einen Verlaufseintrag und `version_code` +0.1, kein Mockup nötig.
- Am Ende steht das Ergebnis im Commit und die Seitenliste ist neu veröffentlicht.
