---
name: mockup-erstellen
description: >
  Erstellt UI-Mockups als HTML-Entwürfe für Screens, Dialoge, Abläufe und Layoutvarianten – nach dem Skill-Profil des
  Projekts (Bereich Mockup). Use when users want to mocken, entwerfen, skizzieren, zeigen, visualisieren, layouten, or
  clarify how a screen should look before coding — including UI proposals, dialog sketches, a mockup for a process or
  topic without a named screen ("Mockup zu X", "Konzept mit Mockups", "zeig mir mal ein Mockup davon"), changes to an
  existing project mockup ("erst ins Mockup einbauen"), also mid ticket or code task, its generator sources, its
  approval („Mockup 3 ist abgenommen“), and the Seitenliste and Datenliste (also „Seitenleiste“): anlegen, laden,
  zeigen, aktualisieren, also when setting them up in an existing project. For "mock and then implement": triggers
  first, then defers to code-erstellen. Do not trigger for direct XAML or Lit component implementation, small UI fixes
  in existing code, creating a new project, or non-UI design topics like database design.
---

# Mockup-Erstellen — UI-Entwürfe als HTML

## Zweck

Erstellt HTML-Mockups für die Screens des aktiven Projekts. Stellt sicher, dass:
- Namenskonvention und Ablage des Projekts eingehalten werden (Skill-Profil, Bereich Mockup)
- die richtigen Docs und Design-Tokens des Projekts geladen werden
- der Workflow (Vorschau → Bestätigung → Speichern → Abnahme festhalten) befolgt wird
- bestehende Mockups nicht überschrieben werden
- der Stil über alle Screens konsistent bleibt (Token-Abgleich mit der Designquelle)

| Fall | Reference |
|------|-----------|
| Auswahlfragen, ohne Skill-Profil, Docs laden, bestehende Mockups prüfen, Commit-Vorschlag | [references/ablauf.md](references/ablauf.md) |
| HTML-Regeln (Standalone, Tokens, Struktur, Interaktivität) | [references/html.md](references/html.md) |
| Standard für Projekte mit Oberfläche: je Seite eine Datei, gemeinsames Theme, Seiten- und Datenliste | [references/seitenliste.md](references/seitenliste.md) |
| Profil „Sitemap: ja“: Ordner je Fenster, Klick-Navigation, `_SITEMAP.md` | [references/sitemap.md](references/sitemap.md) |
| Wie zwei Projekte (BPM, Heidi) die Werte füllen | [references/beispiele.md](references/beispiele.md) |
| Cowork-Chat (Visualizer, Desktop Commander, Arbeitsverzeichnis nach cc-steuerung) | [references/cowork.md](references/cowork.md) |

## Vorrang / Delegation an andere Skills

Ist die Hauptabsicht echte Code-Implementierung, nicht hier weiterarbeiten, sondern delegieren:

| Hauptabsicht | Zuständiger Skill |
|--------------|-------------------|
| View/Komponente schreiben oder ändern (XAML, Lit-Komponente, Dialog) | **code-erstellen** |
| ViewModel, Commands, Bindings, Selektoren implementieren | **code-erstellen** |
| Kleiner UI-Fix in bestehendem Code (Farbe, Größe, Binding) | **code-erstellen** |
| Code-Struktur oder Logik der UI | **code-erstellen** |

Hier bleibt ein neuer UI-Entwurf als HTML-Mockup (Screen-Vorschlag, Layout-Klärung vor dem Code, Dialog-Skizze), auch
eine Änderung an einem bestehenden Projekt-Mockup mitten in einem Ticket- oder Code-Ablauf („erst ins Mockup
einbauen“). Dazu gehören die Quellen, aus denen das Mockup erzeugt wird (z. B. Generator-Skripte im Mockup-Ordner), und
der Abnahme-Eintrag am Abnahme-Ort des Profils, auch wenn er in einer README steht. mockup-erstellen liefert HTML in
die Mockup-Ablage; sobald es um echten Code geht, gehört die Arbeit in code-erstellen. Umgekehrt ruft code-erstellen
diesen Skill über den **Mockup-Hook** (Deep + UI + `Code.Mockup-Policy`) auf und wartet auf die festgehaltene Abnahme.

## Grundsätze

- **Fragen nur bei offener Entscheidung** – wenn nach Auftrag, Skill-Profil, Regel und Kontext wirklich etwas offen
  ist –, dann als Auswahlfrage mit dem Frage-Werkzeug der Umgebung. Typische Stellen:
  [references/ablauf.md](references/ablauf.md#auswahlfragen).
- **Branch** nach der Branch-Policy des Skill-Profils: `current` → der aktuelle Branch aus der Shell
  (`git branch --show-current`); `fixed:<branch>` → der aktuelle muss dieser sein, sonst Auswahlfrage (wechseln /
  abbrechen). Ohne Shell gilt bei `fixed:<branch>` dieser Branch, bei `current` eine Auswahlfrage. Ohne Skill-Profil:
  [references/ablauf.md](references/ablauf.md#ohne-skill-profil). Nie automatisch einen Branch annehmen.
- **Arbeitsverzeichnis** ist in Claude Code die Repo-Wurzel der Sitzung (`git rev-parse --show-toplevel`).

## Voraussetzung: Skill-Profil

`CLAUDE.md` des Repos, Abschnitt `## Skill-Profil` (Spezifikation `docs/skill-profile-v1.md` im Skill-Repo).
Pflichtfelder: die Grundfelder, `Mockup.Ablage` (Ordner und Namensschema; gibt es dort `_SITEMAP.md`, gilt „Sitemap:
ja“), `Mockup.Designquelle` (Datei mit den gültigen Tokens, Referenz-Mockup, Token-Form im HTML), `Mockup.Ansichten`
(Pflichtansichten), `Mockup.Abnahme-Ort`; für den Commit `Commit.Format` und `Commit.Module`. Fehlt ein Pflichtfeld oder
steht es auf `fehlt`: genau dieses Feld nennen und nach `docs/skill-profile-v1.md`, Abschnitt „Fehlende Werte“, fragen.
Kein Skill-Profil: [references/ablauf.md](references/ablauf.md#ohne-skill-profil).

Weitere Felder für Projekte mit Seitenliste (keine Pflichtfelder; fehlen sie, gilt der Abschnitt „Sitemap und
Seitenliste“): `Mockup.Theme` (Theme-Dateien und Befehl), `Mockup.Seitenliste` (Quelldatei je Seite,
Befehl für Liste und Doku), `Mockup.Dev-Schalter` (Standard:
[references/seitenliste.md](references/seitenliste.md#dev-schalter)), `Mockup.Beziehungen` (Befehl, der die
Verbindungen aus dem Code liest), `Mockup.Pruefung` (Check für den Abgleich), `Mockup.Datenliste` (Quelldatei und Befehl
des Reiters „Daten“).

## Sitemap und Seitenliste

- **Sitemap:** Hat das Profil „Sitemap / Klick-Navigation: ja“, vor jedem Mockup
  [references/sitemap.md](references/sitemap.md) lesen: Namenskonvention mit Ordner je Fenster, Klick-Navigation,
  `_SITEMAP.md` mit Selbstcheck, neues oder nachträglich eingefügtes Fenster. Ohne „Sitemap: ja“ wird sie nicht geladen.
- **Seitenliste** (Standard für Projekte mit Oberfläche): vor jedem Mockup
  [references/seitenliste.md](references/seitenliste.md) lesen. Steht `Mockup.Seitenliste` auf `none`, ist das Projekt
  ausgenommen: Es gilt die Arbeitsweise unten ohne Seitenliste, und die Reference wird nicht geladen.
- **Felder fehlen** (nur wenn `Mockup.Ablage` und `Mockup.Seitenliste` nicht `none` sind; `Mockup.Seitenliste`, `Mockup.Theme`, `Mockup.Beziehungen`, `Mockup.Pruefung`, `Mockup.Datenliste`
  oder ihre Dateien): sagen, was fehlt, und per Auswahlfrage „Jetzt anlegen (Empfehlung)“ / „Nach dieser Aufgabe
  anlegen“ / „Dieses Projekt ausnehmen“ (Felder werden `none`). Eine laufende kleine Aufgabe wird nicht blockiert.
  Ablauf: [references/seitenliste.md](references/seitenliste.md#prüfen-und-nachträglich-anlegen).
- **„Aktualisiere Seitenliste“** gleicht Commits und Versionen je Seite ab: Jede Änderung ist eine neue Version, Claude
  liest die Diffs und schreibt den Verlauf, das Skript zählt und erzeugt; dazu der Theme-Abgleich als Hinweis. Ablauf:
  [references/seitenliste.md](references/seitenliste.md#aktualisieren).

## Workflow

Verbindlich, in dieser Reihenfolge. Die Einzelheiten in `ablauf.md` und `html.md` liest Claude, sobald ihr Schritt dran
ist; einmal je Sitzung reicht. Sitemap und Seitenliste gelten vor jedem Mockup (Abschnitt „Sitemap und Seitenliste“).

### Kontext sammeln
Welches Modul, welcher Screen? Gibt es schon ein Mockup, das aktualisiert werden soll? Welche Daten/Felder soll der
Screen zeigen? Gibt es einen bestehenden Screen als Stil-Referenz?

### Docs laden
Pflicht vor dem Mockup: Designquelle vollständig und Referenz-Mockup des Profils, die Aufgabe, für die das Mockup
entsteht, Design-Entscheidungen im Memory und am Entscheidungs-Ort, bei „Sitemap: ja“ die `_SITEMAP.md` des Moduls.
Farbwerte, Spacing und Token-Namen kommen immer aus diesen Dateien, nie aus dem Skill. Einzelheiten:
[references/ablauf.md](references/ablauf.md#docs-laden).

### Bestehende Mockups prüfen
Vor einem neuen Mockup die Ablage listen, mit Seitenliste zuerst sie lesen; gibt es die Seite, wird nur ihre Datei
geändert. Eine bestehende Mockup-Datei nicht still überschreiben (Auswahlfrage Archivieren / Überschreiben /
Abbrechen; nicht bei Seiten der Seitenliste). Einzelheiten:
[references/ablauf.md](references/ablauf.md#bestehende-mockups-prüfen).

### HTML-Regeln
Vor dem ersten Entwurf lesen; jede Mockup-Datei folgt [references/html.md](references/html.md): allein öffenbar (außer Seiten mit Theme), Tokens in
der Form der Designquelle, keine externen Ressourcen, wenn das Projekt sie verbietet, keine komplexe Logik.

### Vorschau
- **Claude Code:** Datei in die Ablage schreiben (Speichern ist hier dieselbe Datei) und im **Browser-Bereich** öffnen
  (`file://`-Pfad bzw. `preview_start`), Screenshot prüfen, zusätzlich per `SendUserFile` (render) an den User;
  Ansichten aus dem Profil im Browser nachstellen (`resize_window` auf die Breite der Ansicht). Mit Seitenliste statt
  der einzelnen Datei die Seitenliste samt Seiten und Theme veröffentlichen und den Link nennen
  ([references/seitenliste.md](references/seitenliste.md#vorschau)).
- **Cowork:** [references/cowork.md](references/cowork.md#vorschau)
- User bestätigt oder gibt Änderungswünsche; iterieren, bis der User zufrieden ist.

### Token-Abgleich (Pflicht vor dem Speichern)
- Alle Token-Werte im Mockup (Token-Block bzw. Hex-Werte) gegen die **Designquelle** des Profils vergleichen.
- Abweichungen als Liste (Token, Mockup-Wert, Quell-Wert) → Auswahlfrage: Mockup anpassen / Tokens-Datei ändern
  (Aufgabe für code-erstellen) / begründet lassen (Begründung ins Mockup als Kommentar).
- Neue Tokens, die es in der Quelle nicht gibt, gelten als Abweichung. Das Mockup darf keine Werte enthalten, die später
  „aus Versehen“ Standard der App werden.
- Für erzeugte Theme-Dateien entfällt der Abgleich; er gilt für alles, was in der Seite oder im von Hand gepflegten
  Theme-Teil steht ([references/seitenliste.md](references/seitenliste.md#mockups-und-theme)).

### Ansichten prüfen (`Mockup.Ansichten`)
Jede Pflichtansicht ist im Mockup vorhanden (z. B. Desktop und Smartphone-Breite nebeneinander). Fehlt eine →
Auswahlfrage: ergänzen / ohne speichern (Begründung) / abbrechen.

### Auf Platte speichern
- Erst nach Bestätigung des Users.
- **Claude Code:** Write in die Ablage des Profils (Repo-Wurzel + Ablage); kein zusätzlicher Trigger nötig.
  **Cowork:** [references/cowork.md](references/cowork.md#speichern).
- Dateiname nach dem Namensschema des Profils (bei Sitemap: `references/sitemap.md#Namenskonvention`).
- Nur bei Profil „Sitemap: ja“: Sitemap aktualisieren (`references/sitemap.md#Sitemap und Selbstcheck`), Aufrufer-HTMLs
  patchen (`references/sitemap.md#Interaktivität und Klick-Navigation`, `references/sitemap.md#Neues Fenster anlegen`),
  tote Pfade scannen (`references/sitemap.md#Neues Fenster anlegen`).

### Abnahme festhalten
Pflicht, sobald der User abnimmt.
- Auswahlfrage „Abgenommen / Änderungen nötig / Später“ – erst nach der Vorschau der finalen Datei.
- Bei „Abgenommen“ an den **Abnahme-Ort des Profils** (`Mockup.Abnahme-Ort`) schreiben: Datum, Datei, Umfang (welche
  Seiten/Zustände), bewusst weggelassene Extras. Führt das Projekt ein Register für gewollte Abweichungen, kommt eine
  Abweichung zum bisherigen Verhalten dort hinein. Beispiele:
  [references/beispiele.md](references/beispiele.md#abnahme-ort).
- Ohne festgehaltene Abnahme gilt das Mockup für code-erstellen (Mockup-Hook) als **nicht** abgenommen.
- Bei „Später“: Hinweis, dass der Bau des Schritts blockiert bleibt.
- Mit Seitenliste: `version_mockup`, `version_abgenommen`, Verlauf und Befehl nach
  [references/seitenliste.md](references/seitenliste.md#abnahme); der Eintrag gilt nur für diese Seite.

### Commit-Vorschlag
`Commit.Format` mit dem Doku-Modul aus `Commit.Module`, Typ `Docs`; Abnahme-Eintrag und bei Seitenliste Quelldatei und
erzeugte Dateien im selben Commit. Einzelheiten: [references/ablauf.md](references/ablauf.md#commit-vorschlag).

## VERBOTEN

- Farbwerte, Spacing-Werte oder Token-Namen im Skill hardcoden
- ein Mockup erstellen, ohne die Docs zu laden
- ein Mockup ohne Bestätigung des Users im Chat auf Platte schreiben; im Cowork-Chat ohne ausdrücklichen DC-Trigger
  ([references/cowork.md](references/cowork.md#speichern))
- ein Mockup im Visualizer anzeigen und direkt das Visualizer-HTML speichern (der Visualizer nutzt andere
  CSS-Variablen als das Projekt)
- **speichern ohne Token-Abgleich** gegen die Designquelle oder mit Tokens, die es dort nicht gibt
- **speichern ohne die Pflichtansichten** des Profils (`Mockup.Ansichten`) ohne Auswahlfrage
- **Abnahme nur im Chat** – ohne Eintrag am Abnahme-Ort gilt das Mockup als nicht abgenommen
- **Ablage oder Namensschema aus den Beispielen oder einem anderen Projekt annehmen** – alles aus dem Skill-Profil
- **externe Ressourcen im Mockup** (Web-Fonts, CDN), wenn das Projekt sie verbietet
- Umlaute oder Leerzeichen in Datei- oder Ordnernamen
- Branch automatisch annehmen (Branch-Policy, Shell oder Auswahlfrage)
- Prosa-Fragen bei festen Entscheidungsoptionen (z.B. Archivieren oder Überschreiben)
- bei Profil „Sitemap: ja“: eine NN-Nummer doppelt vergeben, ohne Klick-Navigation auf interaktiven Elementen speichern
  (alle Buttons/Tabs/Karten brauchen `onclick`), das Sitemap-Update vergessen (`_SITEMAP.md` ist die einzige Quelle)
  oder Aufrufer-HTMLs beim neuen Fenster nicht patchen ([references/sitemap.md](references/sitemap.md))
- **tote Pfade vor der Mockup-Erstellung nicht prüfen** – `alert('Mockup folgt: X')` muss ersetzt werden, wenn X jetzt
  existiert
- **Pfade in `onclick` ohne Selbstcheck speichern** – Datei-Existenz und Sitemap-Konsistenz prüfen
  ([references/sitemap.md](references/sitemap.md#sitemap-und-selbstcheck))
- **Bausteine in Seiten kopieren, erzeugte Theme-Dateien von Hand ändern, Abnahme ohne Verlaufseintrag**
  ([references/seitenliste.md](references/seitenliste.md))
