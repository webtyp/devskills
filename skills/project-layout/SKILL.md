---
name: project-layout
description: The one directory distribution every webtyp application uses — config/ as the single composition root, modules/ registries, tests/ at the root, web/{browser,server,edge}/main.go — one main per folder, the folder is the binary, the two build-tag axes (platform wasm, destination browser), optional cmd/migrate/ — and its invariants and review checklist. Use when creating an app, placing a file, choosing a build tag, or reviewing project structure.
---

# Project layout

STATUS (remove this line when WASM_LIBRARIES_MASTER_PLAN closes): decided and implemented locally, not published — the edge is JavaScript only (`web/edge` → `app.js` with goesm + `edge.js`, never `edge.wasm`); Web Workers live in `web/webworkers/<name>/` (renamed from `web/workers/`) or a library's `webworker/`, each declaring its compiler; see **wasm**.

A new directory or file convention is public API: **api-design** first.
Module files: **app-modules**. Generated server main: **app-server-main**. REST / Cloudflare variant: **app-rest-edge**.

```text
/
├── config/                    // the composition root: App (shared), services (backend), screens (browser)
│   ├── app.go                 // no tag: var App = appkit.App{Name, TenantID, Timezone, Countries, SignIn, Modules, Log} — the modules once, in build order
│   ├── css.go                 // !wasm: RootCSS() global theme (read by sitec)
│   ├── deploy.go              // deploy: deploy.Plan, read by AST, linked by no binary
│   ├── pwa.go                 // !wasm: PWA() manifest config
│   ├── lang.json              // the app dictionary (skill langc)
│   ├── services/              // package services (server and Worker; never imported by web/browser)
│   │   ├── backend.go         // var Backend = backend.Backend{Events, API, Agents, Public, Routes, Modules}
│   │   ├── server.go          // !wasm: var Server = backend.Server{Database, NewIDs} (a Worker adds edge.go: wasm)
│   │   ├── mcp.go             // MCPTools() — operations an agent may call
│   │   ├── migrations.go      // !wasm: GENERATED: var Schema = ddl.Schema{...} in App.Modules order
│   │   └── removed.go         // !wasm: GENERATED: var Removed = []ddl.Removed{} (written once; edited by webtyp dev)
│   └── screens/               // package screens (browser only; never imported by web/server)
│       └── browser.go         // var Browser = browser.Browser{Caller, NewIDs, Modules} — each module's screens
├── docs/logo/logo.png         // the app's icon: square, ≥512 px (optional logo.svg beside it); sitec derives the whole icon set in memory — nothing to declare, nothing generated
├── migrate/main.go            // GENERATED: migrate.App(services.Server.Database, log.Println, services.Schema) (runs with go run ./migrate)
├── tests/                     // EVERY test of the repo
├── web/                       // the only output folder: no .build/, no edge/ at the root
│   ├── browser/main.go        // GENERATED: browser.Run(config.App, screens.Browser, layoutapp.New(devtools.Menu())) → web/public/script.js (goesm default; WEBTYP_FRONTEND=wasm opt-out)
│   ├── workers/<name>/main.go // optional lazy TinyGo WASM compute Worker → /<name>.wasm + /<name>.worker.js (e.g. pdf.wasm)
│   ├── server/main.go         // GENERATED (skill app-server-main): backend.Build + httpd.New + built.Mount → web/server/server
│   ├── edge/main.go           // optional Worker → web/edge/app.js (goesm) + web/edge/edge.js
│   └── public/                // the only thing served, to anyone: never a binary
```

Each module is named once in `App.Modules` (its `Definition`, skill **module-layout**) and given its two parts by the
app: how it is built (`Backend.Modules`) and its screens (`Browser.Modules`), both found by `Definition.Name`; appkit fails at
start naming a module that lacks one. How people enter is one line, `App.SignIn` — appkit builds the sign-in itself. No `config/auth.go`,
`config/html.go`, `config/routes.go`, `modules/` registry or hand-written migrate command. A tagless file references
only what exists under every tag: what belongs to one binary goes in a tagged file and its pair. Server-only
migrations list lives in `config/migrations.go` (`!wasm`).

STATUS (remove this line when MVP_DEPLOYMENT_ROADMAP closes): an app never commits a `compose.yaml` or `Dockerfile`; for a self-hosted server the target `selfupdate.Server` of `webtyp/selfupdate` generates the compose on the server from `config/deploy.go`. The entry point folder under `web/` determines the deployment target: `web/edge/` → Worker (`goflare.Worker`, `github.Actions`); `web/server/` only → Server (`selfupdate.Server`, `gorelease.Local`).


**`appkit` is production only.** It is the piece an app ships: isomorphic (same declaration for server and browser)
and agnostic of development. Development operations (running migrations on save, diagrams, introspection, demo
tools) live in the piece responsible for them and are driven by `webtyp/app` (`webtyp dev`), never added to `appkit`.

## Build tags: two axes, one name per binary

The **folder** under `web/` says which binary a main builds; a main carries no destination tag (at most `wasm`/`!wasm`), because a tag of our own (`browser`) hides the file from gopls. Relative paths (`web/public`) resolve against the process's working directory, never the binary's folder: every launcher starts it at the project (or package) root. **Backend and front are separated by PACKAGE, never by a tag inside one package** (owner rule, 2026-11-17, recurrent): the import graph decides what enters the wasm; `wasm`/`!wasm` stays for platform APIs. STATUS (remove this line when BUILD_DESTINATIONS_MASTER_PLAN closes): `appkit` (`appkit`, `appkit/backend`, `appkit/browser`) and `config` (`config`, `config/services`, `config/screens`) are already split by package; the `browser` tag is still passed by the tools until the remaining gates of `BUILD_DESTINATIONS_MASTER_PLAN` close (write no new file with `browser`). **Platform** `wasm`/`!wasm` is set by the compiler (`GOARCH=wasm`, browser **and** Worker). **Destination** `browser`/`!browser` is passed only by the client compiler (`-tags browser`, `browser,dev` in development); `goflare` refuses it and the native server passes none.

| Runs in | Tag |
|---|---|
| browser only | `browser` |
| Worker only | `wasm && !browser` (rare: the Worker main needs none, its folder separates it) |
| native server only | `!wasm` |
| browser + Worker | `wasm` |
| native server + Worker | `!browser` |
| all three | none |

**No other tag.** App and library code uses only `wasm`/`!wasm`, `browser`/`!browser` and `dev`/`!dev` (development only: `DEV_AUTOLOGIN`; the normal build **is** production). Never invent one (`prod`, `server`, `local`): a file behind a tag nobody passes is never compiled and breaks unseen (mjosefa-cms, 2026-10-28). Code that talks to the operating system keeps Go's own `windows`/`linux`/`darwin`; opt-in test suites keep theirs.

Rule: *why is it split?* The API does not exist on that platform (`syscall/js`, `os`, `net`) → `wasm`/`!wasm`. It belongs to another binary → `browser`/`!browser`. Libraries carry no destination tag — the linker already drops what a binary never calls, so server-only code of a library (an SVG generator, an endpoint) stays untagged — and keep `wasm`/`!wasm` only for a missing API; only a library file imported by both browser and Worker that must behave differently uses `browser`. Every destination is tested on its platform (`gotest` runs one pass per destination: skill **testing**).

## Invariants

1. **`config/` is one package** and declares one value, `config.App`, read by every binary — **never `config.Config`**. Tests edit a copy (`app := config.App; app.Server.Database = …`).
2. **`config → modules`, never `modules → config`**: a module never imports the app.
3. **`web/<binary>/` is `package main` only**: env/origin resolution + a call into `config`. `RootCSS()` lives in `config/css.go` because `sitec` imports it and a `main` is not importable.
4. **Every test in `tests/`** (`package tests`, imports `config`); run with `gotest` (skill **testing**).
5. **An untagged file compiles into all three binaries**: it imports only cross-platform packages. Server logic is `!browser`, renderer code is `browser`, asset producers are `!wasm`. Consequence for any tool that computes a build graph: the asset files of a browser-only package, and what they import, exist only in the **native** graph **with** `-tags=browser` — probe each platform with and without the destination tag, never one combination per platform.
6. **The app chooses the database, and only the app.** The concrete engine (`postgres`, `sqlite`, `indexdb`, `storage/mem`) is imported only in `config/`, `web/*/main.go`, `cmd/` or tests. Every library — `appkit`, `dbsync`, `changelog`, `orm`, the modules — receives the connection through the engine-agnostic contracts (`storage`, `orm`) and never opens or picks one; depending on those contracts is fine, they run in server, Worker and browser alike. Check: `grep -rln 'webtyp.com/postgres\|webtyp.com/sqlite\|webtyp.com/indexdb' --include=*.go <library> \| grep -v '_test.go\|/tests/'` → empty.

## Review checklist

- [ ] `config/` imports nothing from the repo's module tree.
- [ ] `web/<binary>/main.go` only resolves config and calls `config`; no destination tag.
- [ ] Own routes, if any → `AppServer.Routes` (one-parameter, **app-server-main**); no empty `config/routes.go`.
- [ ] `RootCSS()` in `config/css.go`.
  STATUS (remove this line when ARCHITECTURE_MASTER_PLAN closes): D55 — it is optional. An app without `RootCSS()` uses the default theme and `webtyp dev` says so once, linking `webtyp/css` `docs/THEMING.md`; a module never needs one.
- [ ] `docs/logo/logo.png`, square and ≥512 px: the only way to give an app an icon. Without it `webtyp dev` says so once, with a link; a module never needs one and its demo gets the webtyp logo in memory.
- [ ] Module checklist of **app-modules** passes.
- [ ] No `_test.go` outside `tests/`; no `config.Config`; no `edge/`, no `.build/`.
- [ ] `.gitignore`: `/web/public/`, `/web/server/server`, `/web/edge/edge.*`.
