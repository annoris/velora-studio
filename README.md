<div align="center">

<img src="velora/logo.svg" alt="Velora Studio Logo" width="280" />

# Velora Studio

### Architecture of Silence

**A zero-build editorial architectural experience exploring acoustic serenity through WebGL living photography, generative WebAudio soundscapes, SVG mask choreography, and native View Transitions.**

<p>
  <a href="https://annoris.github.io/velora-studio/">
    <img src="https://img.shields.io/badge/Live_Demo-Launch_Interactive_Site-101e26?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/WebGL-Live_Shaders-3b4d57?style=for-the-badge&logo=webgl&logoColor=white" alt="WebGL" />
  <img src="https://img.shields.io/badge/WebAudio-Acoustic_Engine-5a6b73?style=for-the-badge" alt="WebAudio" />
  <img src="https://img.shields.io/badge/Zero_Build-Vanilla_ES-101e26?style=for-the-badge&logo=javascript&logoColor=white" alt="Zero Build Vanilla ES" />
</p>

### 🚀 [Launch Live Interactive Demo → `https://annoris.github.io/velora-studio/`](https://annoris.github.io/velora-studio/)

<br />

<img src="velora/velora-studio-linkedin-demo.gif" alt="Velora Studio Interactive Showcase" width="100%" />

</div>

---

## Highlights & Interactive Craft

- **Living WebGL Photography (`live.js`)** — Subtle, real-time displacement & atmospheric motion shaders layered over architectural photography with automatic FPS monitoring, dynamic resolution scaling, and `IntersectionObserver` pausing.
- **Measured Day-Cycle Showcase (`home.js`)** — Interactive *“A day at Lull House, measured”* timeline toggling across five acoustic & lighting moments (`06:10 · 31 dB` through `23:40 · 21 dB`) with synchronized photography and WebGL shader transitions.
- **Generative WebAudio Soundscape (`sound.js`)** — Optional, user-initiated ambient acoustic layer calibrated to room silence with smooth gain envelopes and session persistence.
- **Editorial Motion & SVG Choreography (`fx.js` & `site.js`)** — Scroll-linked parallax, kinetic serif/sans typography reveals, custom pointer feedback, and multi-page View Transitions across all six routes.
- **3-Step Acoustic Brief Modal (`modal.js`)** — Guided project intake with target decibel calibration (`20–45 dB`), acoustic metaphor feedback, and interactive demo confirmation (`Request VL-XXXX · Received · 25 dB`).
- **Privacy-First & Accessible** — Zero third-party trackers, zero cookies, responsive `1440px` desktop to `390px` mobile layouts with zero horizontal overflow, and full `prefers-reduced-motion` support.

---

## Multi-Route Experience

| Route | Experience |
| :--- | :--- |
| [`/`](https://annoris.github.io/velora-studio/) | Editorial home — Hero, acoustic numbers, four architectural layers, selected residences, interactive day-cycle toggle, and 3-step brief modal |
| [`/project/`](https://annoris.github.io/velora-studio/project/) | Selected residential projects index with seamless View Transitions |
| [`/project/lull-house/`](https://annoris.github.io/velora-studio/project/lull-house/) | Lull House architectural & acoustic case study |
| [`/project/pine-court/`](https://annoris.github.io/velora-studio/project/pine-court/) | Pine Court courtyard residence case study |
| [`/method/`](https://annoris.github.io/velora-studio/method/) | Five-step architectural & acoustic methodology |
| [`/privacy/`](https://annoris.github.io/velora-studio/privacy/) | Local-only browser state & zero-tracker notice |

---

## System Architecture

```mermaid
flowchart LR
    HTML["6 Static HTML Routes<br/>(Multi-Page + View Transitions)"] --> CSS["site.css<br/>(12-Col Grid, Fluid Type, Motion)"]
    HTML --> SITE["site.js<br/>(Navigation, Preloader, State)"]
    SITE --> FX["fx.js<br/>(Scroll Reveals & SVG Masks)"]
    SITE --> HOME["home.js<br/>(Day-Cycle Timeline & Counters)"]
    SITE --> LIVE["live.js<br/>(WebGL Shaders & FPS Guard)"]
    SITE --> SOUND["sound.js<br/>(WebAudio Ambient Engine)"]
    SITE --> MODAL["modal.js<br/>(3-Step Acoustic Brief Modal)"]
```

See [ARCHITECTURE.md](ARCHITECTURE.md) for a concise technical breakdown of the zero-build vanilla runtime, shader pipeline, and asset strategy.

---

> **Curated Showcase Notice:** This repository serves as a curated interactive showcase & GitHub Pages deployment for **Velora Studio — Architecture of Silence (2026)**. Explore the live experience at [`https://annoris.github.io/velora-studio/`](https://annoris.github.io/velora-studio/).
