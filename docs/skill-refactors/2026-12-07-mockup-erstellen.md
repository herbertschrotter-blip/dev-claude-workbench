# Regel-Inventar: mockup-erstellen (07.12.2026)

- **Skill:** mockup-erstellen, Stand vor dem Umbau v0.78.4 (Commit db55712; SKILL.md 324 Zeilen, Körper 311 Zeilen,
  19.404 Zeichen ≈ 5.500 Tokens)
- **Anlass:** Herbert, Übergabe vom 07.12.2026 und Auftrag „mach alles“: nach code-erstellen auch mockup-erstellen
  entschlacken. Ausgangswert und Messgröße wie in `2026-12-07-code-erstellen.md`; mockup-erstellen: 81 Ladungen ×
  ≈ 5.500 Tokens ≈ 0,45 Mio. Tokens. Die Description wurde unmittelbar davor in v0.78.4 geschärft (Safe Patch) und
  bleibt in diesem Umbau unverändert.
- **Ohne DROP:** Herbert wollte keinen weiteren Freigabe-Durchgang („mach alles“); deshalb fällt keine Regel weg, es
  wird nur verschoben, zusammengelegt und neu gefasst.
- **Quellen:** `skills/mockup-erstellen/SKILL.md`; `references/seitenliste.md`, `sitemap.md` (je ein Verweis
  angepasst), `cowork.md`, `beispiele.md` (unverändert)

## Zielstruktur

- `SKILL.md`: Zweck (mit Tabelle Fall → Reference), Vorrang / Delegation, Grundsätze, Voraussetzung: Skill-Profil,
  Sitemap und Seitenliste, Workflow (Kontext, Docs laden, Bestehende Mockups prüfen, Vorschau, Token-Abgleich,
  Ansichten, HTML-Regeln, Speichern, Abnahme festhalten, Commit-Vorschlag), VERBOTEN
- `references/ablauf.md` (neu): Auswahlfragen, Ohne Skill-Profil, Docs laden, Bestehende Mockups prüfen,
  Commit-Vorschlag
- `references/html.md` (neu): Standalone-fähig, Tokens in der Form des Profils, Struktur, Interaktivität

## Inventar

| ID | Alt-Ort | Regelkern | Zustand | Neu-Ort | Bezug | Freigabe | Prüfung |
|---|---|---|---|---|---|---|---|
| R001 | SKILL.md#Frontmatter | Description | KEEP | SKILL.md#Frontmatter | Stand v0.78.4 | | ✅ |
| R002 | SKILL.md#Zweck (Z. 19) | fünf Zusicherungen (Ablage/Namen, Docs/Tokens, Workflow, nicht überschreiben, Stil konsistent) | KEEP | SKILL.md#Zweck | | | ✅ |
| R003 | SKILL.md#Zweck (Z. 26) | Projektwerte im Skill-Profil; Beispiele, Cowork, Seitenliste als Verweise | REWRITE | SKILL.md#Zweck | Tabelle Fall → Reference | | ✅ sinngemäß |
| R004 | SKILL.md#Vorrang (Z. 36) | bei echter Code-Implementierung delegieren | KEEP | SKILL.md#Vorrang / Delegation an andere Skills | | | ✅ |
| R005 | SKILL.md#Vorrang (Z. 41–44) | vier Tabellenzeilen → code-erstellen | KEEP | SKILL.md#Vorrang / Delegation an andere Skills | | | ✅ |
| R006 | SKILL.md#Vorrang (Z. 46) | hier bleibt neuer UI-Entwurf, auch Änderung am Projekt-Mockup mitten im Ablauf, Generator-Quellen, Abnahme-Eintrag | KEEP | SKILL.md#Vorrang / Delegation an andere Skills | | | ✅ |
| R007 | SKILL.md#Vorrang (Z. 53) | HTML in die Ablage; Code → code-erstellen; Mockup-Hook von code-erstellen wartet auf Abnahme | REWRITE | SKILL.md#Vorrang / Delegation an andere Skills | knapper | | ✅ sinngemäß |
| R008 | SKILL.md#Grundsätze (Z. 62) | Fragen nur bei offener Entscheidung, Auswahlfrage | KEEP | SKILL.md#Grundsätze | | | ✅ |
| R009 | SKILL.md#Grundsätze (Z. 65) | Tabelle typischer Auswahlfragen (8 Situationen) | MOVE | references/ablauf.md#Auswahlfragen | | | ✅ |
| R010 | SKILL.md#Grundsätze (Z. 76) | Prosa-Fragen nur ohne feste Optionen, bei Präferenz, bei Freitext | MOVE | references/ablauf.md#Auswahlfragen | | | ✅ |
| R011 | SKILL.md#Grundsätze (Z. 80) | Branch nach Branch-Policy (current/fixed, ohne Shell) | KEEP | SKILL.md#Grundsätze | | | ✅ |
| R012 | SKILL.md#Grundsätze (Z. 82) | Branch ohne Skill-Profil (Chat-Kontext, Shell, Pflicht-Branch, Auswahlfrage) | MOVE | references/ablauf.md#Ohne Skill-Profil | | | ✅ |
| R013 | SKILL.md#Grundsätze (Z. 84) | nie automatisch einen Branch annehmen | KEEP | SKILL.md#Grundsätze | | | ✅ |
| R014 | SKILL.md#Arbeitsverzeichnis (Z. 90) | Claude Code: Repo-Wurzel | KEEP | SKILL.md#Grundsätze | | | ✅ |
| R015 | SKILL.md#Arbeitsverzeichnis (Z. 91) | Cowork: Arbeitsverzeichnis nach cc-steuerung | MERGE | references/cowork.md (Kopf) | steht dort schon; Tabelle in SKILL.md#Zweck nennt es | | ✅ sinngemäß |
| R016 | SKILL.md#Voraussetzung (Z. 97) | Skill-Profil lesen; Pflichtfelder; fehlt → „Fehlende Werte“ | KEEP | SKILL.md#Voraussetzung: Skill-Profil | | | ✅ |
| R017 | SKILL.md#Voraussetzung (Z. 102) | Rückfall älteres `## Mockup-Profil` | MOVE | references/ablauf.md#Ohne Skill-Profil | | | ✅ |
| R018 | SKILL.md#Voraussetzung (Z. 104) | fehlt beides → Auswahlfrage mit Vorschlag aus dem Repo, nie annehmen | MOVE | references/ablauf.md#Ohne Skill-Profil | | | ✅ |
| R019 | SKILL.md#Voraussetzung (Z. 107–118) | Feldtabelle Ablage … Commit-Modul (Zuordnung altes Profil) | MOVE | references/ablauf.md#Ohne Skill-Profil | Pflichtfelder mit Bedeutung zusätzlich in SKILL.md | | ✅ |
| R020 | SKILL.md#Voraussetzung (Z. 119–124) | Felder Theme, Seitenliste, Dev-Schalter, Beziehungen, Prüfung, Datenliste | REWRITE | SKILL.md#Voraussetzung: Skill-Profil | als Absatz | | ✅ sinngemäß |
| R021 | SKILL.md#Voraussetzung (Z. 126) | Beispiele BPM/Heidi | MERGE | SKILL.md#Zweck | Tabellenzeile beispiele.md | | ✅ sinngemäß |
| R022 | SKILL.md#Sitemap (Z. 132) | bei „Sitemap: ja“ sitemap.md vor jedem Mockup lesen; sonst nicht laden | KEEP | SKILL.md#Sitemap und Seitenliste | | | ✅ |
| R023 | SKILL.md#Seitenliste (Z. 141) | Standard; vor jedem Mockup seitenliste.md lesen; `none` = ausgenommen | KEEP | SKILL.md#Sitemap und Seitenliste | | | ✅ |
| R024 | SKILL.md#Seitenliste (Z. 145) | Felder fehlen → Auswahlfrage; kleine Aufgabe nicht blockieren | KEEP | SKILL.md#Sitemap und Seitenliste | | | ✅ |
| R025 | SKILL.md#Seitenliste (Z. 150) | „Aktualisiere Seitenliste“: Versionen, Verlauf, Skript, Theme-Abgleich | KEEP | SKILL.md#Sitemap und Seitenliste | | | ✅ |
| R026 | SKILL.md#Docs laden (Z. 158) | Docs laden ist Pflicht vor dem Mockup | KEEP | SKILL.md#Workflow | | | ✅ |
| R027 | SKILL.md#Docs laden (Z. 160) | keine Farbwerte, Spacing, Token-Namen im Skill; Designquelle und Referenz-Mockup lesen | KEEP | SKILL.md#Workflow | auch ablauf.md#Docs laden | | ✅ |
| R028 | SKILL.md#Docs laden (Z. 163–166) | Designquelle ganz, Kopf des Referenz-Mockups, Seitenübersicht, Projektregeln, Ladereihenfolge | MOVE | references/ablauf.md#Docs laden | SKILL.md: Kurzform | | ✅ |
| R029 | SKILL.md#Docs laden (Z. 168) | Beispiele Docs laden BPM/Heidi | MOVE | references/ablauf.md#Docs laden | | | ✅ |
| R030 | SKILL.md#Bestehende Mockups (Z. 172) | Ablage listen; mit Seitenliste zuerst sie; vorhandene Seite nur ändern | KEEP | SKILL.md#Workflow | auch ablauf.md | | ✅ |
| R031 | SKILL.md#Bestehende Mockups (Z. 174) | NN_Fenster existiert → Variante | MOVE | references/ablauf.md#Bestehende Mockups prüfen | | | ✅ |
| R032 | SKILL.md#Bestehende Mockups (Z. 175) | Update bestehender Datei → Auswahlfrage; nicht bei Seitenliste | KEEP | SKILL.md#Workflow | | | ✅ |
| R033 | SKILL.md#Bestehende Mockups (Z. 177) | abgelöste Mockups bleiben, Vermerk am Abnahme-Ort | MOVE | references/ablauf.md#Bestehende Mockups prüfen | | | ✅ |
| R034 | SKILL.md#Sitemap laden (Z. 182) | bei „Sitemap: ja“ `_SITEMAP.md` vor jedem Mockup lesen | KEEP | SKILL.md#Workflow | Details in ablauf.md#Docs laden | | ✅ |
| R035 | SKILL.md#Sitemap laden (Z. 183) | Navigationskanten kennen | MOVE | references/ablauf.md#Docs laden | | | ✅ |
| R036 | SKILL.md#Sitemap laden (Z. 184) | toter Pfad → prüfen, Cleanup | MOVE | references/ablauf.md#Docs laden | auch VERBOTEN | | ✅ |
| R037 | SKILL.md#Design-Referenz (Z. 188) | Stil-Referenz aus bestehendem Code oder Screenshot; Konsistenz | MOVE | references/ablauf.md#Docs laden | | | ✅ |
| R038 | SKILL.md#Workflow (Z. 197) | verbindlich, in dieser Reihenfolge | KEEP | SKILL.md#Workflow | | | ✅ |
| R039 | SKILL.md#Kontext sammeln (Z. 200) | vier Kontextfragen | KEEP | SKILL.md#Workflow | als Absatz | | ✅ |
| R040 | SKILL.md#Docs laden im Ablauf (Z. 206) | Designquelle, Referenz, Ladereihenfolge | MERGE | SKILL.md#Workflow; references/ablauf.md#Docs laden (Ladereihenfolge) | R026–R028 | | ✅ sinngemäß |
| R041 | SKILL.md#Docs laden im Ablauf (Z. 207) | `_SITEMAP.md` bei „Sitemap: ja“ | MERGE | SKILL.md#Workflow | R034 | | ✅ sinngemäß |
| R042 | SKILL.md#Docs laden im Ablauf (Z. 208) | Aufgabenquelle, Akzeptanz sagt, was das Mockup zeigen muss | REWRITE | SKILL.md#Workflow | Details in ablauf.md#Docs laden | | ✅ sinngemäß |
| R043 | SKILL.md#Docs laden im Ablauf (Z. 209) | Memory und Entscheidungs-Ort auf Design-Entscheidungen prüfen | KEEP | SKILL.md#Workflow | | | ✅ |
| R044 | SKILL.md#Vorschau (Z. 212) | Claude Code: schreiben, Browser-Bereich, Screenshot, SendUserFile, Ansichten nachstellen; Seitenliste veröffentlichen | KEEP | SKILL.md#Workflow | | | ✅ |
| R045 | SKILL.md#Vorschau (Z. 217) | Cowork → cowork.md | KEEP | SKILL.md#Workflow | | | ✅ |
| R046 | SKILL.md#Vorschau (Z. 218) | bestätigen oder ändern, iterieren | KEEP | SKILL.md#Workflow | | | ✅ |
| R047 | SKILL.md#Token-Abgleich (Z. 222) | alle Token-Werte gegen Designquelle vergleichen | KEEP | SKILL.md#Workflow | | | ✅ |
| R048 | SKILL.md#Token-Abgleich (Z. 223) | Abweichungen als Liste → Auswahlfrage | KEEP | SKILL.md#Workflow | | | ✅ |
| R049 | SKILL.md#Token-Abgleich (Z. 225) | neue Tokens sind Abweichung | KEEP | SKILL.md#Workflow | | | ✅ |
| R050 | SKILL.md#Token-Abgleich (Z. 226) | keine Werte, die aus Versehen Standard werden | KEEP | SKILL.md#Workflow | | | ✅ |
| R051 | SKILL.md#Token-Abgleich (Z. 227) | erzeugte Theme-Dateien ohne Abgleich | KEEP | SKILL.md#Workflow | | | ✅ |
| R052 | SKILL.md#Ansichten (Z. 231) | jede Pflichtansicht vorhanden; sonst Auswahlfrage | KEEP | SKILL.md#Workflow | | | ✅ |
| R053 | SKILL.md#Speichern (Z. 235) | erst nach Bestätigung | KEEP | SKILL.md#Workflow | | | ✅ |
| R054 | SKILL.md#Speichern (Z. 236) | Claude Code: Write in die Ablage, kein Trigger nötig | KEEP | SKILL.md#Workflow | | | ✅ |
| R055 | SKILL.md#Speichern (Z. 237) | Cowork → cowork.md | KEEP | SKILL.md#Workflow | | | ✅ |
| R056 | SKILL.md#Speichern (Z. 238) | Dateiname nach Namensschema | KEEP | SKILL.md#Workflow | | | ✅ |
| R057 | SKILL.md#Speichern (Z. 239) | Sitemap: aktualisieren, Aufrufer patchen, tote Pfade scannen | KEEP | SKILL.md#Workflow | | | ✅ |
| R058 | SKILL.md#Abnahme festhalten (Z. 242) | Pflicht, sobald der User abnimmt | KEEP | SKILL.md#Workflow | | | ✅ |
| R059 | SKILL.md#Abnahme festhalten (Z. 243) | Auswahlfrage nach Vorschau der finalen Datei | KEEP | SKILL.md#Workflow | | | ✅ |
| R060 | SKILL.md#Abnahme festhalten (Z. 244) | Eintrag am Abnahme-Ort mit Datum, Datei, Umfang, Extras; Register für Abweichungen | KEEP | SKILL.md#Workflow | | | ✅ |
| R061 | SKILL.md#Abnahme festhalten (Z. 247) | ohne Eintrag nicht abgenommen | KEEP | SKILL.md#Workflow | | | ✅ |
| R062 | SKILL.md#Abnahme festhalten (Z. 248) | „Später“: Bau bleibt blockiert | KEEP | SKILL.md#Workflow | | | ✅ |
| R063 | SKILL.md#Abnahme festhalten (Z. 249) | Seitenliste: Versionen, Verlauf, Befehl; nur diese Seite | KEEP | SKILL.md#Workflow | | | ✅ |
| R064 | SKILL.md#Commit-Vorschlag (Z. 253) | Format mit Doku-Modul, Typ Docs | KEEP | SKILL.md#Workflow | Muster in ablauf.md | | ✅ |
| R065 | SKILL.md#Commit-Vorschlag (Z. 254) | Version nach Versionsregel | MOVE | references/ablauf.md#Commit-Vorschlag | | | ✅ |
| R066 | SKILL.md#Commit-Vorschlag (Z. 255) | Abnahme-Eintrag im selben Commit | KEEP | SKILL.md#Workflow | | | ✅ |
| R067 | SKILL.md#Commit-Vorschlag (Z. 256) | Sitemap/Aufrufer in der Message erwähnen | MOVE | references/ablauf.md#Commit-Vorschlag | | | ✅ |
| R068 | SKILL.md#Commit-Vorschlag (Z. 257) | Seitenliste: Quelle und erzeugte Dateien im selben Commit | KEEP | SKILL.md#Workflow | | | ✅ |
| R069 | SKILL.md#Standalone-fähig (Z. 264–268) | allein öffenbar, eigener Style-Block, keine externen Ressourcen, Seiten mit Theme ausgenommen | MOVE | references/html.md#Standalone-fähig | SKILL.md#Workflow: Kurzform | | ✅ |
| R070 | SKILL.md#Tokens (Z. 271–274) | Token-Form wie die Quelle, nicht hardcoden, keine Vorschau-Variablen | MOVE | references/html.md#Tokens in der Form des Profils | | | ✅ |
| R071 | SKILL.md#Struktur (Z. 277) | HTML-Gerüst | MOVE | references/html.md#Struktur | | | ✅ |
| R072 | SKILL.md#Interaktivität (Z. 294–297) | Hover, Tabs, Klick-Navigation Pflicht bei Sitemap, keine komplexe Logik | MOVE | references/html.md#Interaktivität | | | ✅ |
| R073 | SKILL.md#VERBOTEN (Z. 304) | Werte im Skill hardcoden | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R074 | SKILL.md#VERBOTEN (Z. 305) | Mockup ohne Docs | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R075 | SKILL.md#VERBOTEN (Z. 306) | schreiben ohne Bestätigung | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R076 | SKILL.md#VERBOTEN (Z. 307) | Cowork: schreiben ohne DC-Trigger | KEEP | SKILL.md#VERBOTEN | mit R075 in einer Zeile | | ✅ |
| R077 | SKILL.md#VERBOTEN (Z. 308) | NN-Nummer doppelt (Sitemap) | REWRITE | SKILL.md#VERBOTEN | in der Sitemap-Zeile | | ✅ sinngemäß |
| R078 | SKILL.md#VERBOTEN (Z. 309) | Umlaute/Leerzeichen in Namen | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R079 | SKILL.md#VERBOTEN (Z. 310) | Visualizer-HTML speichern | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R080 | SKILL.md#VERBOTEN (Z. 312) | Branch automatisch annehmen | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R081 | SKILL.md#VERBOTEN (Z. 313) | speichern ohne Token-Abgleich | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R082 | SKILL.md#VERBOTEN (Z. 314) | speichern ohne Pflichtansichten | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R083 | SKILL.md#VERBOTEN (Z. 315) | Abnahme nur im Chat | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R084 | SKILL.md#VERBOTEN (Z. 316) | Ablage/Namensschema aus Beispielen annehmen | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R085 | SKILL.md#VERBOTEN (Z. 317) | externe Ressourcen | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R086 | SKILL.md#VERBOTEN (Z. 318) | Prosa-Fragen bei festen Optionen | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R087 | SKILL.md#VERBOTEN (Z. 319) | ohne Klick-Navigation speichern (Sitemap) | REWRITE | SKILL.md#VERBOTEN | in der Sitemap-Zeile | | ✅ sinngemäß |
| R088 | SKILL.md#VERBOTEN (Z. 320) | Sitemap-Update vergessen | REWRITE | SKILL.md#VERBOTEN | in der Sitemap-Zeile | | ✅ sinngemäß |
| R089 | SKILL.md#VERBOTEN (Z. 321) | tote Pfade nicht prüfen | KEEP | SKILL.md#VERBOTEN | eigener Punkt | | ✅ |
| R090 | SKILL.md#VERBOTEN (Z. 322) | Aufrufer-HTMLs nicht patchen | REWRITE | SKILL.md#VERBOTEN | in der Sitemap-Zeile | | ✅ sinngemäß |
| R091 | SKILL.md#VERBOTEN (Z. 323) | Pfade in onclick ohne Selbstcheck | KEEP | SKILL.md#VERBOTEN | eigener Punkt | | ✅ |
| R092 | SKILL.md#VERBOTEN (Z. 324) | Bausteine kopieren, Theme von Hand, Abnahme ohne Verlauf | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| N001 | – | Einzelheiten aus ablauf.md und html.md lesen, sobald ihr Schritt dran ist (einmal je Sitzung); Sitemap und Seitenliste weiter vor jedem Mockup | NEW | SKILL.md#Workflow | wie bei code-erstellen | | ✅ |

## DROP-Gruppen

keine

## Verweise von außen

| Stelle | Verweis | Was passiert |
|---|---|---|
| skills/mockup-erstellen/references/seitenliste.md (Z. 162) | `../SKILL.md#Standalone-fähig` | mitgeändert: `html.md#Standalone-fähig` |
| skills/mockup-erstellen/references/seitenliste.md (Z. 210) | `../SKILL.md#Abnahme festhalten` | bleibt gültig |
| skills/mockup-erstellen/references/sitemap.md (Z. 4) | `SKILL.md`, Workflow und HTML-Regeln | mitgeändert: „`SKILL.md` und `html.md`“ |
| skills/mockup-erstellen/references/sitemap.md (Z. 265) | `SKILL.md`, Abschnitt „Workflow“ | bleibt gültig |
| skills/mockup-erstellen/references/beispiele.md (Z. 4) | `../SKILL.md#Voraussetzung: Skill-Profil` | mitgeändert: `ablauf.md#Ohne Skill-Profil` |
| README.md (Z. 646) | references-Liste | mitgeändert |
| skills/code-erstellen (Mockup-Hook) | Abnahme festhalten | bleibt gültig |

## Prüfung

- **Größe:** SKILL.md 324 → 192 Zeilen; Körper 19.404 → 13.148 Zeichen (≈ 5.500 → ≈ 3.750 Tokens je Ladung, −32 %).
  Neu in references: ablauf.md, html.md.
- **Gutachten (work:gutachter, 07.12.2026):** ein mittlerer Befund (HTML-Regeln erst nach der Vorschau erreichbar →
  Schritt „HTML-Regeln“ vor die Vorschau, „vor dem ersten Entwurf lesen“) und kleinere: Bedingung bei „Felder fehlen“
  wieder eingesetzt; tote Pfade und onclick-Selbstcheck wieder als eigene, allgemeine VERBOTEN-Punkte; N001 nimmt
  Sitemap und Seitenliste („vor jedem Mockup“) aus; Rückfall-Tabelle um die sechs Seitenlisten-Felder ergänzt;
  Seitenlisten-Felder als „keine Pflichtfelder“ gekennzeichnet; beispiele.md verweist auf ablauf.md#Ohne Skill-Profil;
  README-Liste ergänzt. Alle nachgeprüft und behoben.
- **Alt→Neu:** 92 IDs mit Zustand; Neu-Orte vom Gutachter nachgelesen. **Neu→Alt:** neu nur N001.
- **Prüfskript:** `tools/validate-skills.ps1` per GitHub Actions nach dem Push von bd4a372: grün.
- **Routing-Eval** (`--tag mockup-erstellen`, 3 Läufe, 07.12.2026): 24 Fälle, alle 1.00 / 100 %; dazu die 4 neuen Fälle aus v0.78.4; Report
  `quality/evals/results/2026-12-07T23-05-12-348Z/`.
