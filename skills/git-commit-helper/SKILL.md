---
name: git-commit-helper
description: >
  Erstellt fertige Git-Commit-Befehle und Commit-Messages im einheitlichen Format
  [vX.Y.Z] Modul, Typ: Kurztitel – projektneutral, Versionsquelle und
  Doku-Checkliste kommen aus dem Skill-Profil (CLAUDE.md des Repos). Use when
  users want to commit changes, need a git commit command, ask for a commit
  message, or want the correct version bump for an existing change (including
  PATCH/MINOR/MAJOR decisions or semver questions). Do not trigger for code
  creation, code review, git push, or general Zustimmung wie "ok" oder "passt".
---

# Git Commit Helper

| Fall | Reference |
|------|-----------|
| Ohne Skill-Profil, fehlende Werte (Rückfall, Repo durchsuchen, Doku-Check), Branch und Push ohne Profil | [references/ohne-profil.md](references/ohne-profil.md) |
| Regeln der Prüfläufe, von Hand oder im Cowork-Chat | [references/pruefen.md](references/pruefen.md) |
| Beispielwerte: älteres Commit-Profil, Aufgabennummer, Versionsregel, Doku-Checklisten, Commit ohne Format | [references/beispiele.md](references/beispiele.md) |
| Cowork-Chat: Shell, Sequenz zum Kopieren, Prüfläufe | [references/cowork.md](references/cowork.md) |

## Vorrang / Delegation an andere Skills

Zuständig für Commit-Befehle, Commit-Messages und Version-Bumps. Ist die Hauptabsicht etwas anderes, delegieren:

| Hauptabsicht | Zuständiger Skill |
|--------------|-------------------|
| Code schreiben oder ändern (Services, ViewModels, Dialoge, Logik) | **code-erstellen** |
| UI-Entwurf als HTML-Mockup | **mockup-erstellen** |
| ClickUp-Task anlegen, updaten, schließen | **tracker** |
| Doku schreiben (ADR, Konzept, Frontmatter, Quickload) | **doc-pflege** |
| Konsistenzprüfung Code ↔ Docs | **audit** |

Nach Code-Änderungen liefert code-erstellen den Commit-Vorschlag selbst (`skills/code-erstellen/SKILL.md`, Abschnitt
„Commit und Doku-Hinweise“); das ist kein Auslöser. Dieser Skill springt erst an, wenn der Nutzer ausdrücklich
„commit“, „commit-message“, „welche Version“ o.ä. fragt oder code-erstellen an ihn delegiert hat.

## Grundsätze

- **Fragen nur bei offener Entscheidung**, dann als Auswahlfrage mit dem Frage-Werkzeug der Umgebung: Typ unklar
  (Feature, Fix, Change, Refactor, Perf, Docs), Version-Bump unklar (MAJOR Breaking, MINOR Feature, PATCH Fix), ein
  benötigter Wert fehlt im Skill-Profil. Prosa nur bei einer offenen Frage ohne feste Optionen (z.B. Kurztitel) oder
  wenn der Nutzer eine Präferenz signalisiert hat.
- **Branch** nach der Branch-Policy des Skill-Profils: `current` → der aktuelle Branch aus der Shell
  (`git branch --show-current`); `fixed:<branch>` → der aktuelle muss dieser sein, sonst Auswahlfrage (wechseln /
  abbrechen). Ohne Shell gilt bei `fixed:<branch>` dieser Branch, bei `current` eine Auswahlfrage. Ohne Profil:
  [references/ohne-profil.md](references/ohne-profil.md#branch-push-und-prüfläufe-ohne-profil). Nie automatisch einen Branch
  annehmen.
- **Push** nach der Push-Policy des Skill-Profils:
  - `user-only`: kein `git push` in der Sequenz; der Nutzer pusht selbst
  - `allowed`: `git push` nur, wenn der Nutzer es ausdrücklich will
  - `required-after-commit`: `git push origin <branch>` als Glied der Sequenz
  - `required-at-session-end`: kein Push in der Sequenz; gepusht wird am Ende der Sitzung
  - ohne Push-Policy: erst committen, dann Auswahlfrage (pushen / nicht pushen)

## Voraussetzung: Skill-Profil

Alles Projektspezifische steht im Skill-Profil der `CLAUDE.md` (`docs/skill-profile-v1.md` im Skill-Repo). Claude liest
es, bevor Version, Doku oder Commit-Sequenz angefasst werden, nie aus dem Gedächtnis; einmal gelesen, gilt es für die
Sitzung. Eine andere `Profil-Version` als 1: nicht weiterarbeiten. Kein Profil oder ein fehlender Wert:
[references/ohne-profil.md](references/ohne-profil.md).

| Feld | Wofür | bei `none` |
|------|-------|------------|
| `Commit.Format` | Format der ersten Zeile | ohne Versions- und Modulteil |
| `Commit.Module` | Modul-Namen | kein Modul in der ersten Zeile |
| `Commit.Versionsquelle` | aktuelle Version und die Datei, die hochgezählt wird | kein Versionsteil, keine Versionsdatei |
| `Commit.Versionsregel` | wann und wie die Nummer steigt; überschreibt die Zuordnung unter „Typen“ | Standard-Zuordnung unter „Typen“ |
| `Commit.Push-Policy`, `Branch-Policy` | Push und Branch (Grundsätze) | |
| `Commit.Pre-Commit-Checks`, `### Checks` | Prüfläufe vor dem Commit | keine Prüfläufe |
| `Commit.Doku-Check` | Doku-Check vor dem Commit | kein Doku-Check |

`none` ist gültig: der Teil entfällt ohne Rückfrage. Steht in `Commit.Versionsregel` oder `Commit.Doku-Check` ein
`ref:<pfad>#<überschrift>`, gilt der Abschnitt, auf den es zeigt; Claude liest ihn vor dem Commit.

## Commit-Format (Standard)

```
[vX.Y.Z] Modul, Typ: Kurztitel
```

Standard für alle Projekte; `Commit.Format` gleich dem Standard → dieses Format, ein anderes → jenes, `none` →
`Typ: Kurztitel`.

- **Aufgaben- oder Ticket-Nummer** (z. B. Aufgaben-ID aus dem Tracker;
  [references/beispiele.md](references/beispiele.md#aufgabennummer-im-kurztitel)): an den Anfang des Kurztitels oder in
  die zweite Zeile – nie vor das `[vX.Y.Z]`.
- **Modul:** ein Name aus `Commit.Module`. Berührt eine Änderung mehrere Module, gilt das Hauptmodul (wo die Absicht
  liegt); die übrigen werden im Kurztitel genannt. Sind die Teile unabhängig, werden es zwei Commits.
- **Zweite Zeile (optional):** nach einer Leerzeile ein bis drei Sätze mit Begründung, Befund oder Verweis (Ticket,
  Doku-Abschnitt). Nie Prosa in die erste Zeile.

### Typen

Feature → MINOR · Fix → PATCH · Change → PATCH/MINOR · Refactor → PATCH · Perf → PATCH · Docs → PATCH · Test → PATCH ·
Chore (Werkzeuge, Konfiguration, Abhängigkeiten) → PATCH. Das ist der Standard; `Commit.Versionsregel` darf ihn
überschreiben ([references/beispiele.md](references/beispiele.md#versionsregel)).

Die Version kommt aus der Versionsquelle des Profils (z.B. Directory.Build.props bei WPF, package.json bei
Node/TypeScript, pom.xml bei Java, INDEX.md, wo das Projekt sie dort führt; bei `changelog:<Datei>` die Nummer des
obersten Eintrags).

## Ablauf

Die Schritte laufen in dieser Reihenfolge.

### Arbeitsverzeichnis (PFLICHT)

Repo-Wurzel, ermittelt mit `git rev-parse --show-toplevel` in der Shell der Umgebung (im Cowork-Chat:
[references/cowork.md](references/cowork.md#shell-im-cowork-chat)); bei Worktrees die Wurzel des Worktrees. Claude
ermittelt es immer selbst, ohne zu fragen.

### Git-Status

`git status --short` in der Shell der Umgebung ausführen. Kein Commit ohne vorherigen Status.

### Versionsdatei hochzählen (PFLICHT bei Version-Bump)

Die Versionsquelle des Profils (z.B. Directory.Build.props, package.json samt package-lock.json, pom.xml; bei
`changelog:<Datei>` ein neuer oberster Eintrag) wird auf die neue Nummer gesetzt und gehört in denselben Commit. Ohne
Änderung der Versionsdatei kein `[vX.Y.Z]` mit neuer Nummer. Die Nummer folgt aus Typ und `Commit.Versionsregel`; bei
`Commit.Versionsquelle: none` entfällt der Schritt.

### Doku-Check vor dem Commit (PFLICHT)

Die Punkte aus `Commit.Doku-Check` werden vor der Commit-Sequenz abgearbeitet, damit Code, Version und Doku in einem
Commit landen: jede betroffene Datei wird genannt, geändert und im selben Commit mitgenommen. Fehlt der Wert im Profil:
[references/ohne-profil.md](references/ohne-profil.md#fehlende-werte).

### Prüfläufe vor dem Commit

Die Pre-Commit-Checks des Skill-Profils, deren Pfad-Muster eine geänderte Datei trifft, laufen vor dem Commit; bei
rotem Ergebnis kein Commit.

- **Claude Code:** `python3 <Skill-Ordner>/scripts/checks.py --vor-commit` (unter Windows je nach Installation
  `python`). Es liest das Profil, wählt die passenden Checks, lässt sie gleichzeitig laufen (`(allein)` im Profil für
  sich), merkt sich grüne Läufe und gibt die Tabelle aus. Exit 0 grün; 1 rot; 2 ein Befehl fehlt auf diesem Rechner
  (dann sagen, wo der Check läuft, z. B. per CI); 3 Profil oder git nicht lesbar. Die Tabelle wird unverändert gemeldet,
  übersprungene Checks eingeschlossen; bei Rot die Ausgabe aus der Log-Datei lesen. Die Sequenz folgt erst, wenn alle
  gelaufenen Checks grün sind. Lange Checks (über etwa eine Minute) im Hintergrund starten, Ausgabe in eine Datei, das
  Ergebnis danach vollständig lesen. Einen Nachweis für einen Stand ohne offene Änderung erzeugt
  `--checks <name> --immer`.
- Die Regeln, die das Skript umsetzt (passende Checks, Eingaben und Nachweis für audit, gleichzeitig oder nacheinander,
  Meldung): [references/pruefen.md](references/pruefen.md); von Hand gelten sie, wenn das Skript nicht läuft (kein
  Python), und im Cowork-Chat, dort zusammen mit
  [references/cowork.md](references/cowork.md#prüfläufe-im-cowork-chat). Ohne Skill-Profil läuft der Testbefehl des
  Projekts: [references/ohne-profil.md](references/ohne-profil.md#branch-push-und-prüfläufe-ohne-profil).

### Commit-Befehle (One-Block-Regel)

**Kernregel:** Eine komplette Commit-Sequenz steht immer in **einem** Code-Block, nie aufgeteilt in Blöcke für `cd` /
`add` / `commit` / `push` – der Nutzer kopiert sie mit einem Klick. Führt Claude die Befehle selbst aus (Claude Code),
gilt dieselbe Sequenz als ein Aufruf. Das Glied `git push origin <branch>` steht nur darin, wenn die Push-Policy es
verlangt oder erlaubt (ohne Push-Policy nach der Auswahlfrage). Die Vorlage richtet sich nach der Shell.

#### PowerShell (Windows)

Trenner: `;` (Semikolon)

```powershell
cd "[Arbeitsverzeichnis]" ; git add <spezifische-dateien> ; git commit -m "[vX.Y.Z] Modul, Typ: Kurztitel" ; git push origin <branch> ; git log -1 --format="%h %s"
```

#### Bash (Linux/macOS, WSL, Git Bash)

Trenner: `&&` (nur weitermachen, wenn der vorherige Befehl OK war)

```bash
cd "[Arbeitsverzeichnis]" && git add <spezifische-dateien> && git commit -m "[vX.Y.Z] Modul, Typ: Kurztitel" && git push origin <branch> && git log -1 --format="%h %s"
```

#### Regeln für die Sequenz

- spezifische Pfade nach `git add`, nicht `git add .`; ein Commit pro logische Änderung
- `"` für Commit-Messages (Windows-kompatibel); Pfade in der Schreibweise der Shell (PowerShell: Backslash; Bash: Slash)
- `git log -1 --format="%h %s"` am Ende, damit der Nutzer den Commit-Hash sofort sieht
- bei Renames `git mv` als zusätzliches Glied vor `git add`
- Branch-Name nach den Grundsätzen einsetzen, nie hartkodiert „main“
- keine Erklärungen; was nötig ist, steht vor oder nach dem Block, nie darin; bei mehreren Commits in einer Antwort je
  Commit ein eigener Block
- mehrzeilig nur, wenn der Nutzer es ausdrücklich will – dann in **einem** Block mit Backtick-Continuation
  (PowerShell) oder Backslash (Bash)

#### Wenn ein Glied der Sequenz fehlschlägt

Rotes Testergebnis, abgelehnter Push, Hook-Fehler oder Konflikt: Die Sequenz bricht am fehlerhaften Glied ab (dafür
`&&` bzw. Prüfung des Exit-Codes). Ursache in einem Satz nennen, nichts überspringen, keinen Teil-Commit „trotzdem“
pushen. Erst wenn die Ursache behoben ist, die ganze Sequenz erneut liefern.

## VERBOTEN

- Branch automatisch annehmen – ohne Branch-Policy, Shell oder Auswahlfrage
- pushen gegen die Push-Policy des Skill-Profils
- Prosa-Fragen bei festen Entscheidungsoptionen (Typ, Version-Bump, fehlender Profilwert)
- **mehrere Code-Blöcke für eine Commit-Sequenz** – alles in einem Block, `;`- oder `&&`-getrennt
- **Erklärungen zwischen den Befehlen**, die das Kopieren stören – Erklärungen kommen vor oder nach dem Block, nie
  hinein
- **Versionsquelle oder Doku-Dateien raten** – beides kommt aus dem Skill-Profil oder aus der Suche im Repo
- **Werkzeugnamen fest verdrahten** (Frage- oder Shell-Werkzeug einer bestimmten Umgebung) – der Skill beschreibt die
  Handlung, Claude wählt das Werkzeug der Umgebung
- **Checks ohne passende Datei ausführen oder übersprungene Checks verschweigen**
