---
name: core-principles
description: Go development principles including SRP, dependency injection, framework-less web, CSS-first interactivity, and file structure constraints. Use for any Go project setup or code review.
---

# Core Principles

> **Who webtyp is for:** someone who is just starting to program. Every API, error, notice, log line, README and
> skill is written so a beginner understands it without asking — never for an expert. Messages: **api-harness** → «Messages».

> **Designing or changing a public API, a CLI surface, or a file convention?**
> Skill **api-design** is the gate that must pass first — prior art, the
> novice-name test, the complexity ledger, the harness, and the zero-debt rules.
> This document covers how code is organised; that one covers what may be added.

- **Simple Subset of Go (Explicit & Sequential):** `webtyp` uses Go for simplicity and restricts itself to a small, explicit subset of the language so any developer can read code top-to-bottom in sequence. Avoid generics (`[T any]`) and `reflect`: write concrete types, interfaces, and explicit type assertions (or `definitionc` codegen). Generics are only accepted with owner approval when benchmarks prove a significant memory/performance gain that concrete types cannot achieve (**api-harness** rule 2).
- **Single Responsibility Principle (SRP):** Every file (CSS, Go, JS) must have a single, well-defined purpose. This must be reflected in both the file's content and its naming convention.

- **Mandatory Dependency Injection (DI):**
    - **No Global State:** Avoid direct system calls (OS, Network) in logic.
    - **Interfaces:** Define interfaces for external dependencies (`Downloader`, `ProcessManager`).
    - **Composition:** Main structs must hold these interfaces.
    - **Injection:** `cmd/<app_name>/main.go` is the ONLY place where "Real" implementations are injected.
    - **Thin Main / Fat Library:** `cmd/*/main.go` files MUST be minimal — only argument parsing and dependency injection. ALL business logic MUST live in exported, testable library functions. Never put orchestration logic, conditionals, or error handling beyond basic print/exit in main.

- **AI-Consumable CLIs (Execution Contract):** Any `cmd/*` binary that may be driven by an automation or LLM (not only humans) MUST honor a deterministic execution contract so a caller can branch on results without a human:
    - **Non-interactive by default:** running with no arguments prints help and exits — it never blocks on a TUI or `stdin`. Interactive/TUI modes are opt-in behind an explicit flag (e.g. `-tui`). Long-lived daemons (`-mcp`) are non-interactive too: agents talk to them over their protocol, not stdin.
    - **Stream separation — stdout = data, stderr = diagnostics:** `stdout` carries only consumable output (help, a resolved value, a machine result); `stderr` carries all logs, progress and diagnostics. A caller capturing stdout must get clean output — use `fmt.Fprintln(os.Stderr, …)` for anything diagnostic.
    - **Exit codes as contract:** `0` on success (including help printed and clean shutdown); non-zero on bad/conflicting flags or startup failure. The agent branches on the code, not on prose. Library functions return errors; the thin `main` maps them to exit codes (that mapping is the only logic allowed in `main`).
    - **Structured results belong to the tool surface:** when an agent needs rich results, expose them through the program's protocol layer (e.g. MCP/JSON-RPC tools), not by parsing free-form stdout.

- **Views belong to the consumer (libraries render no pages):** A reusable library exposes flows, data and contracts — routes (`POST /login`), models (`model.Definition`), callbacks, tokens. A library that renders its own HTML page is a design smell: split the flow (stays in the library) from the view. The view has two homes. The **panel** (every screen behind sign-in) is drawn by the framework's **one layout**, `webtyp/layout/app`: an app never brings its own, it only configures it with data (name, logo, `palette`, menu order) — the way the WordPress, Django or Shopify admin is the same for every site (owner, 2026-12-22, ARCHITECTURE D97). The **public site** is the only place with themes. `webtyp/layout` defines only WHERE things go, never WHAT they contain.

- **Framework-less Development:** For Web projects, use only the **Standard Library** (HTML/CSS/JS). No external frameworks or libraries are allowed.
- **CSS-First Interactivity:** Minimize JavaScript usage. All UI interactivity (toggles, menus, states) must be implemented using pure CSS whenever possible.
- **Minimalist JS:** Use JavaScript only as a last resort for logic that cannot be handled by CSS or the Go backend.

- **Strict File Structure:**
    - **Flat Hierarchy:** Go libraries must avoid subdirectories. Keep files in the root.
    - **Max 500 lines:** Files exceeding 500 lines MUST be subdivided and renamed by domain.
    - **Test Organization:** If >5 test files exist in the root, move **ALL** tests to a `tests/` directory.
