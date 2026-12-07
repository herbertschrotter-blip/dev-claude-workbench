# Abläufe im Detail

Gehört zu `../SKILL.md#Modi`. Hier stehen die Auswahlfragen, was ohne Skill-Profil gilt, die Vorlage für Schema-Regeln
und die Schritte von Projekt-Init, Neue Doc und Doc umbauen.

## Inhalt

- Auswahlfragen
- Ohne Skill-Profil
- Schema-, Config- und Datenänderungen
- Projekt-Init
- Neue Doc
- Doc umbauen

## Auswahlfragen

| Situation | Optionen |
|-----------|----------|
| Modus-Auswahl bei Unsicherheit | Modusnamen als Optionen: Projekt-Init, Router nachziehen, Begleit-Docs, Doku pflegen, Neue Doc oder Umbau, Sitzungsabschluss |
| Befund beim Prüfen nach dem Schreiben mit mehreren Lösungen | Befund je Option: Doc anpassen, Quelle anpassen, Ignorieren mit Begründung |
| Sitzungsabschluss: Aufgabe fertig oder offen? | fertig, offen (Rest bei den offenen Punkten), blockiert (Befund) |
| Doc umbauen: Inhalt passt in kein Kapitel | Eigenes Kapitel am Ende, Vorhandenes Kapitel erweitern, Abbrechen |
| Doku-Hinweis nach Code-Änderung | Jetzt pflegen, Später als Task anlegen, Ignorieren |
| Schema-/DB-Änderung dokumentieren | "Mit Reset-Anweisung", "Mit Migrations-Kapitel (User will explizit)", "Abbrechen" |

Prosa-Fragen nur, wenn eines davon zutrifft:
- offene Frage ohne feste Optionen (z.B. Projektname, Modulname, Freitext-Beschreibung)
- der User hat eine Präferenz signalisiert
- Freitext-Input ist nötig

## Ohne Skill-Profil

1. **Rückfall:** Fehlt der Abschnitt `## Skill-Profil`, das ältere `## Doku-Profil` der `CLAUDE.md` mit den Feldern
   unten (die Doku-Checkliste steht dort im `## Commit-Profil`). Die Spalte „Skill-Profil“ nennt das Feld, das es
   ersetzt.

   | Feld | Skill-Profil | Bedeutung |
   |------|--------------|-----------|
   | Doc-Standard | `Doku.Standard` | Regelwerk für Aufbau und Validierung |
   | Router / Index | `Doku.Router` | Wo steht, welche Doc wofür |
   | Pflicht-Docs | `Doku.Pflichtdokumente` | Dateien mit Pfad (ersetzt die alte Pfadtabelle) |
   | Doc-Typen + Vorlagen | `Doku.Standard` | Was neu angelegt wird und wie |
   | Validierung | `Doku.Validierungsregeln` | Was nach dem Schreiben geprüft wird |
   | Frühphasen-Regel | – (Regel im Router oder Standard des Projekts) | Regeln für Schema-, Config- und Datenänderungen |
   | Advisory | `Commit.Doku-Check` | Doku-Folgen nach Code-Änderung |
   | Sitzungsabschluss | `Doku.Sitzungsabschluss` | Was am Ende jeder Sitzung zu tun ist |
   | Commit-Modul | `Commit.Module` | Modulname für Doku-Commits |

2. **Fehlt beides:** Router und Standard des Repos nehmen, soweit vorhanden
   ([beispiele.md](beispiele.md#rückfall-ohne-profil-bpm)). Was dann noch fehlt, per Auswahlfrage nach
   `docs/skill-profile-v1.md`, Abschnitt „Fehlende Werte“: Profil ergänzen (Vorschlag aus dem Repo) / Wert einmalig nennen / Abbrechen. Nie raten.

**Branch ohne Skill-Profil:** ein in dieser Sitzung schon bekannter Branch; sonst mit Shell `git branch --show-current`;
nennt ein älteres Profil der `CLAUDE.md` einen Pflicht-Branch und der aktuelle weicht ab → Auswahlfrage. Ohne Shell und
unbekannt: die Branches über die GitHub-API auflisten und per Auswahlfrage wählen lassen (Optionen = Branch-Namen).

**Push ohne Push-Policy (kein Skill-Profil):** Commit ja, Push nur nach Auswahlfrage (pushen / nicht pushen).

## Schema-, Config- und Datenänderungen

Werte zweier Projekte: [beispiele.md](beispiele.md#schema--und-datenänderungen).

**Frühphase: Reset statt Migration.** Solange das Projekt die Frühphase führt, beschreibt eine Doc (z. B. Schema-Doc,
ADR, Konzept-Doc) eine Schema-Änderung nicht als „Migration von Schema vN auf vN+1“ mit Änderungsschritten, sondern so:

> Schema-Änderung von N auf N+1 (Frühphase, keine Migration):
> Betroffene Datei(en): <Datei>
> Aktion: User löscht <Datei> → die App erstellt sie beim nächsten Start neu mit Schema vN+1.

Gleiches gilt für Config-Dateien (z. B. JSON-Configs): betroffene Datei nennen, User löscht sie, App erstellt sie neu.
Ausnahme: Der User sagt ausdrücklich „Migration dokumentieren“, oder die Regel ist im Projekt offiziell aufgehoben.

**Abweichung nur mit freigegebenem Eintrag.** Verlangt das Projekt für jede gewollte Abweichung von einem
Referenzverhalten einen freigegebenen Eintrag (z. B. in einem Register am Entscheidungs-Ort), ist eine Abweichung ohne
Eintrag ein Fehler.

## Projekt-Init

1. Grundinfos sammeln (Projektname, Tech-Stack, Repo, DB?, Aufgabenquelle, Auslieferung)
2. Repo scannen
3. **Bereich Doku des Skill-Profils in der CLAUDE.md anlegen** (Felder in `../SKILL.md#Voraussetzung: Skill-Profil`).
   Fehlt das Skill-Profil ganz, richtet es projekt-anlegen ein (Abschnitt „Bestehendes Repo einrichten“); doc-pflege
   ergänzt danach den Bereich Doku
4. Standard-Doc-Set laut Profil generieren
5. Korrekte Vorlagen des Profils
6. Invarianten-Check (Abschnitt „Neue Doc“)
7. Paket dem User vorlegen

## Neue Doc

1. Vorlage für den Doc-Typ aus `Doku.Standard` laden
2. Router laden → verwandte Docs identifizieren
3. Kurzfassungen verwandter Docs (z. B. Quickload) lesen → fachliche Invarianten sammeln
4. Doc nach der Vorlage des Standards erstellen (z. B. Frontmatter, Quickload, Kapitelstruktur)
5. Invarianten-Check durchführen – jede Antwort an den Ort, den der Standard dafür vorsieht:

```
📋 Invarianten-Check:
- Gibt es fachliche Regeln die bei JEDER Änderung gelten?
- Welche Kapitel müssen IMMER gelesen werden?
- Gibt es Abhängigkeiten zu anderen Modulen?
```

6. Router-Eintrag vorschlagen

## Doc umbauen

1. Vorlage für den Doc-Typ aus dem Profil laden
2. Bestehende Doc komplett laden
3. Inhalt auf die Standard-Kapitel mappen
4. Pflichtteile der Vorlage (z. B. Frontmatter, Quickload) ergänzen oder aktualisieren
5. Invarianten-Check (Abschnitt „Neue Doc“)
6. Vollständigkeits-Check gegen das Original; bei einer langen Doc in Claude Code zusätzlich ein `work:gutachter`, der
   Original und Umbau unabhängig abgleicht und fehlende Inhalte meldet

Die Refactoring-Invariante steht in `../SKILL.md#Neue Doc oder Umbau`.
