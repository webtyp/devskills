---
name: wasm
description: Go rules for code compiled to WASM with TinyGo — stdlib replacements (webtyp/fmt, webtyp/time, webtyp/json), no maps, goroutines and channels under asyncify. Use when writing frontend Go code.
---

# WASM (TinyGo)

Dev daemon and MCP: **webtyp-app**.

- **`wasm` is a platform, not "the browser":** the Cloudflare Worker is wasm too. Browser-only code is `//go:build browser`; tags table in **project-layout**.
- **stdlib replacements:** `webtyp/fmt` for `fmt`/`strings`/`strconv`/`errors`; `webtyp/time` for `time`; `webtyp/json` for `encoding/json`. Import them without alias so call sites read `fmt.*`, `time.*`, `json.*` — never `tinytime`, `tinyfmt` or `tinyjson` (there is no `tinytime`).
  STATUS (remove this line when CODE_GUARD_MASTER_PLAN closes): measured with TinyGo in `gocheck/docs/STDLIB_WEIGHT.md` and applied to ALL code (browser, Worker, server — one way, no duplicated code): replace only `fmt`, `encoding/json`, `reflect`, `strconv`; use the stdlib `strings` and `errors` (the `webtyp/fmt` string helpers are being removed; `fmt.Err` stays for translatable messages); never compare two interface values (`err == X`, `errors.Is`, +27 KB): check the type with `errors.AsType`; no maps anywhere.
- **Local time only through a `time.Zone`:** `zone, err := time.LoadZone(deps.Timezone)` then `zone.Date(u)`, `zone.Clock(u)`, `zone.At(date, minutes)`, `zone.Day(date)`. There is no implicit local time; what is UTC says so in its name (`DateUTC`, `WeekdayUTC`, `MidnightUTC`). `time.MachineZone()` only for tools. Store an instant (`time.Unix`), never a local date or hour as text beside it.
- **No `map` in WASM code** (binary bloat): use structs or slices.
- **Goroutines and channels are safe:** TinyGo's wasm target uses the `asyncify` scheduler; `js.FuncOf` callbacks sending into a channel is the proven bridge (`webtyp/indexdb`).

**Binary size never decides an architecture** (owner, 2026-11-16): the design is the correct one from the base — backend code (`!browser`), browser code (`browser`) and shared code (no tag) separated automatically by build tags — and never «put it together if the WASM grows less than N %». Too much weight is the symptom of a defect to fix (duplicated code, stdlib packages, backend code reachable from the browser), not an input to a design choice.
- **Memory kept to the minimum, the goal is to switch the garbage collector off** (owner, 2026-11-21): no allocation in a path that repeats — a redraw, an event handler, a scroll — reuse nodes, slices and buffers; allocate once at build time. A change that adds allocations to such a path is a defect.
- **What is not on screen costs nothing, and the framework decides it, once** (owner, 2026-11-21): mounting/unmounting a screen and skipping off-screen rendering live in the chassis (`platformd`) and `widget/style`, never in a component or module.
  STATUS (remove this line when RENDER_RESOURCES_MASTER_PLAN closes): `layout.Deck`, `style.SkipOffscreen()` and `devtools`+`devbrowser` allocation deltas are implemented locally, not published yet.

- **Frontend JS (`goesm` by default; `WEBTYP_FRONTEND=wasm` opt-out):** `webtyp/app` and `webtyp/sitec` (`v0.2.105`) compile `web/browser` to a single SRI-verified ES Module (`script.js`) via `goesm` (0 KB `browser.wasm`, ~251 KB gzip for `mjosefa-cms`, 20/20 E2E stories green). TinyGo WASM stays for lazy compute Web Workers named by domain (`/pdf.wasm` + `/pdf.worker.js`, `webtyp/pdf`). Avoid `fmt.Sprint`/`fmt.Convert` inside synchronous pointer drag handlers so `goesm` does not insert `await` before drag state is set.
  STATUS (remove this line when WASM_LIBRARIES_MASTER_PLAN closes): implemented locally, not published — `web/browser` and `web/edge` are always goesm ES Modules (no `WEBTYP_FRONTEND`/`WEBTYP_EDGE`, no `edge.wasm`: `goflare` uploads `edge.js` + `app.js`); WebAssembly only for Web Workers: a library ships `webworker/main.go`, an app `web/webworkers/<name>/main.go`, found by `sitec.FindWebWorkers`, and each `main.go` declares its compiler on its first line (`//go:build wasm && tinygo` or `wasm && !tinygo`).
