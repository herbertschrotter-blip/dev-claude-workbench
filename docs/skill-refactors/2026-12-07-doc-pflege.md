# Regel-Inventar: doc-pflege (07.12.2026)

- **Skill:** doc-pflege, Stand vor dem Umbau v0.78.4 (SKILL.md 403 Zeilen, Körper 383 Zeilen, 19.703 Zeichen
  ≈ 5.600 Tokens)
- **Anlass:** Herbert, Übergabe vom 07.12.2026 und Auftrag „mach alles“. Ausgangswert und Messgröße wie in
  `2026-12-07-code-erstellen.md`; doc-pflege: 71 Ladungen × ≈ 5.600 Tokens ≈ 0,4 Mio. Tokens. Description unverändert.
- **Ohne DROP:** keine Regel fällt weg; verschoben, zusammengelegt, neu gefasst.
- **Quellen:** `skills/doc-pflege/SKILL.md`; `references/beispiele.md`, `cowork.md` (unverändert)

## Zielstruktur

- `SKILL.md`: Zweck mit Tabelle Fall → Reference, Vorrang / Delegation, Grundsätze, Voraussetzung: Skill-Profil (mit
  Docs lesen), Projektregeln für Schema-, Config- und Datenänderungen (Kurzform), Doku-Hinweise nach Code-Änderungen
  (Kurzform mit Format), Modi (Projekt-Init kurz, Router nachziehen, Begleit-Docs, Doku pflegen, Neue Doc oder Umbau mit
  Refactoring-Invariante, Sitzungsabschluss vollständig), Prüfen nach dem Schreiben, Ausgabeformat, VERBOTEN.
  Überschriften, auf die andere Dateien zeigen, bleiben („Grundsätze“, „Voraussetzung: Skill-Profil“, „Doku pflegen“,
  „Sitzungsabschluss“, „Doku-Hinweise nach Code-Änderungen“, „Prüfen nach dem Schreiben“).
- `references/ablauf.md` (neu): Auswahlfragen, Ohne Skill-Profil, Schema-, Config- und Datenänderungen (Vorlage),
  Projekt-Init, Neue Doc, Doc umbauen
- `references/doku-hinweise.md` (neu): Quelle der Checkliste, typische Fälle, nicht auslösen bei

## Inventar

| ID | Alt-Ort | Regelkern | Zustand | Neu-Ort | Bezug | Freigabe | Prüfung |
|---|---|---|---|---|---|---|---|
| R001 | SKILL.md#Frontmatter | Description | KEEP | SKILL.md#Frontmatter | | | ✅ |
| R002 | SKILL.md#Zweck (Z. 26) | Zweck, Prüfung ohne Auftrag = audit, Werte aus Profil, Projekt-Init, Vorlagen erzwingen | KEEP | SKILL.md#Zweck | | | ✅ |
| R003 | SKILL.md#Zweck (Z. 32) | Beispielwerte; für jedes Projekt nur sein Profil | MOVE | SKILL.md#Zweck | Tabellenzeile | | ✅ |
| R004 | SKILL.md#Vorrang (Z. 39) | bei anderer Hauptabsicht delegieren | KEEP | SKILL.md#Vorrang / Delegation an andere Skills | | | ✅ |
| R005 | SKILL.md#Vorrang (Z. 45–49) | fünf Tabellenzeilen | KEEP | SKILL.md#Vorrang / Delegation an andere Skills | | | ✅ |
| R006 | SKILL.md#Vorrang (Z. 51) | hier bleibt echte Doc-Arbeit (Liste) | KEEP | SKILL.md#Vorrang / Delegation an andere Skills | | | ✅ |
| R007 | SKILL.md#Vorrang (Z. 55) | Doku-Hinweise anderer Skills sind kein Auslöser; Nutzer entscheidet ausdrücklich | KEEP | SKILL.md#Vorrang / Delegation an andere Skills | | | ✅ |
| R008 | SKILL.md#Grundsätze (Z. 66) | Auswahlfrage bei offener Entscheidung | KEEP | SKILL.md#Grundsätze | | | ✅ |
| R009 | SKILL.md#Grundsätze (Z. 69–76) | Tabelle typischer Auswahlfragen (6) | MOVE | references/ablauf.md#Auswahlfragen | | | ✅ |
| R010 | SKILL.md#Grundsätze (Z. 78) | Prosa-Fragen nur ohne feste Optionen, bei Präferenz, Freitext (je einer reicht) | MOVE | references/ablauf.md#Auswahlfragen | | | ✅ |
| R011 | SKILL.md#Grundsätze (Z. 82) | Branch nach Branch-Policy | KEEP | SKILL.md#Grundsätze | | | ✅ |
| R012 | SKILL.md#Grundsätze (Z. 84) | Branch ohne Profil (bekannt, Shell, Pflicht-Branch, GitHub-API) | MOVE | references/ablauf.md#Ohne Skill-Profil | | | ✅ |
| R013 | SKILL.md#Grundsätze (Z. 87) | nie automatisch Branch annehmen | KEEP | SKILL.md#Grundsätze | | | ✅ |
| R014 | SKILL.md#Grundsätze (Z. 89–92) | Push-Policy (drei Fälle) | KEEP | SKILL.md#Grundsätze | | | ✅ |
| R015 | SKILL.md#Grundsätze (Z. 94) | ohne Push-Policy: Commit, Push nach Auswahlfrage | KEEP | SKILL.md#Grundsätze | auch ablauf.md | | ✅ |
| R016 | SKILL.md#Arbeitsverzeichnis (Z. 100) | Pflicht bei Dateizugriff: Claude Code Repo-Wurzel; Cowork → cowork.md | MOVE | SKILL.md#Grundsätze | | | ✅ |
| R017 | SKILL.md#Voraussetzung (Z. 107) | Werte aus Skill-Profil; Cowork → cowork.md | KEEP | SKILL.md#Voraussetzung: Skill-Profil | | | ✅ |
| R018 | SKILL.md#Voraussetzung (Z. 110–122) | Feldtabelle (11 Zeilen) | KEEP | SKILL.md#Voraussetzung: Skill-Profil | | | ✅ |
| R019 | SKILL.md#Voraussetzung (Z. 124) | none gültig; Pflichtfeld fehlt → Fehlende Werte | KEEP | SKILL.md#Voraussetzung: Skill-Profil | | | ✅ |
| R020 | SKILL.md#Voraussetzung (Z. 126–139) | Rückfall älteres Doku-Profil mit Tabelle | MOVE | references/ablauf.md#Ohne Skill-Profil | | | ✅ |
| R021 | SKILL.md#Voraussetzung (Z. 141) | fehlt beides: Router/Standard, Auswahlfrage, nie raten | MOVE | references/ablauf.md#Ohne Skill-Profil | „nie raten“ auch in SKILL.md | | ✅ |
| R022 | SKILL.md#Doc-Laderegel (Z. 149) | Docs nach Ladereihenfolge des Standards/Routers | REWRITE | SKILL.md#Voraussetzung: Skill-Profil | als Absatz „Docs lesen“ | | ✅ sinngemäß |
| R023 | SKILL.md#Projektregeln (Z. 156) | Projektregel für Schema/Config/Daten gilt für jede solche Doku | KEEP | SKILL.md#Projektregeln für Schema-, Config- und Datenänderungen | | | ✅ |
| R024 | SKILL.md#Projektregeln (Z. 160–169) | Frühphase: Reset statt Migration, Vorlage, Config gleich | REWRITE | SKILL.md#Projektregeln für Schema-, Config- und Datenänderungen | Kurzform; Vorlage wörtlich in ablauf.md | | ✅ sinngemäß |
| R025 | SKILL.md#Projektregeln (Z. 171) | Ausnahme: User sagt „Migration dokumentieren“ oder Regel aufgehoben | KEEP | SKILL.md#Projektregeln für Schema-, Config- und Datenänderungen | | | ✅ |
| R026 | SKILL.md#Projektregeln (Z. 173) | Abweichung nur mit freigegebenem Eintrag | KEEP | SKILL.md#Projektregeln für Schema-, Config- und Datenänderungen | | | ✅ |
| R027 | SKILL.md#Doku-Hinweise (Z. 181) | kein Trigger, kein Modus; passive Nachlauf-Checkliste | REWRITE | SKILL.md#Doku-Hinweise nach Code-Änderungen | knapper | | ✅ sinngemäß |
| R028 | SKILL.md#Doku-Hinweise (Z. 188) | DocMaintenanceHints von code-erstellen übernehmen | KEEP | SKILL.md#Doku-Hinweise nach Code-Änderungen | | | ✅ |
| R029 | SKILL.md#Doku-Hinweise (Z. 189) | nach doc-relevanten Änderungen kurze Merkliste, nicht trivial, Fluss nicht unterbrechen | KEEP | SKILL.md#Doku-Hinweise nach Code-Änderungen | | | ✅ |
| R030 | SKILL.md#Quelle der Checkliste (Z. 194) | Quelle Commit.Doku-Check, keine eigene Liste | KEEP | SKILL.md#Doku-Hinweise nach Code-Änderungen | Einzelheiten in doku-hinweise.md | | ✅ |
| R031 | SKILL.md#Typische Fälle (Z. 200) | sieben typische Fälle | MOVE | references/doku-hinweise.md#Typische Fälle (Change-Class-basiert) | Kurzform in SKILL.md | | ✅ |
| R032 | SKILL.md#NICHT triggern (Z. 211) | sechs Fälle ohne Hinweis | MOVE | references/doku-hinweise.md#Nicht auslösen bei | | | ✅ |
| R033 | SKILL.md#Format (Z. 220) | Format `📝 Doc-Hinweis`, nur zutreffende Punkte, User entscheidet | KEEP | SKILL.md#Doku-Hinweise nach Code-Änderungen | | | ✅ |
| R034 | SKILL.md#Modi (Z. 233) | Beispielwerte je Modus | KEEP | SKILL.md#Modi | | | ✅ |
| R035 | SKILL.md#Projekt-Init (Z. 237) | Wann | KEEP | SKILL.md#Projekt-Init | | | ✅ |
| R036 | SKILL.md#Projekt-Init (Z. 240–247) | sieben Schritte, Profil fehlt → projekt-anlegen | MOVE | references/ablauf.md#Projekt-Init | Kurzform in SKILL.md | | ✅ |
| R037 | SKILL.md#Router nachziehen (Z. 253) | Wann; Router laden, Eintrag nachziehen | KEEP | SKILL.md#Router nachziehen | | | ✅ |
| R038 | SKILL.md#Begleit-Docs (Z. 261) | Wann; Doku-Check → Pflicht-Docs | KEEP | SKILL.md#Begleit-Docs | | | ✅ |
| R039 | SKILL.md#Doku pflegen (Z. 269) | Wann; alle Pflicht-Docs, Audit-Befunde; danach prüfen | KEEP | SKILL.md#Doku pflegen | | | ✅ |
| R040 | SKILL.md#Doku pflegen (Z. 275) | mit Agenten: erkunder suchen, Sitzung schreibt, nachlesen | KEEP | SKILL.md#Doku pflegen | | | ✅ |
| R041 | SKILL.md#Neue Doc oder Umbau (Z. 283) | Wann; danach prüfen | KEEP | SKILL.md#Neue Doc oder Umbau | | | ✅ |
| R042 | SKILL.md#Neue Doc (Z. 291–304) | sechs Schritte mit Invarianten-Check-Vorlage | MOVE | references/ablauf.md#Neue Doc | Kurzform in SKILL.md | | ✅ |
| R043 | SKILL.md#Doc umbauen (Z. 308–314) | sechs Schritte, gutachter bei langer Doc | MOVE | references/ablauf.md#Doc umbauen | Kurzform in SKILL.md | | ✅ |
| R044 | SKILL.md#Refactoring-Invariante (Z. 316–321) | nichts löschen/kürzen, eigenes Kapitel, Abschnitt-Prüfung, im Zweifel Kapitel zu viel | KEEP | SKILL.md#Neue Doc oder Umbau | | | ✅ |
| R045 | SKILL.md#Refactoring-Invariante (Z. 323) | VERBOTEN: beim Refactoring weglassen/kürzen | MOVE | SKILL.md#VERBOTEN | | | ✅ |
| R046 | SKILL.md#Sitzungsabschluss (Z. 329) | Wann; ersetzt nicht chat-wechsel | KEEP | SKILL.md#Sitzungsabschluss | | | ✅ |
| R047 | SKILL.md#Sitzungsabschluss (Z. 333–346) | sieben Schritte | KEEP | SKILL.md#Sitzungsabschluss | | | ✅ |
| R048 | SKILL.md#Sitzungsabschluss (Z. 348) | VERBOTEN: uncommittet beenden, fertig ohne Tests/Commit, offene Punkte nur im Chat | MOVE | SKILL.md#VERBOTEN | | | ✅ |
| R049 | SKILL.md#Prüfen nach dem Schreiben (Z. 355–363) | Prüfregeln, Befunde, nichts still korrigieren, Prüfung ohne Auftrag = audit | KEEP | SKILL.md#Prüfen nach dem Schreiben | | | ✅ |
| R050 | SKILL.md#Ausgabeformat (Z. 369–372) | direkt ändern, Vorlage, Commit-Format | KEEP | SKILL.md#Ausgabeformat | | | ✅ |
| R051 | SKILL.md#References (Z. 378) | Liste der references | MOVE | SKILL.md#Zweck | Tabelle | | ✅ |
| R052 | SKILL.md#VERBOTEN (Z. 386) | frei inferieren, welche Docs | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R053 | SKILL.md#VERBOTEN (Z. 387–388) | Pflichtteile, Vorlage | KEEP | SKILL.md#VERBOTEN | eine Zeile mit R058 | | ✅ |
| R054 | SKILL.md#VERBOTEN (Z. 389–390) | Doku-Hinweise trivial / interruptiv | KEEP | SKILL.md#VERBOTEN | eine Zeile | | ✅ |
| R055 | SKILL.md#VERBOTEN (Z. 391) | Ladereihenfolge ignorieren | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R056 | SKILL.md#VERBOTEN (Z. 393) | Branch automatisch | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R057 | SKILL.md#VERBOTEN (Z. 394) | Prosa-Fragen | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R058 | SKILL.md#VERBOTEN (Z. 392) | Invarianten-Check überspringen | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R059 | SKILL.md#VERBOTEN (Z. 395) | Projektregel Schema ohne Freigabe umgehen | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R060 | SKILL.md#VERBOTEN (Z. 397) | Statusliste fertig ohne Tests/Commit | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R061 | SKILL.md#VERBOTEN (Z. 398) | Pfade anderer Projekte | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R062 | SKILL.md#VERBOTEN (Z. 399) | ohne Sitzungsabschluss beenden | KEEP | SKILL.md#VERBOTEN | mit R048 | | ✅ |
| R063 | SKILL.md#VERBOTEN (Z. 400) | erzeugte Doku von Hand ändern | KEEP | SKILL.md#VERBOTEN | | | ✅ |
| R064 | SKILL.md#VERBOTEN (Z. 402) | Docs von Agenten schreiben lassen | KEEP | SKILL.md#VERBOTEN | | | ✅ |

## DROP-Gruppen

keine

## Verweise von außen

| Stelle | Verweis | Was passiert |
|---|---|---|
| skills/audit/SKILL.md (Z. 391) | doc-pflege, Abschnitt „Doku pflegen“ | bleibt gültig |
| skills/chat-wechsel/SKILL.md (Z. 20, 156, 205, 214) | doc-pflege, Sitzungsabschluss | bleibt gültig |
| skills/chatgpt-review/SKILL.md (Z. 324) | doc-pflege, „Neue Doc“ und „Begleit-Docs“ | gültig: „Begleit-Docs“ ist Überschrift in SKILL.md, „Neue Doc“ Teil von „Neue Doc oder Umbau“ und Überschrift in references/ablauf.md |
| skills/doc-pflege/references/cowork.md (Z. 17) | `../SKILL.md#Grundsätze` | bleibt gültig |
| skills/doc-pflege/references/beispiele.md (Z. 3) | `../SKILL.md#Voraussetzung: Skill-Profil` | bleibt gültig |
| README.md | references-Liste | mitgeändert |

## Prüfung

- **Größe:** SKILL.md 403 → 236 Zeilen; Körper 19.703 → 14.396 Zeichen (≈ 5.600 → ≈ 4.100 Tokens je Ladung, −27 %).
- **Gutachten (work:gutachter, 07.12.2026):** kein harter Regelverlust, ein mittlerer Befund (Prosa-Fragen: „oder“ als
  Liste wiederhergestellt) und kleinere: Satz „Auftrag steht ausschließlich in der Description“ zurück; Auswahlfragen
  bei Doku-Hinweis und Befund nach dem Schreiben direkt im Abschnitt; „(kein Skill-Profil)“ bei Push ohne Policy;
  „für ihren Bereich“ im VERBOTEN; „von einem Referenzverhalten“; Fundstelle von „Fehlende Werte“; „Pflicht bei
  Dateizugriff“; „Nur wenn … echte Doc-Arbeit“. Alle nachgeprüft und behoben.
- **Alt→Neu:** 64 IDs mit Zustand; Neu-Orte vom Gutachter nachgelesen. **Neu→Alt:** keine neue Regel mit Wirkung.
- **Prüfskript:** `tools/validate-skills.ps1` per GitHub Actions nach dem Push von ddd653f: grün.
- **Routing-Eval** (`--tag doc-pflege`, 3 Läufe, 07.12.2026): 26 Fälle, alle 1.00 / 100 %; Report
  `quality/evals/results/2026-12-07T23-06-57-330Z/`.
