# Creator Combat

A browser-based 3D arena-fighting prototype built with Three.js.

## Run locally
This project uses Three.js as an ES module from jsDelivr, so run it through a local web server (not by opening index.html directly).

With Python 3 installed:
```bash
python -m http.server 8000
```
Then open http://localhost:8000

## Controls
- A / D or Left / Right: move
- J: punch
- K: kick
- I: heavy attack
- Hold L: block
- Space: dash
- Touch controls are shown on smaller screens

## Current build
- 3D arena and two original procedural prototype fighters
- Player controls and CPU opponent
- Health bars, timer, best-of-three rounds
- Attack effects, hit reactions and block state

This is an early playable prototype, not a finished Tekken-scale game. Character models, rigged animation clips, sound design, additional fighters and deeper combat systems are planned upgrades.

## GitHub Pages
To publish: open repository Settings → Pages, choose Deploy from a branch, select main and /(root), then Save.
