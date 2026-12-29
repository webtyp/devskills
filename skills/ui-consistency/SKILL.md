---
name: ui-consistency
description: The visual rules every module screen obeys — form field layout (label above, 1 column phone / 2 desktop, validation on blur), one heading level, and the colour roles (primary = brand and actions; amber accent = selected AND focused, same in light and dark; outline = passing state, fill = confirmed; data tags neutral). Use when styling or reviewing any form, list row, tag, focus or selected state.
---

# ui-consistency — one product, many modules

Background, prior art and rejected alternatives: `webtyp/docs/UI_CONSISTENCY_DESIGN.md`.


## Who draws what

- **Fields → `form`.** A module declares a model; `form.New(model)` draws it. Never a hand-written `Input(...)` or a field stylesheet in a module.
- **Module title → `platformd`** (`<h1>` in the header, large, beside the app's mark; the app's name and version live in the panel the mark opens, never beside the title). Content has only `<h2>` via `widgetstyle.Heading()`; no component fixes a title's size or weight.
- **The app header belongs to the app and the user** (module title, help, user menu): a module puts no button there; its actions (e.g. «Publish») live inside its own screen (owner rule, 2026-12-29).
- A module's own pieces nobody reuses (floor plan, schedule editor) are styled in the module.

## A module explains itself (user rule, 2026-10-20)

A screen must be usable by someone who was never told how it works: no external explanation, no manual.

- **Words of the person, not of the code.** A screen, field or list is named for what it means to its user ("Quién recibe", "Área"), never for the internal structure it maps (`channel`, `rule`, `scope`, `assignment`). Every label and help text is in `lang.json` — an English label on screen is a defect.
- **No free-text codes.** A value the system defines (an alert type, an area, a unit) is chosen from a list with a human name, never typed.
  - **Countries and phone prefixes** are chosen, never typed: `webtyp/country` (`Catalog`, flags from the code, names via `langc`), the app decides the default and the first ones (`App.Countries` → `Deps.Countries` / `view.BrowserDeps.Countries`), the module holds no country code and fails to start without the default; there is ONE phone, `input.Phone()` (always `+…` with the digits its country has: `country.Validate`; `form` draws the prefix select and the number; `country.Normalize` for plain strings). STATUS (remove this line when PATIENT_DIRECTORY_USABILITY_MASTER_PLAN closes): not published yet.
- **One screen per task, not one per table.** Tables that belong to one task (a channel and its settings) are edited together.
- **One way per task, always the shortest path (owner rule, 2026-11-28).** Every interface offers ONE way to do each thing — never two parallel paths for the same action (e.g. a button AND a second shortcut, or two competing controls on the same row). Giving more than one option complicates the user and signals a design flaw in the framework or module.
- **A field whose meaning is not obvious carries `Field.Help`** (`model/field.go`), shown under it; obvious fields ("Name", "Active") do not.
- **Show where to start.** A module with prerequisites states its first steps; an empty list says what goes there and how to add the first one; a configuration problem is shown on the screen, never only through an operation.
- **A read-only list still offers the actions that make sense** (open the detail, resolve, go to the origin); a list that only displays is a defect.
- **What is saved shows at once wherever it is displayed** — the list row, every select fed by that list, the title — with no code in the module and no reload by hand; a stale row after «Guardado» is a framework defect (**bug-fix-flow**). A failed save names the field that failed, never a bare status code.

## Form

- Label **above** the control: translated, never truncated, never on the border. Help, then error, below; the error replaces the help.
- **1 column on a phone, at most 2 on a desktop**, by the form's own width (`widgetstyle.Grid(2, widgetstyle.ColumnMedium, …)`); textarea and submit `SpanFull`. No width cap.
- Validate **on blur and on submit**, never per keystroke.
- Every field with a widget declares `Label` (English key). A lone checkbox carries its text once, inside the option (no label above, full row). A select with no value shows a prompt option. A radio group names itself with `role=radiogroup` + `aria-labelledby`; never render a title equal to the field name.
- `Radio` = chips. The renderer writes **no colour** (`--color-*` in markup is a defect; `form/tests` guards it).
- **One input box, two density scales:** every input control (`form`, `selectsearch`, `searchbar`, `agedate`, `calendarslider` collapsed) uses `widgetstyle.InputBox()` (Field surface, `RadiusMd`, `--control-height`: `2.5rem`/40 px on desktop, `3rem`/48 px on mobile/coarse pointer) with subtle `IconSm` glyphs in `currentColor` — never a primary-filled `IconCap()` on inputs. Input dropdowns (`selectsearch`) float with `Raise(Popover)` and a transparent click-outside backdrop on desktop (`On(css.Mobile, PartBackdrop, Veil())` only on phones), preserve the chosen value on open/`Esc`/outside-click (only `×` clears), and support `↓`/`↑`/`Enter`/`Esc`, `MaxVisible`, and `OnCreate`. STATUS (remove this line when INPUT_STANDARDIZATION_MASTER_PLAN closes): local, not published yet.

## Colour roles

- **Primary** (gradient by default, solid if the theme clears it) = brand and **actions**.
- **Amber accent** = **selected and focused**, one value in light and dark. Never a second colour in the same indicator. (Exception: applies to backgrounds and borders; inside `countbadge` and `statusbutton`, amber indicates a notice or warning. `countbadge` hides automatically when its count is empty; header status uses a single `statusbutton` pill with a leading dot and inline count.)
- **Tooltips (`title`) add context, never repeat the label:** a native tooltip must explain what happens, what action is available, or show detail that does not fit on the control; if it would match the visible label, omit `title` (keep `aria-label` for screen readers).
- **Picking a radio option with the pointer moves focus to the next visible field** — `form` does it by default, the module configures nothing; arrow keys still move **inside** the group (WAI-ARIA radio pattern) and never jump. So a model's field order is the reading order: declare it in the order the person fills it. STATUS (remove this line when PATIENT_DIRECTORY_USABILITY_MASTER_PLAN closes): decided (D23), not built yet.
- **Focus** = the global 2 px amber inset ring. The label does not change colour on focus (amber text on the light card fails 1.4.3).
- **Outline = passing state, fill = confirmed:** selected and pressed are an amber **fill**; hover is a **1 px** amber outline, focus **2 px**. A hover never paints the content.
- **Icon buttons** (a bare glyph with no box, like the (i) help): hover and press **recolour the glyph** (muted → accent) — no ring, no box, no fill behind it; keyboard focus keeps the accent ring so it stays visible. The outline rule above is for boxes (fields, rows).
- **Data** (codes, counts, tags) is **neutral** (outlined or tonal), never primary-filled. In a list row it rides the bottom-right edge out of the flow (`OnEdge`), so the label keeps the full width and the tag never wraps. A tag on the edge is **opaque** (`Field`, `Panel`, or a solid `Success`/`Warning`/`Danger` for a status), never a translucent `*Wash`: it straddles two surfaces and a tint shows what is behind it (owner, 2026-12-22).
- Recipes: `widgetstyle.AccentOutline` for a hover/focus outline that repaints nothing; `widgetstyle.Picker()` (on a part carrying `widget.PartSelect`) for a `<select>`'s native list, which only `appearance: base-select` can recolour — native elsewhere.
- A colour the theme should own is never written in markup or `css.go`: use a recipe, and a missing recipe is a `widgetstyle` defect (**widget-styling**).

## Messages and the phone strip

- **Module alerts use one contract (owner rule, 2026-12-01):** every module with pending issues exposes `Badge() *countbadge.CountBadge` (`layout.Badged`) to `platformd` (so the menu and its parent group show the count) and renders those pending items inside the screen using `targetlist.TargetList` with `Tone: "danger"` (white card + red dot in the top-right corner), where tapping an item opens the fix directly — never invent a custom warning banner per module.
- A toast is `As(Inverse)` on every device and severity; severity is `role=status|alert`, never colour. On a phone it docks below the header (`DockedClear`), never over it. `platformd.Auto()` floors at 4 s.
- An error toast stays until dismissed (`Notify` makes `Auto()` persistent for `Error`); a message names the action, then the cause ("Could not save: …"); an identical one is not stacked.
- On a phone the detail panel of the list/detail strip takes the full width (`MasterDetail(Full)`): no sliver of the list beside the form.
- **A list that holds more than it shows fades the edge where content is still hidden (owner rule, 2026-12-22):** one form, in one place, everywhere — every scroll region is `widgetstyle.Scroll()` (or a free `ScrollRow`), and `Scroll()` always fades its edges (none at the very top/bottom, none when nothing overflows). There is no opt-in and no opt-out: `ScrollCue()` was deleted because an optional cue is a cue most lists forget. Never a hand-written `overflow-y`; a list that scrolls without fading is a defect in `widgetstyle`, never fixed in the list.
- **Actions on a record live on its row (owner rule, 2026-12-22):** every list row carries a ⋮ (`components/rowmenu`, a native popover that no scroller clips) with the module's `Choice`/`Items` first and the framework base last — Select several…, Delete (red). Never «Edit»: pressing the row already opens the record editable, and a menu holds only what the row's press cannot do (owner, 2026-12-22). `targetlist.Menu` draws it; `crudview` gives every generic screen the base. A value picked there (a status) is saved on the first press and offers «Undo» for ~6 s; never a ✔ to confirm it. The footer (`crudfooter`) never offers the way INTO a selection mode — that is «Select several…» in the row's ⋮; at rest it holds only «+» (if the screen creates records), and 🗑/✏ appear only on a loaded record or as the commit of their mode. The rule lives in `crudfooter`, never in a host (a host that hides its own footer drifts from the others). In selection mode the check takes the ⋮'s place, centred on the row (`listselect` `ApplyRowInFlow`, never a corner badge); rows are marked one by one or with the header's select-all, and the bulk action is the footer's — never an extra bar of actions under the counter (owner, 2026-12-22). Offer only what the record may do now (a status the state machine would reject is not drawn).
- **A list row never grows (owner rule, 2026-12-22):** fixed height, three lines at most; long text is cut to one line with `widgetstyle.Truncate()` and its full text is the `title`. An internal note rides the row's third line and is edited there. Never repeat in a row what the open detail already shows (an ID number).
- **Removing: «Undo» or «Are you sure?» by whether it can come back (owner rule, 2026-12-22):** what can be taken back (a status change, a record annulled or archived) is removed at once with `components/undobar` («… · Undo», 6 s, then committed) — never a confirmation window, which people accept without reading. What is deleted for real (the row leaves the database: a patient with clinical history) keeps the screen's one confirmation (`crudview` `askDelete`): when the time ran out there would be nothing to restore. Never a hand-made undo bar in a module.
