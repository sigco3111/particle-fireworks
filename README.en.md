# 🎆 Particle Fireworks

> High-performance HTML5 Canvas particle fireworks engine — thousands of neon particles burst from any click point with realistic gravity, drag, friction, glitter flicker, glowing trails, and a soft fade-out.

[🇰🇷 한국어](./README.md) · [🇺🇸 English](#)

---

## 🎬 Live Demo

> **👉 [https://sigco3111.github.io/particle-fireworks/](https://sigco3111.github.io/particle-fireworks/)** — open and run in any browser (60fps)

| | |
|---|---|
| ![Demo](https://img.shields.io/badge/Live-Demo-222222?style=for-the-badge&logo=githubpages&logoColor=white) | [![Repo](https://img.shields.io/badge/GitHub-sigco3111%2Fparticle--fireworks-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sigco3111/particle-fireworks) |
| ![Status](https://img.shields.io/badge/Status-Live-22C55E?style=flat-square) | ![Stack](https://img.shields.io/badge/Stack-Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| ![License](https://img.shields.io/badge/License-MIT-F1C40F?style=flat-square) | ![Deps](https://img.shields.io/badge/Dependencies-0-9CA3AF?style=flat-square) |

### 🎮 Quick Start
1. Click the demo link above — page opens in your browser
2. **Click anywhere** on the canvas — fluorescent fireworks ignite 🎆
3. **Multiple clicks** — simultaneous bursts from many positions
4. **Mouse drag** — rapid burst stream
5. That's it. Pure click-to-play, no controls needed.

---

## 🤖 Attribution (How this was made)

This project's code was **auto-generated** using the following model and prompt.

| Field | Value |
|---|---|
| **Model** | MiniMax-M3 |
| **Execution env** | OpenCode CLI |
| **Repository** | [`sigco3111/particle-fireworks`](https://github.com/sigco3111/particle-fireworks) |
| **License** | MIT |
| **Dependencies** | None (Vanilla JS, single HTML file) |

### 📝 Prompt used (verbatim)

```
Write a high-performance JavaScript particle engine: fluorescent fireworks
burst from mouse click points, with realistic gravity acceleration, friction,
and air resistance calculated for every one of thousands of particles that
scatter in all directions. Each particle must twinkle with a glitter effect
while leaving a trailing tail, fading out smoothly as it dies.

Implementation Advice: Use HTML5 Canvas. Use globalCompositeOperation = 'lighter'
for the glowing effect. Simple physics (v = v + a) works well. The "glitter"
can be random opacity flickering. Put all dependency-free code into one HTML file.
```

---

## ✨ Features

- 🎯 **Click to launch** — burst at any cursor position on the canvas
- 🌍 **Real physics** — gravity (`g ≈ 9.81 m/s²` scaled), air drag, ground friction
- ✨ **Glitter flicker** — random opacity modulation per frame for that sapphire sparkle
- 🌈 **Neon palette** — hot fluorescent hues (pink, cyan, yellow, magenta, lime)
- 💫 **Trails** — per-particle movement paths accumulated as afterglow
- ⚡ **High performance** — 2,000+ particles per burst + additive blending via `globalCompositeOperation='lighter'`, stable 60fps
- 💨 **Smooth fade-out** — natural lifetime-based fade with trail decay
- 📦 **Single HTML** — zero dependencies, opens directly in a browser

---

## 🚀 Quick Start

### Option 1: Live Demo (easiest)
Click the [Live Demo](https://sigco3111.github.io/particle-fireworks/) link above → click → enjoy.

### Option 2: Just open the file
```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### Option 3: Local server (recommended)
```bash
python3 -m http.server 8000
# → http://localhost:8000
```

---

## 🎮 Controls

| Input | Effect |
|---|---|
| **Mouse click** | Launch fluorescent fireworks (~2,000+ particles per burst) |
| **Multi-click** | Simultaneous bursts from many positions |
| **Mouse drag** | Rapid burst stream (multi-fire) |
| **No hotkeys** | Click-only by design |

### Why click-only?

Minimal interaction by design. No control panels, no HUD, no settings UI — **just the simulation**. A subtle "CLICK" hint fades in/out at the canvas center until your first interaction.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Rendering** | HTML5 Canvas 2D Context |
| **Glow** | `globalCompositeOperation = 'lighter'` (additive blending) |
| **Physics** | Self-built engine (Euler integration `v = v + a`) |
| **Trails** | per-particle tail array (afterglow accumulation) |
| **Glitter** | per-tick random opacity multiplier (`0.5 ~ 1.0`) |
| **Loop** | `requestAnimationFrame` |
| **Deps** | None (Vanilla JS, single 31KB HTML) |

---

## 📂 Project structure

```
particle-fireworks/
├── index.html      # Single HTML (all code, 31KB)
├── README.md       # Korean (primary)
├── README.en.md    # English
└── LICENSE         # MIT
```

---

## 🎨 Design Choices

Six decisions made during the brainstorming phase:

| Decision | Choice | Why |
|---|---|---|
| **Physics fidelity** | Euler + drag + friction | Match user's "real physics" requirement + stability |
| **Glitter** | Random opacity flicker (`0.5~1.0`) | "Implementation Advice" verbatim + minimal GPU load |
| **Glow / additive** | `globalCompositeOperation='lighter'` | The standard pattern for neon glow |
| **Trails** | Per-particle path accumulation | Visual afterimage of scattering bursts |
| **Interaction depth** | Single input (click) — no controls | Minimal concept, only first-click hint |
| **Color palette** | Pink / cyan / yellow / magenta / lime | Hot fluorescent uniform tone |

### Want to customize?

Tweak these constants at the top of `index.html`:

```js
const CONFIG = {
  PARTICLES_PER_BURST: 2000,  // particles per burst (perf trade-off)
  GRAVITY: 0.18,              // gravity acceleration (px/frame²)
  AIR_DRAG: 0.992,            // air drag coefficient (0~1)
  FRICTION: 0.85,             // ground friction coefficient (0~1)
  TRAIL_LENGTH: 8,            // trail length
  GLITTER_MIN: 0.5,           // min glitter opacity
  GLITTER_MAX: 1.0,           // max glitter opacity
  // ... more options in code comments
};
```

For advanced users: try swapping `globalCompositeOperation='lighter'` for `'source-over'` (no accumulation, clean scatter) or `'screen'` (brighter additive tone).

---

## 📜 License

MIT © 2026 sigco3111

---

## 🙏 Acknowledgments

This project was generated with the [MiniMax-M3](https://example.com) model in an OpenCode CLI environment. Prompt engineering and design decisions were made by the repository owner.

- **Coding mission reference**: [cokac.com — 코드깎는노인](https://cokac.com/list/announcement/24)

<p align="center"><sub>🎆 Built with Canvas 2D · sigco3111 · MIT · AI-generated by MiniMax-M3</sub></p>
