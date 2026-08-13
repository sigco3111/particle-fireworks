# 🎆 Particle Fireworks

> HTML5 Canvas API 기반 형광 파티클 불꽃놀이 엔진 — 클릭 한 번에 수천 개의 형광 입자가 현실 물리(중력·공기 저항·마찰)와 함께 사방으로 비산하며, 글리터 반짝임과 부드러운 꼬리·페이드 효과로 소멸합니다.

[🇰🇷 한국어 (기본)](#) · [🇺🇸 English](./README.en.md)

---

## 🎬 라이브 데모 (Live Demo)

> **👉 [https://sigco3111.github.io/particle-fireworks/](https://sigco3111.github.io/particle-fireworks/)** — 브라우저에서 바로 실행 (60fps)

| | |
|---|---|
| ![Demo](https://img.shields.io/badge/Live-Demo-222222?style=for-the-badge&logo=githubpages&logoColor=white) | [![Repo](https://img.shields.io/badge/GitHub-sigco3111%2Fparticle--fireworks-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/sigco3111/particle-fireworks) |
| ![Status](https://img.shields.io/badge/Status-Live-22C55E?style=flat-square) | ![Stack](https://img.shields.io/badge/Stack-Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black) |
| ![License](https://img.shields.io/badge/License-MIT-F1C40F?style=flat-square) | ![Deps](https://img.shields.io/badge/Dependencies-0-9CA3AF?style=flat-square) |

### 🎮 빠른 사용법
1. 위 데모 링크 클릭 → 브라우저에서 페이지 열기
2. **아무 곳이나 마우스 클릭** — 형광 불꽃놀이 발사 🎆
3. **연속 클릭** — 다양한 위치에서 동시 폭발
4. **마우스 드래그** — 빠른 폭발 스트림
5. 끝. 별도 컨트롤 없이 클릭만으로 즐기는 미니멀 인터랙션

---

## 🤖 생성 정보 (Attribution)

이 프로젝트의 코드는 아래 모델과 프롬프트를 이용해 **자동으로 생성**되었습니다.

| 항목 | 값 |
|---|---|
| **모델** | MiniMax-M3 |
| **실행 환경** | OpenCode CLI |
| **저장소** | [`sigco3111/particle-fireworks`](https://github.com/sigco3111/particle-fireworks) |
| **라이선스** | MIT |
| **의존성** | 없음 (Vanilla JS, 단일 HTML) |

### 📝 사용된 프롬프트 (원문)

```
마우스 클릭 지점에서 현실적인 중력 가속도, 마찰력, 공기 저항이 모두 계산된 형광색 불꽃놀이가 터지며
수천 개의 파티클이 사방으로 비산하고, 각 파티클이 소멸할 때까지 반짝이는 글리터 효과와 함께 꼬리를
남기며 부드럽게 페이드 아웃되는 고성능 파티클 엔진을 자바스크립트로 작성해줘.
Implementation Advice: Use HTML5 Canvas. Use globalCompositeOperation = 'lighter' for the glowing effect.
Simple physics (v = v + a) works well. The "glitter" can be random opacity flickering.
모든 의존관계의 코드를 하나의 HTML에 담는 형태로 코드 작성.
```

---

## ✨ 주요 특징 (Features)

- 🎯 **클릭으로 발사** — 캔버스 어디서나 마우스 클릭 한 번에 형광 불꽃놀이 발사
- 🌍 **현실 물리** — 중력(`g ≈ 9.81 m/s²` 스케일), 공기 저항(drag), 지면 마찰까지 모두 적용
- ✨ **글리터 반짝임** — 매 프레임마다 무작위 opacity 변조로 사파이어 같은 반짝임 구현
- 🌈 **네온 팔레트** — 핑크·시안·옐로우·마젠타·라임 등 형광(hot fluorescent) 색상
- 💫 **꼬리(trail)** — 각 파티클의 이동 경로를 afterglow 스타일로 누적 렌더
- ⚡ **고성능** — 폭발당 2,000+ 파티클 + `globalCompositeOperation='lighter'` 가산 블렌딩으로 60fps 안정
- 💨 **부드러운 페이드** — 수명 종료까지 자연스러운 페이드아웃, 트레일도 함께 감쇠
- 📦 **단일 HTML** — 외부 의존성 0개, 파일 하나만 열면 실행

---

## 🚀 실행 방법 (Quick Start)

### 방법 1: 라이브 데모 (가장 간단)
위 [Live Demo](https://sigco3111.github.io/particle-fireworks/) 링크 클릭 → 클릭 → 즐기기.

### 방법 2: 그냥 브라우저로 열기
```bash
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### 방법 3: 로컬 서버 (권장)
```bash
python3 -m http.server 8000
# → http://localhost:8000
```

---

## 🎮 조작법 (Controls)

| 입력 | 효과 |
|---|---|
| **마우스 클릭** | 형광 불꽃놀이 발사 (폭발당 ~2,000+ 파티클) |
| **연속 클릭** | 다양한 위치에서 동시 폭발 |
| **마우스 드래그** | 빠른 폭발 스트림 (다중 발사) |
| **별도 키 없음** | 클릭만으로 모든 인터랙션 가능 |

### 왜 클릭만?

미니멀 인터랙션이 컨셉. 컨트롤 패널/HUD/설정 UI 없이 **순수하게 시뮬레이션만 즐기는** 모드. 첫 클릭 전에는 화면 중앙에 "CLICK" 힌트가 페이드인/아웃으로 부드럽게 안내합니다.

---

## Tech Stack

| 영역 | 사용 기술 |
|---|---|
| **렌더링** | HTML5 Canvas 2D Context |
| **광원 효과** | `globalCompositeOperation = 'lighter'` (가산 블렌딩) |
| **물리** | 자체 물리 엔진 (Euler 적분 `v = v + a`) |
| **트레일** | per-particle tail array (afterglow 누적) |
| **반짝임** | per-tick random opacity multiplier (`0.5 ~ 1.0`) |
| **루프** | `requestAnimationFrame` |
| **의존성** | 없음 (Vanilla JS, 31KB 단일 HTML) |

---

## 📂 프로젝트 구조

```
particle-fireworks/
├── index.html      # 단일 HTML (모든 코드 포함, 31KB)
├── README.md       # 한국어 (기본)
├── README.en.md    # English
└── LICENSE         # MIT
```

---

## 🎨 디자인 결정 (Design Choices)

브레인스토밍 단계에서 내린 결정 6가지:

| 결정 포인트 | 선택 | 이유 |
|---|---|---|
| **물리 정밀도** | Euler 적분 + drag + friction | 사용자 요구 "현실 물리" 충족 + 안정성 |
| **글리터 표현** | random opacity flicker (`0.5~1.0`) | "Implementation Advice" 명시 그대로 + GPU 부담 최소 |
| **광원/가산** | `globalCompositeOperation='lighter'` | 형광 발광(neon glow)의 표준 패턴 |
| **트레일** | per-particle 이동경로 누적 | 사방 비산하는 파티클의 시각적 잔상 표현 |
| **인터랙션 깊이** | 단일 입력(클릭) — 컨트롤 없음 | 미니멀 컨셉, 첫 클릭 유도 힌트만 |
| **색상 팔레트** | 핑크/시안/옐로우/마젠타/라임 | 형광(hot fluorescent) 톤 통일 |

### 직접 커스터마이즈하고 싶다면

`index.html` 상단에서 다음 상수를 조정하면 분위기를 바꿀 수 있어요:

```js
const CONFIG = {
  PARTICLES_PER_BURST: 2000,  // 폭발당 파티클 수 (성능 트레이드오프)
  GRAVITY: 0.18,              // 중력 가속도 (px/frame²)
  AIR_DRAG: 0.992,            // 공기 저항 계수 (0~1)
  FRICTION: 0.85,             // 지면 마찰 계수 (0~1)
  TRAIL_LENGTH: 8,            // 꼬리 길이
  GLITTER_MIN: 0.5,           // 글리터 최소 opacity
  GLITTER_MAX: 1.0,           // 글리터 최대 opacity
  // ... 더 많은 옵션은 코드 내 주석 참조
};
```

고급 사용자용: `globalCompositeOperation='lighter'`를 `'source-over'`로 바꾸면 누적 없는 깨끗한 비산, `'screen'`으로 바꾸면 더 밝은 톤의 가산 등 다른 블렌드 모드 실험 가능.

---

## 📜 License

MIT © 2026 sigco3111

---

## 🙏 Acknowledgments

이 프로젝트는 [MiniMax-M3](https://example.com) 모델과 OpenCode CLI 환경에서 생성되었습니다. 프롬프트 엔지니어링과 디자인 결정은 저장소 소유자가 직접 수행했습니다.

- **코딩미션 참조 페이지**: [cokac.com — 코드깎는노인](https://cokac.com/list/announcement/24)

<p align="center"><sub>🎆 Built with Canvas 2D · sigco3111 · MIT · AI-generated by MiniMax-M3</sub></p>
