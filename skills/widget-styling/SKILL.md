---
name: widget-styling
description: Writing a stylesheet with the webtyp/widgetstyle DSL — widgetstyle.For builder, parts and states, composed recipes over hand-composition, allowed tokens, and the rule that a missing recipe is a defect in widgetstyle. Use when writing or reviewing any css.go.
---

# Stylesheets — the `style` DSL

A stylesheet in this ecosystem is **Go**, not CSS. There are no `.css` files
and nothing is `//go:embed`-ed.

## Where it lives

`<package>/buildassets/css.go`, a package function, no build tag (**project-layout** «Sides»; the
same idea as vanilla-extract's `.css.ts`: runs at build time, nothing of it ships). The
filename is the contract — any other name is invisible to `sitec`.

```go
package buildassets

import (
    "webtyp.com/components/rangeslider"
    "webtyp.com/css"
    "webtyp.com/widget"
    "webtyp.com/widgetstyle"
)

func RenderCSS() *css.Stylesheet {
    return widgetstyle.For(&rangeslider.RangeSlider{}).
        Root(
            widgetstyle.Row(widgetstyle.Space4),
            widgetstyle.As(widgetstyle.Inset),
            widgetstyle.Pad(widgetstyle.Space2),
        ).
        Part(PartItem,
            widgetstyle.Row(widgetstyle.Space2),
            widgetstyle.CenterContent(),
        ).
        When(widget.Current, PartItem,
            widgetstyle.As(widgetstyle.AccentInverse),
        ).
        Cue(widget.Hover, PartItem,
            widgetstyle.As(widgetstyle.AccentHover),
        ).
        Stylesheet()
}
```

`RenderCSS()` returns `*css.Stylesheet` — never a `string`.

## Builder methods on `*widgetstyle.Sheet`

`Root`, `Part`, `Within`, `When`, `WhenWithin`, `Cue`, `CueWithin`,
`CueWithinHover`, `CueAcross`, `StateAcross`, `On`, `OnlyOn`, then
`Stylesheet()`.

- `Part(p, …)` styles one `widget.Part`.
- `When(state, part, …)` reacts to a `widget.State` bound in the markup
  (skill **dom-elements**).
- `Cue(cue, part, …)` reacts to an interaction cue (`widget.Hover`, …).
- `On(device, …)` / `OnlyOn(device, …)` scope to a device.

**`Stylesheet()` runs `Validate()` and panics on an invalid composition.** The repo's
conformance suite calls every `RenderCSS()`, so registration is the test; never assert emitted
declarations (**testing** → «What deserves a test»).

## Use the composed recipe, not its parts

When `style` ships a recipe for the thing, use it. The parts are frequently
**not** safely composable by hand, and the recipe's doc says so.

`widgetstyle.Button(Surface)` is *the* recipe for anything the user presses. Its doc
records why: `KeepSize()` looks like the way to stop a button filling its panel
and is not — it emits flex-shrink/grow, which govern the **main** axis, while a
button inside a `Stack` is stretched across the **cross** axis by
`align-items: stretch`. Every component that composed its own reached a
different answer, and one shipped an 800px-wide "Add row" bar.

Same for `SlideDeck`, `MasterDetail`, `Sidebar`, `Flyout`, `Drawer`,
`ControlBox`, `IconBox`, `Scroll`, `Cover`.

A `Row` wraps when it does not fit; a header that must read as one line (icon +
text column + chip) adds `OneLine()` and gives `Grow()` to the part that yields.

Use `SkipOffscreen()` (`content-visibility: auto` + `contain-intrinsic-block-size: auto var(--control-height, …)`) on repeating framework containers (floor card, list row, page section) that do not wrap a `Flyout`, `Backdrop(Viewport)`, or `OnEdge` overhang.
A horizontal strip that shows N whole children and slides to the next (two floor plans side by side, one on a phone)
is `ScrollRow(gap)` + `PagesInView(n)`, with `On(css.Mobile, …, PagesInView(1))`; never a hand-written width.
To visually push back a reference layer or unselected siblings, bind `widget.Receded` and declare `When(widget.Receded, part, widgetstyle.Recede(widgetstyle.Dim))` (or `widgetstyle.DimBlur`), adding `widgetstyle.PassThrough()` when pointer events should reach the layer underneath.

A recipe that already derives a treatment does not want a second one:
`Button` derives hover, focus and press from its own family, so adding a
`Cue(widget.Hover, …)` on top is redundant composition and `Validate()` may
reject it.

## A missing recipe is a defect in `widgetstyle`

If the rule you need has no recipe, **stop**. That is a defect in
`webtyp/widgetstyle`, and it gets its own `docs/PLAN.md` in that repository.
It is never hand-composed at the call site. Fix at the root, never at the leaf
(skill **api-design**).
**Transitions are single-source (DRY):** no component or layout may invent its
own transition speed, delay, or easing — every animated effect comes from one
shared signature/recipe in `widgetstyle` backed by `webtyp/css` tokens.

## Never hardcode a value

No hex, no `px`, no `rem`, no magic number. Everything comes from a recipe or an
allowed token. `components/conformance_test.go` holds the list — ~109 tokens:

```
--color-*      (primary/secondary/success/error/surface/outline/muted/hover/
                selection/disabled, each with on-*, -light, -dark, -hover,
                -focus, -press variants)
--text-*  --leading-*  --font-weight-*  --tracking-*
--space-0|1|2|3|4|6|8|12      --radius-sm|md|lg|full
--shadow-*  --duration-*  --ease-*  --z-*  --bp-*  --max-w-*
```

Anything else fails the conformance test.

Scales are typed, not raw: `widgetstyle.Space2`, `widgetstyle.TextSm`, `widgetstyle.IconSm`,
`widgetstyle.RadiusMd`, `widgetstyle.MotionBase`, and the `widgetstyle.Surface` family
(`Page`, `Panel`, `Inset`, `Primary`, `Secondary`, `Highlight`, `Accent`,
`AccentWash`, `AccentInverse`, `AccentHover`, `Success`, `Danger`,
`DangerWash`, `Subtle`, `Bare`, `Inactive`).

## No CSS text anywhere in Go — `css.go` is the only source of a look

Not only in `css.go`: **no Go file of any webtyp package writes CSS** — no `<style>` block inside
generated SVG or HTML, no `style="…"` attribute, no CSS in a string constant, no `@media`. Such CSS
escapes the token set and the app's theme (a diagram drawing its own `@media (prefers-color-scheme)`
stayed dark inside an app switched to light). A generated artifact (SVG, HTML) carries **classes and
geometry only**; its look is the package's `css.go` with this DSL — an SVG drawing uses `Paint(s)`
(shape), `Ink(s)` (text), `Line(s)` (stroke, no fill) and `Dashed()`. A file opened outside the app
(a checked-in `.svg`) embeds that same sheet, generated: `css.Theme(css.DefaultLight()).String()` plus the
package's `RenderCSS().String()`. A look the DSL cannot express yet is a missing recipe: plan in
`widgetstyle` (above), never a hand-written fallback.

## Never declare `:root` or `RootCSS()`

Theme tokens are global state owned by the application (or `webtyp/dom`'s
default theme). A component or widget only **consumes** tokens. A third-party
`RootCSS()` is ignored with a warning — the single-override rule.

## Related skills

- **dom-elements** — binding the states this stylesheet reacts to
- **components** — where `css.go` sits in a component
- **api-design** — the gate for adding a `style` Option or a `widget.Part`
- **ui-consistency** — which colours and layouts a stylesheet may express (colour roles, form layout)
- **Text that must not grow its box:** `Truncate()` (one line, «…», `min-width: 0`) on the part; `OneLine()` only keeps a Row's children from wrapping. Put the full text in `title`.
