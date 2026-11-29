---
name: isomorphic-libraries
description: What a webtyp library is — isomorphic by default (the same code runs in the browser over indexdb and on the server over SQL), what must stay out of it (server transports, generator/validator tooling), how kit packages like appkit separate front and back with build tags, and `tests/go.mod` for heavy test dependencies. Use before judging a package "server-only", before adding an import to a library, when a library test needs httpd, or when placing code in model/router/crud/appkit.
---

# Isomorphic libraries

Tags and layout: **project-layout**. Tests: **testing**. Contracts and lego pieces: **api-harness**.

## What a library is

- **Isomorphic by default.** `model`, `storage`, `orm`, `crud`, `router`, `events`, `rbac`, `rpc`, `mcp`… run in the browser (over `indexdb`) **and** on the server (over `sqlite`/`postgres`), so an app is full stack with one declaration. Never conclude "this is server code" because a package imports `storage`, `orm`, `crud` or `router`: the browser uses them too. When unsure, read the library's `AGENTS.md`; do not guess from the import list.
- **Platform split only when the API does not exist there** (`wasm`/`!wasm`), **or when the host already ships the primitive and the Go version would put heavy code in the JS** (owner, 2026-11-29): `crypto/asym` (ES256) and `crypto/rsasig` (RS256) sign and verify with Web Crypto in `wasm` and with the standard library natively, same signature and same keys — `crypto/x509`, `math/big` and the curves were half of a Worker. The `wasm` file waits on the promise with `webtyp.com/await.Promise` (never its own copy), and the tests that compare with the standard library run in both passes. Everything else is untagged and imports only isomorphic packages.
- **Server libraries carry no tag to stay out of the page** (`postgres`, `sqlite`, `mcp`, `keyring`, `server/httpd`; owner, 2026-11-29). `sitec.BuildBrowserModule` refuses a `web/browser` graph that reaches `net`, `net/http`, `database/sql` or `os/exec`, naming the library that brings it. Never add `//go:build !wasm` to every file of a library to keep it out of the browser: one forgotten file reopens the hole. The edge (`sitec.BuildESModule`, goflare) has no such lock.

- **Go → ESM in browser (`goesm`, the only path):** `goesm` compiles the same Go UI packages (`dom`, `form`, `components`, `layout`, `view`, `input`, module `ui/`) directly to ES Modules running on the browser GC/JIT (0 KB `browser.wasm`); TinyGo WASM stays for lazy compute Workers (`/pdf.wasm`).

## What stays out of a library

- **Server transports are injected by the consumer.** `webtyp/server/httpd` (and any `net/http` server) is imported only by `web/server/main.go` and `config/`; a library accepts `router.Router` or a narrow interface. A library whose `go.mod` lists `httpd`, `sqlite` or `postgres` is polluted: remove it.
- **A test that really needs `httpd`** (critical, end to end) lives in `tests/` with **its own `go.mod`** (`replace` to the library under test), so the library's `go.mod` never lists it. Everything else uses fakes at the edge.
- **`model` and `router` hold contracts and isomorphic structures only.** Code that only a generator or a validator tool runs (checkers, parsers) goes in its own library, imported by whoever needs it; its error texts must not enter the dictionary of every WASM consumer.

## Contracts never depend on their implementations — not even in tests

A library that is a contract (`storage`, `orm`, `crud`, `router`, `rbac`, `changelog`…) has no database driver, no server and no other implementation in its `go.mod`, **tests included**. What every implementation must show — atomic transactions, one winner among concurrent writers, a duplicate key reported, a revision that rejects a stale update, a migration that applies — is a **conformance suite**: an exported `conformance` package in the contract's own repo that imports no implementation and takes a factory (`conformance.Run(t, Factory{New: …})`).
Each implementation (`sqlite`, `postgres`, `indexdb`, …) runs that suite in its own `tests/` module and **must pass it**; the contract's own tests run it against the in-memory implementation that ships with it (`storage/mem`). A missing guarantee is added to the suite once, never to a test inside a contract that imports a driver. A library that needs a driver in its `go.mod` to be tested is a defect: move the test into a suite.

## Kit packages (`appkit`)

- A kit separates its sides **by package**, never by build tags inside one package: root (`App` and shared errors), `<kit>/backend` (server/Worker composition) and `<kit>/browser` (browser composition). The import graph decides what enters each binary.
- A kit never builds an HTTP server: the server `main` creates it (`httpd.New`) between `backend.Build` and `Built.Mount`, because `httpd.Config` needs the `Authn`/`Authorize`/`Policy` that `Build` returns.

**Only the app imports `appkit`, and `appkit` never picks a concrete** (owner, 2026-11-16): the database driver, HTTP server, transport, id generator, event broker and MCP server are chosen by the app in `config/` and passed in (`Backend.Events`, `Backend.API` = `rpc.JSON{}`, `Backend.Agents` = `mcp.Tools{…}`, `Server.Database`, `Server.NewIDs`); `appkit` asks for them by contract. Modules and libraries (`access` included) never import `appkit`.
