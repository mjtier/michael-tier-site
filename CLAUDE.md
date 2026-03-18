# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static personal brand website for Michael Tier (TPM / AI Transformation / Engineering Leadership). Zero-dependency — no npm, no build tools, no frameworks. All vanilla HTML5, CSS3, and ES6 JavaScript.

## Development

```bash
# Local server (pick one)
python3 -m http.server 3000
npx serve . -l 3000
# Or open index.html directly in a browser
```

No build step, no tests, no linter configured.

## Architecture

Single-page site with 4 files:

- **index.html** — All 7 sections (Hero, About, Expertise, Impact, Career, Platforms, Contact) plus JSON-LD structured data and Open Graph meta
- **base.css** — CSS reset, global defaults, `.sr-only` utility, `prefers-reduced-motion` handling
- **style.css** — Design tokens (CSS custom properties in `:root`), all component styles, responsive breakpoint at 768px
- **app.js** — Five self-contained IIFEs: theme toggle, mobile menu, header scroll hide/show, IntersectionObserver scroll animations (with stagger), active nav highlighting

## Design System

All design tokens live in `style.css` `:root` — colors, typography, spacing, radii, transitions. Dark mode uses `[data-theme="dark"]` selector overrides.

- **Fonts:** Switzer (headings) + Satoshi (body) from Fontshare CDN
- **Typography:** Fluid scale using `clamp()` — 7 sizes from `--text-xs` to `--text-3xl`
- **Colors:** Warm off-white light mode (`#F5F3EE`), deep navy dark sections (`#0F1B2D`), teal primary (`#2B8A8E`)
- **Spacing:** 4px base unit system (`--space-1` through `--space-32`)
- **Content widths:** `--content-narrow` (640px), `--content-default` (960px), `--content-wide` (1200px)

## Key Patterns

- Theme toggle respects `prefers-color-scheme` on load, stores choice in `data-theme` attribute
- Scroll animations use IntersectionObserver with 80ms stagger delay per grid child, and respect `prefers-reduced-motion`
- Header hides on scroll-down, shows on scroll-up (100px threshold), uses `requestAnimationFrame`
- Hosted on GitHub Pages from `main` branch
