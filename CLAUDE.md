# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Personal portfolio served by GitHub Pages at https://gustavoapellaniz.github.io/Presentation_Page/.
Plain HTML, CSS and vanilla JS (ES modules). No framework, no build step, no tests: the files in the
repo are exactly what is served (`.nojekyll` disables Jekyll processing).

## Run locally

```bash
python3 -m http.server 8000   # modules need a server; opening the file directly won't run main.js
```

## Structure that spans files

- **One stylesheet, one script for all pages.** `css/styles.css` holds design tokens in `:root`.
  `js/main.js` is a list of `init*` functions called at the bottom; each one returns early if its
  elements are missing, so the same file serves every page. Features hook onto data attributes
  (`data-decode`, `data-typewriter`, `data-roles`, `data-copy`).
- **No-JS fallback:** each page's `<head>` adds class `js` to `<html>` before loading `main.js`.
  CSS only hides `.reveal` elements under `.js .reveal`, so content stays visible without JS.
- **Reduced motion:** with `prefers-reduced-motion: reduce`, every animation is off and the final
  state shows at once (handled both in CSS and by the `reduceMotion` check in `main.js`). Keep this
  for any new animation.
- **Accessibility features to preserve:** skip link, landmarks, visible focus, keyboard-operable
  menu (`aria-expanded`, Escape closes) and `<details>` panels.
- `404.html` uses absolute paths on purpose (it is served from any URL depth).
- Each page has its own `<link rel="canonical">`, Open Graph tags and JSON-LD. When adding or
  renaming a page, update `sitemap.xml` (including `lastmod`) and the nav in every page.
- Fonts are self-hosted woff2 under OFL in `assets/fonts/`; no external font CDN.

## Content rules

- `privacy.html` is the privacy-policy URL registered in Google Play Console; per-app sections go
  under "App privacy policies". Do not move or rename it.
- The CV at `assets/CV_Gustavo_Fraga_Apellaniz_EN.pdf` (linked by the "Download CV" buttons in
  `index.html` and `about.html`) must not contain a phone number or age.
- Project cards on the home page are `<article class="card">` elements in `index.html`.
