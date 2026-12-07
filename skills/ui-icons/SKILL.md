---
name: ui-icons
description: Shipping icons from a Go package — webtyp/icons per-glyph packages (Ref in <glyph>, Def() in <glyph>/buildassets), IconSvg() *sprite.Sprite in a component's buildassets/svg.go, only the reference reaches the browser, currentColor. Use when a component, layout or module needs an icon.
---

# UI icons

The reference reaches the browser, the geometry stays in `buildassets/`, the filename (`buildassets/svg.go`) is the contract. Placement in a component: **components**.

An icon has two halves that must reach different places:

- the **reference** — the symbol id, a plain string: `svg.Icon("trash")`. This
  is all that may reach the browser.
- the **geometry** — the `<path>` data and viewBox. Build time only: `sitec`
  extracts it, injects it once into the page, and the markup points at it with
  `<use href="#trash">`. Shipping geometry to the browser would drag
  `webtyp/json` + `webtyp/model` into the page for nothing.

## Prefer a shared glyph from `webtyp/icons`

`webtyp.com/icons` is the shared set, **one package per glyph** (`trash`,
`pencil`, `plus`, `undo`, `selectall`…): `<glyph>` holds `Ref`, `<glyph>/buildassets`
holds `Def()`. No build tag: `sitec` refuses a page that reaches a `buildassets` package.

```go
// render code — only the id string reaches the browser
import "webtyp.com/icons/trash"

trash.Ref.Render(string(clsIcon))   // <svg class=…><use href="#trash"/></svg>
```

```go
// buildassets/svg.go — hand the geometry to your sprite
package buildassets

import (
    pencil "webtyp.com/icons/pencil/buildassets"
    trash "webtyp.com/icons/trash/buildassets"
    "webtyp.com/svg/sprite"
)

func IconSvg() *sprite.Sprite {
    return sprite.NewSprite(trash.Def(), pencil.Def())
}
```

Adding a glyph to the shared set is a new folder in `webtyp/icons` — it never
touches the ones already there. Copy `trash/`, rename, swap the `Ref` id, and
paste the viewBox + path into `buildassets/svg.go`: `icons.Solid(<glyph>.Ref, viewBox, d)`
(`icons` is `webtyp.com/icons/buildassets`). Keep it a solid
single-path glyph; anything else is not that family and calls `sprite.Define`
directly.

## A glyph only this package owns

Reference in the root (it reaches the browser), geometry in `buildassets/svg.go`:

```go
const IconPhone = svg.Icon("rangeslider-phone")   // prefix ids with the package
```

```go
package buildassets

func IconSvg() *sprite.Sprite {
    return sprite.NewSprite(
        sprite.Define(rangeslider.IconPhone, "0 0 24 24",
            sprite.Path("M6.62 10.79a15.053 15.053 0 006.59 6.59l…"),
        ),
    )
}
```

**`IconSvg()` returns `*sprite.Sprite` — never `map[string]string`.** Builders:
`sprite.NewSprite(defs…)`, `sprite.Define(icon, viewBox, body…)`,
`sprite.Path(d)`, `sprite.Raw(s)`, `(*Sprite).AddFile(id, svgFile)`,
`sprite.MergeAll(sprites…)`.

## Hard rules

- `IconSvg()` is a package function in `<package>/buildassets/svg.go`, no build tag (**project-layout** «Sides»).
- Every path uses `fill="currentColor"` (or `stroke`). **Never hardcode a
  colour in SVG** — the box around the glyph owns the colour, so a white-text
  button yields a white glyph and a red box a red glyph.
- The class passed to `Ref.Render(class)` is where size and colour come from.
- The sprite is injected inline into the `<body>`; there is no
  `/assets/icons.svg` URL, so `href="#id"` always resolves with no network
  request. Never reference the sprite by URL from CSS.
