# Doku-Hinweise nach Code-Änderungen – Einzelheiten

Gehört zu `../SKILL.md#Doku-Hinweise nach Code-Änderungen`.

## Quelle der Checkliste

Die Nachlauf-Checkliste ist `Commit.Doku-Check` im Skill-Profil (im älteren `## Commit-Profil` die Doku-Checkliste,
gepflegt vom git-commit-helper). doc-pflege führt keine eigene Liste; es liest dieselbe. Beispiele:
[beispiele.md](beispiele.md#doku-hinweise).

## Typische Fälle (Change-Class-basiert)

Die Checkliste wird nach doc-relevanten Änderungen durchlaufen:
- Neue Tabelle / Schemaänderung / neue Entität
- Neue Architekturentscheidung / gewollte Abweichung von einer Projektregel
- Neuer Code-Entry-Point (neues Interface, neuer Service, neuer Dialog, neue Komponente)
- Neues Modul / neuer Workflow mit Benutzerwirkung
- Neue Abhängigkeit (NuGet, npm, Projektreferenz)
- Neues Doc / Doc-Refactor
- Bauschritt abgeschlossen (Statusliste, Aufgabenquelle)

## Nicht auslösen bei

- Lokale UI-Textfixes, Styling-Änderungen
- Kleine Refactors ohne Verhaltensänderung
- Umbenennungen ohne Strukturwirkung
- Reine Formatierungen
- Explorative Zwischenstände
- Bug-Fixes, die keine Architektur berühren
