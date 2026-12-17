---
name: app-modules
description: How a module is built inside a webtyp app or a veltylabs module repo — typed backend/screens functions, lazy Activate(), flat files, forbidden names, and reusable modules that ship their own ui/ and seed/ (the demo is seed.Demo, never a web/ folder). Use when adding or reviewing a module.
---

# App modules

Directory around them and the package split: **project-layout**.

## A module is typed — never `[]any`

In an app using `appkit`, each module's backend is built in `config/backend/backend.go` (`backend.Module`) and its screens are wired in `config/browser.go` (`browser.Module`). There is no `modules/server.go`/`modules/browser.go` registry and no `server.go`/`browser.go` pair with `browser`/`!browser` tags.

A screen is **data** (`view.Screen`): a leaf has `Presenter` + `Permission`, a group has `Children` + `Help` and no permission. The app draws them with `layout/app.BuildMenu`, which runs `Screen.Validate` and returns its `error` — never a silently missing screen.

| File | Tag | Why |
|---|---|---|
| `<m>.go`, `ui/*.go` | none | imported only by `config/backend` (backend) or `config` (ui) |
| `ui/buildassets/svg.go`, `ui/buildassets/css.go` | none | package functions `sitec` runs while building; `sitec` refuses a page or edge module that reaches a `buildassets` package |

## Rules

- The whole view is built in `ui/` (never in the module root).
- **Lazy:** never fetch in `Init()`; load in `Activate()`, called by the chassis when the screen becomes active (`layout/app` wires it).
- Un módulo nunca arranca temporizadores ni goroutines para trabajo periódico: lo declara como `schedule.Task` (`Tasks()` en el servidor, `browser.Module.Tasks` en el navegador) y lo corre appkit.
- Un módulo nunca reintenta, espera ni limita llamadas por su cuenta (dueño, 2026-12-16): reintentos, esperas hacia el servidor (`backoff.WaitBeforeCallingServerAgain`, usada por `sse` y `rpc`) y capacidad (`httpd` + `postgres`, según la máquina) están cerrados en el framework y no se configuran; un módulo que importa `webtyp.com/backoff` para hablar con su propio servidor no entra a la app.
  STATUS (remove this line when EXECUTION_ORDER_MASTER_PLAN closes): `WaitBeforeCallingServerAgain` y la compuerta de `httpd` son del paso 82 (D26).
- A screen that is not a list (wizard, chat) is a `view.Screen.Component` leaf (+ `Help`) — never flatten it into a list. Its component may be built with `layout/chatview`, `layout/crudview` or `layout/twocolumns`: that module then imports those pieces (the one accepted exception), never `layout/platformd`.
  STATUS (remove this line when ARCHITECTURE_MASTER_PLAN closes): D16 deletes this exception — a module imports only `webtyp/view` contracts (+ `components` in a bespoke screen) and the chassis picks `crudview`/`chatview`/`twocolumns`; only the app (and the daemon, for the demo) imports `layout`.
- A list narrowed by a selector (one patient's records, one professional's services) is the module's standard presenter with `view.WithFilter(func() model.Model { … })`, the selector in `crudview.Config.Scope` and `Reload` on change (`HideSearch: true` when a search over it makes no sense; a `selectsearch` picker gets `StartOpen: true`, since choosing is the only thing to do on the empty screen) — never a hand-written presenter nor a caller wrapper that rewrites `ReadArgs.Filter`. The entity's `Search` rule applies the filter; an empty filter lists nothing when the full table is huge.
  STATUS (remove this line when CLINICAL_AGENDA_LIVE_MASTER_PLAN closes): `WithFilter`/`HideSearch`/`StartOpen` are local; `appointment_booking`'s `staffCaller` still wraps the caller.
- Flat: no subdirectories except `docs/` (`find modules -mindepth 2 -type d | grep -v /docs` → empty).
- Forbidden names: `init.go`, `backend.go`, `view.go`, `frontend.go`, `client.go`, `*_wasm.go`.
- Static check: `webtyp.com/router/layoutscan.VerifyLayout`.

## Reusable modules (`github.com/veltylabs/<m>`)

The app writes **no** `modules/<m>/`; it imports `<m>/ui` from its registry. The module repo carries:

- `<m>/ui` — `ID`, `Label`, `Screens(d view.BrowserDeps) []view.Screen` with **no tag** (only the browser main imports `ui`), its asset producers (`css.go`, `svg.go`, `image.go`…) in `ui/buildassets/` as package functions, no tag. Neither the root nor `ui` imports `layout` (exception: a `Component` screen built with `layout/chatview`/`crudview`/`twocolumns`, or implementing `layout.UsesNotifier`; never `platformd`), so a `layout` release does not force a module release. A `Component` screen tells the user «saved» or an error through the platform's notices (`UseNotifier(layout.Notifier)` + `Notify(msgtype.Success|Error, msg, layout.Auto())`), never a status line of its own.
- `<m>/seed` — `Load(...) (Data, error)`, demo data through the module's own methods, and `demo.go` (no tag: only the demo main imports `seed`) with `func Demo() (view.Demo, error)`: the runnable demo (`storage/mem` + seed + `ui.Screens`). **A screen is built and tested there, never in the app.** A module has **no `web/` folder**: `webtyp` at the module root finds `seed.Demo`, generates the browser main outside the repo (`os.UserCacheDir()/webtyp/demos/<hash>/`, `app/demo_module.go`) and draws it with `layout`, so the module's `go.mod` never lists `layout`.

Modules never import each other (skill **module-layout**): each one is autonomous and talks to another only through a narrow interface it declares; a screen mixing modules lives in the app, which wires those interfaces. A module calls another's interface only inside an operation, never in `New`, so the build order never couples them; when two modules need each other, the app hands one a small adapter that finds the other at call time (`backend.FindBuiltModule`). When modules wire each other, `modules/server.go` returns a typed struct with `Operations() []router.OperationModule`.

**A printable document is described, never drawn, by the module** (owner, 2026-12-08): the module never imports a print engine (`webtyp/pdf`, an HTML/SVG engine); the app injects the engines and the printer is set up once per machine (driver paper size, no margins) whatever the engine. The module declares it with `view.PrintableRecord` on the record and the app's engines draw it (skill **printable-documents**); the demo's engines are `seed.Demo.DocumentEngines`, the demo standing in for the app.

## Webhooks and provider returns — never trust the request

A provider calling back (payment return, signed webhook) is a route of **that provider's adapter package**, mounted by the app
(`Backend.Routes`), never a crud table: its format is the provider's and it carries no session.
- The adapter passes the module **identification only** (payment id, provider token). The module's method never accepts an
  outcome from the request: it obtains the truth itself with its secret — **fetch-back** to the provider API (`Gateway.Confirm`), or a
  **signature** over the raw body (`webtyp.com/crypto/hmac`: `HMACSHA256` + constant-time `HMACEqual`, timestamp within 5 minutes) — and
  settles only what the provider reports.
- Idempotent: providers retry; a repeated event changes nothing (state machine or provider event id).
- Answer 2xx fast; slow work runs after commit (outbox, D25 of ARCHITECTURE_MASTER_PLAN while it lives). Secrets: skill **secrets**.
- **One verification core for every signed webhook** (WhatsApp, Facebook/Meta, Stripe-like): raw body, signature schemes (`X-Hub-Signature-256`
  `sha256=` HMAC…), timestamp tolerance, provider handshakes (Meta's `hub.challenge`), body size limit and event-id dedup live in **one**
  `webtyp` library; an adapter only declares its scheme and secret. It does not exist yet: the first signed-webhook consumer creates it
  (**api-design**, reusing `webtyp/crypto/hmac` and `webtyp/idempotency`) — never a verifier written inside an adapter.

## Before a module enters an app — the review it must pass

Each point comes from a real defect (mjosefa-cms audit, 2026-10-28). A module that fails one stays out of the app's registry until fixed in its own repo.

1. Saves with the wire shapes of **module-layout** (`{records}`, `{ids, fields, record}`, `{ids}`) and answers errors through the shared piece, never its own `errors.go`. STATUS (remove this line when MVP_DEPLOYMENT_ROADMAP closes): the shared piece is `webtyp/rpc` (its M2i); until then the 400 carries the field and a 500 never carries `err.Error()`.
2. One resource per table, named by the framework, never typed as a string. STATUS (remove this line when MVP_DEPLOYMENT_ROADMAP closes): until its M2h ships, a `res*` constant equal to the table's `ModelName()`.
3. Foreign keys declared: its band of the app's database diagram has no errors and no warnings of its own.
4. Every screen registered, opened in the module's demo and seen in a screenshot.
5. Tests that travel through the real codec (real JSON), never a fake writer.
6. English keys, translated: `langc sync .` reports nothing pending.

## Checklist

- [ ] No `modules/<m>/` duplicating a module that ships `<m>/ui`.
- [ ] Flat files, canonical names, view in `browser.go`.
- [ ] No function returns `[]any`.
- [ ] Tags as in the table above.
