# Regel-Inventar: code-erstellen (07.12.2026)

- **Skill:** code-erstellen, Stand vor dem Umbau v0.78.2 (letzte Änderung der SKILL.md: Commit 4c4a040; SKILL.md 460
  Zeilen, Körper 442 Zeilen, 26.236 Zeichen ≈ 7.500 Tokens)
- **Anlass:** Herbert, Übergabe vom 07.12.2026 (Firmenlaptop): Kosten senken, Qualität halten, Regeltreue sichern. Die
  Description bleibt unverändert, damit die Auslösung mit dem Ausgangswert vergleichbar bleibt.
- **Ausgangswert (skill-auswertung 07.12.2026, Standard komplett, seit letzter Auswertung):**
  - Runden: ha-pi 1.102, Firmenlaptop 774, desktop-pc 306, surface7 0; 1.377 Prompts, 43 Sitzungen
  - ohne Skill 73 %, genau ein Skill 16 %, mehrere Skills 11 %, gescheiterte Aufrufe 0
  - Urteile über 1.154 Runden: richtig 93,9 %, unklar 5,7 %, bestätigte Fehler 4 (0,35 %, alle an der Grenze von
    mockup-erstellen)
  - 527 Aufrufe von Workbench-Skills, davon 92 % Neuladungen (Wächter-Grenzen, `docs/skill-guard-v1.md`)
  - code-erstellen: 211 Ladungen × ≈ 7.500 Tokens ≈ 1,6 Mio. Tokens (Schätzung Zeichen/3,5, nur SKILL.md)
- **Messgröße für den Vergleich:** Zeichen der SKILL.md × Ladungen je Zeitraum; Auslösung (Anteil richtig, bestätigte
  Fehler) darf nicht schlechter werden. Wiederholung nach etwa drei Wochen mit `tools/skill-log/skill_log_report.py`.
- **Quellen:** `skills/code-erstellen/SKILL.md`, `references/agenten.md`, `references/beispiele.md`,
  `references/cowork.md`, `references/stacks/*.md` (unverändert)

## Zielstruktur

- `SKILL.md`: Zweck (mit Tabelle Fall → Reference), Vorrang / Delegation, Grundsätze, Skill-Profil, Ablauf (Modus, Aufgabe und
  Kontext, Impact Check, Code, Tests, Selbst-Review, Commit, Auslieferung, Tracker-Abgleich), Aufgaben-Stichwörter,
  Agenten, VERBOTEN
- `references/planung.md` (neu): Ohne Skill-Profil, Auswahlfragen, Modus, Kopf zuerst lesen, Impact Check, Blocking
  Conditions
- `references/seitenliste.md` (neu): Seiten- und Datenliste vor dem Bau, beim Bau, nach der Auslieferung
- `references/abschluss.md` (neu): Commit-Bericht, Tracker-Abgleich, Aufgaben-Stichwörter
- `references/agenten.md`, `beispiele.md`, `cowork.md`, `stacks/*.md`: unverändert bis auf Verweise auf Abschnitte, die
  umziehen

Gespart wird, weil der Skill-Wächter nur die SKILL.md neu laden lässt; die references liest Claude einmal je Sitzung und
nur, wenn der Schritt dran ist.

## Inventar

| ID | Alt-Ort | Regelkern | Zustand | Neu-Ort | Bezug | Freigabe | Prüfung |
|---|---|---|---|---|---|---|---|
| R001 | SKILL.md#Frontmatter | Description mit Auslösern und „Do not trigger“ | KEEP | SKILL.md#Frontmatter | unverändert (Vorgabe) |  | ✅ |
| R002 | SKILL.md#Zweck (Z. 24) | vor dem Code Docs gelesen, Akzeptanz bekannt, Tests laufen, ausgeliefert; Werte aus dem Skill-Profil | REWRITE | SKILL.md#Zweck | knapper |  | ✅ sinngemäß |
| R003 | SKILL.md#Zweck (Z. 33) | Stack-Tabelle csharp-wpf, home-assistant(-yaml), python, typescript-lit | KEEP | SKILL.md#Zweck |  |  | ✅ |
| R004 | SKILL.md#Zweck (Z. 37) | Beispiele BPM/Heidi → references/beispiele.md | KEEP | SKILL.md#Zweck |  |  | ✅ |
| R005 | SKILL.md#Zweck (Z. 38) | Cowork-Chat → references/cowork.md | KEEP | SKILL.md#Zweck |  |  | ✅ |
| R006 | SKILL.md#Vorrang (Z. 44) | bei Hauptabsicht eines Nachbar-Skills delegieren | REWRITE | SKILL.md#Vorrang / Delegation an andere Skills | knapper |  | ✅ sinngemäß |
| R007 | SKILL.md#Vorrang (Z. 50) | UI-Entwurf, Mockup → mockup-erstellen | KEEP | SKILL.md#Vorrang / Delegation an andere Skills |  |  | ✅ |
| R008 | SKILL.md#Vorrang (Z. 51) | Deep-UI und Mockup-Policy → erst Mockup, Abnahme abwarten | KEEP | SKILL.md#Vorrang / Delegation an andere Skills |  |  | ✅ |
| R009 | SKILL.md#Vorrang (Z. 52) | Commit, Message, Bump → git-commit-helper | KEEP | SKILL.md#Vorrang / Delegation an andere Skills |  |  | ✅ |
| R010 | SKILL.md#Vorrang (Z. 53) | ADR, Konzept, Frontmatter, Quickload → doc-pflege | KEEP | SKILL.md#Vorrang / Delegation an andere Skills |  |  | ✅ |
| R011 | SKILL.md#Vorrang (Z. 54) | Tracker ohne Code → tracker; Aufgabe per ID umsetzen bleibt hier | KEEP | SKILL.md#Vorrang / Delegation an andere Skills |  |  | ✅ |
| R012 | SKILL.md#Vorrang (Z. 55) | read-only Prüfung → audit | KEEP | SKILL.md#Vorrang / Delegation an andere Skills |  |  | ✅ |
| R013 | SKILL.md#Vorrang (Z. 57) | nur echte Implementierung bleibt hier | MERGE | SKILL.md#Vorrang / Delegation an andere Skills | R006 |  | ✅ sinngemäß |
| R014 | SKILL.md#Vorrang (Z. 61) | „kein globales Regelsystem, sondern lokaler Vorrang“ | DROP |  | Erklärung ohne eigene Vorgabe | D1 (Herbert, 07.12.2026) | ✅ entfernt |
| R015 | SKILL.md#Grundsätze (Z. 69) | Fragen nur bei offener Entscheidung, dann Auswahlfrage | KEEP | SKILL.md#Grundsätze |  |  | ✅ |
| R016 | SKILL.md#Grundsätze (Z. 72) | Tabelle typischer Auswahlfragen (11 Situationen mit Optionen) | MOVE | references/planung.md#Auswahlfragen |  |  | ✅ |
| R017 | SKILL.md#Grundsätze (Z. 86) | Prosa-Fragen nur bei Freitext, Präferenz, Erklärung | DROP |  | Wissen, das Claude ohnehin hat; R015 deckt es | D2 (Herbert, 07.12.2026) | ✅ entfernt |
| R018 | SKILL.md#Grundsätze (Z. 91) | Branch vor dem ersten Schreibzugriff nach Branch-Policy (current/fixed, ohne Shell) | REWRITE | SKILL.md#Grundsätze | knapper |  | ✅ sinngemäß |
| R019 | SKILL.md#Grundsätze (Z. 94) | Branch ohne Skill-Profil: bekannt → Shell (älteres Code-Profil, Abweichung → Auswahlfrage) → ohne Shell Auswahlfrage → merken | MOVE | references/planung.md#Ohne Skill-Profil |  |  | ✅ |
| R020 | SKILL.md#Grundsätze (Z. 103) | nie automatisch einen Branch annehmen | KEEP | SKILL.md#Grundsätze |  |  | ✅ |
| R021 | SKILL.md#Arbeitsverzeichnis (Z. 109) | Claude Code: Repo-Wurzel, bei Worktrees der Worktree | REWRITE | SKILL.md#Grundsätze | eine Zeile |  | ✅ sinngemäß |
| R022 | SKILL.md#Arbeitsverzeichnis (Z. 113) | Cowork-Chat → cowork.md | MERGE | SKILL.md#Zweck | R005 |  | ✅ sinngemäß |
| R023 | SKILL.md#Arbeitsverzeichnis (Z. 115) | keine hardcodierten absoluten Pfade | MERGE | SKILL.md#VERBOTEN | R116 |  | ✅ sinngemäß |
| R024 | SKILL.md#Voraussetzung (Z. 123) | Feldtabelle des Skill-Profils (13 Zeilen) | REWRITE | SKILL.md#Skill-Profil | Spalte „Wofür“ knapper |  | ✅ sinngemäß |
| R025 | SKILL.md#Voraussetzung (Z. 139) | Pflichtfelder | KEEP | SKILL.md#Skill-Profil |  |  | ✅ |
| R026 | SKILL.md#Voraussetzung (Z. 142) | v1; none gültig; fehlt → „Fehlende Werte“; andere Version → nicht weiter | KEEP | SKILL.md#Skill-Profil |  |  | ✅ |
| R027 | SKILL.md#Voraussetzung (Z. 145) | Rückfall älteres `## Code-Profil` mit Feldzuordnung | MOVE | references/planung.md#Ohne Skill-Profil |  |  | ✅ |
| R028 | SKILL.md#Voraussetzung (Z. 149) | fehlt beides: Router, Rest per Auswahlfrage | MOVE | references/planung.md#Ohne Skill-Profil |  |  | ✅ |
| R029 | SKILL.md#Voraussetzung (Z. 151) | nie ohne Docs coden | MOVE | references/planung.md#Ohne Skill-Profil | wörtlich; mit Profil deckt R108 |  | ✅ sinngemäß |
| R030 | SKILL.md#Voraussetzung (Z. 153) | Stack-Referenzen lesen, bevor Modus, Impact Check oder Blocking beurteilt werden | KEEP | SKILL.md#Skill-Profil |  |  | ✅ |
| R031 | SKILL.md#Voraussetzung (Z. 155) | Stack-Datei fehlt → Auswahlfrage ableiten / ohne; nie raten | KEEP | SKILL.md#Skill-Profil |  |  | ✅ |
| R032 | SKILL.md#Voraussetzung (Z. 157) | neue Sprache = neue Datei, Skill bleibt | MERGE | SKILL.md#VERBOTEN | R127 |  | ✅ sinngemäß |
| R033 | SKILL.md#Voraussetzung (Z. 160) | Werte BPM/Heidi als Beispiel | MERGE | SKILL.md#Zweck | R004 |  | ✅ sinngemäß |
| R034 | SKILL.md#Anfrage klassifizieren (Z. 171) | Modus-Kriterien Lite / Standard / Deep | MOVE | references/planung.md#Modus | SKILL.md behält eine Kurzform |  | ✅ |
| R035 | SKILL.md#Anfrage klassifizieren (Z. 168) | Beispiele je Sprache in der Stack-Referenz | MOVE | references/planung.md#Modus |  |  | ✅ |
| R036 | SKILL.md#Anfrage klassifizieren (Z. 192) | Modus unsicher → Auswahlfrage | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R037 | SKILL.md#Anfrage klassifizieren (Z. 194) | Mockup-Hook: Deep + UI + Policy → mockup-erstellen, Abnahme abwarten; Ausnahme per Auswahlfrage | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R038 | SKILL.md#Aufgabenquelle (Z. 200) | Aufgabenquelle lesen (Ziel, Akzeptanz, Nicht ändern, Voraussetzungen); Akzeptanz → Testfall und Impact-Zeile | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R039 | SKILL.md#Aufgabenquelle (Z. 203) | Pflichtkontext in der Reihenfolge des Profils | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R040 | SKILL.md#Aufgabenquelle (Z. 205) | Grundentscheidungen am Entscheidungs-Ort lesen; Änderung dort nachtragen | REWRITE | SKILL.md#Ablauf | knapper |  | ✅ sinngemäß |
| R041 | SKILL.md#Aufgabenquelle (Z. 209) | Seitenliste bei UI zuerst lesen; Prüfliste und Impact Check | MOVE | references/seitenliste.md#Vor dem Bau | SKILL.md: Verweis |  | ✅ |
| R042 | SKILL.md#Aufgabenquelle (Z. 210) | Mockup weicht ab oder älter + Policy → mockup-erstellen; nur abgenommene Stände bauen | REWRITE | SKILL.md#Ablauf | beim Mockup-Hook, nur wenn die Policy greift; wörtlich auch in seitenliste.md#Vor dem Bau |  | ✅ sinngemäß |
| R043 | SKILL.md#Aufgabenquelle (Z. 213) | Felder/Dateien der Seitenliste fehlen → Auswahlfrage; kleine Aufgabe nicht blockieren | MOVE | references/seitenliste.md#Vor dem Bau |  |  | ✅ |
| R044 | SKILL.md#Aufgabenquelle (Z. 217) | Datenliste bei Datenänderungen lesen, betroffene Seiten nennen | MOVE | references/seitenliste.md#Vor dem Bau |  |  | ✅ |
| R045 | SKILL.md#Aufgabenquelle (Z. 218) | Schema geändert → Befehl, Doku im selben Commit; neue Tabelle mit Eintrag | MOVE | references/seitenliste.md#Beim Bau |  |  | ✅ |
| R046 | SKILL.md#Kopf zuerst lesen (Z. 223) | Docs mit Kopf: erst den Kopf; ohne Kopf ganz | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R047 | SKILL.md#Kopf zuerst lesen (Z. 225) | sieben Schritte (Router, Kopf ~30 Zeilen, Kapitel nach Bedarf, Fallback) | MOVE | references/planung.md#Kopf zuerst lesen |  |  | ✅ |
| R048 | SKILL.md#Kopf zuerst lesen (Z. 228) | fachliche Invarianten sofort in den Impact Check | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R049 | SKILL.md#Kopf zuerst lesen (Z. 229) | Pflichtlesen-Kapitel immer laden, wenn das Modul betroffen ist | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R050 | SKILL.md#Kopf zuerst lesen (Z. 234) | Höchstzahlen je Modus | MOVE | references/planung.md#Modus |  |  | ✅ |
| R051 | SKILL.md#Code Entry Points (Z. 238) | Kopplungsregeln aus Stack-Referenz und Architekturregeln | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R052 | SKILL.md#Code Entry Points (Z. 239) | mehrere Stacks: Vertrag zuerst laden | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R053 | SKILL.md#Impact Check (Z. 244) | Impact Check vor dem Code; Lesart je Stack in der Stack-Referenz | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R054 | SKILL.md#Impact Check (Z. 247) | Vorlage mit 18 Zeilen | MOVE | references/planung.md#Impact Check |  |  | ✅ |
| R055 | SKILL.md#Blocking (Z. 272) | Zielschicht unklar → Auswahlfrage | MOVE | references/planung.md#Blocking Conditions | SKILL.md nennt die Fälle zusammengefasst |  | ✅ |
| R056 | SKILL.md#Blocking (Z. 273) | Referenzdatei fehlt → Auswahlfrage | MOVE | references/planung.md#Blocking Conditions |  |  | ✅ |
| R057 | SKILL.md#Blocking (Z. 274) | Verdrahtung nicht geladen → laden | MOVE | references/planung.md#Blocking Conditions |  |  | ✅ |
| R058 | SKILL.md#Blocking (Z. 275) | externe Kommunikation ohne Datenschutz-Doc → laden | MOVE | references/planung.md#Blocking Conditions |  |  | ✅ |
| R059 | SKILL.md#Blocking (Z. 276) | UI ohne Design-Doc/Mockup → laden | MOVE | references/planung.md#Blocking Conditions |  |  | ✅ |
| R060 | SKILL.md#Blocking (Z. 277) | Schema/Vertrag ohne Doc → laden | MOVE | references/planung.md#Blocking Conditions |  |  | ✅ |
| R061 | SKILL.md#Blocking (Z. 278) | Stack-Referenz nicht gelesen → lesen | MERGE | SKILL.md#Skill-Profil | R030 |  | ✅ sinngemäß |
| R062 | SKILL.md#Blocking (Z. 279) | Pflichtlesen nicht geladen → laden | MERGE | SKILL.md#Ablauf | R049 |  | ✅ sinngemäß |
| R063 | SKILL.md#Blocking (Z. 280) | Akzeptanz nicht gelesen → lesen | MERGE | SKILL.md#Ablauf | R038 |  | ✅ sinngemäß |
| R064 | SKILL.md#Blocking (Z. 281) | Policy greift ohne abgenommenes Mockup → mockup-erstellen | MERGE | SKILL.md#Ablauf | R037 |  | ✅ sinngemäß |
| R065 | SKILL.md#Blocking (Z. 282) | Invariante würde verletzt → Auswahlfrage | KEEP | SKILL.md#Ablauf | auch in planung.md |  | ✅ |
| R066 | SKILL.md#Blocking (Z. 283) | Migration nötig → Auswahlfrage (Frühphasen-Prinzip) | KEEP | SKILL.md#Ablauf | auch in planung.md |  | ✅ |
| R067 | SKILL.md#Blocking (Z. 285) | nicht blind coden, per Auswahlfrage klären, was zu laden ist | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R068 | SKILL.md#Code erzeugen (Z. 289) | Standards, Referenzimplementierung als Muster, nichts fest verdrahten | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R069 | SKILL.md#Code erzeugen (Z. 292) | neue Seite → Zeile in der Quelldatei; Stiländerung → Theme-Befehl, im selben Commit | MOVE | references/seitenliste.md#Beim Bau |  |  | ✅ |
| R070 | SKILL.md#Tests (Z. 297) | je Akzeptanz-Zeile ein Test; Muster laut Stack-Referenz | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R071 | SKILL.md#Tests (Z. 299) | Checks aus Code.Tests ausführen; Exit 0 ist Bedingung | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R072 | SKILL.md#Tests (Z. 301) | nur passende Checks, übersprungene nennen, parallel, lange im Hintergrund und ganz lesen | REWRITE | SKILL.md#Ablauf | setzt checks.py um; Regeln bleiben in git-commit-helper |  | ✅ sinngemäß |
| R073 | SKILL.md#Tests (Z. 303) | schon grün und unverändert → nicht noch einmal | MERGE | SKILL.md#Ablauf | R072 |  | ✅ sinngemäß |
| R074 | SKILL.md#Tests (Z. 304) | Befehl checks.py --checks | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R075 | SKILL.md#Tests (Z. 307) | Cowork-Chat → cowork.md | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R076 | SKILL.md#Tests (Z. 308) | Tests rot → Auswahlfrage; nie still löschen | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R077 | SKILL.md#Tests (Z. 310) | Ergebnis als Tabelle, Anzahl, was rot und warum | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R078 | SKILL.md#Selbst-Review (Z. 315) | vor dem Commit Diff prüfen (Fehler, Randfälle, Sicherheit, Komplexität) | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R079 | SKILL.md#Selbst-Review (Z. 318) | code-review low, Deep medium; Cowork → cowork.md | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R080 | SKILL.md#Selbst-Review (Z. 320) | Review meldet nur; hat es geändert → sagen, Stand prüfen | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R081 | SKILL.md#Selbst-Review (Z. 323) | Befund beheben oder begründen; Checks erneut | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R082 | SKILL.md#Selbst-Review (Z. 325) | Ergebnis als Zeile im Commit-Bericht | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R083 | SKILL.md#Selbst-Review (Z. 327) | entfällt nur ohne Code | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R084 | SKILL.md#Ausgabe (Z. 331) | Claude Code: Dateien direkt ändern, im Chat Zusammenfassung statt Code | DROP |  | Wissen, das Claude ohnehin hat | D2 (Herbert, 07.12.2026) | ✅ entfernt |
| R085 | SKILL.md#Ausgabe (Z. 334) | Cowork-Ausgabeformat → cowork.md | MERGE | SKILL.md#Zweck | R005 |  | ✅ sinngemäß |
| R086 | SKILL.md#Commit (Z. 339) | Format, Version, Bump aus dem Profil über git-commit-helper | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R087 | SKILL.md#Commit (Z. 340) | Doku-Zeilen (DocMaintenanceHints) aus Commit.Doku-Check | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R088 | SKILL.md#Commit (Z. 343) | Vorlage Commit-Bericht | MOVE | references/abschluss.md#Commit-Bericht |  |  | ✅ |
| R089 | SKILL.md#Commit (Z. 358) | Bump unklar → Auswahlfrage | MERGE | references/planung.md#Auswahlfragen | R016 |  | ✅ sinngemäß |
| R090 | SKILL.md#Auslieferung (Z. 362) | nur mit Code.Auslieferung; Claude Code führt aus und prüft; Cowork → cowork.md | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R091 | SKILL.md#Auslieferung (Z. 365) | Prüfreihenfolge je Stack in der Stack-Referenz | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R092 | SKILL.md#Auslieferung (Z. 366) | dem Nutzer sagen, was er wie sichtprüft | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R093 | SKILL.md#Auslieferung (Z. 367) | Neustart → neustart, Frage vor dem Einspielen | KEEP | SKILL.md#Ablauf |  |  | ✅ |
| R094 | SKILL.md#Auslieferung (Z. 370) | Seitenliste nach Auslieferung bzw. Commit aktualisieren (Versionen, veröffentlichen) | MOVE | references/seitenliste.md#Nach der Auslieferung | SKILL.md#Ablauf: Kurzform, auch ohne Auslieferung |  | ✅ |
| R095 | SKILL.md#Tracker-Abgleich (Z. 378) | nur mit Tracker; nach dem Commit passende Aufgabe suchen | REWRITE | SKILL.md#Ablauf | Kurzform; Ablauf in abschluss.md |  | ✅ sinngemäß |
| R096 | SKILL.md#Tracker-Abgleich (Z. 381) | Kandidaten → Auswahlfrage mit Optionen | MOVE | references/abschluss.md#Tracker-Abgleich |  |  | ✅ |
| R097 | SKILL.md#Tracker-Abgleich (Z. 390) | „Neue Aufgabe“ → tracker neu; Auswahl → tracker done | MOVE | references/abschluss.md#Tracker-Abgleich |  |  | ✅ |
| R098 | SKILL.md#Tracker-Abgleich (Z. 392) | nicht automatisch schließen | MERGE | SKILL.md#VERBOTEN | R118 |  | ✅ sinngemäß |
| R099 | SKILL.md#Tracker-Abgleich (Z. 393) | ClickUp nur über tracker | MERGE | SKILL.md#VERBOTEN | R117 |  | ✅ sinngemäß |
| R100 | SKILL.md#Tracker-Abgleich (Z. 395) | Beispiel → beispiele.md | MOVE | references/abschluss.md#Tracker-Abgleich |  |  | ✅ |
| R101 | SKILL.md#Aufgaben-Stichwörter (Z. 401) | Stichwort für spätere Aufgabe → Auswahlfrage (tracker neu / Befund-Ort / nichts); kein Anker in Claude Code; Cowork Auto-Anker | MOVE | references/abschluss.md#Aufgaben-Stichwörter | SKILL.md#Aufgaben-Stichwörter: Kurzform |  | ✅ |
| R102 | SKILL.md#Arbeit aufteilen (Z. 411) | Agenten erkunder, pruefer, gutachter; Code schreibt die Sitzung | REWRITE | SKILL.md#Agenten | knapper |  | ✅ sinngemäß |
| R103 | SKILL.md#Arbeit aufteilen (Z. 413) | lohnt bei viel Lesen und langen Checks, nicht in Lite | MERGE | references/agenten.md#Wann aufteilen | steht dort schon |  | ✅ sinngemäß |
| R104 | SKILL.md#Arbeit aufteilen (Z. 413) | Fable für die schwersten Aufgaben, Nutzer in einer Zeile informieren | MERGE | references/agenten.md#Modell und Stufe wählen | steht dort schon |  | ✅ sinngemäß |
| R105 | SKILL.md#Arbeit aufteilen (Z. 414) | Agenten-Ergebnisse prüfen; Commit, Push, Auslieferung, Neustart bleiben in der Sitzung | KEEP | SKILL.md#Agenten |  |  | ✅ |
| R106 | SKILL.md#Modus-Übersicht (Z. 422) | Tabelle Kopf/Langform/Code/Impact/Tests je Modus | MOVE | references/planung.md#Modus |  |  | ✅ |
| R107 | SKILL.md#Modus-Übersicht (Z. 428) | Kopf und Langform zählen nur Docs mit Kopf | MOVE | references/planung.md#Modus |  |  | ✅ |
| R108 | SKILL.md#VERBOTEN (Z. 434) | Code ohne Pflichtkontext und Stack-Referenzen | KEEP | SKILL.md#VERBOTEN | mit R112 in einer Zeile |  | ✅ |
| R109 | SKILL.md#VERBOTEN (Z. 435) | Kopf zuerst überspringen | MERGE | SKILL.md#Ablauf | R046 |  | ✅ sinngemäß |
| R110 | SKILL.md#VERBOTEN (Z. 436) | Pflichtlesen-Kapitel ignorieren | MERGE | SKILL.md#Ablauf | R049 |  | ✅ sinngemäß |
| R111 | SKILL.md#VERBOTEN (Z. 437) | fachliche Invarianten ignorieren | KEEP | SKILL.md#VERBOTEN | mit R123 in einer Zeile |  | ✅ |
| R112 | SKILL.md#VERBOTEN (Z. 438) | Annahmen ohne geladene Dateien | KEEP | SKILL.md#VERBOTEN | mit R108 |  | ✅ |
| R113 | SKILL.md#VERBOTEN (Z. 439) | Impact Check weglassen | MERGE | SKILL.md#Ablauf | R053 |  | ✅ sinngemäß |
| R114 | SKILL.md#VERBOTEN (Z. 440) | DocMaintenanceHints weglassen | MERGE | SKILL.md#Ablauf | R087 |  | ✅ sinngemäß |
| R115 | SKILL.md#VERBOTEN (Z. 441) | Branch automatisch annehmen | MERGE | SKILL.md#Grundsätze | R020 |  | ✅ sinngemäß |
| R116 | SKILL.md#VERBOTEN (Z. 442) | hardcodierte absolute Pfade | KEEP | SKILL.md#VERBOTEN |  |  | ✅ |
| R117 | SKILL.md#VERBOTEN (Z. 443) | ClickUp direkt statt über tracker | KEEP | SKILL.md#VERBOTEN | mit R118 |  | ✅ |
| R118 | SKILL.md#VERBOTEN (Z. 444) | Aufgaben ohne Bestätigung auf Done | KEEP | SKILL.md#VERBOTEN |  |  | ✅ |
| R119 | SKILL.md#VERBOTEN (Z. 445) | Prosa-Fragen bei festen Optionen | KEEP | SKILL.md#VERBOTEN | Beispielliste kürzer |  | ✅ |
| R120 | SKILL.md#VERBOTEN (Z. 446) | Commit bei roten Tests oder ohne Checks | KEEP | SKILL.md#VERBOTEN | mit R121, R130 |  | ✅ |
| R121 | SKILL.md#VERBOTEN (Z. 447) | roten Test löschen oder überspringen | KEEP | SKILL.md#VERBOTEN |  |  | ✅ |
| R122 | SKILL.md#VERBOTEN (Z. 448) | unpassende Checks laufen lassen, übersprungene verschweigen | MERGE | SKILL.md#Ablauf | R072 |  | ✅ sinngemäß |
| R123 | SKILL.md#VERBOTEN (Z. 449) | Akzeptanzkriterien ignorieren | KEEP | SKILL.md#VERBOTEN |  |  | ✅ |
| R124 | SKILL.md#VERBOTEN (Z. 450) | Deep-UI ohne Mockup bei Policy | KEEP | SKILL.md#VERBOTEN |  |  | ✅ |
| R125 | SKILL.md#VERBOTEN (Z. 451) | Auslieferung vergessen | KEEP | SKILL.md#VERBOTEN |  |  | ✅ |
| R126 | SKILL.md#VERBOTEN (Z. 452) | Stack-Begriffe eines Projekts für ein anderes annehmen | KEEP | SKILL.md#VERBOTEN |  |  | ✅ |
| R127 | SKILL.md#VERBOTEN (Z. 453) | Sprachspezifisches in die SKILL.md | KEEP | SKILL.md#VERBOTEN |  |  | ✅ |
| R128 | SKILL.md#VERBOTEN (Z. 454) | Optionen im Chat aufzählen und auf getippte Antwort warten | MERGE | SKILL.md#VERBOTEN | R119 |  | ✅ sinngemäß |
| R129 | SKILL.md#VERBOTEN (Z. 455) | Migration ohne Freigabe | KEEP | SKILL.md#VERBOTEN |  |  | ✅ |
| R130 | SKILL.md#VERBOTEN (Z. 456) | Commit ohne Selbst-Review oder mit unbegründetem Befund | KEEP | SKILL.md#VERBOTEN |  |  | ✅ |
| R131 | SKILL.md#VERBOTEN (Z. 457) | Agent pushen, einspielen, neu starten, Tracker ändern lassen; ungeprüft übernehmen | KEEP | SKILL.md#VERBOTEN |  |  | ✅ |
| R132 | SKILL.md#VERBOTEN (Z. 459) | Cowork-Verbote zum Auto-Anker → cowork.md; in Claude Code Auswahlfrage | MERGE | references/abschluss.md#Aufgaben-Stichwörter | R101 |  | ✅ sinngemäß |
| N001 | – | Vorlagen und Listen der references lesen, sobald der Schritt dran ist (einmal je Sitzung reicht) | NEW | SKILL.md#Ablauf | damit die ausgelagerten Teile sicher gelesen werden |  | ✅ |

## DROP-Gruppen

- **D1 – Erklärung ohne eigene Vorgabe:** R014. Freigegeben von Herbert per Auswahlfrage, 07.12.2026.
- **D2 – Wissen, das Claude ohnehin hat:** R017 (wann Prosa-Fragen erlaubt sind; R015 und VERBOTEN decken es), R084
  (in Claude Code Dateien direkt ändern, im Chat zusammenfassen). Freigegeben von Herbert per Auswahlfrage, 07.12.2026.

## Verweise von außen

| Stelle | Verweis | Was passiert |
|---|---|---|
| skills/git-commit-helper/SKILL.md (Z. 36) | `skills/code-erstellen/SKILL.md`, Abschnitt „Commit und Doku-Hinweise“ | bleibt gültig (Überschrift beibehalten) |
| skills/code-erstellen/references/cowork.md (Z. 3, 30) | `../SKILL.md`, Abschnitt „Aufgaben-Stichwörter“ | mitgeändert: `abschluss.md#Aufgaben-Stichwörter` |
| skills/code-erstellen/references/cowork.md (Z. 88, 105) | `../SKILL.md`, Abschnitte „Selbst-Review“, „Auslieferung“ | bleibt gültig |
| skills/code-erstellen/references/beispiele.md (Z. 3) | `../SKILL.md#Voraussetzung: Skill-Profil` | bleibt gültig |
| skills/tracker/references/anker-system.md (Z. 9) | `skills/code-erstellen/references/cowork.md#Auto-Anker bei Aufgaben-Stichwörtern` | bleibt gültig |
| skills/audit/SKILL.md (Z. 128) | `skills/code-erstellen/references/stacks/<key>.md` | bleibt gültig |

## Prüfung

- **Größe:** SKILL.md 460 → 232 Zeilen; Körper 442 → 214 Zeilen, 26.236 → 15.108 Zeichen (≈ 7.500 → ≈ 4.300 Tokens je
  Ladung, −42 %). Neu in references: planung.md, seitenliste.md, abschluss.md.
- **Alt→Neu:** 132 IDs, alle mit Zustand (KEEP 66, MOVE 28, REWRITE 10, MERGE 25, DROP 3); für 109 IDs ein
  Merkmal im neuen Text gesucht und gefunden (Skript im Scratchpad), die übrigen MERGE-Zeilen über ihre Ziel-ID.
- **Gutachten (work:gutachter, 07.12.2026):** drei mittlere Befunde (Mockup-Hook ohne Policy-Bedingung, Seitenliste
  nur unter „Auslieferung“, fehlende Felder nicht erreichbar) und kleinere (Aufgaben-Stichwörter, Cowork-Ausnahme beim
  Test-Verbot, „schon grün“, Modus-Kurzform, R029, README, INDEX-Überschrift) – alle nachgeprüft und behoben.
- **Neu→Alt:** jede normative Aussage der neuen SKILL.md und der drei neuen references gehört zu einer ID; neu ist nur
  N001.
- **Prüfskript:** `tools/validate-skills.ps1` per GitHub Actions nach dem Push von 35e71a4: grün.
- **Routing-Eval** (`--tag code-erstellen`, 3 Läufe, 07.12.2026): 43 Fälle, alle 1.00 / 100 %; Report
  `quality/evals/results/2026-12-07T14-34-56-666Z/`.
