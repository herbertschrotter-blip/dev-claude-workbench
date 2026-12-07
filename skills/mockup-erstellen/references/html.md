# HTML-Regeln für Mockups

Gehört zu `../SKILL.md#Workflow`. Gilt für jede Mockup-Datei.

## Standalone-fähig

- Mockup-HTML muss im Browser allein öffenbar sein
- Eigener `<style>`-Block mit den Tokens der Designquelle des Profils (geladen, nicht im Skill gespeichert)
- Kein Framework, keine externen Dependencies (keine Web-Fonts, keine CDN-Skripte), wenn das Projekt sie verbietet
- Seiten mit Theme sind nicht allein öffenbar und haben keinen eigenen Token-Block, auch nicht in der „Struktur“ unten:
  sie brauchen die Theme-Dateien (`seitenliste.md#Mockups und Theme`). Das Verbot externer Ressourcen bleibt.

## Tokens in der Form des Profils

- Tokens in der Form der Designquelle: Hex-Werte aus der Quelle, oder CSS-Variablen in einem `:root`-Block mit
  **denselben Werten wie die Quelle** (Token-Abgleich); Komponenten-Klassen wie im Referenz-Mockup
- Werte aus der Designquelle laden, nicht im Skill hardcoden
- Variablen einer Vorschau-Umgebung dürfen nie ins gespeicherte Mockup ([cowork.md](cowork.md#visualizer-variablen))

## Struktur

```html
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<title><Projekt> <Modul/Seite> — <Blatt></title>
<style>
/* Tokens aus der Designquelle des Profils (Hex-Werte oder :root { --… } wie die Quelle) */
</style>
</head>
<body>
<!-- Mockup Content -->
</body>
</html>
```

## Interaktivität

- Hover-Effekte über `onmouseover`/`onmouseout` erlaubt
- Tab-Wechsel via einfaches JS erlaubt
- **Klick-Navigation zwischen Mockups: Pflicht bei Profil „Sitemap: ja“** –
  `sitemap.md#Interaktivität und Klick-Navigation`; ohne Sitemap: Tabs innerhalb der Datei, Zustände (z. B.
  Leerlauf/Lauf/Fehler) als umschaltbare Varianten
- Keine komplexe Logik – es ist ein Mockup, kein Prototyp
