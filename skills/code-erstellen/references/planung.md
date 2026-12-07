# Planen vor dem Code

Gehört zu `../SKILL.md#Ablauf`. Hier stehen die Listen und Vorlagen für die Schritte vor dem Code: was ohne Skill-Profil
gilt, welche Auswahlfragen typisch sind, wie der Modus bestimmt wird, wie Docs gelesen werden, die Vorlage des Impact
Checks und die Blocking Conditions.

## Inhalt

- Ohne Skill-Profil
- Auswahlfragen
- Modus
- Kopf zuerst lesen
- Impact Check
- Blocking Conditions

## Ohne Skill-Profil

1. **Rückfall:** der ältere Abschnitt `## Code-Profil` der CLAUDE.md. Seine Felder entsprechen den v1-Feldern: Stacks →
   `Code.Stacks`, Build/Lint und Tests → `Code.Tests`, Pflicht-Docs → `Code.Pflichtkontext`, Aufgabenquelle →
   `Code.Aufgabenquelle`, Schichten / Kopplung → `Code.Architekturregeln`, Auslieferung → `Code.Auslieferung`,
   Mockup-Pflicht → `Code.Mockup-Policy`, Notiz-Ort (Befunde und Ideen ohne Aufgabe) → `Code.Befund-Ort`.
2. **Fehlt beides:** der Router im Repo (meist `INDEX.md`), soweit vorhanden
   ([beispiele.md](beispiele.md#rückfall-ohne-profil-bpm)); was dann noch fehlt, per Auswahlfrage nach der Profil-Regel
   „Fehlende Werte“ (Profil ergänzen / einmalig nennen / abbrechen). Nie ohne Docs coden.

**Branch ohne Skill-Profil:**
1. Ist der Branch in dieser Sitzung schon bekannt → verwenden.
2. **Shell verfügbar:** `git branch --show-current` liefert den Branch – das ist eine Tatsache, keine Frage. Nennt das
   ältere Code-Profil einen Pflicht-Branch und der aktuelle weicht ab → Auswahlfrage (wechseln / trotzdem / abbrechen),
   nie stumm weiterarbeiten.
3. **Keine Shell** (reiner Chat, GitHub API): Branches auflisten und per Auswahlfrage den aktiven wählen lassen
   (Optionen = alle Branch-Namen, z.B. aus `git branch -a`).
4. Den gewählten Branch für die ganze Sitzung merken.

## Auswahlfragen

Typische Stellen, an denen nach Auftrag, Profil und Kontext etwas offen bleibt:

| Situation | Optionen |
|-----------|----------|
| Modus unklar | Lite, Standard, Deep |
| Zielschicht mehrdeutig | die Schichten der Stack-Referenz |
| Mehrere Referenz-Implementierungen | Dateinamen als Optionen |
| Fachliche Invariante würde verletzt | "Trotzdem fortsetzen", "Abbrechen", "Andere Lösung" |
| Aufgaben-Zuordnung nach Commit | Aufgaben-Kandidaten als Optionen + "Keine Aufgabe" + "Neue Aufgabe anlegen" |
| Mehrere Blocking Conditions | Welche Datei zuerst laden (Kandidaten) |
| Commit-Version unklar (Major/Minor/Patch) | MAJOR (Breaking), MINOR (Feature), PATCH (Fix); `Commit.Versionsregel` hat Vorrang (z.B. Vorabversion: jede Änderung zählt hoch) |
| User muss Referenzdatei angeben | Kandidaten aus Projektstruktur |
| Bestehende Daten/Configs betroffen | "Daten löschen, neu anlegen lassen", "Migration bauen", "Abbrechen" |
| Tests rot nach dem Bau | "Fix jetzt", "Test anpassen (Begründung)", "Abbrechen" |
| `Code.Mockup-Policy` greift (Deep + UI) | "Mockup zuerst", "Ohne Mockup weiter (User-Entscheid)" |

## Modus

Die Kriterien sind stack-neutral; die konkreten Beispiele je Sprache stehen in `stacks/<key>.md` (Abschnitt
„Modus-Eskalation“). Profil oder Stack-Referenz können eigene Kriterien ergänzen.

```
mode = Lite

Eskalation auf Standard:
- neue öffentliche Funktion in einem bestehenden Baustein
- neuer Dialog / View / Komponente / Command
- Persistenz- oder Backend-Logik ohne neues Schema
- mehrere Dateien in einem Modul
- neue Validierungs-/Statuslogik

Eskalation auf Deep:
- neue Schnittstelle / Implementierung (Vertrag)
- Schema-Änderung
- externe Kommunikation / Import / Export
- mehrere Schichten / Projekte
- neuer Benutzerfluss / neue Seite
- Datenschutz
- Verdrahtung betroffen und nicht rein lokal
```

| Modus | Kopf (Docs) | Langform | Code | Impact | Tests |
|-------|-------------|----------|------|--------|-------|
| Lite | max 3 | max 2 | 1-3 | Kurz | bestehende laufen lassen |
| Standard | max 6 | max 4 | 3-8 | Voll | + je Akzeptanz-Zeile ein Test |
| Deep | max 10 | max 8 | 5-12+ | Voll + Blocking | + E2E für den Benutzerfluss; Mockup-Hook |

Kopf und Langform zählen nur Docs mit Kopf (Abschnitt „Kopf zuerst lesen“).

## Kopf zuerst lesen

Gilt, wo die Docs einen Kopf haben (Frontmatter, Quickload); sonst die Docs des Pflichtkontexts ganz lesen.

1. Relevante Docs aus dem Router (`Doku.Router`) bzw. dem Pflichtkontext identifizieren (Primary zuerst)
2. Für jede Doc: nur den Kopf laden (etwa die ersten 30 Zeilen: Frontmatter + Quickload)
3. Fachliche Invarianten sofort in den Impact Check übernehmen
4. Pflichtlesen-Kapitel: IMMER laden, wenn das Modul betroffen ist → Blocking Condition
5. Aus dem Kopf (Kapitel-Feld) entscheiden, welche Kapitel relevant sind
6. Nur relevante Kapitel als Langform nachladen
7. Kein Kopf vorhanden → ganze Doc laden

## Impact Check

Zeilen stack-neutral; die Lesart je Sprache (was „Verdrahtung“ oder „Persistenz“ konkret heißt) steht in
`stacks/<key>.md`, Abschnitt „Impact-Check-Zeilen“.

```
📋 Impact Check:
- UI / Styles / Design-Tokens: [Ja/Nein]
- Zustand / Bindings / Commands: [Ja/Nein]
- Domäne / Schnittstelle (Vertrag): [Ja/Nein]
- Persistenz / Backend: [Ja/Nein]
- Verdrahtung / Registrierung: [Ja/Nein]
- Externe Kommunikation: [Ja/Nein]
- Datenschutz: [Ja/Nein]
- Settings / Konfiguration: [Ja/Nein]
- Lebenszyklus / Render-Verhalten: [Ja/Nein]
- Logging / Fehlerbehandlung: [Ja/Nein]
- Bestehende Daten/Configs betroffen?: [Ja/Nein] (Frühphasen-Prinzip)
- Seitenliste betroffen: [Nummern der Seiten oder Nein] (`Mockup.Seitenliste` nicht `none`)
- Datenliste betroffen: [Nummern D/S und betroffene Seiten oder Nein] (`Mockup.Datenliste` nicht `none`)
- Referenzimplementierung: [Name oder Nein]
- Fachliche Invarianten verletzt?: [Liste oder Nein] (Regeln des Projekts, „Nicht ändern“ der Aufgabe)
- Akzeptanzkriterien der Aufgabenquelle: [Liste → werden Testfälle]
- Tests betroffen (Code.Tests): [welche Dateien]
- Auslieferung nötig (Code.Auslieferung): [Ja/Nein, welcher Schritt]
```

## Blocking Conditions

Code-Erstellung blockieren, wenn:
- Zielschicht unklar → Auswahlfrage mit den Schichten der Stack-Referenz
- Referenzdatei nicht gefunden → Auswahlfrage mit Kandidaten oder "Ohne Referenz"
- Verdrahtung betroffen, aber nicht geladen → erst laden (Datei laut Stack-Referenz „Blocking“)
- Externe Kommunikation ohne Datenschutz-Doc → erst laden (laut Stack-Referenz/Profil)
- UI ohne Design-Doc bzw. Mockup → erst laden
- Schema/Vertrag ohne Doc → erst laden (Vertrags-Doku des Profils)
- Stack-Referenz für einen Schlüssel aus `Code.Stacks` nicht gelesen → erst lesen
- Pflichtlesen-Kapitel nicht geladen, obwohl das Modul betroffen ist → laden
- Akzeptanzkriterien der Aufgabenquelle nicht gelesen → erst lesen
- `Code.Mockup-Policy` greift und kein abgenommenes Mockup → mockup-erstellen (Mockup-Hook)
- Fachliche Invariante würde verletzt → Auswahlfrage (Trotzdem fortsetzen / Abbrechen / Andere Lösung)
- Migration / Backward-Compatibility wäre nötig → Auswahlfrage (Daten löschen + neu anlegen / Migration explizit
  gewünscht / Abbrechen) – Frühphasen-Prinzip laut `Code.Architekturregeln`

Nicht blind coden: per Auswahlfrage klären, welche Datei noch geladen werden muss.
