---
name: components
description: Creating a component in webtyp/components — the two-word naming rule, file layout, widget identity (Name/Part/Kind), conformance registration, and tests. Use when creating or reviewing a UI component.
---

# Components

One sub-package per component: `webtyp/components/<name>/`. Neighbours: dom tree **dom-elements** · stylesheet **widget-styling** · icons **ui-icons** · images **ui-images** · WASM stdlib **wasm**. A new `widget.Part`, `style` option or exported field: **api-design** first; a recipe `widgetstyle` lacks is a defect there, never hand-composed here.

## Naming — two words: `<characteristic><generic class>`

Package and struct: `modaldialog/ModalDialog`, `themetoggle/ThemeToggle`, `actionbutton/ActionButton` — never `dialog/Dialog`, `button/Button`.

- The second word is the generic concept (dialog, toggle, tabs, card, grid…); the first distinguishes this implementation, so siblings can coexist (`ModalDialog` beside `DrawerDialog`).
- Name the trait that survives its settings (`DeckTabs` = panels stay mounted, not "slide": slide can be turned off).
- Test: if you cannot name the sibling that would coexist, the name is too generic.

## File structure — the filename is the contract

```
rangeslider/
├── rangeslider.go       # name, parts, the struct, WidgetName/WidgetKind, Render(), interactivity
├── buildassets/         # runs only while sitec builds; never ships
│   ├── css.go           # func RenderCSS() *css.Stylesheet { return widgetstyle.For(&rangeslider.RangeSlider{})… }
│   ├── svg.go           # func IconSvg() *sprite.Sprite, only if it ships glyphs
│   └── image.go         # only if it ships rasters
├── rangeslider_test.go

└── README.md
```

A component has **no `frontend/` and no `backend/`**: it lives at the component root (the only side subfolder is `buildassets/`), and any browser API it uses comes from root isomorphic packages over `webtyp/js` (e.g. `webtyp/dom`, `webtyp/media`, `webtyp/gamepad`) or an interface passed by the caller — never `syscall/js` or a `*/frontend` import (`devflow/sides.go` enforces this). `buildassets/css.go`, `svg.go`, `js.go`, `html.go`, `image.go` are found by name (sitec reads `X/buildassets` when the page reaches `X`); any other name is invisible. No build tag or `*_wasm.go` suffix in any file (**project-layout** «Sides»). No `ssr.go`, no `.css` files.

## Identity — no class string by hand

```go
const NameRangeSlider = widget.Name("rangeslider")
const PartTrack = widget.Part("track")
var clsRoot, clsTrack = NameRangeSlider.Root(), NameRangeSlider.Class(PartTrack)

func (c *RangeSlider) WidgetName() widget.Name { return NameRangeSlider }
func (c *RangeSlider) WidgetKind() widget.Kind { return widget.Region }
```

- Apply with `.Set(cls.AsAttr())`; `.Class("rangeslider__track")` is forbidden.
- Pick the `Kind` that describes the thing: `TestKindAllowsEveryState` checks every state used is allowed by it.
- Dot-import `webtyp.com/dom` and `webtyp.com/html` (house style).

## Register in `components/conformance_test.go` — all three

1. the import (alphabetical);
2. `&rangeslider.RangeSlider{},` in the `RenderCSS()` slice;
3. `"rangeslider": &rangeslider.RangeSlider{},` in `TestKindAllowsEveryState`.

## Off-screen cost is not the component's

A component never decides to unmount itself or to skip rendering when off screen: the chassis and `widgetstyle` do it for every component at once (skill **wasm**, «What is not on screen costs nothing»).

Screens and steps inside a screen are mounted only while current: `layout.NewDeck` for the screens that slide (`platformd`), `layout.NewStepDeck` for the steps of a screen; never a hand-written `dom.Show` per step. On return, `dom` runs `Init` again, then `Render`, so every `Init` must be repeatable: long-lived subscriptions go in the constructor, timers stop in `ctx.OnCleanup`. STATUS (remove this line when RENDER_RESOURCES_MASTER_PLAN closes): `layout.Deck` is local, not published.

## Test driver — `components/drive/<name>`

A component the user acts on (it has an `On…` handler) ships its driver in the same change: `components/drive/<name>/`, a package named like the component (module `webtyp.com/components/drive`, so `components` never depends on a browser). `Drive(ses, …)` finds it the way a person does (a selector by its placeholder, a menu by its row) and its methods are what a person does with it (`Choose`, `Pick`, `Draw`, `Search`) and checks (`ExpectOption`, `ExpectBand`). A change to how the component opens, focuses or lays out its parts updates the driver in the same change, never a story. `TestInteractiveComponentsShipADriver` fails for an interactive component with no driver; `pendingDrivers` only shrinks.

## Tests

Only behaviour (keyboard, selection, events, ARIA contract) — never the look (**testing** → «What deserves a test»). The stylesheet is validated by the conformance registration above, not by a per-component test.
- **`rowmenu` is the one ⋮ of a row** (owner, 2026-12-22): never build a per-row menu inside a component; take `rowmenu.RowMenu`, give it the module's `Choice`/`Items` and the base callbacks, and place it beside the row's content, not inside a button.
