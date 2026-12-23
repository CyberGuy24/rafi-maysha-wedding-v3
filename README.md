# Ashikur Zaman Rafi & Sanjida Akter Maysha — Wedding Invitation (Storybook Card)

An interactive, storybook-style digital wedding invitation in Bengali for **Ashikur Zaman Rafi** and **Sanjida Akter Maysha** — Friday, 25 December 2026, Hotel Holiday Xpress, Dhaka, Bangladesh.

**Live site:** https://cyberguy24.github.io/rafi-maysha-wedding-v3/

---

## About

A single, fully self-contained `index.html` that presents the invitation as a little **book** guests flip through:

1. **Cover** — decorated Bengali front page with the couple's names and date
2. **Invitation** — Bismillah, the invitation message and both families' request
3. **Date & venue** — wedding date, address and a Google Maps directions link
4. **Dua** — Quranic verses and a closing prayer

Highlights:

- **3D page-flip animation** on a `400/680` aspect-ratio book that scales to any screen
- **Pre-rendered SVG ornaments** (lotus, vines, canopies, crests, frames) drawn inside each page
- **Soft ambient music** generated in the browser from an embedded PCM buffer via the Web Audio API, with an automatic WAV fallback when audio is blocked
- **Touch, mouse and keyboard**: swipe left/right on phones, click/tap to turn pages, `←`/`→`/`Enter`/`Space` on desktop
- **Accessible**: ARIA labels, focusable book, `prefers-reduced-motion` support, pauses music when the tab is hidden
- **Zero external dependencies**: fonts and audio are embedded — no CDN, no trackers, no analytics

## Tech stack

| Layer | Technology |
|---|---|
| Markup | HTML5, Bengali (`lang="bn"`), RTL Arabic verses |
| Styling | Plain CSS — container-query units (`cqw`), `svh`, `min()`, 3D transforms, gradients |
| Behaviour | Vanilla JavaScript — page state machine, touch handlers, Web Audio API |
| Fonts | Two embedded TTF fonts (SIL Open Font License 1.1, license text inside `index.html`) |
| Audio | Raw PCM synthesized to a looping clip in-browser (with WAV blob fallback) |
| Hosting | GitHub Pages (static) |
| Deployment | GitHub Actions (`actions/deploy-pages`) |

## Project structure

```
rafi-maysha-wedding-v3/
├── index.html               # The complete invitation (HTML + CSS + JS + embedded assets)
├── favicon.ico              # Site icon (linked from index.html)
├── favicon-192.png          # High-resolution icon
├── apple-touch-icon.png     # iOS home-screen icon
├── social-preview-v2.jpg    # Open Graph / Twitter preview image (1200×630)
├── .github/workflows/
│   └── deploy-pages.yml     # Automatic GitHub Pages deployment
├── .gitignore
└── README.md
```

## Run locally

Open `index.html` in any modern browser — no build step, server or internet connection is required for the invitation itself.

```bash
# optional local server
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deployment

Every push to `main` automatically deploys the site to GitHub Pages via `.github/workflows/deploy-pages.yml`:

1. Checks out the repository
2. Configures GitHub Pages
3. Uploads the site folder as the deployment artifact
4. Deploys it with `actions/deploy-pages`

You can also run it manually: **Actions → Deploy wedding website to GitHub Pages → Run workflow**.

**GitHub Pages setting:** Settings → Pages → Source = **GitHub Actions**.

## Editing guide

- **Text (names, date, venue):** inside the four `<article>` blocks near the top of `<body>`.
- **Music:** the `<script>` containing `const bytes=Uint8Array.from(atob('…'))` holds 32 kHz / 16-bit stereo PCM; replace it with new PCM to change the tune.
- **Fonts:** the two `@font-face` rules inside `<style>` (embedded TTF data URIs). OFL license texts are at the end of `index.html`.
- **Link preview (social share):** update `<link rel="canonical">`, `og:url`, `og:image`, `og:image:secure_url` and `twitter:image` in `<head>`, and `social-preview-v2.jpg` if the image changes.
- **Ornaments/design:** the SVG frames are inline in each `<article>`; styling is in the single `<style>` block.

## Privacy

This repository contains only the public invitation website. Embedded data is limited to two fonts, an SVG texture and the audio buffer — no credentials, API keys, cookies, analytics or trackers.

## Credits

Invitation design and code by **S M Kaif**. Embedded fonts: Indigo (The Indigo Project Authors) and a Latin display family, both under the SIL Open Font License 1.1 — license texts included in `index.html`.
