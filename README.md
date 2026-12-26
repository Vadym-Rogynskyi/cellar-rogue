# Cellar Rogue

A turn-based dungeon crawl where the hero is a very small mouse and the treasure is a very large cheese.

**Live site:** https://vadym-rogynskyi.github.io/cellar-rogue/

![Screenshot of Cellar Rogue](cover.jpg)

## What it does

- Procedural floors with rooms, corridors and fog of war
- Eight creatures with their own habits
- Items, traps, keys and a boss on floor seven
- Turn-based controls for keyboard, tap and swipe
- Pixel art drawn in code and a seeded daily run

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
