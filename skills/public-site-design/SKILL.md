---
name: public-site-design
description: Designing distinctive, modern public websites and themes in webtyp — adapted from webtyp/website-design-skill (gemini-frontend-design) onto webtyp/widgetstyle, layout/landing, components, and ui-images. Use when creating, styling, or reviewing any public site theme, landing section, hero banner, or marketing card.
---

# Public site design

Map of the framework: [framework-map](../framework-map/SKILL.md). Full reference: `~/Dev/Project/webtyp/website-design-skill/skills/gemini-frontend-design/SKILL.md` + `webtyp-org-context.md`.

## Rules

1. **Typed `widgetstyle` only (**widget-styling**):** zero raw CSS, `<style>`, `style="..."`, hex or `px`/`rem` in Go. If a landing effect is missing (`TextDisplay`, `HorizonVeil`, `Glass`, `HoverLift`, `HoverZoom`), add the token/recipe to `webtyp/css` and `webtyp/widgetstyle` first.
2. **Full-bleed hero, never a boxed modal:** `herobanner` bleeds photography edge-to-edge (`AutoRotate()` slides) under a bottom-weighted `HorizonVeil()`, with oversized `TextDisplay` `<h1>`, `<= 25` words of supporting copy, and **one** primary CTA (`PrimaryAction`) in the high-contrast clearing — never an opaque `As(Page)` box covering the photo and never a 3–4 column KPI/stat strip below the hero.
3. **Three-size body discipline:** lock at most 3 font sizes below the hero (`Text2xl` section `<h2>`, `TextLg` card `<h3>`, `TextBase` prose/lists); differentiate hierarchy by weight and `Glyph(Subtle)`, never `< 13px` text above the fold. Hero `<h1>` (`TextDisplay`) and navbar wordmark are exempt.
4. **Zero decorative clutter:** start sections directly with `<h1>`/`<h2>` (no `.eyebrow` kickers, `ALL CAPS` micro-labels, or `01`/`02` prefixes), put **zero** non-interactive badges/chips on cards, and use at most one primary CTA button per section (no automatic ghost-button pairs or nested card-in-card cages).
5. **Art-directed imagery (**ui-images**):** declare rasters in `image.go` (`RenderImages()`); give every photo card in a grid **one unique, cohesive image** (never repeat a photo across two cards in the same section, and render text wordmarks cleanly when no logo image exists).
6. **Calibrated motion:** use brisk (`140–240ms`, smooth ease-out) `HoverLift()` / `HoverZoom()` recipes animating explicit `transform`/`box-shadow`/`opacity` (never `transition: all`), paired `Hover` + `Focus` cues, and `@media (prefers-reduced-motion: reduce)`.
7. **Live visual critique (**webtyp-app**):** verify `app_get_logs`, `browser_get_console` and `browser_get_errors` (0 CSP/404/JS errors), and inspect screenshots of desktop (opening + scrolled sections) and `390x844` mobile (`browser_emulate_device`).
