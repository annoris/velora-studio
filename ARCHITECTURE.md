# Velora Studio — Architecture Overview

Velora Studio is engineered as a **zero-build, zero-dependency static web experience** delivered across six semantic HTML routes and seven focused vanilla ES modules.

## 1. Zero-Build Static Core & Routing

- **Routes:** `/`, `/project/`, `/project/lull-house/`, `/project/pine-court/`, `/method/`, and `/privacy/` — all using relative asset resolution so the site deploys cleanly under any subpath (including GitHub Pages `/velora-studio/`).
- **Typography & Media:** Self-hosted `woff2` variable/subset fonts (`Instrument Serif`, `Inter Tight`, `Geist Mono`) and responsive `<picture>` art direction (`AVIF` → `WebP` → `JPEG` across `480w`–`3200w`).
- **View Transitions:** Cross-document & session-coordinated photo handoffs between `/project/` and individual residence case studies, paired with scroll-position restoration.

## 2. WebGL Living Photography (`assets/live.js`)

- Renders real-time GLSL fragment shaders onto `<canvas>` overlays aligned to hero, day-cycle, and contact photography using companion `*-live.png` displacement/mask maps.
- **Adaptive Performance Guard:**
  - Defers initialization via `requestIdleCallback` after the opening reveal completes.
  - Uses `IntersectionObserver` to pause rendering when off-screen and `ResizeObserver` to keep viewport & `object-position` crop uniforms synchronized.
  - Monitors live frame rate; automatically steps down to `0.5x` resolution if FPS drops below `20`, and gracefully detaches the WebGL context if a constrained device cannot sustain smooth motion.
  - Respects `prefers-reduced-motion: reduce`.

## 3. Generative WebAudio Engine (`assets/sound.js`)

- Lazily constructs an `AudioContext` strictly on explicit user interaction (browser autoplay compliant).
- Synthesizes a subtle, non-fatiguing ambient acoustic floor with smooth fade-in/fade-out gain ramps, persisting toggle state in `sessionStorage` across route navigations.

## 4. SVG Mask Choreography & Editorial Motion (`assets/fx.js`, `assets/home.js`, `assets/site.js`)

- **Scroll & Reveal Pipeline:** `IntersectionObserver`-driven staggered text/image reveals, architectural layer transitions, and subtle scroll-linked scale/parallax transforms.
- **Interactive Day-Cycle (`home.js`):** Coordinates five measured time-of-day states (`06:10` to `23:40`) at Lull House, swapping responsive photography, updating decibel indicators, and emitting custom events so `live.js` seamlessly rebinds its WebGL texture and displacement mask.

## 5. 3-Step Acoustic Brief Modal (`assets/modal.js`)

- Progressive 3-step inquiry flow (*Location* → *Target Quietness in dB* → *Contact Details*) with focus management, keyboard escape handling, and ARIA live-region status updates.
- Interactive demo submission animates a simulated acoustic measurement countdown (`68 dB → 25 dB`) and renders a clean confirmation summary (`Request VL-XXXX · Received · 25 dB`) without transmitting personal data externally.

## 6. Deployment Topology

- **`gh-pages` branch:** Serves the static `site/` bundle with `.nojekyll` and `404.html` at `https://annoris.github.io/velora-studio/`.
- **`main` branch:** Curated showcase repository containing brand vector assets (`velora/logo.svg`), recorded showcase preview (`velora/velora-studio-linkedin-demo.gif`), `README.md`, and `ARCHITECTURE.md`.
