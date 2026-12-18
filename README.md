# ✨ Lumo Firefly Garden

[![HTML5](https://img.shields.io/badge/HTML5-Single%20File-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-Canvas%202D%20%26%20Web%20Audio-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
[![PWA Ready](https://img.shields.io/badge/PWA-Service%20Worker-6d4aff)](https://web.dev/progressive-web-apps/)

An interactive, single-file HTML5 Canvas firefly-catching game featuring seasonal gardens, jar progression, combo streak effects, ambient Web Audio, and dynamic weather shifts.

## 🆕 What's New in This Update

- **Configurable Weather Shift Interval:** New **Weather shift every** slider (`10s`–`90s`, default `25s`) in Settings, persisted in `localStorage`.
- **Soft Drifting Mist Wisps:** Low-opacity radial mist layers that drift with the active wind vector (`curWindX`), bob gently across the garden, and fade smoothly when weather shifts are disabled or Low-power mode is enabled.
- **Focused Firefly Gameplay:** Clean swarm experience centered on normal, split, mini, and golden fireflies alongside power-ups (`Freeze`, `Magnet`, `Double`) and jar upgrades.

## ✨ Features

- **Catch & Sweep Gameplay:** Click, tap, or drag across the canvas to catch fireflies and collect power-up drops, complete with dynamic swipe trails and combo streak shimmer.
- **Jar / Lantern Progression:** Upgrade from **Mason Jar (`Lv.1`)** → **Paper Lantern (`Lv.2`)** → **Moss Terrarium (`Lv.3`)** → **Crystal Lantern (`Lv.4`)** to unlock wider catch reach and orbiting jar orbs.
- **Seasonal Gardens & Weather Cycles:** Switch between **Night**, **Snow**, **Ocean**, and **Void**—each with its own weather moods (wind drift, grass sway, drift scaling, mist intensity, and toast updates).
- **Audio & Performance Controls:** Synthesized Web Audio chimes, golden-catch arpeggios, optional ambient pad music, animated garden silhouettes, live FPS readout, and **Low-power mode** (24 FPS cap, reduced DPR, trimmed particles).
- **Persistence & Offline Support:** Automatically saves high scores and settings to `localStorage` and registers `./sw.js` with `manifest.json`.

## 🎮 Controls & Shortcuts

| Action | Control |
| :--- | :--- |
| Catch / Sweep | Mouse drag or touch swipe |
| Toggle Settings | `S` or ⚙️ button |
| Pause / Resume | `P` or ⏸ / ▶ button |
| Mute / Unmute | `M` |

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone [https://github.com/YOUR-USERNAME/YOUR-REPO.git](https://github.com/YOUR-USERNAME/YOUR-REPO.git)
   cd YOUR-REPO
