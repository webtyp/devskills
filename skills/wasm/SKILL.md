---
name: wasm
description: Go rules for code compiled to WASM with TinyGo — stdlib replacements (webtyp/fmt, webtyp/time, webtyp/json), no maps, goroutines and channels under asyncify. Use when writing frontend Go code.
---

# WASM (TinyGo)

Dev daemon and MCP: **webtyp-app**.

- **`wasm` is a platform, not "the browser":** the Cloudflare Worker is wasm too. Browser-only code is `//go:build browser`; tags table in **project-layout**.
- **stdlib replacements:** `webtyp/fmt` for `fmt`/`strings`/`strconv`/`errors`; `webtyp/time` for `time`; `webtyp/json` for `encoding/json`. Import them without alias so call sites read `fmt.*`, `time.*`, `json.*` — never `tinytime`, `tinyfmt` or `tinyjson` (there is no `tinytime`).
  STATUS (remove this line when CODE_GUARD_MASTER_PLAN closes): measured with TinyGo in `gocheck/docs/STDLIB_WEIGHT.md` and applied to ALL code (browser, Worker, server — one way, no duplicated code): replace only `fmt`, `encoding/json`, `reflect`, `strconv`; use the stdlib `strings` and `errors` (the `webtyp/fmt` string helpers are being removed; `fmt.Err` stays for translatable messages); never compare two interface values (`err == X`, `errors.Is`, +27 KB): check the type with `errors.AsType`; no maps anywhere.
- **No `encoding/json` in the browser:** `sitec.BuildESModule` refuses a `web/browser` that reaches it and names the packages importing it; use `webtyp.com/json`. goesm compiles the standard library's `encoding/json` as it is, with no shortcut of its own.
- **Local time only through a `time.Zone`:** `zone, err := time.LoadZone(deps.Timezone)` then `zone.Date(u)`, `zone.Clock(u)`, `zone.At(date, minutes)`, `zone.Day(date)`. There is no implicit local time; what is UTC says so in its name (`DateUTC`, `WeekdayUTC`, `MidnightUTC`). `time.MachineZone()` only for tools. Store an instant (`time.Unix`), never a local date or hour as text beside it.
- **No `map` in WASM code** (binary bloat): use structs or slices.
- **Goroutines and channels are safe:** TinyGo's wasm target uses the `asyncify` scheduler; `js.FuncOf` callbacks sending into a channel is the proven bridge (`webtyp/indexdb`).

**Binary size never decides an architecture** (owner, 2026-11-16): the design is the correct one from the base — backend code (`!browser`), browser code (`browser`) and shared code (no tag) separated automatically by build tags — and never «put it together if the WASM grows less than N %». Too much weight is the symptom of a defect to fix (duplicated code, stdlib packages, backend code reachable from the browser), not an input to a design choice.
- **Memory kept to the minimum, the goal is to switch the garbage collector off** (owner, 2026-11-21): no allocation in a path that repeats — a redraw, an event handler, a scroll — reuse nodes, slices and buffers; allocate once at build time. A change that adds allocations to such a path is a defect.
- **What is not on screen costs nothing, and the framework decides it, once** (owner, 2026-11-21): mounting/unmounting a screen and skipping off-screen rendering live in the chassis (`platformd`) and `widget/style`, never in a component or module.
  STATUS (remove this line when RENDER_RESOURCES_MASTER_PLAN closes): `layout.Deck`, `style.SkipOffscreen()` and `devtools`+`devbrowser` allocation deltas are implemented locally, not published yet.

- **Go compiles to JavaScript; WebAssembly only in Web Workers.** `web/browser` → one SRI-verified ES Module (`script.js`) and `web/edge` → `app.js` + `edge.js` (the `cloudflare/assets/worker.mjs` bridge), both with `goesm`: no opt-out, no `browser.wasm`/`edge.wasm`. Heavy work runs in a Web Worker: the app's `web/webworkers/<name>/main.go` or a library's `webworker/main.go` (`webtyp/pdf` → `/pdf.wasm` + `/pdf.worker.js`, with nothing in the app), found by `sitec.FindWebWorkers`. Each Worker `main.go` declares its compiler on its first line: `//go:build wasm && tinygo` (small, simd128) or `//go:build wasm && !tinygo` (full standard library; Go has no wasm SIMD). Avoid `fmt.Sprint`/`fmt.Convert` inside synchronous pointer drag handlers so `goesm` does not insert `await` before drag state is set.
