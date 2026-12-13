# Majestic Garage Doors — AI Agent Guardrails

Read this file before making any edits to this repository.

## 1. Default Scope: Text & Assets Only

Unless the user **explicitly** asks to change layout, styling, or JavaScript behavior:
- Keep all edits strictly scoped to **HTML copy/text, links, contact details, FAQs, product descriptions, and media files inside `assets/`**.
- Make minimal, targeted edits. Do **not** reformat unrelated sections of a file, reorganize markup, or "clean up" code you were not asked to touch.
- Preserve existing HTML structure, element hierarchy, `id` attributes, `class` names, and inline event handlers.

## 2. Protected Files (Do Not Modify Unless Explicitly Asked)

| Path | Role | Guardrail |
| --- | --- | --- |
| `styles.css` | Global layout, responsive breakpoints, animations, and design tokens | **Do not modify** core layout rules, navbar positioning, grid/flexbox structures, or `@media` queries unless explicitly requested. |
| `main.js` | Homepage hero video, GSAP ScrollTrigger animations, loading overlay | **Do not modify** JS logic or remove DOM `id`/class hooks it relies on (`#heroVideo`, `#hero`, `#navbar`, `#heroTagline`, `#taglineLine`, `#scrollIndicator`, `#loadingOverlay`, `#loadingBar`). |
| `menu.js` | Mobile navigation drawer and dropdown toggles | **Do not modify** JS logic or remove `#hamburger`, `#mobileMenu`, or `onclick="toggleMenu()"`. |
| `gallery.js` | Gallery scroll animations, 3D hover tilt, and lightbox viewer | **Do not modify** JS logic or remove `.gallery-grid`, `.gallery-item`, `.gallery-item__img`, `#galleryLightbox`, `#lightboxImg`, `#lightboxClose`, `#lightboxPrev`, `#lightboxNext`. |
| `static/` | Pre-compiled React bundle (`static/css/`, `static/js/`, `static/media/`) used by `configurator.html` | **Never edit** compiled files inside `static/`. |

### Additional Protected Elements
- **Contact forms (`contact.html`, `wholesale-contact.html`)**: Do not alter Formspree endpoints (`action="https://formspree.io/f/..."`), form `id`s, field `name` attributes, or the Formspree AJAX script unless explicitly requested.
- **Navigation bar & mobile menu**: The `<nav class="navbar">` and `<div class="mobile-menu">` are shared across all HTML pages. If the user explicitly asks to change a nav label or link, update it consistently across every page without changing classes or structure.
- **Cache-busting query strings**: Leave `?v=...` parameters on stylesheet/script tags intact unless intentionally updating those files.

## 3. Working with Assets

- Place new photos in `assets/garageshots/` (prefer `.webp` format for fast loading) and downloadable PDFs/brochures in `assets/`.
- Always include descriptive `alt` text on images.
- When replacing an image, update only the `src` (and `alt` if needed) without altering container classes or layout styles.
- Keep relative paths clean (e.g., `assets/garageshots/example.webp`) and verify the referenced file actually exists.

## 4. Brand & Design System (When Visual Changes Are Explicitly Requested)

If the user explicitly requests a new section, component, or visual update, strictly follow the existing design system:
- **Display Font:** `'Playfair Display'` (serif) for headings (`letter-spacing: 0.04em` or more, `font-weight: 500`).
- **Body Font:** `'Inter'` (sans-serif) for body copy, labels, and buttons.
- **Section Labels:** Uppercase, `letter-spacing: 4px`, `font-size: 0.7rem`, `font-weight: 500`, `color: var(--gold)`.
- **Colors:** Use existing CSS variables only (`--bg-primary`, `--bg-secondary`, `--bg-elevated`, `--text-primary`, `--text-secondary`, `--gold`, `--gold-glow`). Do not introduce new fonts or off-brand colors.
- **Spacing & Effects:** Use `--space-md` / `--space-lg`, glassmorphism tokens (`--glass-bg`, `--glass-blur`, `--glass-border`), and `--ease-smooth`.
- **Heading Separators:** Uniform `width: 50px; height: 1.5px; opacity: 0.5; background: var(--gold);`.
- **Feature Sections:** Use `background: linear-gradient(135deg, var(--bg-primary) 0%, var(--bg-secondary) 100%);` without a top `.section::before` gradient separator.

## 5. Hygiene & Verification Before Finishing

- Double-check that all modified HTML tags are properly closed and all image/link paths resolve.
- Keep commits small, descriptive, and focused on a single change so any update is easy to review or roll back via Git.
- Never commit local environments, OS metadata, secrets, or scratch notes (`venv/`, `.DS_Store`, `.env`, internal planning `.md` files).
