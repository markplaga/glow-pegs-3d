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
