# <img src="icons/favicon.svg" width="32" height="32" alt=""> Maniac Forums RPG

Retro-RPG im Browser (Draufsicht, 16×16-Sprites, NES/EGA-Look) über die Suche nach dem Spiel, das im Forum seit Jahren „bald“ kommt. Kein Soundtrack, nur Effekte und Gebrabbel.

## Spielen
**Online:** https://popesick.github.io/maniac-rpg/ (auch als [Claude-Artifact](https://claude.ai/artifact/RzEGYwQodnsunk4Dw5mBC5); Spielstände gelten je Seite und lassen sich per Code übertragen)

Oder lokal: `index.html` im Browser öffnen. Kein Build, keine Abhängigkeiten, kein Internet nötig. Spielstände liegen im Browser (localStorage).

| Taste | Wirkung |
|---|---|
| Pfeile / WASD | laufen (Umschalt: rennen) |
| Enter / Leertaste | reden, bestätigen |
| X / Esc | Menü, zurück (hält auch den Auto-Kampf an) |
| M / Q | Karte / Questlog |
| F oder Alt+Enter | Vollbild (ganzzahlig vergrößert, auf 8K 18-fach) |

Gamepad geht auch. Am Handy liegen halbdurchsichtige Tasten über dem Bild. Das Zahnrad öffnet Vollbild, „Tasten anordnen“ (verschieben, Größe, Deckkraft, getrennt für Hoch- und Querformat) und „Als App installieren“ (läuft dann auch offline). Im Bonus-Dungeon: links/rechts drehen, hoch vorwärts, runter zurück.

Nach dem Abspann öffnet sich am Brunnen der Startseite das Politik-Forum: drei Ebenen in 3D-Ansicht. Ältere Spielstände funktionieren weiter. Unter Optionen → „Spielstand übertragen“ gibt es den Stand als Code zum Kopieren und Einlesen.

## Aufbau
| Datei | Inhalt |
|---|---|
| `js/core.js` | Takt, Eingabe, Pixelfont, Soundeffekte, Fenster |
| `js/art.js` | alle Sprites und Kacheln (als Text im Code) |
| `js/data.js` | Items, Ausrüstung, Fähigkeiten, Gegner, Begegnungen |
| `js/world.js` | Kartengenerator (fester Seed), Bewegung |
| `js/dungeon.js` | Bonus-Dungeon: Labyrinth, 3D-Ansicht, Automap |
| `js/battle.js` | Kampf auf dem Raster, Mod-Bosse mit vier Phasen, Quizfragen |
| `js/npcs.js` | **Figuren und ihre Sprüche: hier Insider ergänzen** |
| `js/story.js` | Quests, Handlung, Abspann |
| `js/maps.js` | Kartendefinitionen, Schilder, Truhen |
| `js/politik.js` | Bonus-Kapitel Politik-Forum: Gegner, Karten, Quest, Texte |
| `js/main.js` | Titel, Menüs, Laden, Speichern |
| `js/touch.js` | Tasten am Handy, Installation als App |
| `sw.js`, `manifest.webmanifest`, `icons/` | App (PWA) und Offline-Betrieb. Neue Dateien in `sw.js` eintragen |

In Texten: `~Wort~` hebt hervor, `{name}` ist der Spielername, `{er/sie/es}` richtet sich nach der Figur.

## Prüfen
```
npm install
node test/karten.mjs                  # alles erreichbar, alle Verweise gültig
node test/durchspielen.mjs haupt      # Bot spielt die Hauptquest
node test/durchspielen.mjs alles      # ... mit allen Nebenquests
node test/durchspielen.mjs bonus      # nur der Bonus-Dungeon
node test/bedienung.mjs /tmp/bilder   # echte Tasten, Bilder von Karten und Bossen
```
Die Tests nutzen das installierte Chrome (anderer Pfad: `CHROME=...`).

## Lizenz
[MIT](LICENSE)
