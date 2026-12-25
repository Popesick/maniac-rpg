# Maniac Forums RPG

Retro-RPG im Browser (Draufsicht, 16×16-Sprites, NES/EGA-Look) über die Suche nach dem Spiel, das im Forum seit Jahren „bald“ kommt. Kein Soundtrack, nur Effekte und Gebrabbel.

## Spielen
`index.html` im Browser öffnen. Kein Build, keine Abhängigkeiten, kein Internet nötig. Spielstände liegen im Browser (localStorage).

| Taste | Wirkung |
|---|---|
| Pfeile / WASD | laufen (Umschalt: rennen) |
| Enter / Leertaste | reden, bestätigen |
| X / Esc | Menü, zurück (hält auch den Auto-Kampf an) |
| M / Q | Karte / Questlog |

Gamepad und Touch-Knöpfe gehen auch.

## Aufbau
| Datei | Inhalt |
|---|---|
| `js/core.js` | Takt, Eingabe, Pixelfont, Soundeffekte, Fenster |
| `js/art.js` | alle Sprites und Kacheln (als Text im Code) |
| `js/data.js` | Items, Ausrüstung, Fähigkeiten, Gegner, Begegnungen |
| `js/world.js` | Kartengenerator (fester Seed), Bewegung |
| `js/battle.js` | Kampf auf dem Raster, Mod-Bosse mit vier Phasen, Quizfragen |
| `js/npcs.js` | **Figuren und ihre Sprüche: hier Insider ergänzen** |
| `js/story.js` | Quests, Handlung, Abspann |
| `js/maps.js` | Kartendefinitionen, Schilder, Truhen |
| `js/main.js` | Titel, Menüs, Laden, Speichern |

In Texten: `~Wort~` hebt hervor, `{name}` ist der Spielername, `{er/sie/es}` richtet sich nach der Figur.

## Prüfen
```
npm install
node test/karten.mjs                  # alles erreichbar, alle Verweise gültig
node test/durchspielen.mjs haupt      # Bot spielt die Hauptquest
node test/durchspielen.mjs alles      # ... mit allen Nebenquests
node test/bedienung.mjs /tmp/bilder   # echte Tasten, Bilder von Karten und Bossen
```
Die Tests nutzen das installierte Chrome (anderer Pfad: `CHROME=...`).
