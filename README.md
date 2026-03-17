# Michael Tier — Personal Brand Website

Professional personal brand website for **Michael Tier**, a 27-year technology veteran specializing in enterprise AI, cloud infrastructure, defense systems, and technical program management.

**Live site:** [mjtier.github.io/michael-tier-site](https://mjtier.github.io/michael-tier-site/)

---

## Tech Stack

This is a zero-dependency, static site — no build tools, no frameworks, no npm packages. Every line of HTML, CSS, and JavaScript was written from scratch.

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Markup** | Semantic HTML5 | `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>` — structured for accessibility and SEO |
| **Styling** | Vanilla CSS3 | Custom properties (design tokens), `clamp()` fluid typography, CSS Grid, Flexbox |
| **Interactivity** | Vanilla JavaScript | Theme toggle, scroll animations, mobile menu, sticky header |
| **Fonts** | [Fontshare](https://www.fontshare.com/) CDN | Switzer (headings) + Satoshi (body) |
| **Hosting** | GitHub Pages | Static deployment from `main` branch |

### No build step required. Open `index.html` in a browser and it works.

---

## Project Structure

```
michael-tier-site/
├── index.html          # Single-page site (all 7 sections)
├── base.css            # CSS reset and global defaults
├── style.css           # Design tokens, components, layout
├── app.js              # Theme toggle, scroll reveals, mobile nav
├── assets/
│   └── favicon.svg     # MT monogram favicon
└── README.md
```

---

## Design System

### Typography
- **Display:** Switzer (Fontshare) — authoritative geometric sans-serif for headings
- **Body:** Satoshi (Fontshare) — clean, precise sans-serif for body text
- **Scale:** Fluid `clamp()`-based type tokens from `--text-xs` (12px) to `--text-3xl` (80px)

### Color Palette
- **Primary dark:** `#0F1B2D` (deep navy) — hero, career timeline, contact sections
- **Light surface:** `#F5F3EE` (warm off-white) — about, impact, platforms sections
- **Accent:** `#2B8A8E` (refined teal) — CTAs, section labels, highlight numbers
- **Full dark/light mode** with system preference detection and manual toggle

### Spacing
4px base unit system (`--space-1` through `--space-32`) for consistent margins, padding, and gaps across all breakpoints.

---

## Features

- **Single-page architecture** with smooth-scroll anchor navigation
- **Dark / Light mode** — respects `prefers-color-scheme`, with manual toggle
- **Responsive** — mobile-first, tested at 375px through 1440px+
- **Sticky header** with hide-on-scroll-down, show-on-scroll-up behavior
- **Scroll animations** — IntersectionObserver-based fade-ins with staggered timing
- **Mobile hamburger menu** with animated open/close
- **Inline SVG logo** (MT monogram) with matching SVG favicon
- **SEO optimized** — Open Graph meta tags, JSON-LD Person structured data, semantic HTML
- **Accessible** — proper heading hierarchy, `aria-labels`, focus-visible rings, skip links
- **~45KB total page weight** (excluding fonts)

---

## Sections

| # | Section | Description |
|---|---------|-------------|
| 1 | **Hero** | Positioning statement, company logo bar, primary CTA |
| 2 | **About** | Career narrative, education credentials |
| 3 | **Expertise** | Three target role areas: TPM, AI Transformation, Engineering Leadership |
| 4 | **Impact** | Six quantified achievement metrics |
| 5 | **Career** | Visual timeline spanning 1998–present |
| 6 | **Platforms** | LinkedIn, Dice, Wellfound profile links |
| 7 | **Contact** | Email, LinkedIn, availability statement |

---

## Local Development

No dependencies to install. Just serve the files:

```bash
# Using Python
python3 -m http.server 3000

# Using Node (if 'serve' is installed)
npx serve . -l 3000

# Or just open index.html directly in a browser
```

---

## Custom Domain Setup

To connect a custom domain (e.g., `michaeltier.com`):

1. Purchase the domain from any registrar
2. Add a CNAME record pointing to `mjtier.github.io`
3. In this repo: **Settings → Pages → Custom domain** → enter the domain
4. GitHub provisions SSL automatically

---

## License

© 2026 Michael Tier. All rights reserved.

Built with [Perplexity Computer](https://www.perplexity.ai/computer).
