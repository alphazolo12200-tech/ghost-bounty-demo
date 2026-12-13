# GHOST BOUNTY – Free Browser Demo

> **Short description (for the GitHub "About" box):**
> Free playable demo of GHOST BOUNTY, a 3D sniper assassination game. Take contracts, manage limited ammo, buy weapons and suit abilities. Runs in your browser: no install needed. 2 of 50 missions included.

**Suggested repository name:** `ghost-bounty-demo`
**Suggested topics:** `browser-game`, `html5-game`, `threejs`, `sniper-game`, `3d-game`, `webgl`, `stealth-game`, `indie-game`

## Play the demo

**Online (GitHub Pages):** after you enable Pages (see below), the game runs at
`https://<your-username>.github.io/ghost-bounty-demo/`

**Offline / locally:** download the repository (or the ZIP), keep `index.html` and `three.min.js` in the same folder, and open `index.html` in a modern browser. No internet connection is needed; the 3D engine is bundled.

## What is in the demo

- 2 full contracts (of the 50-contract game)
- Eliminate marked targets while guards patrol, and decide whether to be loud or quiet
- Limited rounds per mission: every bullet counts
- Armory and Suit Shop with 12 weapons, attachments (optics, suppressors, lasers, flashlights, triggers), six-stat weapon cards, armor and ammo upgrades
- Suit abilities: Ghost Cloak, Adrenal Boost, Threat Scan
- First-person and third-person views, scoped aiming with mouse-wheel zoom
- Four difficulties: Recruit, Regular, Hardened, Veteran
- On-screen touch controls for phones and tablets (switch on in the main menu)
- You start the demo with $1,500 to try the shop

The full game adds 50 contracts, boss missions with reinforcements and forced-stealth contracts.

## Controls

| Action | Keyboard / mouse | Mobile |
|---|---|---|
| Move | W A S D | Left joystick |
| Look | Mouse | Drag on right side |
| Fire | Left mouse | FIRE |
| Aim / scope | Right mouse | AIM |
| Scope zoom | Mouse wheel | ZOOM + / ZOOM − |
| Sprint / hold breath (scoped) | Shift | – |
| Jump / Crouch | Space / C | JUMP / CROUCH |
| Reload | R | RELOAD |
| Switch weapon | 1 / 2 | SWAP |
| First / third person | V | VIEW |
| Ghost Cloak / Adrenal Boost / Threat Scan | Q / E / F | CLOAK / BOOST / SCAN |
| Flashlight | G | LIGHT |
| Pause | Esc | II |

## Requirements

A recent Chrome, Edge, Firefox or Safari with **WebGL enabled** (hardware acceleration on). Progress (money, unlocks, loadout) is saved in your browser's local storage.

## Publish on GitHub Pages

1. Create a new public repository named `ghost-bounty-demo`.
2. Upload `index.html`, `three.min.js` and `README.md` to the root of the repository.
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose branch `main` and folder `/ (root)`, then save.
4. After a minute your demo is live at `https://<your-username>.github.io/ghost-bounty-demo/`.

## Troubleshooting

- **Black screen / "could not start" message:** enable hardware acceleration in your browser and update the browser. Make sure `three.min.js` sits next to `index.html`.
- **Screen stops turning / mouse look stuck:** the mouse must be captured by the game. Click the game (or press Resume on the pause screen) to capture it; Esc releases it. If your browser blocks mouse capture, move the cursor toward the left, right, top or bottom of the screen to keep turning, or use the arrow keys. Make sure you uploaded the newest `index.html` and hard-refresh the page (Ctrl+F5).
- **Touch controls missing:** open the main menu and switch "Mobile touch controls" ON, then accept a contract.
- **Progress lost:** progress lives in your browser's local storage, so clearing site data or using private browsing resets it.

## Copyright and license

© 2026 AlphaZolo. All rights reserved. GHOST BOUNTY, its name, game design, code, artwork and all related content are the intellectual property of the copyright holder. This demo is provided free of charge for personal, non-commercial play and evaluation only. You may not copy, modify, redistribute, resell, host elsewhere, reverse engineer or create derivative works from this demo or any part of it without prior written permission. The demo is provided "as is", without warranty of any kind. The full game is a separate product. This project bundles [three.js](https://threejs.org/) r128 as `three.min.js` (MIT License, © three.js authors), which remains the property of its authors. All characters, organizations and events in the game are fictional.
