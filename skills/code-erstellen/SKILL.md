---
name: code-erstellen
description: >
  Plant und erzeugt Codeänderungen im aktiven Projekt nach dessen Skill-Profil
  (Pflicht-Docs, Aufgabenquelle, Stack-Referenzen, Tests, Auslieferung) –
  projektneutral für jedes Repo mit Profil (z. B. C#/WPF, TypeScript/Lit,
  HA-YAML, Python). Use when users want to schreiben, erstellen, bauen,
  implementieren, fixen, refaktorieren, ändern, ergänzen, korrigieren, or
  erweitern application code — views, dialogs, components, services, view
  models, repositories, handlers, validators, models, validation, persistence,
  data flows, schemas, migrations, automations, or any source file (.cs, .xaml,
  .ts, .js, .py, .yaml, .json). Triggers also on bug fixes, UI fixes in existing
  screens/components, implementing logic regardless of domain, and code work
  on a task by its ID ("mach BSM-002", "weiter mit BSM-014"). Do not
  trigger for UI mockups and their sources, git commit
  commands, explicit documentation authoring (ADR / Konzept-Doc / Frontmatter
  / Quickload), ClickUp task actions without code work, or read-only audits.
---

# Code-Erstellen — Orchestrator Skill

## Zweck

Stellt sicher, dass vor jeder Code-Erstellung die relevanten Docs gelesen und geprüft sind, die Akzeptanz der Aufgabe
bekannt ist, Tests laufen und die Änderung ausgeliefert wird. Welche Docs, Tests und Auslieferungsschritte das sind und
in welcher Reihenfolge die Docs geladen werden, steht im **Skill-Profil** des Projekts (Abschnitt „Voraussetzung:
Skill-Profil“).

| Fall | Reference |
|------|-----------|
| Stack `csharp-wpf` (C# / .NET / WPF) | [references/stacks/csharp-wpf.md](references/stacks/csharp-wpf.md) |
| Stack `home-assistant`, `home-assistant-yaml` (Pakete, Automationen, Skripte, Dashboards) | [references/stacks/home-assistant.md](references/stacks/home-assistant.md) |
| Stack `python` | [references/stacks/python.md](references/stacks/python.md) |
| Stack `typescript-lit` (Lit-Komponenten in Home Assistant) | [references/stacks/typescript-lit.md](references/stacks/typescript-lit.md) |
| Planen: ohne Skill-Profil, Auswahlfragen, Modus, Kopf zuerst lesen, Impact Check, Blocking Conditions | [references/planung.md](references/planung.md) |
| Seiten- und Datenliste vor dem Bau, beim Bau, nach der Auslieferung | [references/seitenliste.md](references/seitenliste.md) |
| Commit-Bericht, Tracker-Abgleich, Aufgaben-Stichwörter | [references/abschluss.md](references/abschluss.md) |
| Arbeit auf Agenten aufteilen (Claude Code) | [references/agenten.md](references/agenten.md) |
| Wie zwei Projekte (BPM, Heidi) die Werte füllen | [references/beispiele.md](references/beispiele.md) |
| Arbeit im Cowork-Chat (Desktop Commander, Arbeitsverzeichnis, Auto-Anker, Ausgabeformat, Tests, Auslieferung) | [references/cowork.md](references/cowork.md) |

## Vorrang / Delegation an andere Skills

code-erstellen ist der größte Catch-all. Ist die Hauptabsicht eine der folgenden, nicht hier weiterarbeiten, sondern
delegieren; hier bleibt nur echte Code-Implementierung (Services, ViewModels, Dialoge, Persistenzlogik, Validierung …).

| Hauptabsicht | Zuständiger Skill |
|--------------|-------------------|
| UI-Entwurf, Layout-Klärung, Screen-Vorschlag, neues HTML-Mockup | **mockup-erstellen** |
| Großer UI-Umbau (Modus Deep) und `Code.Mockup-Policy` greift → zuerst Mockup, Abnahme abwarten, dann hier weiter | **mockup-erstellen** (Mockup-Hook) |
| Commit-Befehl, Commit-Message, Version-Bump | **git-commit-helper** |
| ADR, Konzept, Frontmatter, Quickload, Doku-Refactor | **doc-pflege** |
| Tracker-Aktion ohne Code-Arbeit (neu, done, update, split, …); eine Aufgabe per ID umsetzen („mach <PRÄFIX>-NNN“, „weiter mit <PRÄFIX>-NNN“) bleibt hier, tracker setzt nur den Status | **tracker** |
| Read-only Konsistenzprüfung zwischen Code und Docs | **audit** |

## Grundsätze

- **Fragen nur bei offener Entscheidung** – wenn nach Auftrag, Skill-Profil, Regel und Kontext wirklich etwas offen
  ist –, dann als Auswahlfrage mit dem Frage-Werkzeug der Umgebung. Typische Stellen:
  [references/planung.md](references/planung.md#auswahlfragen).
- **Branch** (vor dem ersten Schreibzugriff) nach der Branch-Policy des Skill-Profils: `current` → der aktuelle Branch
  aus der Shell (`git branch --show-current`); `fixed:<branch>` → der aktuelle muss dieser sein, sonst Auswahlfrage
  (wechseln / abbrechen). Ohne Shell gilt bei `fixed:<branch>` dieser Branch, bei `current` eine Auswahlfrage. Ohne
  Skill-Profil: [references/planung.md](references/planung.md#ohne-skill-profil). Nie automatisch einen Branch annehmen,
  weder `main` noch einen anderen.
- **Arbeitsverzeichnis** ist in Claude Code die Repo-Wurzel der Sitzung (`git rev-parse --show-toplevel`); bei Worktrees
  der Worktree, nie das Haupt-Checkout.

## Voraussetzung: Skill-Profil

Die Werte kommen aus dem Skill-Profil der `CLAUDE.md` im Repo (`docs/skill-profile-v1.md` im Skill-Repo):

| Feld | Wofür |
|------|-------|
| `Code.Stacks` | Schlüssel der Stack-Referenzen `references/stacks/<key>.md`; mehrere erlaubt |
| `Code.Pflichtkontext` | Docs und ihre Ladereihenfolge vor dem Code |
| `Code.Aufgabenquelle` | wo Ziel und Akzeptanz stehen |
| `Code.Architekturregeln` | Schichten, Kopplung, Verdrahtung; Regeln zu Migration und Daten |
| `Code.Tests` | Namen der Checks unter `### Checks` (auch Build und Lint), Pflicht vor dem Commit |
| `Code.Auslieferung` | Schritte nach dem Commit |
| `Code.Mockup-Policy` | wann ein UI-Umbau zuerst als Mockup kommt (`required:<bedingung>`); `none` = nie Pflicht |
| `Code.Befund-Ort` | wo Befunde und Ideen ohne Aufgabe landen |
| `Mockup.Seitenliste`, `Mockup.Theme`, `Mockup.Beziehungen`, `Mockup.Pruefung`, `Mockup.Datenliste` | Seiten- und Datenliste; Pflicht bei Projekten mit Oberfläche, `none` = ausgenommen bzw. kein Datenspeicher |
| `Doku.Router`, `Doku.Entscheidungs-Ort` | Routing zu den Docs; Grundentscheidungen des Projekts |
| `Commit.Format`, `Commit.Versionsquelle`, `Commit.Versionsregel`, `Commit.Doku-Check` | Commit-Zeile, Version, Doku-Hinweise |
| `Tracker.Provider`, `Tracker.Config` | Tracker-Abgleich und Präfix der Aufgaben |
| `Branch-Policy` | Branch (Grundsätze) |

Pflichtfelder: die Grundfelder, `Code.Stacks`, `Code.Pflichtkontext`, `Code.Architekturregeln`, `Code.Tests`,
`Code.Auslieferung`; `Code.Aufgabenquelle`, wenn das Projekt Aufgaben führt. `none` ist gültig: der Teil entfällt. Steht
ein Pflichtfeld auf `fehlt` oder fehlt es: genau dieses Feld nennen und nach `docs/skill-profile-v1.md`, Abschnitt
„Fehlende Werte“, fragen. Eine andere `Profil-Version` als 1: nicht weiterarbeiten. Kein Skill-Profil:
[references/planung.md](references/planung.md#ohne-skill-profil).

**Stack-Referenzen** für jeden Schlüssel in `Code.Stacks` lesen, **bevor** Modus, Impact Check oder Blocking beurteilt
werden; sie liefern die sprachspezifische Lesart der neutralen Regeln unten. Fehlt eine Datei → Auswahlfrage
„Stack-Referenz aus dem Repo ableiten und anlegen“ / „Ohne Stack-Referenz weiter“; nie stumm raten.

## Ablauf

Die Listen und Vorlagen der references liest Claude, sobald ihr Schritt dran ist; einmal je Sitzung reicht.

### Modus

Lite ist der Grundfall; Standard u. a. bei neuer öffentlicher Funktion, neuer Komponente, Persistenz- oder
Validierungslogik oder mehreren Dateien eines Moduls; Deep u. a. bei Vertrag, Schema, externer Kommunikation,
Datenschutz, mehreren Schichten oder einem neuen Benutzerfluss. Vollständige Kriterien und Grenzen je Modus:
[references/planung.md](references/planung.md#modus). Passt die Anfrage zu mehreren Modi:
Auswahlfrage.

**Mockup-Hook:** Modus Deep + UI betroffen + `Code.Mockup-Policy` greift → an **mockup-erstellen** delegieren, Abnahme
abwarten, erst dann weiter; Ausnahme nur per Auswahlfrage („Ohne Mockup weiter“). Greift die Policy und weicht das
Mockup vom Auftrag ab oder ist es älter als der Code, ebenso an mockup-erstellen geben. Gebaut werden nur abgenommene
Stände.

### Aufgabe und Kontext laden

1. **Aufgabenquelle** (`Code.Aufgabenquelle`): Ziel, **Akzeptanzkriterien**, „Nicht ändern“, Voraussetzungen. Jede
   Akzeptanz-Zeile wird ein Testfall und eine Zeile im Impact Check.
2. **Pflichtkontext** in der Reihenfolge des Profils (`Code.Pflichtkontext`).
3. **Grundentscheidungen:** Nennt das Profil `Doku.Entscheidungs-Ort`, die Grundentscheidungen dort vor der ersten
   fachlichen Erweiterung lesen. Sie sind Projektkontext, keine unveränderliche Architektur; eine Änderung wird dort
   nachgetragen.
4. **Seiten- und Datenliste:** bei UI- oder Datenänderungen zuerst lesen; fehlen die Felder `Mockup.*` oder ihre
   Dateien, per Auswahlfrage anlegen lassen oder das Projekt ausnehmen. Beides:
   [references/seitenliste.md](references/seitenliste.md#vor-dem-bau).
5. **Kopf zuerst:** Wo Docs einen Kopf haben (Frontmatter, Quickload), erst den Kopf lesen, dann nur die nötigen
   Kapitel ([references/planung.md](references/planung.md#kopf-zuerst-lesen)); sonst die Doc ganz. Fachliche Invarianten
   gehen sofort in den Impact Check; Pflichtlesen-Kapitel werden immer geladen, wenn ihr Modul betroffen ist.
6. **Code Entry Points:** Kopplungsregeln aus den Stack-Referenzen (Abschnitt „Schichten und Kopplungsregeln“) plus
   `Code.Architekturregeln`. Bei mehreren Stacks (z.B. Karte + Backend) die Schnittstelle dazwischen – den Vertrag –
   zuerst laden.

### Impact Check und Blocking

Vor dem Code den Impact Check ausgeben, Vorlage: [references/planung.md](references/planung.md#impact-check). Fehlt
etwas, das Stack-Referenz, Profil oder Aufgabe verlangen (Zielschicht, Referenzdatei, Verdrahtung, Datenschutz-,
Design- oder Vertrags-Doc), nicht blind coden: erst laden oder per Auswahlfrage klären; vollständige Liste:
[references/planung.md](references/planung.md#blocking-conditions). Würde eine fachliche Invariante verletzt →
Auswahlfrage (Trotzdem fortsetzen / Abbrechen / Andere Lösung). Wäre eine Migration nötig → Auswahlfrage (Daten löschen
+ neu anlegen / Migration explizit gewünscht / Abbrechen), Frühphasen-Prinzip laut `Code.Architekturregeln`.

### Code erzeugen

Standards aus den Architekturregeln und dem Pflichtkontext, Referenzimplementierungen als Muster. Nichts fest
verdrahten, was das Profil als dynamisch nennt. Seiten- und Datenliste beim Bau:
[references/seitenliste.md](references/seitenliste.md#beim-bau).

### Tests (Pflicht, Checks aus `Code.Tests`)

1. Für jede Akzeptanz-Zeile einen Test schreiben oder erweitern (Unit für Domäne/Selektoren, E2E für Bedienung; Muster
   und Orte laut Stack-Referenz „Tests“).
2. **Claude Code:** die Checks aus `Code.Tests` ausführen, mit dem Skript von git-commit-helper:
   `python3 <Skills-Ordner>/git-commit-helper/scripts/checks.py --checks <Code.Tests, mit Komma>`. Es wählt die Checks
   nach geänderten Dateien, lässt sie gleichzeitig laufen und überspringt, was seit dem letzten grünen Lauf unverändert
   ist; Regeln in
   `skills/git-commit-helper/SKILL.md#Prüfläufe vor dem Commit`. Exit 0 ist Bedingung für den Commit.
   **Cowork-Chat:** [references/cowork.md](references/cowork.md#tests-und-selbst-review-im-cowork-chat).
3. **Tests rot** → Auswahlfrage: „Fix jetzt“ / „Test anpassen (Begründung in Aufgabenquelle)“ / „Abbrechen“. Nie einen
   roten Test still löschen oder überspringen.
4. Ergebnis als Tabelle Check / Dauer / Ergebnis, übersprungene Checks eingeschlossen; dazu Anzahl der Tests, was rot
   war und warum. Kein „Tests laufen“ ohne Ausgabe.

### Selbst-Review (Pflicht vor dem Commit)

Tests finden nicht alles. Vor dem Commit den eigenen Diff mit frischem Blick prüfen: Fehler, Randfälle, Sicherheit,
unnötige Komplexität.

1. **Claude Code:** den eingebauten Skill `code-review` auf den aktuellen Diff laden (Stufe `low`, im Modus Deep
   `medium`). **Cowork-Chat:** [references/cowork.md](references/cowork.md#tests-und-selbst-review-im-cowork-chat). Das
   Review meldet nur; beheben, testen und committen macht dieser Skill. Hat es doch Dateien geändert oder committet
   (`git status`, `git log`), das dem Nutzer sagen und den Stand prüfen, bevor es weitergeht.
2. Jeden Befund beheben oder mit Begründung stehen lassen; nach einer Korrektur die betroffenen Checks erneut laufen
   lassen.
3. Ergebnis als Zeile im Commit-Bericht (`🔍 Selbst-Review`).

Entfällt nur, wenn der Diff keinen Code enthält (nur Doku); dann im Bericht „entfällt: kein Code“.

### Commit und Doku-Hinweise (→ git-commit-helper + doc-pflege)

Format, Versionsquelle und Bump-Regel kommen aus dem Skill-Profil über git-commit-helper. Zum Commit gehört der Bericht
mit den Doku-Zeilen (DocMaintenanceHints) aus `Commit.Doku-Check`, den Tests und dem Selbst-Review; Vorlage:
[references/abschluss.md](references/abschluss.md#commit-bericht).

### Auslieferung (Schritte aus `Code.Auslieferung`)

Nur wenn das Profil eine Auslieferung nennt. **Claude Code** führt sie aus und prüft das Ergebnis; im Cowork-Chat:
[references/cowork.md](references/cowork.md#auslieferung). Die Prüfreihenfolge je Stack steht in der Stack-Referenz
(z.B. home-assistant: Deploy → check_config → reload/restart → Zustand prüfen). Zum Schluss dem Nutzer sagen, was er wie
sichtprüfen soll. Braucht das Einspielen einen Neustart, gelten für die Frage davor und den Neustart selbst
`skills/neustart/SKILL.md#Frage vor dem Einspielen` und der Skill neustart.

**Seitenliste** (Felder nicht `none`): nach der Auslieferung aktualisieren, ohne `Code.Auslieferung` direkt nach dem
Commit ([references/seitenliste.md](references/seitenliste.md#nach-der-auslieferung)).

### Tracker-Abgleich (optional)

Führt das Projekt einen Tracker (`Tracker.Provider`), nach dem Commit über tracker eine passende offene Aufgabe suchen
und per Auswahlfrage vorschlagen: [references/abschluss.md](references/abschluss.md#tracker-abgleich).

## Aufgaben-Stichwörter

Klingt im Gespräch etwas nach einer späteren Aufgabe, für die es noch keine gibt, in Claude Code per Auswahlfrage
anbieten, sie anzulegen oder am Befund-Ort zu vermerken; im Cowork-Chat gilt der Auto-Anker:
[references/abschluss.md](references/abschluss.md#aufgaben-stichwörter).

## Agenten

In Claude Code kann die Sitzung Lesen und Suchen (`erkunder`), Checks (`pruefer`) und ein unabhängiges Gutachten
(`gutachter`) an Agenten geben; den Code schreibt sie selbst. Was die Agenten liefern, prüft die Sitzung, bevor sie es
übernimmt; Commit, Push, Auslieferung und Neustart bleiben bei ihr. Wann, welcher Agent, welches Modell:
[references/agenten.md](references/agenten.md).

## VERBOTEN

- Code ohne Pflichtkontext des Profils und ohne die Stack-Referenzen aus `Code.Stacks`; Annahmen ohne geladene Dateien
- fachliche Invarianten oder Akzeptanzkriterien der Aufgabenquelle ignorieren – sie sind Prüf- und Testliste
- Commit bei roten Tests, ohne die Checks aus `Code.Tests` (Claude Code) oder ohne Selbst-Review des Diffs; einen offenen Befund ohne
  Begründung stehen lassen
- einen roten Test löschen oder überspringen ohne Auswahlfrage und Begründung
- Prosa-Fragen oder im Chat aufgezählte Optionen bei festen Entscheidungen – immer Auswahlfrage (z. B. Branch, Modus,
  Aufgaben-Zuordnung, Blocking mit bekannten Kandidaten)
- hardcodierte absolute Pfade bei Dateizugriff, in keiner Umgebung
- ClickUp-Aufgaben direkt anlegen oder schließen (immer über tracker) oder ohne Bestätigung des Nutzers auf Done setzen
- Migration / Backward-Compatibility ohne Freigabe des Nutzers bauen (Frühphasen-Prinzip)
- Deep-UI-Umbau ohne Mockup, wenn `Code.Mockup-Policy` greift – außer der Nutzer entscheidet es per Auswahlfrage
- die Auslieferung vergessen, wenn das Profil eine nennt – fertig ist die Änderung erst, wenn sie läuft
- Stack-Begriffe eines Projekts (WPF, DI, SQLite, XAML) für ein anderes annehmen
- Sprachspezifisches in die SKILL.md schreiben – es gehört nach `references/stacks/<key>.md`; eine neue Sprache ist eine
  neue Datei, der Skill bleibt neutral
- einen Agenten pushen, einspielen, neu starten oder Aufgaben im Tracker ändern lassen oder seine Ergebnisse ungeprüft
  übernehmen
