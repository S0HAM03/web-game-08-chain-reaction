# 💥 Chain Reaction — Color Battle

A **2–4 player same-screen** explosive chain reaction game. Click a cell to place your orb, fill it to its critical mass and it **EXPLODES** — sending orbs to every neighbor and potentially triggering a massive cascade that conquers the entire board!

> **Deployable on CrazyGames as a single `index.html` file — no server required.**

---

## 🎮 How to Play

1. **Select 2–4 players** on the menu screen
2. **Take turns** clicking any empty cell or one of your own cells
3. Each cell has a **critical mass** based on its position:
   - Corner cells → **2** orbs to explode
   - Edge cells → **3** orbs to explode
   - Centre cells → **4** orbs to explode
4. When a cell reaches its critical mass → **EXPLOSION!**
   - All orbs fly to neighbouring cells
   - Converts those neighbours to your colour
   - If they overflow → they also explode → **chain reaction!**
5. **Eliminate all opponents** by converting every cell to your colour

> 🏆 Last colour standing wins!

---

## ✨ Features

- **2 to 4 players** on a single device (pass-the-phone)
- **BFS chain reaction engine** — cascades resolve step-by-step with smooth animation
- **Explosion flash animation** — cells burst white and spread orbs to neighbours
- **Neon glow orbs** with radial gradient and box-shadow lighting
- **Turn banner** — slides in showing whose turn it is
- **Live orb counter** per player in the top bar
- **Win screen** with confetti burst and neon name glow
- **Sound effects** via Web Audio API (no external dependencies)
- **Fully responsive** — works on mobile, tablet, desktop
- **Zero dependencies** — single `index.html`, no npm, no build step

---

## 🧠 Game Logic

```
Critical Mass = number of adjacent cells
  Corner  (4 total)  → CM = 2
  Edge    (22 total) → CM = 3
  Centre  (30 total) → CM = 4

On explosion at cell (r, c):
  cell.count -= criticalMass(r, c)
  if cell.count == 0: cell.owner = none
  for each neighbour (nr, nc):
    neighbour.owner = currentPlayer
    neighbour.count++
    if neighbour.count >= criticalMass(nr, nc): queue.push(neighbour)

Win: only one player's colour remains after all players have moved
```

---

## 🚀 Deploying to CrazyGames

This game is designed for CrazyGames submission:

1. **Upload** the single `index.html` file directly in the developer portal
2. CrazyGames hosts it on their CDN — **you pay nothing**
3. Optionally integrate the **CrazyGames SDK** for ad revenue:
   ```html
   <script src="https://sdk.crazygames.com/crazygames-sdk-v3.js"></script>
   ```
   Add `gameplayStart()` / `gameplayStop()` calls around game sessions

---

## 🎨 Design

- **Background**: `#080818` (deep dark navy)
- **Grid cells**: subtle dark panels with neon border glow when owned
- **Orbs**: radial gradient + neon box-shadow in player colour
- **Fonts**: Bungee (display) + Nunito (body) via Google Fonts
- **Player colours**:
  | Player | Colour |
  |--------|--------|
  | P1 | `#FF2A5F` — Red/Pink |
  | P2 | `#00E5FF` — Cyan |
  | P3 | `#00FF66` — Green |
  | P4 | `#FFD700` — Yellow |

---

## 📁 Structure

```
chain-reaction/
└── index.html    ← Entire game (HTML + CSS + JS, ~500 lines)
```

---

## 📄 License

MIT — Free to use, modify, and submit to game portals.
