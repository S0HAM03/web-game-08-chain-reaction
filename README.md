# Chain Reaction — Color Battle 💥

A sophisticated, highly volatile local multiplayer board game built with HTML5, CSS, and native Web Audio API. Designed specifically for the CrazyGames portal with full SDK v3 integration.

## 🎮 Play the Game
*No download required. Open `index.html` in any modern web browser to play.*

## ✨ Features
* **Explosive Physics:** Place atoms on a 9x9 grid. When a cell reaches critical mass, it explodes, taking over neighboring cells and triggering massive chain reactions.
* **Glass Dark UI:** A premium, modern "glassmorphism" aesthetic with a deep slate background, orbiting 3D atoms, and neon accents.
* **Procedural Audio Engine:** High-quality, native Web Audio API synthesizer. Features a deep space ambient drone, glassy "clink" placement sounds, and heavy bass sweeps for atom fusion explosions—no external `.mp3` files needed!
* **2 to 4 Players:** Local "pass-and-play" multiplayer. Outsmart your friends on the same device.
* **Fully Responsive:** Playable on Desktop, Tablet, and Mobile devices (touch optimized).

## 🚀 CrazyGames Integration
This project is fully compliant with the **CrazyGames HTML5 SDK (v3)** requirements:
* ✅ `sdkGameLoadingStart()` and `sdkGameLoadingStop()`
* ✅ `gameplayStart()` and `gameplayStop()`
* ✅ `requestAd('midgame')` on Rematch
* ✅ **Strict Audio Policies:** Muted by default on boot, pauses during ads, and pauses when the browser tab loses focus (`visibilitychange`).

## 🛠️ Tech Stack
* **HTML5**
* **CSS3** (CSS Grid, Flexbox, Keyframe Animations, Glassmorphism)
* **Vanilla JavaScript** (ES6, Web Audio API, Canvas/DOM manipulation)

## 💡 How to Play
1. The game starts with an empty grid.
2. Players take turns placing a single atom of their color in either an **empty cell** or a **cell they already control**.
3. A cell can hold a maximum number of atoms equal to its neighboring cells (corners hold 1, edges hold 2, middle cells hold 3).
4. If an atom is placed into a cell that is at its limit, it **explodes**! The atoms spread to the adjacent cells, converting them to the exploding player's color and adding 1 atom to them.
5. This can trigger a **Chain Reaction** if the neighboring cells also reach critical mass.
6. A player is eliminated when they have no atoms left on the board. The last player standing wins!

---
*Created by S0HAM03*
