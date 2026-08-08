# Gobinath — UI/UX Architect & Frontend Developer

A premium, single-page portfolio website for **Gobinath**, a UI/UX designer and frontend developer with 3+ years of experience spanning freelance visual design and corporate digital production.

The site showcases core design capabilities, two selected projects, the designer's methodology, and a contact section — all in a clean, luxury aesthetic built with a custom serif + sans-serif type system.

## ✨ Features

- **Fixed header navbar** with scrollspy — navigation links highlight automatically as sections scroll into view
- **Hero section** with giant typographic name, borderless portrait art, and an "Available to Work" status badge
- **Expertise section** — three capability cards (UI/UX Architecture, Enterprise & SaaS Systems, AI Workflows & Prototyping) with custom inline SVG icons
- **Selected Projects** — full-width project cards for the **Azentra** license management platform and the **Apex** digital luxury wallet
- **Case study page** — a dedicated deep-dive page for the Azentra project (`Azentra/azentra-casestudy.html`)
- **About section** — design philosophy, UI/UX process, design-to-engineering execution, experience metrics, and client logos (Schawk, Nestlé, Danone)
- **Contact section** — direct email link plus a message form that opens your email client with the message pre-filled (`mailto:`)
- **Interactive extras** — mouse-tracking crosshair lines and real-time scrollspy powered by vanilla JavaScript
- **Fully responsive** layout with a modern CSS design-token system

## 🧱 Tech Stack

- **HTML5** — semantic markup with accessibility attributes (ARIA labels, form labels)
- **CSS3** — custom properties (design tokens), BEM-style class naming, flexbox/grid, media queries
- **Vanilla JavaScript** — IntersectionObserver scrollspy and cursor-tracking effects
- **Google Fonts** — Playfair Display (headings) + Plus Jakarta Sans (body)
- No build tools, frameworks, or dependencies — plain static files, ready to host anywhere

## 📁 Project Structure

```
Main-Web/
├── index.html              # Main single-page portfolio
├── style.css               # All shared styles + design tokens
├── gobin_portrait.png      # Hero portrait art
├── Azentra/
│   ├── azentra-casestudy.html  # Dedicated Azentra case study page
│   ├── CaseStudy.png           # Case study image asset
│   └── Pro1_MC.png             # Azentra project mockup
├── Cloudflow/
│   ├── cloudflow-casestudy.html # CloudFlow case study page
│   ├── cloudflow.png            # CloudFlow full case study poster
│   └── Cloudflow thumbnail.png  # CloudFlow project card thumbnail
└── Backup/                 # Older snapshot of index.html + style.css
```

## 🚀 Getting Started

This is a static site — no installation or build step required.

### Option 1: Open directly

Double-click `index.html` in your file explorer, or run:

```bash
# Windows
start index.html

# macOS / Linux
open index.html
```

### Option 2: Local dev server (recommended)

Serve the folder so relative paths and the case-study page behave exactly as they will in production:

```bash
# Python
python -m http.server 8000
# then visit http://localhost:8000

# Node.js (if you prefer)
npx serve .
```

## 🎨 Design System

The visual identity lives in CSS custom properties at the top of `style.css` — accent colors, fonts, spacing, container widths, and the fixed nav height can all be tuned in one place.

| Token group | Examples |
|---|---|
| Colors | `--accent-blue`, `--text-primary`, `--text-secondary` |
| Typography | Playfair Display / Plus Jakarta Sans via `--font-*` |
| Layout | `--container-max-width`, `--nav-height` |
| Motion | Button hover transitions, card states |

## ✏️ Customization

- **Your content** — update names, descriptions, project details, and the resume link directly in `index.html`
- **Contact email** — the form uses a `mailto:` link pointing at `gobinathgobi08@gmail.com`. To change the recipient, update the `action` and the `mailto:` URL in the contact-form submit handler in `index.html`
- **Project images** — swap the PNG files or update the `src` attributes in the projects section
- **Resume link** — the "Resume" nav item currently points to a Google Drive PDF link

## 📄 License

© 2026 Gobinath. All rights reserved. Personal portfolio — not licensed for commercial redistribution.
