# Majestic Garage Doors Website

Static marketing website for **Majestic Garage Doors**, built with vanilla HTML, CSS, and JavaScript (plus a pre-built interactive door configurator bundle in `static/`).

## Site Pages

| File | Page |
| --- | --- |
| `index.html` | Homepage (hero video, services overview, about us, gallery teaser, reviews) |
| `services.html` | Services |
| `popular-products.html` | Popular Products |
| `catalogs.html` | Digital Catalogs & Brochures |
| `configurator.html` | Interactive Door Configurator |
| `gallery.html` | Our Work / Photo Gallery |
| `faq.html` | Frequently Asked Questions |
| `contact.html` | Contact Us (Formspree form) |
| `wholesale-contact.html` | Wholesale Partners (Formspree form) |

## Project Structure

- `*.html` — Site pages (safe for copy, link, and image updates)
- `assets/` — Brand logo, hero video, brochures, partner logos (`assets/marquee/`), and project photos (`assets/garageshots/`)
- `styles.css` — Core global stylesheet, design tokens, and responsive breakpoints (**avoid modifying unless needed**)
- `main.js`, `menu.js`, `gallery.js` — Core interactions, animations, mobile menu, and gallery lightbox (**avoid modifying unless needed**)
- `static/` — Compiled React bundle for `configurator.html` (**do not edit manually**)
- `AGENTS.md` & `.cursorrules` — Guardrails and brand guidelines for AI editors

## Previewing Locally

No build step is required. Run any static file server from the repo root, for example:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Editing Safely (Especially with AI Tools)

- **Keep changes focused on content & assets:** Edit text in the `.html` files and add/replace media in `assets/`.
- **Leave core layout & scripts alone:** Avoid changing `styles.css`, `main.js`, `menu.js`, `gallery.js`, or `static/` unless intentionally making a design or functionality change.
- **AI assistants:** Both `AGENTS.md` and `.cursorrules` are included to automatically instruct AI coding tools to stay within safe boundaries and preserve the brand design system.
- **Rolling back a mistake:** Everything is tracked in Git. You can inspect recent commits with `git log --oneline` and revert any unwanted commit with `git revert <commit-hash>`.
