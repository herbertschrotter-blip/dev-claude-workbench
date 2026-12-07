# Ohne Skill-Profil oder mit fehlenden Werten

Gehört zu `../SKILL.md#Voraussetzung: Skill-Profil`.

## Rückfall auf das ältere Commit-Profil

Fehlt der Abschnitt `## Skill-Profil`, gilt der ältere Abschnitt `## Commit-Profil` der CLAUDE.md. Modul-Namen
entsprechen `Module`, Bump-Regel `Versionsregel`, Doku-Checkliste `Doku-Check` (dort `Doku-Checkliste:` je Datei eine
Zeile „Datei → wann“); die Versionsquelle heißt gleich. Muster: [beispiele.md](beispiele.md#älteres-commit-profil).

## Fehlende Werte

- **Fehlt ein Wert:** nur dieses Feld melden und per Auswahlfrage klären: *Profil ergänzen* / *Wert einmalig nennen* /
  *Abbrechen* (Regel „Fehlende Werte“ in `docs/skill-profile-v1.md`).
- **Fehlt das Profil ganz:** das Repo selbst durchsuchen – `docs/`-Ordner, `*.md` in der Wurzel und in `docs/`,
  bekannte Versionsdateien (Directory.Build.props, package.json, pom.xml, pyproject.toml, *.csproj) – und das Gefundene
  als Vorschlag für einen Abschnitt `## Skill-Profil` zeigen. Angelegt wird er erst, wenn der Nutzer zustimmt.
- **`Commit.Doku-Check` fehlt** (anders als `none`): `docs/` und `*.md` im Repo auflisten und per Auswahlfrage klären,
  welche Dateien bei dieser Änderung dran sind; das Ergebnis als Vorschlag für `Commit.Doku-Check` ins Profil
  übernehmen (Regel „Fehlende Werte“). Beispiel-Checklisten zweier Projekte: [beispiele.md](beispiele.md#doku-check).

## Branch, Push und Prüfläufe ohne Profil

- **Branch:** ein in der Sitzung schon bekannter Branch, sonst die Shell (`git branch --show-current`); ohne Shell per
  Auswahlfrage fragen.
- **Push:** erst committen, dann Auswahlfrage (pushen / nicht pushen); `git push origin <branch>` nur bei „pushen“.
- **Prüfläufe:** ohne Skill-Profil läuft vor dem Commit der Testbefehl, den das Projekt verlangt (CLAUDE.md); bei rotem
  Ergebnis kein Commit.
