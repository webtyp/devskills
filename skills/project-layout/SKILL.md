---
name: project-layout
description: The one directory distribution every webtyp application uses — config/ as the single composition root, modules/ registries, tests/ at the root, web/{browser,server,edge}/main.go — one main per folder, the folder is the binary, sides by folder and imports (shared root, frontend/, backend/; a tag only on a Web Worker main), optional cmd/migrate/ — and its invariants and review checklist. Use when creating an app, placing a file, choosing a build tag, or reviewing project structure.
---

# Project layout
A new directory or file convention is public API: **api-design** first.
Module files: **app-modules**. Generated server main: **app-server-main**. REST / Cloudflare variant: **app-rest-edge**.

```text
/
├── config/                    // the composition root: App and Browser (shared), backend (server/Worker)
│   ├── app.go                 // no tag: var App = appkit.App{Name, TenantID, Timezone, Countries, SignIn, Modules, Log, OpenToAgents} — the modules once, in build order; OpenToAgents = what an AI agent may use
│   ├── browser.go             // var Browser = browser.Browser{Caller, NewIDs, Modules} — each module's screens
│   ├── buildassets/css.go       // RootCSS() global theme (package function sitec runs while building)
│   ├── deploy.go              // deploy: deploy.Plan, read by AST, linked by no binary
│   ├── pwa.go                 // PWA() manifest config
│   ├── lang.json              // the app dictionary (skill langc)
│   └── backend/               // package backend (server and Worker; never imported by web/browser)
│       ├── backend.go         // var Backend = backend.Backend{Events, API, Agents, Public, Routes, Modules}
│       ├── server.go          // var Server = backend.Server{Database, NewIDs}
│       ├── migrations.go      // GENERATED: var Schema = ddl.Schema{...} in App.Modules order
│       └── removed.go         // GENERATED: var Removed = []ddl.Removed{} (written once; edited by webtyp dev)
├── docs/logo/logo.png         // the app's icon: square, ≥512 px (optional logo.svg beside it); sitec derives the whole icon set in memory — nothing to declare, nothing generated
├── migrate/main.go            // GENERATED: migrate.App(appbackend.Server.Database, log.Println, appbackend.Schema) (runs with go run ./migrate)
├── tests/                     // EVERY test of the repo
├── web/                       // the only output folder: no .build/, no edge/ at the root
│   ├── browser/main.go        // GENERATED: browser.Run(config.App, config.Browser, layoutapp.New(devtools.Menu())) → web/public/script.js (goesm); + webmcp when App.OpenToAgents
│   ├── workers/<name>/main.go // optional lazy TinyGo WASM compute Worker → /<name>.wasm + /<name>.worker.js (e.g. pdf.wasm)
│   ├── server/main.go         // GENERATED (skill app-server-main): backend.Build + httpd.New + built.Mount → web/server/server
│   ├── edge/main.go           // optional Worker → web/edge/app.js (goesm) + web/edge/edge.js; goflare looks ONLY here (an edge/main.go at the root is never built: iam deployed nothing for days, 2026-11-30)
│   └── public/                // the only thing served, to anyone: never a binary
```

Each module is named once in `App.Modules` (its `Definition`, skill **module-layout**) and given its two parts by the
app: how it is built (`Backend.Modules`) and its screens (`Browser.Modules`), both found by `Definition.Name`; appkit fails at
start naming a module that lacks one. How people enter is one line on each side: `Backend.SignIn` (server modes, `config/backend/backend.go`) and `Browser.SignIn` (entry screens) — appkit builds the sign-in itself. No `config/auth.go`,
`config/html.go`, `config/routes.go`, `modules/` registry or hand-written migrate command. What belongs to one binary goes in a
`backend/` or `frontend/` package that only that binary's main imports, never in a tagged file and its pair. Server-only
migrations list lives in `config/migrations.go`.

An app never commits a `compose.yaml` or `Dockerfile`; for a self-hosted server the target `selfupdate.Server` of `webtyp/selfupdate` generates the compose on the server from `config/deploy.go`. The entry point folder under `web/` determines the deployment target: `web/edge/` → Worker (`goflare.Worker`, `github.Actions`); `web/server/` only → Server (`selfupdate.Server`, `gorelease.Local`).


**`appkit` is production only.** It is the piece an app ships: isomorphic (same declaration for server and browser)
and agnostic of development. Development operations (running migrations on save, diagrams, introspection, demo
tools) live in the piece responsible for them and are driven by `webtyp/app` (`webtyp dev`), never added to `appkit`.

## Sides: by folder and imports, never by tags

The **folder** under `web/` says which binary a main builds. **The page and the edge are JavaScript (goesm), not WebAssembly; only Web Workers are WebAssembly** (owner, 2026-12-04, BUILD_DESTINATIONS D34). goesm loads packages as `GOOS=js GOARCH=wasm`, so in a library `wasm` does not mean «WebAssembly» nor «browser»: a tag there only confuses, and the confusion is how backend code reached the page by accident.

- **One tag, one place:** `//go:build wasm && tinygo` (or `wasm && !tinygo`) on the `main.go` of a Web Worker (`web/webworkers/<name>/main.go`, `<lib>/webworker/main.go`) — it picks the compiler. No library, module, `ui/`, `config/` or `backend/` file carries `wasm`/`!wasm`.
- **Imports decide what enters each binary:** the root of a repo is shared and holds browser code that compiles on both platforms (no tag; never import `syscall/js` directly — use `webtyp/js`, the single isomorphic JS bridge). **Platform bridges** — `js`, `dom`, `time`, `fetch`, `crypto`, `lang` — are the only libraries whose files may carry a wasm tag (they pick the host's implementation under one name every consumer imports, so no consumer chooses or passes anything; the list is `isBrowserBaseModule` in `devflow/sides.go`); a new bridge is the owner's call; `frontend/` is reserved only for packages that genuinely split browser vs server composition (e.g. `appkit/frontend`, `sse/frontend`) or whose root is the heavy half that must not enter the page (`pdf`: the root draws, `pdf/frontend` is the page's client of its Web Worker; `gotest` accepts `frontend/` without `backend/` when `webworker/main.go` exists), never to work around `syscall/js`; **`frontend/` is a library's browser half, `browser` is an app's page assembly** — `web/browser/**`, `config/browser.go` and a module's `seed/demo.go` may import any `frontend/`, the rest of a root may not; `backend/` is server and edge code (database, disk, routes); `buildassets/` is code that only runs while `sitec` builds and never ships (asset producers `css.go`/`svg.go`/`image.go`/`js.go`/`html.go` as package functions — `func RenderCSS() *css.Stylesheet` over the component's own struct (`widgetstyle.For(&rangeslider.RangeSlider{})`)); a whole build-time library (`css`, `widgetstyle`, `svg/sprite`) imports the marker `webtyp.com/buildassets` instead. The root never imports any `frontend/`/`backend/`/`buildassets/`; `frontend/` never imports a `backend`; only `buildassets/` code imports `buildassets/` code. `sitec` refuses a page that reaches a `backend` path and a page or edge module that reaches build-time code, naming the chain; `gotest` reports a `wasm` tag or `*_wasm.go`/`*_js.go` suffix outside a Worker main, `syscall/js` outside `webtyp/js`, and crossed imports, and runs `sitec check`, so the same refusal turns `gotest` red.
- **Only `backend/` is isolated** (owner, 2026-12-07): generated code (`definition_gen.go` of `definitionc`) stays in the root, because its imports (`model`, `orm`, `crud`, `fmt`, `time`) are isomorphic and reach no server-only package on wasm.
- **Browser code on the server is harmless; server code in the browser is the defect.** So a platform pair (`x.back.go`/`x.front.go`) becomes one implementation, the light one written for the browser (`webtyp.com/fmt`, `time`, `json`), never the stdlib one: stdlib was not made for the page and loads the script with code nobody uses.
- **Frozen, copied from frameworks that already solved it — never redesigned:** `backend/` is SvelteKit's [`$lib/server`](https://svelte.dev/docs/kit/server-only-modules) and React Router's [`.server`](https://reactrouter.com/api/framework-conventions/server-modules) (the build fails naming the import chain); `frontend/` is `.client`; `buildassets/` is vanilla-extract's [`.css.ts`](https://vanilla-extract.style/) (build time: runs while building, nothing of it ships; not «compile»: the code is run, not translated). Go compiles packages, not files, so where they split by file name we split by folder.
- **What differs by platform is chosen by the main**, passed in as a value (`pdf.NewDocument(tf, disk.Files{})` on the server, `opfs` in the Worker), never by a tag inside the library.
- **Old tags leave with the next change, not with a wave:** `gotest` lists them per repo (`sides ⚠️ N`); any change to a repo clears that repo's `sides` warnings in the same change (as with `langc`), and a NEW file never adds one.

## Invariants

1. **`config/` is one package** and declares one value, `config.App`, read by every binary — **never `config.Config`**. Tests edit a copy (`app := config.App; app.Server.Database = …`).
2. **`config → modules`, never `modules → config`**: a module never imports the app.
3. **`web/<binary>/` is `package main` only**: env/origin resolution + a call into `config`. `RootCSS()` lives in `config/buildassets/css.go` because `sitec` runs it while building and a `main` is not importable.
4. **Every test in `tests/`** (`package tests`, imports `config`); run with `gotest` (skill **testing**).
5. **A file without a tag compiles wherever its package is imported**: what a binary contains is what its main imports (root, `frontend/` or `backend/`), never a tag.
6. **The app chooses the database, and only the app.** The concrete engine (`postgres`, `sqlite`, `indexdb`, `storage/mem`) is imported only in `config/`, `web/*/main.go`, `cmd/` or tests. Every library — `appkit`, `dbsync`, `changelog`, `orm`, the modules — receives the connection through the engine-agnostic contracts (`storage`, `orm`) and never opens or picks one; depending on those contracts is fine, they run in server, Worker and browser alike. Check: `grep -rln 'webtyp.com/postgres\|webtyp.com/sqlite\|webtyp.com/indexdb' --include=*.go <library> \| grep -v '_test.go\|/tests/'` → empty.

## Review checklist

- [ ] `config/` imports nothing from the repo's module tree.
- [ ] `web/<binary>/main.go` only resolves config and calls `config`; no destination tag.
- [ ] Own routes, if any → `AppServer.Routes` (one-parameter, **app-server-main**); no empty `config/routes.go`.
- [ ] `RootCSS()` in `config/buildassets/css.go`.
  STATUS (remove this line when ARCHITECTURE_MASTER_PLAN closes): D55 — it is optional. An app without `RootCSS()` uses the default theme and `webtyp dev` says so once, linking `webtyp/css` `docs/THEMING.md`; a module never needs one.
- [ ] `docs/logo/logo.png`, square and ≥512 px: the only way to give an app an icon. Without it `webtyp dev` says so once, with a link; a module never needs one and its demo gets the webtyp logo in memory.
- [ ] Module checklist of **app-modules** passes.
- [ ] No `_test.go` outside `tests/`; no `config.Config`; no `edge/`, no `.build/`.
- [ ] `.gitignore`: `/web/public/`, `/web/server/server`, `/web/edge/edge.*`.
