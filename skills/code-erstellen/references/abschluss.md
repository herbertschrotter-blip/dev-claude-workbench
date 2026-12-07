# Nach dem Code: Commit-Bericht, Tracker, Aufgaben-Stichwörter

Gehört zu `../SKILL.md#Ablauf`.

## Commit-Bericht

Format, Versionsquelle und Bump-Regel kommen aus dem Skill-Profil (`Commit.Format`, `Commit.Versionsquelle`,
`Commit.Versionsregel`; git-commit-helper). Die Doku-Zeilen (DocMaintenanceHints) sind die Punkte aus
`Commit.Doku-Check`. Beispiele aus zwei Projekten: [beispiele.md](beispiele.md#doku-check-und-commit).

```
[vX.Y.Z] Modul, Typ: Kurztitel

📝 Doc-Pflege nötig:
- <je Punkt aus Commit.Doku-Check>: [Ja/Nein]
- Frontmatter / Kopf: [welche Docs]

🧪 Tests: [Befehl, Ergebnis, Exit-Code]
🔍 Selbst-Review: [Stufe, Befunde, behoben / begründet offen]
📂 Gelesene Dateien: [Liste]
📋 Nur Kopf gelesen: [Liste]
⚠️ Annahmen: [falls vorhanden]
🚫 Nicht geladen: [Begründung]
```

## Tracker-Abgleich

Nur wenn das Projekt einen Tracker führt (`Tracker.Provider`). Nach erfolgreichem Commit:

1. Offene Aufgabe suchen, die zur Änderung passt: über tracker (`tracker suche`) mit Schlüsselwörtern aus dem
   Commit-Titel.
2. Kandidaten gefunden → Auswahlfrage:
   ```
   Frage: "Commit passt zu folgenden Aufgaben. Welche soll auf Done?"
   Optionen:
   - "<PRÄFIX>-NNN | <Titel der Aufgabe>"
   - "<PRÄFIX>-NNN | <andere passende Aufgabe>"
   - "Keine Aufgabe passt"
   - "Neue Aufgabe anlegen"
   ```
3. „Neue Aufgabe anlegen“ → `tracker neu`; Aufgabe gewählt → `tracker done`.
4. Nur vorschlagen, nie automatisch schließen; alle ClickUp-Operationen über den tracker-Skill.

Beispiel aus einem Projekt: [beispiele.md](beispiele.md#tracker-abgleich).

## Aufgaben-Stichwörter

Klingt ein Thema im Gespräch offensichtlich nach einer späteren Aufgabe, für die es noch keine gibt (z.B. „das müssen
wir noch bauen“, „ins backlog“), fragt Claude in Claude Code per Auswahlfrage: „Aufgabe jetzt anlegen (`tracker neu`)“ /
„Am Befund-Ort vermerken“ (`Code.Befund-Ort`) / „Nichts“. Einen Chat-Anker gibt es hier nicht, weil Claude Code weder
Chat-Suche noch `[ANKER-LIVE]`-Memory hat. Im Cowork-Chat setzt Claude stattdessen einen Auto-Anker, mit den Verboten
dort: [cowork.md](cowork.md#auto-anker-bei-aufgaben-stichwörtern).
