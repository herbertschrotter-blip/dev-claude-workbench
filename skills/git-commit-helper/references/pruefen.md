# Prüfläufe vor dem Commit – die Regeln

Gehört zu `../SKILL.md#Prüfläufe vor dem Commit`. In Claude Code setzt `../scripts/checks.py` diese Regeln um; von Hand
gelten sie, wenn das Skript nicht läuft (kein Python) oder im Cowork-Chat. Andere Skills (code-erstellen) verweisen
über `../SKILL.md#Prüfläufe vor dem Commit` hierher.

Die Checks laufen auf der Maschine, nicht im Modell; ihre Laufzeit ist Wartezeit für den Nutzer.

- **Nur passende Checks:** Ein Check aus `Pre-Commit-Checks` läuft nur, wenn mindestens eine geänderte Datei zu
  einem seiner Pfad-Muster passt (gestaged, ungestaged und neu, laut `git status --short`). Ein Check ohne
  Pfad-Muster läuft immer. Jeden übersprungenen Check ausdrücklich melden: `übersprungen: <check> – keine passende
  Datei`.
- **Auswahl und Eingaben:** Pfad-Muster sind die Auswahl (`[auswahl: …]` oder eine Klammer ohne Schlüssel);
  `[eingaben: …]` nennt alle Dateien, die das Ergebnis bestimmen, und löst den Check ebenfalls aus. Mit Eingaben
  gilt „schon grün“ nur, solange keine dieser Dateien sich geändert hat, auch eine eingecheckte nicht; je grünem Lauf
  legt das Skript einen Datensatz im Git-Ordner ab, den audit als Ausführungsnachweis liest
  (`docs/skill-profile-v1.md`, Abschnitt „Checks“). Fehlerhafte Angaben im Profil: kein Check läuft, Exit 3.
  Einen Nachweis für einen Stand ohne offene Änderung erzeugt `--checks <name> --immer`.
- **Gleichzeitig oder nacheinander:** Unabhängige Checks gleichzeitig starten, wenn sie sich nicht um Kerne, Dateien,
  Ports oder Datenbanken streiten. Zwei Läufe, die beide alle Kerne nutzen oder dieselbe Test-Datenbank schreiben,
  laufen nacheinander, die schnellen zuerst, damit ein rotes Ergebnis früh kommt.
- **Lange Checks** (über etwa eine Minute) im Hintergrund starten, Ausgabe in eine Datei. Danach das Ergebnis
  vollständig lesen (Zusammenfassung, Fehler, Warnungen), nicht nur die letzte Zeile oder den Exit-Code.
- **Meldung** als Tabelle, übersprungene Checks eingeschlossen:

  | Check | Dauer | Ergebnis |
  |---|---|---|
  | unit | 0:42 | grün |
  | integration | – | übersprungen – keine passende Datei |
