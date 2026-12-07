# Regel-Inventar: git-commit-helper (07.12.2026)

- **Skill:** git-commit-helper, Stand vor dem Umbau v0.78.4 (SKILL.md 302 Zeilen, Körper 291 Zeilen, 15.260 Zeichen
  ≈ 4.400 Tokens)
- **Anlass:** Herbert, Übergabe vom 07.12.2026 und Auftrag „mach alles“. Ausgangswert und Messgröße wie in
  `2026-12-07-code-erstellen.md`; git-commit-helper: 119 Ladungen × ≈ 4.400 Tokens ≈ 0,5 Mio. Tokens. Description
  unverändert.
- **Ohne DROP:** keine Regel fällt weg; verschoben, zusammengelegt, neu gefasst.
- **Quellen:** `skills/git-commit-helper/SKILL.md`; `references/beispiele.md`, `cowork.md` (unverändert);
  `scripts/checks.py` (unverändert)

## Zielstruktur

- `SKILL.md`: Tabelle Fall → Reference, Vorrang / Delegation, Grundsätze, Voraussetzung: Skill-Profil (Tabelle mit
  Spalte „bei `none`“), Commit-Format (Standard) mit Typen, Ablauf (Arbeitsverzeichnis, Git-Status, Versionsdatei,
  Doku-Check, Prüfläufe vor dem Commit, Commit-Befehle mit PowerShell/Bash und Regeln, Fehlschlag), VERBOTEN.
  Überschriften, auf die andere Dateien zeigen, bleiben („Prüfläufe vor dem Commit“, „Commit-Befehle (One-Block-Regel)“,
  „PowerShell (Windows)“, „Voraussetzung: Skill-Profil“).
- `references/ohne-profil.md` (neu): Rückfall auf das ältere Commit-Profil, fehlende Werte, Branch und Push ohne Profil
- `references/pruefen.md` (neu): die Regeln der Prüfläufe für Hand und Cowork-Chat

## Inventar

| ID | Alt-Ort | Regelkern | Zustand | Neu-Ort | Bezug | Freigabe | Prüfung |
|---|---|---|---|---|---|---|---|
| R001 | SKILL.md#Frontmatter | Description | KEEP | SKILL.md#Frontmatter | | | ✅ |
| R002 | SKILL.md#Vorrang (Z. 19) | bei anderer Hauptabsicht delegieren | KEEP | SKILL.md#Vorrang / Delegation an andere Skills | | | ✅ |
| R003 | SKILL.md#Vorrang (Z. 25–29) | fünf Tabellenzeilen | KEEP | SKILL.md#Vorrang / Delegation an andere Skills | | | ✅ |
| R004 | SKILL.md#Vorrang (Z. 31) | zuständig nur für die Commit-Erstellung selbst | MERGE | SKILL.md#Vorrang / Delegation an andere Skills | R002 | | ✅ sinngemäß |
| R005 | SKILL.md#Vorrang (Z. 35) | Commit-Vorschlag von code-erstellen ist kein Auslöser; erst bei ausdrücklichem Wunsch oder Delegation | KEEP | SKILL.md#Vorrang / Delegation an andere Skills | | | ✅ |
| R006 | SKILL.md#Grundsätze (Z. 45) | Auswahlfrage bei offener Entscheidung; Typ, Bump, fehlender Wert | KEEP | SKILL.md#Grundsätze | | | ✅ |
| R007 | SKILL.md#Grundsätze (Z. 50) | Prosa nur ohne feste Optionen oder bei Präferenz | KEEP | SKILL.md#Grundsätze | | | ✅ |
| R008 | SKILL.md#Grundsätze (Z. 52) | Branch nach Branch-Policy (current/fixed, ohne Shell) | KEEP | SKILL.md#Grundsätze | | | ✅ |
| R009 | SKILL.md#Grundsätze (Z. 54) | Branch ohne Profil: bekannt → Shell → Auswahlfrage | MOVE | references/ohne-profil.md#Branch, Push und Prüfläufe ohne Profil | | | ✅ |
| R010 | SKILL.md#Grundsätze (Z. 55) | nie automatisch einen Branch annehmen | KEEP | SKILL.md#Grundsätze | | | ✅ |
| R011 | SKILL.md#Grundsätze (Z. 56–60) | Push-Policy in vier Ausprägungen | KEEP | SKILL.md#Grundsätze | | | ✅ |
| R012 | SKILL.md#Grundsätze (Z. 62) | ohne Push-Policy: erst committen, dann Auswahlfrage | KEEP | SKILL.md#Grundsätze | Einzelheit auch in ohne-profil.md | | ✅ |
| R013 | SKILL.md#Voraussetzung (Z. 67) | Projektspezifisches aus dem Profil, vor Version/Doku/Sequenz lesen | KEEP | SKILL.md#Voraussetzung: Skill-Profil | | | ✅ |
| R014 | SKILL.md#Voraussetzung (Z. 70–78) | Feldtabelle (7 Zeilen) | KEEP | SKILL.md#Voraussetzung: Skill-Profil | Spalte „bei `none`“ ergänzt aus R018 | | ✅ |
| R015 | SKILL.md#Voraussetzung (Z. 82) | andere Profil-Version → nicht weiter | KEEP | SKILL.md#Voraussetzung: Skill-Profil | | | ✅ |
| R016 | SKILL.md#Voraussetzung (Z. 83) | Rückfall älteres Commit-Profil | MOVE | references/ohne-profil.md#Rückfall auf das ältere Commit-Profil | | | ✅ |
| R017 | SKILL.md#Voraussetzung (Z. 86) | fehlender Wert → Auswahlfrage; Profil fehlt → Repo durchsuchen, Vorschlag, erst nach Zustimmung anlegen | MOVE | references/ohne-profil.md#Fehlende Werte | | | ✅ |
| R018 | SKILL.md#Voraussetzung (Z. 92–98) | `none` gültig; Bedeutung je Feld | REWRITE | SKILL.md#Voraussetzung: Skill-Profil | als Tabellenspalte | | ✅ sinngemäß |
| R019 | SKILL.md#Voraussetzung (Z. 100) | `ref:` in Versionsregel/Doku-Check gilt, vor dem Commit lesen | KEEP | SKILL.md#Voraussetzung: Skill-Profil | | | ✅ |
| R020 | SKILL.md#Voraussetzung (Z. 103) | Profil nie aus dem Gedächtnis; gilt für die Sitzung | KEEP | SKILL.md#Voraussetzung: Skill-Profil | | | ✅ |
| R021 | SKILL.md#Commit-Format (Z. 108–118) | Standardformat; Format gleich/anders/none | REWRITE | SKILL.md#Commit-Format (Standard) | knapper | | ✅ sinngemäß |
| R022 | SKILL.md#Commit-Format (Z. 120) | Aufgabennummer an den Anfang des Kurztitels oder zweite Zeile, nie vor `[vX.Y.Z]` | KEEP | SKILL.md#Commit-Format (Standard) | | | ✅ |
| R023 | SKILL.md#Commit-Format (Z. 124) | Modul; Hauptmodul; unabhängige Teile = zwei Commits | KEEP | SKILL.md#Commit-Format (Standard) | | | ✅ |
| R024 | SKILL.md#Commit-Format (Z. 129) | zweite Zeile optional; nie Prosa in die erste | KEEP | SKILL.md#Commit-Format (Standard) | | | ✅ |
| R025 | SKILL.md#Typen (Z. 134–141) | Typ → Bump | REWRITE | SKILL.md#Typen | als eine Zeile | | ✅ sinngemäß |
| R026 | SKILL.md#Typen (Z. 143) | Versionsregel darf überschreiben | KEEP | SKILL.md#Typen | | | ✅ |
| R027 | SKILL.md#Typen (Z. 146) | Version aus der Versionsquelle | KEEP | SKILL.md#Typen | | | ✅ |
| R028 | SKILL.md#Ablauf (Z. 153) | Reihenfolge der Schritte | KEEP | SKILL.md#Ablauf | | | ✅ |
| R029 | SKILL.md#Arbeitsverzeichnis (Z. 157) | Repo-Wurzel selbst ermitteln, Worktree, ohne zu fragen | KEEP | SKILL.md#Arbeitsverzeichnis (PFLICHT) | | | ✅ |
| R030 | SKILL.md#Git-Status (Z. 165) | `git status --short`; kein Commit ohne Status | KEEP | SKILL.md#Git-Status | | | ✅ |
| R031 | SKILL.md#Versionsdatei (Z. 172) | Versionsquelle auf neue Nummer, im selben Commit; sonst kein neues `[vX.Y.Z]`; none entfällt | KEEP | SKILL.md#Versionsdatei hochzählen (PFLICHT bei Version-Bump) | | | ✅ |
| R032 | SKILL.md#Doku-Check (Z. 181) | Doku-Check vor der Sequenz; jede Datei nennen, ändern, im selben Commit | KEEP | SKILL.md#Doku-Check vor dem Commit (PFLICHT) | | | ✅ |
| R033 | SKILL.md#Doku-Check (Z. 181) | älteres Profil: `Doku-Checkliste:` | MOVE | references/ohne-profil.md#Rückfall auf das ältere Commit-Profil | | | ✅ |
| R034 | SKILL.md#Doku-Check (Z. 185) | Wert fehlt → Docs auflisten, Auswahlfrage, Vorschlag fürs Profil | MOVE | references/ohne-profil.md#Fehlende Werte | | | ✅ |
| R035 | SKILL.md#Doku-Check (Z. 189) | Beispiel-Checklisten | MOVE | references/ohne-profil.md#Fehlende Werte | auch Tabelle Fall → Reference | | ✅ |
| R036 | SKILL.md#One-Block-Regel (Z. 193) | Sequenz immer in einem Block; selbst ausgeführt ein Aufruf | KEEP | SKILL.md#Commit-Befehle (One-Block-Regel) | | | ✅ |
| R037 | SKILL.md#One-Block-Regel (Z. 199) | Push-Glied nur nach Push-Policy; Vorlage nach Shell | KEEP | SKILL.md#Commit-Befehle (One-Block-Regel) | | | ✅ |
| R038 | SKILL.md#PowerShell (Z. 204) | Vorlage PowerShell mit `;` | KEEP | SKILL.md#PowerShell (Windows) | | | ✅ |
| R039 | SKILL.md#Bash (Z. 212) | Vorlage Bash mit `&&` | KEEP | SKILL.md#Bash (Linux/macOS, WSL, Git Bash) | | | ✅ |
| R040 | SKILL.md#Regeln für die Sequenz (Z. 220) | spezifische Pfade | KEEP | SKILL.md#Regeln für die Sequenz | | | ✅ |
| R041 | SKILL.md#Regeln für die Sequenz (Z. 221) | ein Commit pro logische Änderung | KEEP | SKILL.md#Regeln für die Sequenz | | | ✅ |
| R042 | SKILL.md#Regeln für die Sequenz (Z. 222) | `"` für Messages | KEEP | SKILL.md#Regeln für die Sequenz | | | ✅ |
| R043 | SKILL.md#Regeln für die Sequenz (Z. 223) | `git log -1` am Ende | KEEP | SKILL.md#Regeln für die Sequenz | | | ✅ |
| R044 | SKILL.md#Regeln für die Sequenz (Z. 224) | Renames mit `git mv` | KEEP | SKILL.md#Regeln für die Sequenz | | | ✅ |
| R045 | SKILL.md#Regeln für die Sequenz (Z. 225) | Branch nach Grundsätzen, nie „main“ hartkodiert | KEEP | SKILL.md#Regeln für die Sequenz | | | ✅ |
| R046 | SKILL.md#Regeln für die Sequenz (Z. 226) | passende Pre-Commit-Checks vor dem Commit; rot → kein Commit | MOVE | SKILL.md#Prüfläufe vor dem Commit | | | ✅ |
| R047 | SKILL.md#Regeln für die Sequenz (Z. 227) | ohne Profil der Testbefehl des Projekts | MOVE | references/ohne-profil.md#Branch, Push und Prüfläufe ohne Profil | | | ✅ |
| R048 | SKILL.md#Prüfläufe (Z. 232) | Checks laufen auf der Maschine, Laufzeit ist Wartezeit | MOVE | references/pruefen.md | | | ✅ |
| R049 | SKILL.md#Prüfläufe (Z. 234) | checks.py-Befehl, was es tut, Exit-Codes, Tabelle unverändert, Log bei Rot | KEEP | SKILL.md#Prüfläufe vor dem Commit | | | ✅ |
| R050 | SKILL.md#Prüfläufe (Z. 239) | ohne Python die Regeln von Hand | KEEP | SKILL.md#Prüfläufe vor dem Commit | Regeln in pruefen.md | | ✅ |
| R051 | SKILL.md#Prüfläufe (Z. 241) | nur passende Checks; übersprungene melden | MOVE | references/pruefen.md | Kern im VERBOTEN | | ✅ |
| R052 | SKILL.md#Prüfläufe (Z. 245) | Auswahl und Eingaben, Nachweis, Exit 3, `--immer` | MOVE | references/pruefen.md | `--immer` auch in SKILL.md | | ✅ |
| R053 | SKILL.md#Prüfläufe (Z. 251) | gleichzeitig oder nacheinander | MOVE | references/pruefen.md | | | ✅ |
| R054 | SKILL.md#Prüfläufe (Z. 254) | lange Checks im Hintergrund, Ausgabe ganz lesen | KEEP | SKILL.md#Prüfläufe vor dem Commit | auch in pruefen.md | | ✅ |
| R055 | SKILL.md#Prüfläufe (Z. 256) | Meldung als Tabelle mit übersprungenen | MOVE | references/pruefen.md | Kurzform in SKILL.md | | ✅ |
| R056 | SKILL.md#Prüfläufe (Z. 263) | Claude Code: Checks vor der Sequenz, Sequenz erst bei grün | KEEP | SKILL.md#Prüfläufe vor dem Commit | | | ✅ |
| R057 | SKILL.md#Prüfläufe (Z. 264) | Cowork → cowork.md | KEEP | SKILL.md#Prüfläufe vor dem Commit | | | ✅ |
| R058 | SKILL.md#Fehlschlag (Z. 268) | Abbruch am Glied, Ursache nennen, nichts überspringen, kein Teil-Commit pushen, ganze Sequenz neu | KEEP | SKILL.md#Wenn ein Glied der Sequenz fehlschlägt | | | ✅ |
| R059 | SKILL.md#Mehrzeilig (Z. 276) | mehrzeilig nur auf Wunsch, in einem Block | MOVE | SKILL.md#Regeln für die Sequenz | | | ✅ |
| R060 | SKILL.md#Regeln (Z. 282) | Pfade in der Schreibweise der Shell | MOVE | SKILL.md#Regeln für die Sequenz | | | ✅ |
| R061 | SKILL.md#Regeln (Z. 283) | keine Erklärungen | MOVE | SKILL.md#Regeln für die Sequenz | allgemein; was nötig ist, vor oder nach dem Block | | ✅ |
| R062 | SKILL.md#Regeln (Z. 284) | mehrere Commits: je ein Block | MOVE | SKILL.md#Regeln für die Sequenz | | | ✅ |
| R063 | SKILL.md#Fall → Reference (Z. 290) | Tabellenzeilen beispiele, cowork | MOVE | SKILL.md (Tabelle oben) | | | ✅ |
| R064 | SKILL.md#VERBOTEN (Z. 295–297) | Branch, Push-Policy, Prosa-Fragen | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R065 | SKILL.md#VERBOTEN (Z. 298) | mehrere Code-Blöcke | KEEP | SKILL.md#VERBOTEN | mit R066 | | ✅ |
| R066 | SKILL.md#VERBOTEN (Z. 299) | Erklärungen zwischen den Befehlen | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R067 | SKILL.md#VERBOTEN (Z. 300) | Versionsquelle oder Doku-Dateien raten | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R068 | SKILL.md#VERBOTEN (Z. 301) | Werkzeugnamen fest verdrahten | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R069 | SKILL.md#VERBOTEN (Z. 302) | Checks ohne passende Datei, übersprungene verschweigen | KEEP | SKILL.md#VERBOTEN | | | ✅ |

## DROP-Gruppen

keine

## Verweise von außen

| Stelle | Verweis | Was passiert |
|---|---|---|
| skills/code-erstellen/SKILL.md (Tests) | `skills/git-commit-helper/SKILL.md#Prüfläufe vor dem Commit` | bleibt gültig (Überschrift beibehalten; Kern dort, alle Regeln über den Verweis auf `references/pruefen.md`) |
| skills/git-commit-helper/scripts/checks.py (Z. 6, Docstring) | „Regeln: SKILL.md, Abschnitt Prüfläufe vor dem Commit“ | bleibt gültig, gleicher Weg |
| README.md (Z. 645) | references-Liste | mitgeändert |
| skills/git-commit-helper/references/cowork.md | `#Commit-Befehle (One-Block-Regel)`, `#PowerShell (Windows)` | bleibt gültig |
| skills/git-commit-helper/references/beispiele.md | `#Voraussetzung: Skill-Profil` | bleibt gültig |

## Prüfung

- **Größe:** SKILL.md 302 → 201 Zeilen; Körper 15.260 → 11.424 Zeichen (≈ 4.400 → ≈ 3.250 Tokens je Ladung, −25 %).
- **Gutachten (work:gutachter, 07.12.2026):** ein mittlerer Befund (Prüflauf-Regeln mit Skript nicht mehr erreichbar →
  lange Checks und `--immer` zurück in SKILL.md, Verweis auf pruefen.md ohne Bedingung, auch für den Verweis aus
  code-erstellen) und kleinere: „Keine Erklärungen“ wieder allgemein, VERBOTEN-Zusatz „vor oder nach dem Block“ zurück;
  Prüflauf ohne Profil im Schritt verlinkt (Überschrift „Branch, Push und Prüfläufe ohne Profil“); Cowork verweist auf
  pruefen.md und cowork.md; Spalte „bei `none`“ für Versionsregel = Standard-Zuordnung; README-Liste ergänzt. Alle
  nachgeprüft und behoben.
- **Alt→Neu:** 69 IDs mit Zustand; Neu-Orte vom Gutachter nachgelesen. **Neu→Alt:** keine neue Regel.
- **Prüfskript:** `tools/validate-skills.ps1` per GitHub Actions nach dem Push von 1171dd7: grün.
- **Routing-Eval** (`--tag git-commit-helper`, 3 Läufe, 07.12.2026): 7 Fälle, alle 1.00 / 100 %; Report
  `quality/evals/results/2026-12-07T23-28-36-295Z/`.
