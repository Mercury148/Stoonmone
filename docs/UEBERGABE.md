# Übergabe zwischen Sessions

Stand: 2026-12-09, Branch `claude/optimistic-dijkstra-1k05z0`, Box-Funktion samt Zeitung in Commit `fba7f39`
(gepusht) und per Fast-Forward auf `main` (GitHub Pages baut von `main`, taubertouristguide.com).

## Ziel
Kompendium: Schalter „Sort by: Alphabetical / Boxes“. Nach Boxen sortiert steht jede Box als Abschnitt untereinander
(Produktbild + Name als Link zur Shopseite, darunter die Modelle der Box als normale Kacheln).

## Nächster Schritt
1. Nichts offen. Auf Wunsch des Nutzers wird direkt nach `main` gebracht (Fast-Forward-Push, kein Pull Request).

## Zuletzt erledigt
- „Reset filters“ (nur sichtbar beim Filtern, Klasse `show`, gesetzt in `showCount`; alle Filterbereiche):
  ab 720px Text-Link `.filter-reset-link` in der Synergies-`<summary>` links neben „x of y characters“ (Klick ohne
  Auf-/Zuklappen: preventDefault + stopPropagation); darunter schwebender runder Knopf `.filter-reset-fab` (⏪-SVG)
  unten rechts über der Leiste, im Editor höher (über Play/Export). Zeile `.filter-meta` nur noch mit `note`/`extra`.
- Willkommens-Rundgang: Schritt 2 erwähnt „Reset filters“ bzw. den ⏪-Knopf (je nach Breite), neuer Schritt 3 zeigt auf „Sort by“ (übersprungen ohne Boxen).
  Läuft nur bei neuen Nutzern (`once`).
- Box-Sortierung: `boxGroups()`, `renderSortButton()`, `sortByBoxes()` in `app.js` vor „Sammlung“; Aufruf in
  `renderCardsNow`. Wahl in `settings.compendiumSort`. Schalter `#compendium-sort` wird in `boot()` gebaut und als
  `extra` rechts in die Zeile unter den Filtern gesetzt; nur sichtbar, wenn `boxes` nicht leer. Der Hinweis auf
  moonstonethegame.com steht als `lead` über dem Suchkasten (unter der Einführung), weil er auf dem Handy mit dem
  Sortierschalter kollidierte. Filter gelten weiter; leere Boxen fallen weg; Modelle ohne Box unter „Not in a box“; Modelle aus
  mehreren Boxen erscheinen mehrfach. `checkData()` prüft Box-IDs. Anzahl im Kopf: „8 models“, gefiltert „4/8 models“.
  Keine ↗-Pfeile mehr (weder Box-Ansicht noch Kartenansicht).
- „Contained in:“ in der Kartenansicht (auf Wunsch zusätzlich zum Sortierschalter), nicht in der Spielansicht:
  breites Fenster → `.card-side.left` LINKS neben der Karte, rechtsbündig (`boxPanel()`: Boxname als Shop-Link,
  Bild in `.box-side-frame` mit Kartenrahmen/Ladestreifen, max. 11rem, Namen in Fließtextschrift 460, gleichnamige
  Modelle zusammengefasst „Murder Bunny (3×)“; mehrere Boxen nebeneinander in `.box-entries`, Raster mit subgrid,
  damit Bilder auf einer Höhe stehen, Namenslisten dicht von oben (`align-content: start`); Klammerzusatz im
  Boxnamen „(2 Player Starter)“ in eigener Zeile; Boxnamen mittig über dem Bild, ohne ↗; max. 2 Boxen pro Modell); „Summoned by“ bleibt rechts (`.card-side`);
  schmal/hochkant → „Summoned by“-Zeile ÜBER der Karte (wächst bei vielen Namen, Karte wird kleiner; Fokus beim
  Öffnen auf die Karte statt auf den ersten Link), Zeile `.box-line` mit Boxnamen als Shop-Links unter Close (`--rows-boxes` verkleinert
  die Karte, `fitCardView` misst die unterste Zeile). Getestet 1600×900, 1366×768, 390×844.
- Box-Bilder freigestellt (Skript `cutout.py`, nur im Scratchpad): Flood-Fill des hellgrauen Screenshot-Hintergrunds
  (225,225,225) vom Rand → transparent, Kante 1 px geschrumpft + weich, knapp zugeschnitten. Originale als Backup nur
  im Scratchpad (`boxes-backup/`). In der Box-Ansicht folgt der Schatten per `drop-shadow` der Pergamentkante.
- Boxdaten vollständig: 60 Boxen in `"boxes"` (`data/characters.json`), alle mit Bild `images/boxes/<id>.webp`
  (5,6 MB gesamt) und Shop-URL. Jedes Kompendium-Modell steckt in mindestens einer Box („Not in a box“ erscheint
  daher nicht mehr; der Code bleibt für künftige Modelle).
- Mit echten Daten getestet (Edge headless, 1600×1000 und 390×844) beim Stand von 48 Boxen: kein Bild kaputt. Die
  Sortierung ist danach eingebaut und nur per Node-Test geprüft.

- Zeitung Vol. II · No. 3 „Every Citizen Boxed!“ (`data-issue="2026-12-boxes"`, 2026-12-09, Preis: Mama Gimble's Ear
  Trumpet) in `index.html`; `NEWS_ID = "2026-12-boxes"`, `NEWS_TOUR_KEY = "ttg-hint-news-2026-12-boxes-v1"` (auch in
  `ALL_TIP_KEYS`). „What's new?“ wechselt ins Kompendium; Rundgang: „Sort by“ → erste Kachel („Contained in“).

## Entschieden (vom Nutzer)
- Produktbilder sind Screenshots der Shopseiten; Erlaubnis dafür liegt beim Nutzer vor.
- Sortierschalter im Kompendium UND „Contained in:“ in der Kartenansicht (beides gewünscht).
- Box-Inhalte vom Nutzer bestätigt (u. a. Hunting Horns = Hoff, Jayda, Mr Toodles; Death and Taxes enthält Jobie).
- Reihenfolge (vom Nutzer entschieden, umgesetzt in `boxGroups`): Starter-Sets (`"starter": true`) oben, dann alle
  Boxen alphabetisch nach Name, „Not in a box“ am Schluss. Reihenfolge in der JSON ist egal.


## Wichtige Dateien
- `app.js`: `renderCardsNow`, `boxGroups`, `renderSortButton`, `checkData`, Verdrahtung des Schalters in `boot()`;
  `openCardView` (cardSide, boxLine), `boxesOf`, `boxPanel`, `fitCardView`
- `style.css`: `.sort-row`, `.sort-btn`, `.box-group`, `.box-head` … (nach `.cards-sub`)
- `sw.js`: Bilder werden zur Laufzeit gecacht, Box-Bilder müssen nicht in `DATEIEN`

## Umgebung und Befehle
- Windows, kein Chrome; Edge unter `C:/Program Files (x86)/Microsoft/Edge/Application/msedge.exe`.
- Lokaler Test: Repo-Kopie mit `python -m http.server`, Screenshot per CDP-Skript (Edge `--headless=new
  --remote-debugging-port`). Syntaxcheck: `node --check app.js`. Bilder: Pillow (Python) → WebP, quality 88.

## Fallstricke
- Screenshots, die der Nutzer schickt, während Claude noch arbeitet, werden NICHT unter `…\images\N.png` gespeichert
  (nur sichtbar). Mehrere Bilder in einer normalen Nachricht gehen dagegen.
- Figuren erkennen: Kontaktblatt der Porträt-Kandidaten bauen (Pillow, 4 Spalten, ID darunter).
- Der Service Worker liefert beim ersten Laden evtl. noch die alte `index.html`: Test zweimal laufen lassen.
- Frisches Browserprofil zeigt den Willkommens-Rundgang über der Seite.
