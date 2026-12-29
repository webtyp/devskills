---
name: framework-map
description: The index of the webtyp framework — the components every app is made of (app, screens, sign-in and permissions, transport, operations, database, codec, events, texts, build, deploy), how they depend on each other, which repos form each one and which skill explains it. Use before placing code in any repo, before crossing from one repo to another, or when you do not know which piece does something.
---

# Framework map — zoom from the app down to the code

Three levels, like a map: **this index** (which components exist) → **the component's skill** (linked in the table) (which repo does what,
in which order they depend) → **the repo's code** (`go doc <pkg> <Symbol>`, the source). The code is the last link
because it never goes stale; a README that contradicts the code is a defect of that repo, fixed there.

```mermaid
flowchart TD
    subgraph Build[build time: tools, never inside the binary]
        definitionc[definitionc: definition.go to definition_gen.go]
        appkitc[appkitc: config/ to web/*/main.go and migrate]
        sitec[sitec: HTML shell, CSS, icons, ESM/Workers] ~~~ langc[langc: lang.json]
    end
    subgraph AppRepo[app repo]
        config[config/: App, Backend, Server, screens] ~~~ modules[domain modules: definition.go, rules, ui/]
    end
    subgraph Browser[browser: web/browser, ESM via goesm]
        run[appkit/browser.Run] --> layout[layout: chassis, view.Session] --> screens[view, form, components, dom]
        screens --> caller[router.Caller: rpc over fetch, json]
        caller -.offline.-> local[dbsync: same modules over orm and indexdb]
    end
    subgraph Server[server: web/server httpd, or web/edge cloudflare]
        kit[appkit/backend.Build] --> httpd[server/httpd]
        httpd --> authn[auth: who is calling] --> gate[rbac: may they do it]
        gate --> api[rpc.JSON for screens, mcp.Tools for agents]
        api --> crud[crud: validate, module rule, store]
        crud --> orm[orm] --> storage[storage.Conn: postgres, sqlite with sqlt, cloudflare D1]
        crud --> events[events: externalcalls; sse carries them to the browser]
        migrate[migrate, ddl: each module syncs its tables] --> storage
    end
    caller -->|HTTP POST /api/module/entity| httpd
    AppRepo --> Build
    Build --> Browser
    Build --> Server
```
`web/browser` and `web/edge` compile with `goesm` to ES Modules (no WebAssembly) through `sitec.BuildESModule`: goesm is a library linked into `webtyp` (nothing to install), the module is minified with `webtyp.com/minify` and opens with goesm's and Go's BSD notice (`/*! */`); WebAssembly is only for Web Workers, declared by the app (`web/webworkers/`) or by a library (`webworker/`, e.g. `/pdf.wasm`) — **wasm**. The app declares (`config/`, modules); the build tools turn that into code; at run time the same `crud` operation
travels from a screen through `rpc` to `crud` and `orm`. Libraries are isomorphic: the browser runs `orm` too, over
`indexdb` (**isomorphic-libraries**). `codec` (`json`) and `base` (`fmt`, `time`…) sit under every box; side components (files, documents, AI…)
are imported where needed; build, dev and deploy never enter the app, except `devtools` (development screens).

Repos grouped by domain. 🟢 one clear job, in the right domain · 🔴 a defect listed below. Only the
framework (`webtyp`); apps that consume it and their modules are not part of the map. Who imports whom inside and between domains is drawn in each domain's skill, not here.
Sides: unmarked repos are isomorphic (server/edge and browser); `(browser)`, `(server)`, `(build)` mark single-side repos, and `(browser-base)` marks the `syscall/js` bridge layer (`dom`, `js`) where `wasm`/`!wasm` is allowed.

| Component | Repos | Skill |
|---|---|---|
| base | 🟢 `fmt`, 🟢 `time`, 🟢 `calendar`, 🟢 `context`, 🟢 `filepath`, 🟢 `crypto`, 🟢 `unixid`, 🟢 `msgtype`, 🟢 `color`, 🟢 `font` | [wasm](../wasm/SKILL.md) |
| codec | 🟢 `json`, 🟢 `escape`, 🟢 `base64`, 🔴 `binary` | [wasm](../wasm/SKILL.md) |
| texts | 🔴 `lang` | [translations](../translations/SKILL.md), [langc](../langc/SKILL.md) |
| configuration | 🟢 `env` `(server)`, 🟢 `keyring` `(server)`, 🟢 `dbus` `(server)`, 🟢 `appsecrets` `(server)` | [secrets](../secrets/SKILL.md) |
| model and definitions | 🟢 `model`, 🟢 `input`, 🟢 `definitioncheck` `(build)`, 🟢 `definitionc` `(build)` (`input` holds the field kinds of a definition, not screens; `definitionc` is the generator) | [form-codegen](../form-codegen/SKILL.md) |
| operations | 🟢 `crud` | [crud-module-migration](../crud-module-migration/SKILL.md) |
| database | 🟢 `storage`, 🟢 `orm`, 🟢 `ddl`, 🟢 `migrate` `(server)`, 🟢 `sqlt` `(server)`, 🟢 `sqlite` `(server)`, 🟢 `postgres` `(server)`, 🟢 `indexdb` `(browser)`, 🟢 `changelog`, 🟢 `columncipher`, 🟢 `dataimport` `(server)` | [isomorphic-libraries](../isomorphic-libraries/SKILL.md) |
| offline sync | 🔴 `dbsync`, 🟢 `outbox` | none yet |
| events, queues and alerts | 🟢 `events`, 🟢 `externalcalls` `(server)`, 🟢 `backoff`, 🟢 `schedule`, 🟢 `notify` `(server)`, 🟢 `email` `(server)`, 🟢 `whatsapp` `(server)`, 🟢 `securityevent` | [events-queues-and-alerts](../events-queues-and-alerts/SKILL.md) |
| transport | 🟢 `router`, 🟢 `rpc`, 🟢 `mcp` `(server)`, 🟢 `fetch`, 🟢 `sse`, 🟢 `idempotency`, 🔴 `server` `(server)`, 🔴 `broker` `(server)` | [api-harness](../api-harness/SKILL.md) rules 10–11 |
| sign-in and permissions | 🔴 `auth`, 🟢 `rbac`, 🟢 `access`, 🟢 `user`, 🟢 `webauthn`, 🟢 `jwt` | [sign-in-and-permissions](../sign-in-and-permissions/SKILL.md), [security-audit-flow](../security-audit-flow/SKILL.md) |
| screens | 🟢 `view`, 🟢 `form` `(browser)`, 🟢 `components` `(browser)`, 🟢 `widget`, 🟢 `dom` `(browser-base)`, 🟢 `html`, 🟢 `markdowntext`, 🟢 `css` `(build)`, 🟢 `svg` `(build)`, 🟢 `icons` `(build)`, 🟢 `avatar` `(browser)`, 🔴 `layout` `(browser)` | [dom-elements](../dom-elements/SKILL.md), [components](../components/SKILL.md), [widget-styling](../widget-styling/SKILL.md), [ui-consistency](../ui-consistency/SKILL.md), [public-site-design](../public-site-design/SKILL.md), [ui-icons](../ui-icons/SKILL.md) |
| app | 🟢 `appkit`, 🟢 `preferences` (a person's or a device's choices: theme, language, pinned menu; `preferences/mine` keeps the person's on the server, built by `appkit` in any app with a sign-in), each app's `config/` | [project-layout](../project-layout/SKILL.md), [app-server-main](../app-server-main/SKILL.md) |
| domain values | 🟢 `money`, 🟢 `stock`, 🟢 `network`, 🟢 `country` | [module-layout](../module-layout/SKILL.md) |
| files and images | 🟢 `files`, 🟢 `disk` `(server)`, 🟢 `opfs` `(browser)`, 🟢 `filetype`, 🟢 `artifacts`, 🔴 `image`, 🔴 `imagemin` `(build)` | [ui-images](../ui-images/SKILL.md) |
| documents | 🟢 `document`, 🟢 `organization` (the organisation’s name, contact data and logo in the database; feeds the letterhead), 🔴 `pdf`, 🟢 `print` `(browser)`, 🟢 `printhtml`, 🟢 `chart`, 🟢 `qr` | [printable-documents](../printable-documents/SKILL.md) |
| browser platform | 🟢 `await`, 🟢 `jsvalue`, 🟢 `js` `(browser-base)`, 🟢 `device` `(browser)`, 🟢 `media` `(browser)`, 🔴 `pwa` | [wasm](../wasm/SKILL.md) |
| AI and voice | 🟢 `agent`, 🟢 `agentcontext`, 🟢 `agenttools` (an entity seen by an agent: `For`, `Run`), 🟢 `webmcp` `(browser)` (registers the open screen's agent tools in the browser's `document.modelContext`; reader side `Available`/`Run`), 🟢 `agentmemory`, 🟢 `agentworker`, 🟢 `agenteval` `(build)`, 🟢 `llm`, 🟢 `qwen`, 🟢 `lfm`, 🟢 `decoder`, 🟢 `encoder`, 🟢 `tokenizer`, 🟢 `nn`, 🟢 `weights`, 🟢 `weightsc` `(build)`, 🟢 `embed`, 🟢 `bekko`, 🟢 `vector`, 🟢 `vectordb`, 🟢 `audio`, 🟢 `phoneme`, 🟢 `stt`, 🟢 `tts`, 🔴 `retrieval` | none yet |
| build and dev | 🟢 `app`, 🟢 `appkitc`, 🟢 `sitec`, 🟢 `gobuild`, 🟢 `devflow`, 🟢 `devtui`, 🟢 `tui`, 🟢 `devwatch`, 🟢 `devbrowser`, 🟢 `vm` `(server)` (local QEMU/KVM virtual machines over CoW `qcow2` + `cloud-init` + SSH for testing provisioning and installers), 🟢 `apptest` (stories end to end: `Run` for an app with its server, `RunStaticSite` for a page of a library; the one way to test in the browser), 🟢 `devharness`, 🟢 `devtools`, 🟢 `erd`, 🟢 `sqlmcp`, 🟢 `devskills`, 🟢 `gocheck`, 🟢 `gorun`, 🟢 `command`, 🟢 `modfind`, 🟢 `depfind`, 🟢 `git`, 🟢 `wizard`, 🟢 `markdown`, 🟢 `kvdb`, 🟢 `installer`, 🟢 `goinstall`, 🟢 `tinygo`, 🟢 `wasmbrowsertest`, 🟢 `screenshot` `(build)` | [webtyp-app](../webtyp-app/SKILL.md), [testing](../testing/SKILL.md) |
| deploy | 🟢 `deploy`, 🟢 `goflare`, 🟢 `cloudflareapi` `(server)` (the one Cloudflare REST client: static site to a Worker from memory, domains, tunnels, D1/R2), 🟢 `cloudflare`, 🟢 `tailscale` `(server)` (Tailscale v2 API: single-use auth keys and device key expiry), 🟢 `github`, 🟢 `ghaction`, 🟢 `gorelease`, 🟢 `sitepub`, 🟢 `selfupdate`, 🟢 `update` `(build/server)` | [app-rest-edge](../app-rest-edge/SKILL.md), [secrets](../secrets/SKILL.md), [binary-release](../binary-release/SKILL.md) |
| examples | 🟢 `goflare-demo`, 🟢 `website` | — |

## Pre-built modules (`config.App.Modules`)

Ready-to-mount `crud` modules shipped by `webtyp` (each exports `Definition`, backend `New`, `migrate`, and `ui/`):

| Module | What it gives an app |
|---|---|
| 🟢 `access` | users, roles and audit (sign-in & permissions) |
| 🟢 `organization` | organisation name, contact data and logo (feeds letterheads and public site) |
| 🟢 `palette` | colour palette shared across the app and its modules |
| 🟢 `business_calendar` | opening hours, holidays and closures |
| 🟢 `alert_manager` | tenant alerts, per-person inbox and delivery retries over `notify` |
| 🟢 `chat_room` | internal 1:1, group and broadcast messaging over `crud` + `sse` |
| 🟢 `editorial` | draft → review → approved → published editorial workflow |
| 🟢 `publicsite` | public website fed by `PublicKind`/`PublicRole` fields of app modules, themed via `layout/landing` + `widgetstyle`, published via `sitepub` |
| 🟢 `selfupdate/updates` | self-update check and apply screen |
| 🟢 `appsecrets` | server-side secret configuration (`(server)`) |

Auto-mounted by `appkit` when sign-in is enabled (never listed in `config.App.Modules`): `auth/authority`, `preferences/mine`.

**Why each 🔴** (found in the imports of non-test code; a mark leaves when its repo is fixed):
- `auth`: the contract (root package), the server module (`authority`), seven modes and their browser halves in one repo: a contract and its implementations together ([api-design](../api-design/SKILL.md) gate 4).
- `layout`: carries development screens (`schemaview`, `apiexplorer`; `app/menu.go` imports `ddl`, `erd`, `rpc`) that belong to `devtools`.
- `server`: two jobs, the HTTP server (`httpd`) and the dev-time build-and-run strategies (`strategies.go` imports `gobuild`, `gorun`).
- `lang`: the run-time dictionary and the `langc` extraction tool (imports `modfind`, `input`) in one repo.
- `dbsync`: the sync engine and its on-screen indicator (`ui/` imports `components`).
- `pwa`: the build-time manifest and service-worker generator and a run-time update prompt (`ui/prompt.go`).
- `image`: HTML builders (run time) and a WebP pipeline (`min/`, a tool) in one repo; `imagemin` does the same conversion again.
- `imagemin`: duplicates `image/min`.
- `pdf`: picks its own storage (`env.back.go` → `disk`, `env.front.go` → `fetch`) instead of receiving a `files` contract ([api-harness](../api-harness/SKILL.md) rule 9).
- `broker`: nobody imports it; it overlaps `router` and `server`.
- `binary`: nobody imports it; a second codec beside `json`.
- `retrieval`: a README with no code.

## Rules

- **Each piece belongs to one component and does one thing.** Before writing code, find the component here and the repo
  that owns the concern in its skill (or its code). Code that belongs to another component goes to that repo.
- **`appkit` wires, it implements nothing.** It is the one place an app configures; each choice is a value of the
  owning piece's interface (a sign-in mode is an `auth.Authenticator`), never an enum or a switch inside `appkit`.
- **The diagram is the run-time path, not the imports.** A contract never imports its implementation (`orm` implements
  `crud.Store`, so `orm` imports `crud`); the import graph of a domain is drawn in that domain's skill.
- **A skill holds what changes rarely** (pieces, responsibilities, dependency order); signatures, fields and errors live
  only in the code. A component without a skill is read from its code, and its skill is written when it is next touched.
- **Every change to a `webtyp` package keeps the map true, in the same change** (create with `gonew`, rename, move to
  another domain, edit, delete): check its row
  here (domain, 🟢/🔴 and why) and its domain skill (table and diagram: a new import, repo or job, a fixed 🔴). A
  domain without a skill gets one in that change, with every repo of the domain and the diagram of who imports whom.
  Unsure which domain a repo belongs to: ask the owner, never guess.
