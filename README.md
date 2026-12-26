# StravaRecap — 2026 Year in Sport Video Studio

Zero-backend, 100% browser-side **Strava 2026 Year in Sport** `9:16` (`1080×1920`, `30 fps`) Reel generator built in a single `index.html` file with an Eduplex 3-column studio dashboard.

## Features
- **100% Client-Side Privacy:** Parses Strava `export_*.zip`, `activities.csv` (English & multilingual headers), `.gpx`, `.tcx`, `.fit`, and `.gz` routes directly in your browser using `JSZip`, `PapaParse`, `DOMParser`, and `DecompressionStream` — zero servers, API keys, or tokens.
- **3 Switchable 9:16 Templates (`1080×1920`, No Avatar):**
  1. **Year in Sport (Cream):** `#FFFDF5 → #FFE6D5` gradient, normalized stacked routes drawing in glowing `#FC6412` and cooling to semi-transparent ink, live counters settling at ~25.5s, and full-circle orange pulse at ~26.3s.
  2. **12-Month Grid → Sphere:** `#F3F0E8` archival cream, `JAN`–`DEC` 3×4 grid morphing smoothly into a rotating 3D wireframe globe highlighting your longest run.
  3. **CapCut Overlay:** Pure `#000000` background (for CapCut **Blend → Screen**) or transparent alpha mode, with solid `#FFFFFF` Medium/Bold typography and `#FC6412` active route glow + pulse.
- **Instant Client-Side Export:** Records silent 30fps `.mp4`/`.webm` via `canvas.captureStream(30)` + `MediaRecorder` and exports full-resolution `1080×1920` `.png` cover stills.

## Local Usage & Deployment
Open `index.html` directly in any modern browser, or deploy the repository root as a static site on Vercel (`main` branch, zero build step required).
