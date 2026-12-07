---
name: doc-pflege
description: >
  Schreibt, ändert und korrigiert Projektdokumentation nach dem Skill-Profil
  des Repos: legt neue Docs nach der Vorlage des Projekts an (z. B. ADR,
  Konzept, README, CHANGELOG, BACKLOG), aktualisiert
  Frontmatter, Quickload, Router-Einträge, Statuslisten und
  Übergabe-Dokumente, behebt kaputte Links, veraltete Kapitel und Befunde aus
  einem Audit und macht den Sitzungsabschluss im Repo. Use when users want to
  schreiben, erstellen, pflegen, aktualisieren, anlegen, formulieren,
  dokumentieren, ergänzen, korrigieren, umbauen, or refactoren documentation
  or concepts („Konzept für X“) —
  including bug fixes in docs (typos, broken links, outdated chapters),
  fixing audit findings, structural refactoring of existing docs, and the
  Sitzungsabschluss in the docs. Do not trigger for read-only checks
  or validation without changes (audit), code implementation, automatic
  post-change doc hints, mockup approvals (mockup-erstellen), ChatGPT review
  rounds (chatgpt-review), or generic
  project discussion without an explicit doc request.
---

# Doc-Pflege — Dokumentations-Skill

## Zweck

Schreibt, ändert und korrigiert Projektdokumentation, behebt Befunde aus einem Audit und macht den Sitzungsabschluss im
Repo; eine Prüfung ohne Änderungsauftrag macht audit. Welche Docs es gibt, wie sie aufgebaut sind und was geprüft wird,
steht im **Skill-Profil** des Projekts, Bereich Doku. Initialisiert neue Projekte mit dem Standard-Doc-Set des Profils
und erzwingt die Vorlagen des Profils bei neuen Docs.

| Fall | Reference |
|------|-----------|
| Auswahlfragen, ohne Skill-Profil, Schema-Regeln, Projekt-Init, Neue Doc, Doc umbauen | [references/ablauf.md](references/ablauf.md) |
| Doku-Hinweise nach Code-Änderungen: Quelle, typische Fälle, wann nicht | [references/doku-hinweise.md](references/doku-hinweise.md) |
| Werte zweier Projekte (Vorlagen, Router, Orte, Pfade, Modi, Commit); für jedes Projekt gilt nur sein eigenes Profil | [references/beispiele.md](references/beispiele.md) |
| Cowork-Chat (Profil lesen, Arbeitsverzeichnis, Shell, Dateien ändern) | [references/cowork.md](references/cowork.md) |

## Vorrang / Delegation an andere Skills

Ist die Hauptabsicht Code, Tasks, eine reine Prüfung oder etwas anderes, nicht hier weiterarbeiten, sondern delegieren:

| Hauptabsicht | Zuständiger Skill |
|--------------|-------------------|
| Code schreiben oder ändern (Services, ViewModels, Logik) | **code-erstellen** |
| UI-Entwurf als HTML-Mockup | **mockup-erstellen** |
| Commit-Befehl, Commit-Message, Version-Bump | **git-commit-helper** |
| ClickUp-Task anlegen, updaten, schließen | **tracker** |
| Prüfen oder validieren ohne Änderung (read-only): Konsistenz Code ↔ Docs, Frontmatter, Quickload, Router, Statuslisten | **audit** |

Nur wenn die Hauptabsicht echte Doc-Arbeit ist, bleibt doc-pflege zuständig: neue Doc erstellen, bestehende Doc refactoren, Frontmatter/Quickload ergänzen oder
korrigieren, ADR schreiben, Router-Einträge pflegen, Befunde aus einem Audit beheben, Sitzungsabschluss. Doku-Hinweise,
die code-erstellen oder git-commit-helper nach einer Code-Änderung ausgeben, lösen doc-pflege nicht aus; der Nutzer
entscheidet ausdrücklich („pflege jetzt die Doku“), bevor doc-pflege übernimmt.

## Grundsätze

- **Fragen nur bei offener Entscheidung** – wenn nach Auftrag, Skill-Profil, Regel und Kontext wirklich etwas offen
  ist –, dann als Auswahlfrage mit dem Frage-Werkzeug der Umgebung. Typische Stellen:
  [references/ablauf.md](references/ablauf.md#auswahlfragen).
- **Branch** nach der Branch-Policy des Skill-Profils: `current` → der aktuelle Branch aus der Shell
  (`git branch --show-current`); `fixed:<branch>` → der aktuelle muss dieser sein, sonst Auswahlfrage (wechseln /
  abbrechen). Ohne Shell gilt bei `fixed:<branch>` dieser Branch, bei `current` eine Auswahlfrage. Ohne Skill-Profil:
  [references/ablauf.md](references/ablauf.md#ohne-skill-profil). Nie automatisch einen Branch annehmen.
- **Push** nach der Push-Policy (betrifft den Commit im Sitzungsabschluss): `user-only` → kein Push, der User pusht
  selbst; `allowed` → nur, wenn der User es ausdrücklich will; `required-after-commit` oder `required-at-session-end` →
  Push nach dem Commit. Ohne Push-Policy (kein Skill-Profil): Commit ja, Push nur nach Auswahlfrage.
- **Arbeitsverzeichnis** (Pflicht bei Dateizugriff) ist in Claude Code die Repo-Wurzel der Sitzung (`git rev-parse --show-toplevel`); im
  Cowork-Chat [references/cowork.md](references/cowork.md#arbeitsverzeichnis).

## Voraussetzung: Skill-Profil

Die Werte kommen aus dem Skill-Profil der `CLAUDE.md` (Spezifikation `docs/skill-profile-v1.md` im Skill-Repo; im
Cowork-Chat: [references/cowork.md](references/cowork.md#skill-profil-und-docs-lesen)):

| Feld | Wofür | Pflicht |
|------|-------|---------|
| Grundfelder (`Profil-Version`, `Projekt-ID`, `Repo`, `Branch-Policy`) | Repo und Branch | ja |
| `Doku.Router` | wo steht, welche Doc wofür (Router nachziehen, Neue Doc) | ja |
| `Doku.Standard` | Regelwerk für Aufbau, Vorlagen je Doc-Typ, Ladereihenfolge | ja |
| `Doku.Entscheidungs-Ort` | Befunde und Entscheidungen (Sitzungsabschluss) | ja |
| `Commit.Push-Policy` | Push im Sitzungsabschluss | wenn der Sitzungsabschluss committet |
| `Doku.Pflichtdokumente` | Dateien mit Pfad (Doku pflegen, Begleit-Docs) | wo gesetzt |
| `Doku.Validierungsregeln` | Prüfen nach dem Schreiben | wo gesetzt |
| `Doku.Sitzungsabschluss` | Orte für Statusliste, Stand, offene Punkte; ob am Ende jeder Sitzung Pflicht | wo gesetzt |
| `Commit.Doku-Check` | Doku-Hinweise nach Code-Änderungen, Begleit-Docs | wo gesetzt |
| `Commit.Format`, `Commit.Module` | Doku-Commits | wo gesetzt |
| `Mockup.Seitenliste`, `Mockup.Datenliste` | erzeugte Doku: Quelldatei und Befehl; Sitzungsabschluss | wo gesetzt |

`none` ist gültig: der Teil entfällt. Fehlt ein Pflichtfeld oder steht es auf `fehlt`: genau dieses Feld nennen und
nach `docs/skill-profile-v1.md`, Abschnitt „Fehlende Werte“, fragen. Kein Skill-Profil (älteres `## Doku-Profil`, nur
Router und Standard): [references/ablauf.md](references/ablauf.md#ohne-skill-profil); nie raten.

**Docs lesen** nach der Ladereihenfolge des Standards bzw. Routers (`Doku.Standard`, `Doku.Router`); Beispiele:
[references/beispiele.md](references/beispiele.md#doc-laderegel).

## Projektregeln für Schema-, Config- und Datenänderungen

Führt der Router oder der Standard des Projekts eine Regel, wie Schema-, Config- oder Datenänderungen dokumentiert
werden, gilt sie für jede Doku solcher Änderungen. Zwei Arten kommen vor:
- **Frühphase: Reset statt Migration:** statt eines Migrations-Kapitels eine Reset-Anweisung (betroffene Datei, User
  löscht sie, App legt sie neu an); Ausnahme nur, wenn der User ausdrücklich „Migration dokumentieren“ sagt oder die
  Regel im Projekt aufgehoben ist.
- **Abweichung nur mit freigegebenem Eintrag:** Verlangt das Projekt für jede gewollte Abweichung von einem
  Referenzverhalten einen freigegebenen Eintrag (z. B. Register am Entscheidungs-Ort), ist eine Abweichung ohne Eintrag
  ein Fehler.

Vorlage und Einzelheiten: [references/ablauf.md](references/ablauf.md#schema--config--und-datenänderungen).

## Doku-Hinweise nach Code-Änderungen

Kein Auslöser und kein Modus: eine Nachlauf-Checkliste, die andere Skills (code-erstellen, git-commit-helper) nach
einer Änderung passiv nutzen; doc-pflege wird dadurch nicht aktiv – der Auftrag für doc-pflege steht ausschließlich in
der Description. Quelle ist `Commit.Doku-Check`, keine eigene Liste.

- Hat code-erstellen Doku-Hinweise (DocMaintenanceHints) ausgegeben: sie übernehmen und als Hinweise ausgeben.
- Nach doc-relevanten Änderungen (neue Tabelle, Entscheidung, Entry-Point, Modul, Abhängigkeit, Doc, Bauschritt) eine
  kurze Merkliste am Ende der Antwort – nicht bei trivialen Änderungen und ohne den Arbeitsfluss zu unterbrechen.
  Typische Fälle und wann nicht: [references/doku-hinweise.md](references/doku-hinweise.md).
- Will der User darauf reagieren: Auswahlfrage „Jetzt pflegen / Später als Task anlegen / Ignorieren“.
- Format, nur zutreffende Punkte, keine Checkliste mit leeren Punkten; der User entscheidet, ob und wann gepflegt wird:

```
📝 Doc-Hinweis: [<Doc> — <was sich geändert hat>]
```

## Modi

Werte zweier Projekte zu jedem Modus: [references/beispiele.md](references/beispiele.md). Schritte von Projekt-Init,
Neue Doc und Doc umbauen liest Claude in [references/ablauf.md](references/ablauf.md), sobald der Modus dran ist.

### Projekt-Init

**Wann:** „neues Projekt“, „init projekt“, kein Bereich Doku im Profil und kein Router vorhanden. Grundinfos sammeln,
Repo scannen, den Bereich Doku des Skill-Profils anlegen (fehlt das Profil ganz, richtet es projekt-anlegen ein),
Standard-Doc-Set mit den Vorlagen des Profils, Invarianten-Check, Paket vorlegen:
[references/ablauf.md](references/ablauf.md#projekt-init).

### Router nachziehen

**Wann:** neues Doc, Doc umbenannt, neuer Code-Entry-Point. Router aus `Doku.Router` laden und den Eintrag nachziehen.

### Begleit-Docs

**Wann:** neue Tabelle, Feature, Architekturentscheidung, Abhängigkeit, neue Entität. `Commit.Doku-Check` → betroffene
Pflicht-Docs ändern.

### Doku pflegen

**Wann:** „pflege die Doku“, „aktualisiere alles“, Doku-Fehler beheben (Tippfehler, kaputte Links, veraltete Kapitel)
oder Befunde aus einem Audit beheben.

Alle Pflicht-Docs (`Doku.Pflichtdokumente`) durchgehen und nachziehen, was nicht mehr stimmt; übergebene Audit-Befunde
als Aufgabenliste abarbeiten. Danach die geänderten Docs prüfen (Abschnitt „Prüfen nach dem Schreiben“).

**Mit Agenten (Claude Code):** Sind es viele Docs, sucht je Doc-Gruppe ein `work:erkunder` (Plugin `work`) parallel die
veralteten Stellen und meldet sie mit Datei, Stelle und Grund. Geschrieben wird nur in der Sitzung selbst, damit die
Doku aus einer Hand bleibt; jede gemeldete Stelle vor dem Ändern selbst nachlesen.

### Neue Doc oder Umbau

**Wann:** „neues Konzept für X“, „erstelle Modul-Doc für Y“, „refactore <Doc> nach Standard“, „docs umbauen“, oder wenn
bei Projekt-Init oder Begleit-Docs ein neues Doc entsteht.

- **Neue Doc:** Vorlage aus `Doku.Standard`, verwandte Docs über den Router, deren Invarianten sammeln, Doc nach der
  Vorlage, **Invarianten-Check**, Router-Eintrag vorschlagen ([references/ablauf.md](references/ablauf.md#neue-doc)).
- **Doc umbauen:** Vorlage laden, bestehende Doc komplett laden, auf die Standard-Kapitel mappen, Pflichtteile ergänzen,
  Invarianten-Check, Vollständigkeits-Check gegen das Original, bei langer Doc in Claude Code zusätzlich ein
  `work:gutachter` ([references/ablauf.md](references/ablauf.md#doc-umbauen)).
- Danach die neue oder umgebaute Doc prüfen (Abschnitt „Prüfen nach dem Schreiben“).

**Refactoring-Invariante (harte Regel):** Kein Inhalt darf gelöscht oder gekürzt werden – nur umordnen. Inhalt, der in
kein Standard-Kapitel passt, kommt in ein eigenes Kapitel am Ende. Nach dem Umbau Abschnitt für Abschnitt prüfen, ob
alles aus dem Original in der neuen Struktur steht; im Zweifel lieber ein Kapitel zu viel als Inhalt verlieren.

### Sitzungsabschluss

**Wann:** „sitzung abschließen“, „wir hören auf“, „stand festhalten“, nach dem letzten `tracker done` einer Sitzung,
oder wenn die Doku hinter `Doku.Sitzungsabschluss` ihn am Ende jeder Sitzung verlangt. Ersetzt nicht chat-wechsel
(Übergabeprompt für den nächsten Chat), sondern liefert ihm zu.

Ablauf (Orte aus `Doku.Sitzungsabschluss`; im älteren Doku-Profil Feld „Sitzungsabschluss“):
1. **Aufgabenquelle/Statusliste** nachziehen: jede in der Sitzung angefasste Aufgabe hat den richtigen Status
   (Statusliste ↔ Tracker; fertig / offen / blockiert per Auswahlfrage, wenn unklar)
2. **Befunde und Entscheidungen** eintragen, Entscheidungen in `Doku.Entscheidungs-Ort`
3. **Stand-Abschnitt** schreiben (Version, was gebaut, Stolpersteine; Datum)
4. **Offene Punkte** als Checkliste, erledigte abhaken, neue ergänzen, jede mit Tracker-Bezug oder Begründung, warum
   ohne. `Mockup.Ablage` und `Mockup.Seitenliste` nicht `none`: Ist die Seitenliste aktuell und veröffentlicht (sonst
   aktualisieren, `skills/mockup-erstellen/references/seitenliste.md#Aktualisieren`)? Offene Einträge (Seite ohne
   Mockup, Version ohne Verlaufseintrag, in der Sitzung geänderte Seite ohne Eintrag) hier aufführen. Fehlt sie:
   `skills/mockup-erstellen/references/seitenliste.md#Prüfen und nachträglich anlegen`
5. `Commit.Doku-Check` durchgehen (nichts vergessen)
6. Commit im `Commit.Format` mit dem Doku-Modul aus `Commit.Module`, Typ `Docs`, Kurztitel
   „Sitzungsabschluss <Datum> – <Kurztitel>“ (git-commit-helper); Push nach der Push-Policy (Grundsätze)
7. Kurzer Abschlussbericht im Chat: erledigt / offen / nächster Schritt – derselbe Text taugt als Einstieg für
   chat-wechsel

## Prüfen nach dem Schreiben

Gilt nach Doku pflegen und nach Neue Doc oder Umbau – nur für die Docs, die dabei geändert oder angelegt wurden:
- Prüfregeln: `Doku.Validierungsregeln` (im älteren Doku-Profil das Feld „Validierung“); bei `none` entfällt die
  Prüfung; führt das Projekt keine Regeln, die Prüflisten in `skills/audit/references/doku-validierung.md`.
- Befunde in der eigenen Änderung gleich beheben. Was eine Entscheidung braucht oder vor der Änderung schon so war, als
  Tabelle melden (Doc, Stelle, Befund, Vorschlag); bei mehreren Lösungen Auswahlfrage je Befund (Doc anpassen / Quelle
  anpassen / Ignorieren mit Begründung).
- Nichts stillschweigend korrigieren, was eine Entscheidung des Users ist (Status, Freigaben).

Eine Prüfung ohne Änderungsauftrag („prüfe frontmatter“, „quickload check“, „prüfe die doku“, „stimmt die statusliste“)
macht audit.

## Ausgabeformat

- Dateien direkt im Repo ändern; im Cowork-Chat: [references/cowork.md](references/cowork.md#dateien-ändern)
- neue Docs komplett mit der Vorlage des Profils
- Commit: `Commit.Format` mit dem Doku-Modul aus `Commit.Module`, Typ `Docs`
  ([references/beispiele.md](references/beispiele.md#commit))

## VERBOTEN

- frei ableiten, welche Docs betroffen sind – Bereich Doku des Skill-Profils und `Commit.Doku-Check` lesen
- Docs ohne die Pflichtteile akzeptieren, die der Standard für ihren Bereich verlangt (z. B. Frontmatter); neue Docs ohne die Vorlage
  des Profils erstellen; den Invarianten-Check bei neuen Docs überspringen
- Doku-Hinweise bei trivialen Änderungen ausgeben oder als unterbrechende Checkliste statt kurzer Merkliste
- die Ladereihenfolge des Profils ignorieren
- Branch automatisch annehmen (Branch-Policy, Shell oder Auswahlfrage)
- Prosa-Fragen bei festen Entscheidungsoptionen (z.B. Modus-Auswahl bei Unsicherheit)
- eine Projektregel für Schema-, Config- oder Datenänderungen ohne Freigabe umgehen (z. B. Migrations-Kapitel statt
  Reset-Anweisung, Abweichung ohne freigegebenen Eintrag)
- beim Umbau einer Doc Inhalte weglassen, kürzen oder zusammenfassen
- Statusliste auf `fertig` setzen, solange Tests oder Commit fehlen
- die Sitzung ohne Sitzungsabschluss beenden, wenn Docs geändert wurden; mit uncommitteten Doku-Änderungen beenden;
  offene Punkte nur im Chat statt im Doc
- Pfade oder Dateinamen eines anderen Projekts annehmen (auch aus `references/beispiele.md`) – alles aus dem
  Skill-Profil
- eine aus Seiten- oder Datenliste erzeugte Doku von Hand ändern – stattdessen Quelle und Befehl aus
  `Mockup.Seitenliste` bzw. `Mockup.Datenliste`
- Docs von einem Agenten schreiben lassen oder seine Funde ungeprüft übernehmen (Abschnitt „Doku pflegen“)
