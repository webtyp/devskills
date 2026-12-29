---
name: webtyp-app
description: The global webtyp MCP daemon — starting it, isolated headless browser sessions per agent (Mcp-Session-Id, browser_show_window/browser_hide_window), the human TUI (webtyp dev), IDE auto-config, auth token, HTTP endpoints and diagnostics when the MCP does not answer. Use when working with the webtyp development environment.
---

# webtyp/app — the dev daemon

- **The agent talks to projects only through the global MCP server on `127.0.0.1:6060`** (never reachable from the network). Not running → `webtyp mcp` (from inside a Go module, e.g. the project root — elsewhere it exits with "not a Go module").
- Up to 5 projects run at once on ports `:8080`–`:8084`, each on its own port, on `127.0.0.1` only (a `-tags dev` server signs in by itself); `WEBTYP_DEV_NETWORK=1` opens it to the network to try it from a phone, without autologin there. `start_development` adds/attaches a project; `list_development` lists running projects (`*` marks **your** session's active project); `stop_development` stops one (or all without argument); `stop_server` stops only the server (tabs stay open) to test offline mode, and `start_development` starts it again on the same address. `project` selects the target for `app_info` and `app_get_logs` (omitted = your session's active project). When the binary changes on disk, the daemon snapshots running projects (`projects.json`), relaunches, and restores them.
- STATUS (remove this line when TUI_STAGES_MASTER_PLAN closes): today each case calls `SetActiveTab` and migration runs inside BUILD. Decided: tabs in stage order WIZARD → SECRETS → DATABASE → BUILD → DEPLOY → MCP, `webtyp dev` opens the first with something pending (else BUILD), DATABASE lists leftover columns with data and asks before dropping; MCP `db_migrate_plan` / `db_drop_column`.
- Start a project with the MCP tool `start_development` (headless). **Never run `webtyp` in a shell to start a project.**
- **Module/library demo:** never write a hand-rolled `cmd/demo` or `web/` folder; declare `func Demo() (view.Demo, error)` in `seed/demo.go` (no tag; browser-only code it needs lives in a `frontend/` package) and start the repo with `start_development` — `webtyp` builds the browser main outside the repo and serves `RenderJS()` and `ArtifactSources()` automatically (see **app-modules** → «Reusable modules»).
- Tools are registered once at startup and self-describe via `tools/list`; `browser_*` tools answer "not ready" until your session attaches to a project with `start_development`.

## Isolated headless browser per agent (MCP sessions)

- **Every MCP client gets its own isolated session via `Mcp-Session-Id`** (assigned on `initialize`, echoed on `POST /mcp`, closed on `DELETE /mcp` or after 30 min idle): own active project (`*`), own `db_*` database (`sqlmcp`), and own headless incognito `BrowserContext` (`devbrowser.SessionPool`, pinned to the local dev cert via `FlagSPKIList`). Concurrent agents never fight over tabs, cookies, viewport emulation, console/network/error buffers, or the OS clipboard.
- **Headless by default — never interrupt the human:** call `start_development` on your project to bind your session and open your headless tab. Never open a visible window unprompted.
- **Showing live on request:** when the developer asks to see what you are looking at («muéstrame»), call `browser_show_window` — it promotes **only your session** to a visible Chrome window at your current URL and viewport while other agents keep running headless. Call `browser_hide_window` when done (or if the developer closes the window manually, your next `browser_*` call transparently resumes headless).
- **Human TUI (`webtyp dev`):** opens **one dedicated visible Chrome window per project by default** (own profile, zero tab collisions; pass `webtyp dev --tabs` to opt into tabs in one shared window) at that project's current agent URL, without disturbing headless agents. `restart_development` reloads that window quietly in place without stealing focus. Elements the developer `Alt+click`s flow into `browser_get_selected_element` for headless agents on the same project. Exiting `webtyp dev` (`Ctrl+C`, `detach_tui`) closes only that project's human window and keeps the server running if any MCP session still uses it (`webtyp stop` stops the daemon).

## After every change — look before saying it works (owner rule, 2026-11-23)

When a change is done, read `app_get_logs` (build and server lines) and the browser's `browser_get_console` and
`browser_get_errors` through the webtyp MCP, and open the screen the change touches. A change is not finished while a
build fails, a panic shows or the screen was not looked at; a daemon that did not rebuild is `restart_development`.

## Trying a change in the `webtyp` binary — `goinstall`, never publish (owner rule, 2026-12-24)

The owner's `webtyp` is always a test build: to try a change in `app` or a library it uses (`devflow`, `goflare`,
`deploy`…), add a local `replace` in `webtyp/app` and run `goinstall` there; the owner restarts the TUI. Publish with
`gopush` only when the owner asks.

## Design & UI discussions — verify against the live project via MCP (owner rule, 2026-11-29)

When discussing UI/design tweaks or receiving screenshots from the user, a project is already running in `webtyp`.
Never guess layout, DOM structure or CSS context: inspect the live running project through the `webtyp` MCP
(`list_development`, `browser_get_selected_element`, `browser_inspect_element`, `browser_get_styles`, `browser_screenshot`) before proposing, editing or writing a plan, so every proposal and plan rests on exact live elements.
When the user says they selected an element on the page, call `browser_get_selected_element` **first** (before saving any file, since a rebuild reloads the page and clears the selection).

## IDE config — written automatically at startup (`app.ConfigureIDEs`)

| IDE | File |
|---|---|
| Claude Code | `~/.claude.json` → `"webtyp": {"url": "http://127.0.0.1:6060/mcp", "type": "http", "headers": {"Authorization": "Bearer <token>"}}` |
| VS Code | `~/.config/Code/User/mcp.json` (or profiles) |
| Antigravity | `~/.gemini/antigravity/mcp_config.json` |

Auth: always on. The daemon creates its token once in `~/.config/webtyp/api_key` (0600) and writes it into each IDE entry; the TUI reads the file. Every route but `/version` needs `Authorization: Bearer <token>` (401); a POST must be `application/json` (415); an `Origin` from a web site or `null` → 403; bodies over 1 MiB → 413 (`app/daemon_gate.go`). An IDE session opened before the daemon wrote the header must be restarted.

## The two doors of a self-hosted server

`Port` (the local door) treats every caller as the local network: the first administrator's setup and `trusted_ip`
devices trust it. The Internet arrives only through `INTERNET_PORT` (the tunnel), where every protected route needs
the second factor. Never forward Internet traffic to `Port`; `server/httpd` warns at start when `Port` listens on a
public address.

## Endpoints

| Route | Auth | Purpose |
|---|---|---|
| `POST /mcp` · `DELETE /mcp` | Bearer | JSON-RPC 2.0 MCP (`Mcp-Session-Id`) + `webtyp/*` methods · close session |
| `GET /logs` | Bearer | SSE log stream |
| `GET /webtyp/state` · `POST /webtyp/action` | Bearer | TUI state · key actions (`q`, `r`, start, stop, restart, detach_tui) |
| `GET /version` | — | daemon version |

## MCP does not answer

```bash
curl http://127.0.0.1:6060/mcp -H "Content-Type: application/json" -H "Authorization: Bearer $(cat ~/.config/webtyp/api_key)" \
  -d '{"jsonrpc":"2.0","method":"initialize","id":"1","params":{"protocolVersion":"2025-11-25","clientInfo":{"name":"t","version":"0"}}}'
webtyp mcp                                    # not running → start it (from a Go module dir)
grep -A5 mcpServers ~/.claude.json            # check the IDE entry
```

## A tool fails and `app_get_logs` says nothing — read the daemon's own log

`app_get_logs` holds only the project's tabs; what the daemon itself did (start, stop, deploy check, browser) goes to
its **MCP** tab, the one `webtyp dev` shows. Read it from the agent, never guess:

```bash
timeout 4 curl -sN http://127.0.0.1:6060/logs -H "Authorization: Bearer $(cat ~/.config/webtyp/api_key)" > logs.txt
```

`browser_*` answering «browser is not open» while the project serves: your MCP session has not bound to the project yet (call `start_development` with `project_path`, which opens your headless `BrowserContext` via `app/daemon_sessions.go` `openSessionBrowser`). A tool that stays unusable after `start_development` is a defect of `app` (**bug-fix-flow**), not a step to hand to the user.

## Rebuild on save — the order is the contract

A saved `.go` file runs the watcher handlers **one after another, in this order**: `go.mod` → `definitionc` (regenerates
`*_gen.go`) → the WASM client (front) → the server → browser reload (`app/section-build.go`, `devwatch`). Code shared
by front and server rebuilds **both, front first**; code of one side rebuilds only that side. Guarded by
`devwatch/tests/build_gate_test.go` (`TestBuildGate_SequentialOrdering`): a change that breaks this order is a bug,
never a new behaviour.
