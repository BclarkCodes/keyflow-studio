# Keyflow Studio

A **free, open-source, zero-account, ad-free** touch-typing trainer, analytics workbench, and printable certificate generator built as a single offline-capable HTML file.

**Privacy first:** Everything runs 100% locally in your browser (`localStorage`). Zero servers, zero telemetry, zero ads, zero cookies, zero accounts, and zero external CDN assets.


**Live Demo:** [https://bclarkcodes.github.io/keyflow-studio/](https://bclarkcodes.github.io/keyflow-studio/)

![Keyflow Studio Preview](assets/preview.jpg)

## Features

- **Sculpted 3D Keyboard + Smooth Hand Guides:** Responsive ANSI keyboard with tactile press physics, subtle problem-key heat dots, hover spotlighting, and translucent light-gray anatomical SVG finger guides that smoothly glide to each target key.
- **11 Practice Modes & Games:** Problem Keys drill, 1/3/5-minute timed tests, SQL & Python snippets, HTML/CSS/JS snippets, AI & Digital Citizenship prose, Written Prompts, **Falling Letters**, **Keyboard Jump**, and **Custom Text**.
- **5-Second Idle Auto-Pause:** Stops counting active time, WPM, and Daily Goal after 5 seconds with no typing (and pauses Falling Letters orbs automatically). Resumes on the next keystroke.
- **Built-In Typing Analytics (`📊 Analytics`):**
  - Dual-axis **Speed & Accuracy Trend** chart (last 30 valid sessions) with target line & interactive hover tooltips
  - **26-Key QWERTY Accuracy Heatmap** with exact hits, errors, and finger assignment
  - **Left vs. Right Hand Balance** & **8-Finger Accuracy** breakdown
  - **13-Week Practice Consistency** calendar heatmap
  - **Recent Sessions** log & coach diagnosis banner
  - One-click **Sample Data** button to preview charts right away
- **Top 3 All-Time Personal Records + Printable Certificates:** Ranks your best valid runs (WPM → Accuracy → Duration) and generates a formal, landscape print-ready **Certificate of Achievement** (with embossed SVG seal, guilloché frame, editable recipient name, exact historical date, and deterministic ID).
- **4 Themes & Web Audio Key Sounds:** Midnight Slate, Emerald Terminal, Amber Paper, Solar Dark — plus synthesized `Thock`, `Clicky`, `Soft`, or `Off` audio.
- **Full Data Ownership:** One-click JSON **Export**, **Import**, and **Clear** right inside Analytics.
- **Accessibility & Performance:** Respects `prefers-reduced-motion: reduce`, GPU-friendly animations (`transform`, `opacity`), fits above the fold without scrolling on desktop screens.

## Quick Start

1. Open `index.html` directly in any modern browser (Chrome, Firefox, Safari, Edge) — no build step or server required.
2. Optional local preview server:
   ```bash
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

## Free Hosting (GitHub Pages)

1. Push this directory to a public GitHub repository.
2. Go to **Settings → Pages → Build and deployment → Deploy from a branch** → select `main` / `/ (root)`.
3. Share your live link!

## Originality & License

Keyflow Studio is an independent open-source project released under the **MIT License** (see [LICENSE](LICENSE)). All code, SVG hand silhouettes, SVG certificate ornaments/seal, Web Audio sound synthesis, and practice text banks are original and contain no third-party trademarks, fonts, or proprietary assets. It is not affiliated with or endorsed by any commercial typing platform.
