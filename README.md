<div align="center">

<img src="velora/logo.svg" alt="Velora Studio Logo" width="280" />

# Velora Studio

### Architecture of Silence

**A zero-framework, zero-bundler architectural web experience exploring acoustic serenity through custom WebGL living-photography shaders, procedural WebAudio synthesis, SVG mask choreography, and native View Transitions.**

<p>
  <a href="https://annoris.github.io/velora-studio/">
    <img src="https://img.shields.io/badge/Live_Demo-Launch_Interactive_Site-101e26?style=for-the-badge&logo=githubpages&logoColor=e8edf0" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/WebGL-Custom_GLSL-ba8b70?style=for-the-badge&logo=webgl&logoColor=101e26" alt="WebGL Custom GLSL" />
  <img src="https://img.shields.io/badge/WebAudio-0KB_Procedural_DSP-3b4d57?style=for-the-badge" alt="WebAudio Procedural DSP" />
  <img src="https://img.shields.io/badge/Zero_Build-Vanilla_ES-101e26?style=for-the-badge&logo=javascript&logoColor=e8edf0" alt="Zero Build Vanilla ES" />
  <img src="https://img.shields.io/badge/Playwright_QA-6%2F6_Routes_Passing-2a5948?style=for-the-badge" alt="Playwright QA Passing" />
</p>

### 🚀 [Launch Live Interactive Experience → `https://annoris.github.io/velora-studio/`](https://annoris.github.io/velora-studio/)

<br />

<img src="velora/velora-studio-linkedin-demo.gif" alt="Velora Studio Live Interactive Walkthrough" width="100%" />

</div>

---

## Why I Built This

Most luxury architecture sites either drown the browser in 40 MB of autoplay MP4 loops and heavy animation libraries, or ship static PDF-like galleries that feel lifeless the moment you scroll. I wanted to see how far modern web platform primitives alone could go when treated with the restraint of an acoustic architect.

**Velora Studio** (*“Architecture of silence.”*) is built around a single measurable premise: designing private residences where the interior bedroom noise floor is **25 dB or less** — quieter than a whisper, written into the contract. Every visual and technical choice reinforces that premise:

- **Color & Material System:** Deep lake **Midnight (`#101e26`)**, warm architectural **Bronze (`#ba8b70`)**, and acoustic paper **Frost (`#e8edf0`)** — calibrated for high-contrast editorial typography without harsh pure-black/pure-white glare.
- **Zero Frameworks, Zero Bundler, Zero Dependencies:** No React, no Three.js, no GSAP, no Vite, no npm install. Six semantic HTML routes and seven focused vanilla ES modules run straight from static files, keeping the runtime transparent, portable, and fast.
- **Acoustic Storytelling in Code:** Instead of faking atmosphere with bloated media, water reflections and pine-wind motion are computed per-pixel in a tiny GLSL shader, and the ambient soundscape (`68 dB` city street fading to `25 dB` interior silence as you scroll) is synthesized mathematically in real time with `AudioContext`.

---

## Visual Walkthrough (Live Screenshots)

All six frames below were captured directly from the live production deployment at [`https://annoris.github.io/velora-studio/`](https://annoris.github.io/velora-studio/) on macOS Metal-accelerated Chromium (`1440×900` desktop & `390×844` mobile) after preloader settlement, font loading, and WebGL shader initialization.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="velora/01-hero-architecture-of-silence.png" alt="Velora Studio Hero — Architecture of Silence with WebGL Lake Reflection" width="100%" />
      <p><strong>01 · Hero &amp; Living WebGL Lake Reflection (<code>/</code>)</strong><br />
      Monumental <code>Instrument Serif</code> display typography reflected across a real-time GLSL lake surface. The top telemetry bar anchors the narrative immediately: <code>NOW: 68 DB · YOUR CITY, RIGHT NOW</code> paired with the scroll prompt <code>68 → 25 DB</code>.</p>
    </td>
    <td width="50%" valign="top">
      <img src="velora/02-four-layers-acoustics.png" alt="Silence Has a Number — Decibel Scale and Acoustic Architecture" width="100%" />
      <p><strong>02 · Acoustic Scale &amp; Measured Silence (<code>/</code>)</strong><br />
      Frost paper surface (<code>#e8edf0</code>) framing the studio's decibel ladder from <code>70 dB</code> evening traffic down to <code>25 dB</code> (<em>“A Velora bedroom · written in the contract”</em>), paired with architectural corridor photography and the live right-edge dB tracker.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="velora/03-day-at-lull-house.png" alt="A Day at Lull House, Measured — 5-Moment Interactive Timeline" width="100%" />
      <p><strong>03 · Interactive 5-Moment Day Cycle (<code>/</code>)</strong><br />
      <em>“A day at Lull House, measured.”</em> Toggling between <code>06:10</code> (31 dB), <code>09:00</code> (34 dB), <code>14:30</code> (28 dB — shown active), <code>19:00</code> (33 dB), and <code>23:40</code> (21 dB) synchronizes responsive photography, WebGL shader masks, and the live procedural soundscape.</p>
    </td>
    <td width="50%" valign="top">
      <img src="velora/04-lull-house-case-study.png" alt="Lull House Architectural Case Study" width="100%" />
      <p><strong>04 · Lull House Case Study (<code>/project/lull-house/</code>)</strong><br />
      Full-bleed pine forest &amp; travertine pavilion hero reached via native View Transitions. Displays real site telemetry (<code>29 DB A DAY, ON AVERAGE</code> · <code>30 MIN TO LVIV</code> · <code>1.2 KM TO THE NEAREST ROAD</code>) and drops the live meter to <code>21 DB</code>.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="velora/05-method-five-steps.png" alt="Method — Five-Step Architectural and Acoustic Process" width="100%" />
      <p><strong>05 · Five-Step Acoustic Methodology (<code>/method/</code>)</strong><br />
      Asymmetric split layout pairing Midnight ink (<code>#101e26</code>) with field acoustic measurement photography. Introduces the studio's five-stage workflow from overnight plot logging (<code>27 DB · ON A PLOT, MEASURING</code>) to final commissioning.</p>
    </td>
    <td width="50%" valign="top">
      <img src="velora/06-mobile-responsive.png" alt="Mobile Responsive Homepage at 390x844" width="100%" />
      <p><strong>06 · Mobile Responsive Craft (<code>390×844</code>)</strong><br />
      Tight editorial rhythm on narrow viewports with dedicated <code>SOUND OFF</code> and <code>MENU</code> pills, fluid clamped typography, centered lake reflection framing, and verified <code>0px</code> horizontal overflow across all six routes.</p>
    </td>
  </tr>
</table>

---

## Under the Hood — Real Engineering Notes

<details>
<summary><strong>1. Zero-Dependency WebGL Shaders (<code>fx.js</code> &amp; <code>live.js</code>)</strong> — RGB live-mask displacement &amp; automatic software-GPU fallback</summary>

<br />

Rather than shipping heavy looping background videos, `live.js` mounts a lightweight `webgl` `<canvas>` overlay directly over key architectural photographs (`hero`, `day-cycle`, `contact`) and drives all ambient motion inside a single `precision mediump float` fragment shader using a companion `*-live.png` RGB control mask:

- **Red channel (`m.r`) — Water Ripples & Specular Glint:** Dual-frequency sine wave UV distortion along the lake surface plus a luminance-weighted specular highlight (`pow(max(g, 0.), 10.) * smoothstep(.35, .8, l)`) so reflections shimmer without washing out shadows.
- **Green channel (`m.g`) — Wind Sway & Atmospheric Mist:** Organic foliage displacement and subtle procedural mist drift (`mix(c, vec3(.80, .82, .84) * (.55 + .6 * l), E.x * m.g * n)`).
- **Blue channel (`m.b`) — Interior Light Breathing:** Gentle, non-periodic warm light modulation (`(.55 + .45 * sin(t * .85)) * (.75 + .25 * sin(t * .31))`) inside glazed living rooms.

**Defensive GPU & Battery Engineering:**
- **Software-Renderer Guard:** Queries `WEBGL_debug_renderer_info` and tests the unmasked renderer string against `/swiftshader|llvmpipe|softpipe|software rasterizer|microsoft basic render/i`. On headless or CPU-rasterized devices, WebGL cleanly aborts and removes the canvas so the crisp static photograph renders at 60 FPS with zero jank (overridable via `?live=force` for QA).
- **Adaptive Scaling & Lifecycle:** Honors `prefers-reduced-motion: reduce` and `navigator.connection.saveData`, downscales oversized source images onto a high-smoothing offscreen 2D canvas prior to `texImage2D`, pauses off-screen canvases via `IntersectionObserver`, and automatically steps resolution down to `0.5x` if frame rate dips below `20 FPS`.
- **Choreography (`fx.js`):** Pairs the shader layer with `IntersectionObserver`-driven staggered editorial reveals, SVG mask choreography, and scroll-linked parallax transforms.

</details>

<details>
<summary><strong>2. Procedural WebAudio Soundscape (<code>sound.js</code>)</strong> — Zero audio files, scroll-coupled 68 dB → 25 dB acoustic synthesis</summary>

<br />

Clicking **SOUND OFF → ON** never fetches a single `.mp3` or `.wav` file. `sound.js` lazily initializes a WebAudio `AudioContext` strictly on user gesture and synthesizes an entire living acoustic environment on the fly:

- **Continuous Noise & Resonance Layers:**
  - *Distant City Traffic:* Procedural brown noise buffer through a `320 Hz` lowpass `BiquadFilterNode`.
  - *Passing Cars:* White noise through a dynamically sweeping `520 Hz` bandpass filter (`380–640 Hz`) with randomized attack/decay gain envelopes.
  - *Urban Mains Hum:* Three phase-locked oscillators at `50 Hz`, `100 Hz`, and `150 Hz` (`1.0`, `0.5`, `0.2` gain ratios).
  - *Pine Wind & Gusts:* White noise sculpted by a `900 Hz` bandpass + `2600 Hz` lowpass with slow stochastic gust modulation.
  - *Lake Water & 21 dB Room Tone:* Brown noise filtered at `520 Hz` (modulated lapping) and `140 Hz` (deep interior stillness).
- **Stochastic Micro-Events (routed through a `130 ms` feedback delay & `StereoPannerNode`):**
  - *Birdsong:* Multi-chirp `2.4–4.6 kHz` exponential FM sine sweeps.
  - *Morning Porcelain Cup:* Four-partial inharmonic bell synthesis (`1830`, `3170`, `4890`, `6620 Hz`).
  - *After-Rain Drips:* Rapid `900–1800 Hz` downward pitch sweeps.
  - *Tactile UI Cues:* Subtle dual-oscillator pointer hover/click ticks (`2100 → 1500 Hz` sine + `640 → 420 Hz` triangle).
- **Scroll & Section Coupling:** Maps vertical scroll progress to a continuous **`68 dB → 25 dB`** crossfade from city traffic to quiet forest/room tone, locks onto the exact five acoustic presets when viewing *A day at Lull House, measured* (`31`, `34`, `28`, `33`, `21 dB`), ducks the master lowpass filter to `650 Hz` when dialogs open, exposes live `AnalyserNode` (`fftSize = 512`) frequency bands, and suspends automatically on `visibilitychange`.

</details>

<details>
<summary><strong>3. SVG Mask Choreography, Native View Transitions &amp; Relative Portability</strong> — Zero-build subpath resilience</summary>

<br />

Deploying a multi-page static site under a GitHub Pages subpath (`/velora-studio/`) without a bundler usually breaks either root-relative `/img/...` URLs, font paths, or cross-page transitions. Here is how Velora stays 100% portable:

- **Script-Relative Asset Resolution:** Instead of hardcoding `/velora-studio/` or root `/` paths in JS, runtime asset loaders resolve the site root dynamically from the script's own URL:
  ```js
  const BASE = new URL("../", document.currentScript.src).href;
  ```
  Whether served from `http://localhost:8080/`, `https://annoris.github.io/velora-studio/`, or a custom apex domain, companion `img/{id}-live.png` masks and route assets resolve cleanly every time.
- **6 Self-Hosted WOFF2 Subsets (Zero Google Fonts Requests):**
  - `instrument-serif-latin.woff2` & `instrument-serif-latin-ext.woff2` (editorial display headings)
  - `inter-tight-latin.woff2` & `inter-tight-latin-ext.woff2` (body & architectural captions)
  - `geist-mono-500-latin.woff2` & `geist-mono-500-latin-ext.woff2` (decibel telemetry, coordinates, timestamps)
- **Responsive Art Direction & Native View Transitions:** Every photograph uses responsive `<picture>` markup (`AVIF` → `WebP` → `JPEG` across `480w`–`3200w`) paired with native cross-document View Transitions and session-coordinated photo handoffs between `/project/` and individual residence case studies.

</details>

<details>
<summary><strong>4. Automated Playwright QA Scorecard</strong> — Verified live across all 6 routes on Desktop (1440×900) &amp; Mobile (390×844)</summary>

<br />

Automated Chromium verification executed against `https://annoris.github.io/velora-studio/` (Metal GPU active: `ANGLE Metal Renderer: Apple M4`, `3` WebGL canvases active):

| Route | HTTP | Images Loaded | Broken Images | 404s | Console / Page Errors | Desktop Overflow (`1440×900`) | Mobile Overflow (`390×844`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `/` | `200` | `22` | `0` | `0` | `0` | `0px` | `0px` |
| `/project/` | `200` | `5` | `0` | `0` | `0` | `0px` | `0px` |
| `/project/lull-house/` | `200` | `15` | `0` | `0` | `0` | `0px` | `0px` |
| `/project/pine-court/` | `200` | `6` | `0` | `0` | `0` | `0px` | `0px` |
| `/method/` | `200` | `8` | `0` | `0` | `0` | `0px` | `0px` |
| `/privacy/` | `200` | `1` | `0` | `0` | `0` | `0px` | `0px` |

**Interactive Flows Verified:**
- **5-Moment Day Cycle (`home.js`):** All 5 timeline controls (`06:10 · 31 dB`, `09:00 · 34 dB`, `14:30 · 28 dB`, `19:00 · 33 dB`, `23:40 · 21 dB`) interactively swap photography, decibel readout, and WebGL live masks without layout shift.
- **3-Step Acoustic Brief Modal (`modal.js`):** Progressive `<dialog id="start">` flow (*01 Location* → *02 Target Quietness `20–45 dB`* → *03 Contact Details*) animates the `68 dB → 25 dB` acoustic calibration and renders a local confirmation receipt (`Request VL-XXXX · Received · 25 dB`) with zero external data transmission.

</details>

---

## System Architecture

```mermaid
flowchart LR
    HTML["6 Static HTML Routes<br/>(Native View Transitions)"] --> CSS["site.css<br/>(12-Col Grid, 6 WOFF2 Fonts, Tokens)"]
    HTML --> SITE["site.js<br/>(Preloader, Nav, Route State)"]
    SITE --> FX["fx.js<br/>(Scroll Reveals & SVG Masks)"]
    SITE --> HOME["home.js<br/>(5-Moment Day Cycle & Counters)"]
    SITE --> LIVE["live.js<br/>(GLSL RGB-Mask Shaders & FPS Guard)"]
    SITE --> SOUND["sound.js<br/>(0KB Procedural WebAudio DSP)"]
    SITE --> MODAL["modal.js<br/>(3-Step 68→25 dB Brief Dialog)"]
```

For a deeper breakdown of the runtime pipeline, shader uniforms, and asset layout, see [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Routes & Experience Map

| Route | Live URL | Experience |
| :--- | :--- | :--- |
| Home | [`/`](https://annoris.github.io/velora-studio/) | Living WebGL lake hero, acoustic decibel ladder (`70 → 25 dB`), four architectural layers, selected residences, 5-moment Lull House day cycle, and 3-step brief modal |
| Projects | [`/project/`](https://annoris.github.io/velora-studio/project/) | Curated residential index with seamless cross-document View Transitions |
| Lull House | [`/project/lull-house/`](https://annoris.github.io/velora-studio/project/lull-house/) | Yavoriv Forest 160 m² residence case study — `29 dB` daily average, `21 dB` bedroom floor |
| Pine Court | [`/project/pine-court/`](https://annoris.github.io/velora-studio/project/pine-court/) | Courtyard residence case study exploring sheltered acoustic buffering |
| Method | [`/method/`](https://annoris.github.io/velora-studio/method/) | Five-step architectural & acoustic methodology from overnight plot logging to handover |
| Privacy | [`/privacy/`](https://annoris.github.io/velora-studio/privacy/) | Zero-tracker, zero-cookie, local-only browser state statement |

---

## Public Showcase vs. Static Bundle

This repository intentionally separates presentation from the compiled deployment branch:

- **`main` branch (this branch):** Curated showcase repository containing the brand vector mark (`velora/logo.svg`), recorded walkthrough (`velora/velora-studio-linkedin-demo.gif`), 6 live HD screenshots (`velora/01-*.png`–`velora/06-*.png`), `README.md`, and `ARCHITECTURE.md`.
- **`gh-pages` branch:** Clean zero-build static bundle (`.nojekyll`, `404.html`, 6 HTML routes, 7 vanilla ES modules, 6 WOFF2 fonts, responsive WebP/AVIF photography, and RGB live masks) powering [`https://annoris.github.io/velora-studio/`](https://annoris.github.io/velora-studio/).

---

## Contributing & Feedback

Spotted an acoustic edge case, WebGL shader quirk on a specific GPU, or accessibility improvement? Feel free to open an issue or reach out — thoughtful technical feedback is always welcome.

<div align="center">
  <sub>Crafted with zero frameworks, pure WebGL/WebAudio, and quiet restraint · <strong>Velora Studio — Architecture of Silence</strong></sub>
</div>
