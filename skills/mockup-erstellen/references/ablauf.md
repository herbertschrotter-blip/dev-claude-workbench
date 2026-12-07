# Ablauf im Detail

Gehört zu `../SKILL.md#Workflow`. Hier stehen die Auswahlfragen, was ohne Skill-Profil gilt, die Einzelheiten zum Laden
der Docs, zum Prüfen bestehender Mockups und zum Commit-Vorschlag.

## Inhalt

- Auswahlfragen
- Ohne Skill-Profil
- Docs laden
- Bestehende Mockups prüfen
- Commit-Vorschlag

## Auswahlfragen

Typische Stellen, an denen nach Auftrag, Profil und Kontext etwas offen bleibt:

| Situation | Optionen |
|-----------|----------|
| Token-Abgleich zeigt Abweichungen | Mockup an Tokens anpassen, Tokens-Datei ändern (→ code-erstellen), Abweichung begründet lassen |
| Pflichtansicht fehlt (`Mockup.Ansichten`) | Ansicht ergänzen, Ohne speichern (Begründung), Abbrechen |
| Abnahme | Abgenommen, Änderungen nötig, Später |
| Bestehendes Mockup gefunden: Archiv vs. Überschreiben | Archivieren (_ARCHIV suffix), Überschreiben, Abbrechen |
| NN-Nummer belegt | Nächste freie Nummer, Andere Nummer wählen, Abbrechen |
| Mehrere Stil-Referenzen möglich | Referenz-Dateinamen als Optionen |
| Fenster-Ordner existiert bereits (neue Variante) | Variante hinzufügen, Bestehende ersetzen, Abbrechen |
| Eingehende Links unklar beim neuen Fenster | Liste vorhandener Fenster aus Sitemap als Optionen + "Keine eingehenden Links" |

Prosa-Fragen nur bei einer offenen Frage ohne feste Optionen (z.B. "Welche Daten/Felder soll der Screen zeigen?"), wenn
der User eine Präferenz signalisiert hat oder Freitext nötig ist.

## Ohne Skill-Profil

1. Fehlt der Abschnitt `## Skill-Profil`: das ältere `## Mockup-Profil` der `CLAUDE.md` mit den Feldern unten. Die
   Spalte „Skill-Profil“ nennt, wo der Wert dort steht.
2. **Fehlt beides:** Auswahlfrage nach „Fehlende Werte“ (`docs/skill-profile-v1.md`) mit einem Vorschlag aus dem Repo
   (z. B. ein vorhandener Mockup-Ordner); nie ohne Rückfrage annehmen. Beispielwerte: [beispiele.md](beispiele.md).

| Feld | Skill-Profil | Bedeutung |
|------|--------------|-----------|
| Ablage | `Mockup.Ablage` | Ordner für Mockups |
| Namensschema | `Mockup.Ablage` (Konvention der Ablage) | Datei- und Ordnernamen |
| Design-Quelle | `Mockup.Designquelle` | Datei mit den gültigen Tokens |
| Referenz-Mockup | `Mockup.Designquelle` | Stilvorlage für neue Mockups |
| Token-Form im HTML | `Mockup.Designquelle` | wie Tokens im Mockup stehen (Hex-Werte oder CSS-Variablen mit den Werten der Quelle) |
| Ansichten | `Mockup.Ansichten` | Pflichtansichten je Mockup |
| Sitemap / Klick-Navigation | `Mockup.Ablage` (gibt es dort `_SITEMAP.md`, gilt „ja“) | `sitemap.md` anwenden? |
| Vorschau | – (Umgebung) | wie der User das Mockup sieht |
| Abnahme-Ort | `Mockup.Abnahme-Ort` | wo die Abnahme festgehalten wird |
| Commit-Modul | `Commit.Module` | Modulname für den Commit |
| Theme | `Mockup.Theme` | Dateien des gemeinsamen Themes, Befehl dazu |
| Seitenliste | `Mockup.Seitenliste` | Quelldatei je Seite, Befehl, der Liste und Doku erzeugt |
| Dev-Schalter | `Mockup.Dev-Schalter` | Ort, Speicher, erzeugte Datei; Standard: [seitenliste.md](seitenliste.md#dev-schalter) |
| Beziehungen | `Mockup.Beziehungen` | Befehl, der die Verbindungen aus dem Code liest |
| Prüfung | `Mockup.Pruefung` | Name des Checks für den Abgleich |
| Datenliste | `Mockup.Datenliste` | Quelldatei und Befehl des Reiters „Daten“ |

**Branch ohne Skill-Profil:** Branch aus dem Chat-Kontext verwenden; mit Shell (Claude Code: Bash/PowerShell, Cowork:
DC) `git branch --show-current`, Pflicht-Branch aus dem älteren Code-Profil beachten; ohne Shell und unbekannt:
Auswahlfrage mit den Branch-Namen aus `git branch -a`.

## Docs laden

Der Skill speichert keine Farbwerte, Spacing oder Token-Namen; Designquelle und Referenz-Mockup des Profils werden
gelesen:

- Designquelle vollständig (alle Tokens), vom Referenz-Mockup den Kopf (Token-Block, Layout-Regeln, Navigationsformen)
- die Seitenübersicht der Doku, falls das Projekt eine führt, und die Aufgabe, für die das Mockup entsteht
  (`Code.Aufgabenquelle`; die Akzeptanz sagt, was das Mockup zeigen muss)
- Regeln des Projekts für Mockups (z. B. System-Schriftstapel, keine externen Ressourcen) gelten auch im Mockup
- führt das Projekt eine Ladereihenfolge der Doku (Quickload, Router), die Docs der Designquelle danach laden
- Memory und Entscheidungs-Ort (`Doku.Entscheidungs-Ort`) auf Design-Entscheidungen prüfen
- **Sitemap** (nur bei Profil „Sitemap: ja“): vor jedem neuen Mockup `<Ablage>/<Modul>/_SITEMAP.md` lesen –
  bestehende Navigationskanten kennen (welche Fenster gibt es schon? wer ruft was auf?); bei totem Pfad
  (`alert('Mockup folgt: X')`) prüfen, ob X jetzt existiert → Cleanup (`sitemap.md#Sitemap und Selbstcheck`)
- **Design-Referenz aus bestehenden Screens:** Soll ein neuer Screen im gleichen Modul/Stil wie ein bestehender sein,
  den bestehenden UI-Code laden (View oder Komponente und ihre Styles) als Stil-Referenz oder einen Screenshot vom User
  anfragen. Ziel: Konsistenz über alle Screens.

Wie BPM und Heidi das füllen: [beispiele.md](beispiele.md#docs-laden-bpm-und-heidi).

## Bestehende Mockups prüfen

Vor einem neuen Mockup die Ablage des Profils listen (`<Ablage>/**/*.html`); mit Seitenliste zuerst sie lesen. Gibt es
die Seite, wird nur ihre Datei geändert (`seitenliste.md#Mockups und Theme`).

- Prüfen, ob der `NN_Fenster/`-Ordner schon existiert (dann ist es eine neue Variante, kein neues Fenster –
  `sitemap.md#Neues Fenster anlegen`).
- Bei Update einer bestehenden Mockup-Datei per Auswahlfrage fragen (Archivieren, Überschreiben, Abbrechen); nicht bei
  Seiten der Seitenliste.
- Abgelöste Mockups bleiben liegen, wenn das Projekt es so führt, und werden am Abnahme-Ort als „abgelöst durch
  <Datei>“ vermerkt.

## Commit-Vorschlag

- Format: `Commit.Format` mit dem Doku-Modul aus `Commit.Module`, Typ `Docs`:
  `[vX.Y.Z] <Modul>, Docs: Mockup <Datei> – <Kurztitel>`
- Version: `Commit.Versionsregel` (reine Doku-Commits behalten oft die aktuelle Nummer)
- Abnahme-Eintrag im selben Commit
- Falls Sitemap mitgeändert oder Aufrufer-Mockups gepatcht: in der Commit-Message erwähnen
- Mit Seitenliste: Quelldatei und erzeugte Dateien im selben Commit
