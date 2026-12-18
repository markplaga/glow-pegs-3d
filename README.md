# Glow Pegs 3D

A 3D glowing peg light board you play with in the browser. Push translucent pegs into a backlit board, draw with mirror and fill tools, stamp or scroll text, play 10 animations (fireworks, a waving flag, a thunderstorm and more), save your pictures in the browser, play them as slideshows that build each picture peg by peg, load pictures and run light shows.

**Play:** https://markplaga.github.io/glow-pegs-3d/

## Controls

- Click or drag to place pegs. Right-drag to turn the board, scroll to zoom.
- On touch: one finger draws, two fingers turn and zoom.
- Keys: 1–9 colours · P peg · E erase · F fill · I pick colour · M mirror · Ctrl+S save · Ctrl+Z / Ctrl+Y undo and redo · L lights · Space cycles light shows.

## Install and updates

Glow Pegs is an installable web app (PWA-UPDATE-SYSTEM v2). Open the play link and use your browser's "Install" or "Add to Home Screen". It then works offline.

Every time it opens (and every hour while open) it checks `version.json`. When a new release is published, a bar offers **Update now** or **Later**. Saved pictures, shows and the board are kept through updates. On the claude.ai play link they are also stored in your claude.ai account; anywhere, More → Back up pictures and shows gives a text copy you can restore from. **More → Check for updates** checks on demand and shows the current version.

### Publishing a release

After changing the app, bump the version before pushing to `main`:

```bash
tools/bump-version.sh 1.0.1 "What changed"
```

This writes the same release ID into `index.html`, `sw.js` and `version.json` and checks they agree. Pushing to `main` publishes it; installed copies offer the update on their next check. If you add a file the app needs, also add it to `SHELL` in `sw.js`.

## Running locally

Serve the folder with `python3 -m http.server` and open it in a browser (service workers need http, not `file://`). Three.js r147 is included in `vendor/` (MIT licence in `vendor/THREE-LICENSE`), so nothing loads from a CDN.

## Export to the Drone Show Simulator

More → Drone show turns the board into a show file for the [Drone Show Simulator](https://github.com/markplaga/drone-show) (format `drone-show/1`, described in its `PROTOCOL.md`). **Copy drone show** puts the show on the clipboard and **Download file** saves it as `<title>.drone-show.json`. In the simulator, press **Load show**, then paste it or use **Open file…**.

- Each lit peg becomes one drone in the peg's colour, on a wall of light facing the crowd. Neighbouring pegs are 2.3 m apart in the sky.
- The simulator flies up to 1000 drones. A board with more pegs than that leaves a few pegs out, evenly within each colour.
- The show lifts off to a low level grid, flies up into the picture, holds it for 15 seconds and lands. Twinkle, Chase, Breathe, Sparkle and Ripple carry over as drone light effects.
- Transition times follow the protocol's speed and climb rules with room to spare. Test boards from one peg to a full board pass the simulator's own validation and safety check.

## Ask Claude to draw

On the claude.ai play link, the **Ask Claude** button lets anyone with a Claude account describe a picture. Claude writes a small drawing program (circles, rectangles, lines, polygons, text and dots on the board's −20..20 × −12..12 grid), and the board builds it peg by peg. You can ask for changes, edit the program by hand under "The drawing program", and save the result like any other picture. It uses the viewer's own Claude account. The button is hidden on GitHub Pages, where Claude isn't available.
