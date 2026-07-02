# 🎆 Particle Fireworks

> **High-performance particle fireworks engine** — click anywhere, thousands of neon particles explode with realistic gravity, drag, friction, glitter trails, and a soft fade-out.

---

## ✨ About

**Particle Fireworks** is a single-file HTML5 Canvas demo. Open it in any modern browser, click anywhere on the canvas, and watch a fluorescent burst bloom with thousands of particles that obey real physics — gravity, air drag, friction — spark with random glitter, and gently fade into nothing.

All physics, rendering, and effects live in **one HTML file** with zero dependencies. No build step. No install.

> 🎬 **Try it:** [`index.html`](./index.html) → just double-click and click around.

---

## 🎨 Features

| Feature | Detail |
|---|---|
| 🎯 **Click to launch** | Spawns bursts at any cursor position on the canvas |
| 🌍 **Real physics** | Gravity acceleration (g ≈ 9.81 m/s² scaled), air drag, friction at ground |
| ✨ **Glitter trails** | Each particle flickers with random opacity, leaves a glowing tail |
| 🌈 **Neon palette** | Hot fluorescent hues — pink, cyan, yellow, magenta, lime |
| ⚡ **High performance** | 2,000+ particles per burst at 60fps via `globalCompositeOperation = 'lighter'` |
| 📦 **Zero deps** | One HTML file. Works offline. |

---

## 🧪 Tech Notes

- **Renderer:** HTML5 Canvas 2D
- **Glow:** Additive blending via `globalCompositeOperation = 'lighter'`
- **Physics:** simple Euler `v = v + a`, per-frame force application, NaN/Infinity guards
- **Trail:** per-particle tail array, rendered afterglow style
- **Glitter:** per-tick random opacity multiplier (`0.5 ~ 1.0`)

---

## 🤖 Attribution

This project was generated as a **coding mission** by:

- **Engine:** [OpenCode](https://github.com/sst/opencode) — open-source AI coding agent for the terminal
- **Model:** **MiniMax-M3** (`MiniMax-M3`)
- **Provider:** [MiniMax](https://MiniMax.com)

### 📝 Prompt used

> "마우스 클릭 지점에서 현실적인 중력 가속도, 마찰력, 공기 저항이 모두 계산된 형광색 불꽃놀이가 터지며 수천 개의 파티클이 사방으로 비산하고, 각 파티클이 소멸할 때까지 반짝이는 글리터 효과와 함께 꼬리를 남기며 부드럽게 페이드 아웃되는 고성능 파티클 엔진을 자바스크립트로 작성해줘.
>
> **Implementation Advice:** Use HTML5 Canvas. Use `globalCompositeOperation = 'lighter'` for the glowing effect. Simple physics (`v = v + a`) works well. The 'glitter' can be random opacity flickering. 모든 의존관계의 코드를 하나의 HTML에 담는 형태로 코드 작성."

---

## 🚀 Run locally

```bash
# Just open it
open index.html

# Or serve it
python3 -m http.server 8000
# then visit http://localhost:8000
```

---

## 📜 License

MIT
