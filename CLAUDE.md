# CLAUDE.md

This file provides guidance for AI assistants working with this repository.

## Project Overview

A static Progate landing page clone — a bilingual (Japanese/English) programming education website built as a learning project. It is a **pure HTML + CSS** site with no JavaScript, no build tools, and no package dependencies.

**Repository:** `jinseinagenai/.jinseinagenai.github.io`
**Deployment:** GitHub Pages (static file serving)

---

## Repository Structure

```
.jinseinagenai.github.io/
├── index.html      # Main landing page (90 lines)
├── stylesheet.css  # Complete site styles (272 lines)
├── top.png         # Hero section background image (1024x576, ~666 KB)
└── CLAUDE.md       # This file
```

There are no subdirectories, build scripts, configuration files, or test suites.

---

## Technology Stack

| Layer      | Technology                                    |
|------------|-----------------------------------------------|
| Markup     | HTML5                                         |
| Styling    | CSS3 (float-based layout, media queries)      |
| Icons      | Font Awesome 4.7.0 (CDN)                      |
| Images     | Local PNG + external prog-8.com CDN           |
| JavaScript | None                                          |
| Build      | None — files are served as-is                 |
| Tests      | None                                          |

---

## Page Structure (`index.html`)

| Section          | Element / Class         | Description                                      |
|------------------|-------------------------|--------------------------------------------------|
| Header           | `<header>` / `.header`  | Fixed nav bar — logo, hamburger, nav links       |
| Hero             | `.top-wrapper`          | Background image, headline, signup/login buttons |
| Lesson Cards     | `.lesson-wrapper`       | 4-column grid — HTML&CSS, jQuery, Ruby, PHP      |
| Call to Action   | `.message-wrapper`      | Japanese CTA heading + subheading                |
| Footer           | `<footer>`              | Logo and tagline                                 |

---

## CSS Conventions

- **Naming:** kebab-case class names (`.header-left`, `.lesson-icon`, `.text-contents`)
- **Indentation:** 2 spaces consistently
- **Units:** `px` for fixed sizes, `%` for responsive widths, `rgba()` / hex for colors
- **Layout:** Float-based (no Flexbox or Grid)
- **Responsive breakpoints:**
  - `max-width: 1000px` — 2-column lesson grid
  - `max-width: 750px` — reduced font sizes
  - `max-width: 670px` — mobile: single column, hide nav links, show hamburger
- **No CSS custom properties** (`--variables`) are used
- **No vendor prefixes** are needed at this scope

---

## HTML Conventions

- Standard HTML5 `<!DOCTYPE html>` declaration
- UTF-8 charset and viewport meta tags always present
- Class names are semantic and kebab-cased
- External resources loaded via HTTPS CDN with SRI where available
- No inline styles; all styling is in `stylesheet.css`

---

## Development Workflow

This project has **no build step**. To make changes:

1. Edit `index.html` and/or `stylesheet.css` directly.
2. Open `index.html` in a browser to preview — no server required.
3. Commit and push; GitHub Pages serves the files automatically.

There are no linters, formatters, or test runners to run.

---

## External Dependencies

All external resources are loaded from CDN at runtime:

| Resource              | Source URL                                                                 |
|-----------------------|----------------------------------------------------------------------------|
| Font Awesome 4.7.0    | `https://maxcdn.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css` |
| Progate main logo     | `https://prog-8.com/images/html/advanced/main_logo.png`                    |
| Progate footer logo   | `https://prog-8.com/images/html/advanced/footer_logo.png`                  |
| Course icons          | `https://prog-8.com/images/html/advanced/<lang>_logo.png`                  |

The only local binary asset is `top.png` (hero background).

---

## Key Conventions for AI Assistants

- **Do not introduce JavaScript** unless explicitly requested — the site is intentionally JS-free.
- **Do not add a build system** (npm, webpack, vite, etc.) unless explicitly requested.
- **Match existing CSS style:** 2-space indent, kebab-case classes, float layout, pixel/percentage units.
- **Preserve bilingual content:** Japanese and English text coexist by design.
- **Do not add inline styles** — place all CSS in `stylesheet.css`.
- **Do not remove Font Awesome** — it is used for the hamburger menu icon (`fa-bars`).
- **Responsive design must be maintained** — test all three breakpoints when modifying layout.
- When adding new sections, follow the existing pattern: a wrapper div with a `.container` child.
- Colors in use:
  - Primary text: `#5f5d60`
  - Muted text: `#b3aeb5`
  - Success/signup green: `#239b76`
  - Facebook blue: `#3b5998`
  - Twitter blue: `#55acee`
  - Dark overlay: `rgba(34,49,52,0.9)`

---

## Git Workflow

- **Main branch:** `master`
- **Feature work:** Create a branch with prefix `claude/` for AI-driven changes
- Commit messages should be concise and descriptive (e.g., `Update stylesheet.css`, `Add new lesson card`)
- Push to `origin` and GitHub Pages will redeploy automatically
