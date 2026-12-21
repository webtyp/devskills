---
name: testing
description: What deserves a test (behaviour and domain rules, never the look) and how tests are written and run — gotest, tests/ location, never export for a test, mocks, WASM/stdlib dual pattern, diagram-driven tests. Use before writing, planning or reviewing any test.
---

# Testing

> **Which test an API owes before it may ship** is not here: skill
> **api-design** («Publication») requires a **consumer-shaped test inside the
> library itself**, through the real stack a consumer will use, with a fake only
> at the edge — plus a **conformance suite** in the repo owning the contract once
> a second implementation exists. This skill covers HOW tests are written and
> run; that one covers WHICH test an API owes.

## What deserves a test — behaviour that must keep working, never the look

Ask before writing one: **"does it fail when the product is broken, and only then?"** No → do not write it.

- **Test:** domain rules (validation, state machines, calculations, permissions, tenant isolation); contracts between pieces (encoding, routing, a public API's observable behaviour); behaviour a user relies on (a saved value showing at once in its list row and its selects — **ui-consistency** —, form validation timing, submit, keyboard and focus, the ARIA contract a role promises); every confirmed bug (**bug-fix-flow**).
- **Do not test:** the look — CSS declarations, colours, sizes, spacing, markup order, class strings, copy; trivial code (a recipe composing two options, a getter); implementation details instead of outcomes. These are *change-detector* tests: they break on every intended change and never catch a real defect.
- The look is verified **by eye in the running app** (webtyp MCP screenshot), not by the suite.
- **Edge code (Cloudflare Workers) is tested in the one workerd harness: `cloudflare/tests/d1docker/`** (Miniflare in Docker, the real Workers runtime). Every edge test of `cloudflare` and `goflare` that needs a runtime runs there — extend it, never build a second harness or fake the runtime in Node.
- **Integration with real models runs in `webtyp/agenteval`'s laboratory** (agent + avatar + UI in the browser, never a lab page per app); every run's findings go to `agenteval/docs/REAL_TESTS.md`.
- Structural guards are written **once per repo** (a conformance suite: stylesheets validate, classes match, Kind allows states), never copied per component.
- One test per behaviour, through the public API, the way a consumer uses it.
- **A fixture mirrors the real layout (skill project-layout)**: mains in `web/<binary>/main.go`, `frontend/`/`backend/` folders where a package is shared, dependencies from another module, asset files in `backend/`. A fixture simpler than the layout it stands for (untagged `main.go`, everything in one module) passes with the bug present.
- **Search before you write.** Before adding a test, grep the repo's tests for the behaviour, the symbol and the message it would assert. A test that already pins the scenario is **extended** (same fixture, one more assertion); a test that pins a behaviour you are deliberately changing is **updated or deleted** — never left failing, never shadowed by a second test. A new test is justified only by a scenario no existing one reaches; say which tests were extended, updated and new.

## Domain tests — documented, named by area, owned by the right repo

- **A repo tests only its own rules.** An app (`mjosefa-cms`) tests its business rules and one smoke test that it
  starts with its modules. A test that would be identical in any other app (default deny, MCP closed, health, PWA,
  layout, routing) belongs to the library that owns that behaviour: move it there (it may already exist), never copy.
- **`docs/TESTS.md` in every repo**: one section per area of the domain, with its diagram (`docs/diagrams/<FLOW>.md`)
  when it has a flow; each row is the rule protected and a link to the test:
  ```markdown
  ## Ingreso (LAN)
  | Regla que protege | Prueba |
  |---|---|
  | 3 intentos fallidos bloquean la IP 15 min | [TestLogin_RateLimited](../tests/login_test.go) |
  ```
- **Name `Test<Area>_<Rule>`**: the area is the section (`TestLogin_RateLimited`, `TestImportStaff_RoleFor`);
  `gotest -run TestLogin` runs one section and the list sorts by area.
- **One file per area**: `tests/<area>_test.go` (`tests/login_test.go`); shared helpers in `tests/setup_test.go`.
- **User stories (end to end) are numbered per domain: `H-<DOMAIN>-<NN>`** (`H-ENCOUNTER-01`). A new story takes the next number of ITS domain; a removed one leaves the gap — never renumber, so adding or removing never reorders another domain. File `stories/h_<domain>_<nn>_<flow>.go` in the module that owns it (the folder sorts by domain, then number); the subtest and the `docs/TESTS.md` row carry the same id.
  `gotest` runs them **by default** whenever `tests/` has `//go:build stories` (pass `-no-stories` to skip; `webtyp/apptest` shares one headless Chrome via `devbrowser.AcquireHeadless` and runs stories in parallel up to host RAM/CPU capacity from `webtyp/device`). Status colours in the TESTS.md row: 🔵 to review, 🟡 building, 🟠 debugging, 🔴 fails (with why), 🟢 done.
- **A story does every step the way the person does it, on screen — no shortcut.** Prior data too: the first administrator through the setup form, a professional through «Personal», a device through its screen. Never an HTTP call, a SQL insert or a seed for something a person does in the UI: that would be a backdoor the product does not have and the story would pass while the real flow is broken. Checking what the server answers that person (a 403) from their own browser session is an expectation, not a step, and is allowed.
- **A change one session saves reaches the server a moment later** (autosave): a story that then checks what another session gets waits for it with `Session.ExpectStatus(path, want)` (polls up to the step timeout), never `time.Sleep` or an immediate `StatusOf` (H-ACCESS-04 passed by luck with a sleep and failed without it). The stories server listens on the network (`WEBTYP_DEV_NETWORK=1`, set by `apptest`) so `NewSessionOnAnotherDevice` can enter by the machine's network IP.
- **A story helper leaves the screen as it found it.** Screens stay mounted when the person leaves them (`layout.Deck`) and remember their open stage, so `OpenScreen` on a screen already visited returns to where it stopped. A helper that opens a state (a configuration stage, a selected item) comes paired with the one that closes it (`OpenPCDeviceChoice` / `ClosePCDeviceChoice` in `room_layout/stories`), and a `Given` that receives one receives both (H-DEVICE-01 passed the first check and timed out on the second).
- **AI stories (an AI agent acting on a screen) are `IA-<DOMAIN>-<NN>`**, file `stories/ia_<domain>_<nn>_<flow>.go`, section «AI stories» in `docs/TESTS.md`. The actor is the agent, so its step is a tool call, not a click. **Level 1** (no model, every `gotest`): `Session.CallAgentTool(def, action, input)` runs the tool the open screen registered in WebMCP, as a browser agent does; then `ExpectReply` / `ExpectRefused`, `ExpectAgentToolAsksFirst`, `ExpectNoAgentTools`. **Level 2** (the real model in the browser, `WEBTYP_AI_LEVEL2=1`): `AskAssistant(text)` plus `RunAssistantLevel2`, which passes with 9 of 10 runs. A level 1 story checks the tool, never what a model would pick.
- **Every decision becomes concrete story cases, or it is lost** (owner, 2026-12-07). A decision of a master (`D<n>`) or a rule of a screen («the pending reservation is seen and not chosen») is delivered only when a story walks **each case it implies** with named data (patient without records, with records and no attachments, with attachments, pending reservation). The slice that implements the decision writes or adjusts its story in the same change; the master's decision row names the story id. A decision with no case in a story is not done.
- **The module's demo shows every case its stories walk** (`seed/demo.go`): one record per state, so a person opening the demo can reach each one. Seed ids and values pass the same validation as the screen (`ValidateInput`): a seed that writes past it hides the bug its screen will hit.
- **A step the UI cannot do is a defect fixed now, in the piece that owns it** (the screen, the module, the framework), through **api-design** and **api-harness** — never a workaround in the story or in `apptest`. Until it lands the story stays 🔴 with the missing step as its reason.
- **Implementations pass the contract's suite; contracts import no implementation.** Concurrency, atomicity, duplicate-key and conditional-update guarantees live in the contract's `conformance` package and each implementation runs it (**isomorphic-libraries** «Contracts never depend on their implementations»). Never write such a test inside a contract with a driver imported.
- **Benchmarks (performance is a test that stays in the repo).** A claim about speed or memory is proven by a `Benchmark…` in the repo that owns the code, never by a throwaway measurement outside it: `tests/bench_<area>_test.go` (`BenchmarkArea_Case`, `b.ReportAllocs()`, a baseline row when the claim is an overhead), run with `go test ./tests -run '^$' -bench . -benchmem -count=6`. Results live in `docs/PERFORMANCE.md` (the command, the machine, the version, one table per group, how to read it) and the raw `-count=6` output in `docs/bench/<version>.txt`; a change is better or worse only when `benchstat old.txt new.txt` says so. A plan that touches a hot path re-runs them and updates both in the same change. A benchmark that needs a heavy dependency (a database driver) goes in its own module under `tests/` (**isomorphic-libraries**); one that needs a server reads its DSN from an environment variable and skips when it is unset. A file benchmark runs on a real disk, not `tmpfs` (no `fsync`).
- **Kept in sync automatically**: every `func Test…` appears in `docs/TESTS.md` with a link to its file, and every
  row points to a test that exists. A new test without its row, or a row without its test, is a defect.
  `gotest` checks it (step «tests index»). The exact format, which a plan for a new repo must spell out because there are no rows to copy:
  `# Tests`, a blank line, `| Test | Rule |`, `|---|---|`, then one row per test, `| [TestArea_Rule](../tests/area_test.go) | Area Rule |` (Rule = the name without `Test`, underscore as one space).

### Pentest stories (`S-<AREA>-<NN>`)

- **Pentest stories (`S-<AREA>-<NN>`):** framework-wide security attacks live in `webtyp/apptest` (`PentestStories`, `RunPentest`), and app-specific ones in `tests/pentest_test.go` (`//go:build pentest`).
- **Pre-production gate:** run `gotest -pentest` (`//go:build pentest` + `govulncheck ./...`) as a mandatory gate before every production release.
- **Indexed in `docs/TESTS.md`:** under `## Pentesting (S-*)` (`Id · Vector/Brecha · Historia · Estado` with `🟢`/`🔴`).

## Running and placing tests

- **Testing Runner (`gotest`):** For Go tests, ALWAYS use the globally installed `gotest` CLI command. **DO NOT** use `go test` directly, and **DO NOT** invoke it via `go run webtyp.com/devflow/cmd/gotest`. Simply type `gotest` (no arguments) for the full suite, or `gotest -run TestName`. It automatically handles `-vet`, `style`, `-race`, `-cover`, WASM/browser tests (sharing one headless Chrome via `devbrowser.AcquireHeadless`), E2E stories (when `//go:build stories` exists; `-no-stories` to skip), cross-process resource queueing (`webtyp/device`), and README badges. Both `-flag` and `--flag` are accepted.
- **`gotest` in a plan:** its install line goes in the plan's `## Tools` (**plan-authoring** → «Tool catalog»).
- **Publishing (`gopush`):** If tests pass and docs are updated, ALWAYS use the globally installed `gopush 'your commit message'` CLI command to deploy. **DO NOT** use standard `git commit` / `git push`, and **DO NOT** invoke it via `go run`. It handles testing, tagging, pushing, and updating dependencies automatically.

- **Test location — `tests/`, the root only when justified:**
    - Tests live in `tests/` (never `test/`), as an external package (`package <lib>_test`) that uses **only the exported API** — the same view a consumer has.
    - A test stays at the module root (internal package) **only** when it needs an unexported identifier and the behaviour cannot be observed through the public API. Its first line justifies it: `// Root-level test (justified): exercises <unexported identifiers> — <why the behaviour is not observable through the exported API>.` A root test without that line is a defect.
    - Mechanical criterion for plans and reviews: only exported identifiers → `tests/`; needs an unexported one → first try the public API; still impossible → root + justification. List each root file with its reason in the PR.
    - The repo's habits are not a reason: existing root tests without the justification line, or a `test_hooks.go` full of exports, are old defects — a new test still goes to `tests/` (2026-11-06, `webtyp/app`).
- **Never export API for a test:** a symbol whose only user is a test (a `NewWithRunner`, a `SetHome`, a `XFrom(…, home)` seam, a `Seed`) is unnecessary public API and a defect (see skill **api-design**). Control the environment with test tools instead — `t.Setenv("HOME", …)`, `t.Chdir`, `t.TempDir` (never a build tag: the folder decides where a test runs, «Separation by folder»), or testing the same algorithm through another public entry point (e.g. an explicit-base variant). If none works, the test is a justified root-level test, never a new export.

- **Real-browser E2E tests are mandatory, never skipped for speed (owner, 2026-12-10):** `webtyp` compiles Go to JS (`goesm`), so running in real headless Chrome (`gotest`, `wasmbrowsertest`, `apptest`) is the only real proof browser and UI code works. Never trade browser E2E coverage for native-only mocks because they are faster, and never introduce JS/npm test toolchains (Jest, Vitest, jsdom, Playwright npm) into the framework.
- **Standard library and own ecosystem libraries only:** **NEVER** use external third-party test, assertion, or mocking libraries (e.g., `testify`, `gomega`, `gomock`). Use only Go's standard library (`testing`, `net/http/httptest`, `reflect`, `errors`) and own libraries within the `webtyp` ecosystem (e.g., `webtyp.com/apptest`).
- **Mocking (No I/O):** Tests MUST use Mocks for all external interfaces to remain fast, deterministic, and side-effect free.

- **Automated tests own correctness; manual review is ONLY for look & feel.** Every functional behaviour — auth gates, validation, error codes, state transitions, data isolation, secret/token verification — MUST be covered by an automated test, exercised with the same severity locally and in the deployed target. The **only** thing a developer verifies by hand is the visual result and the user experience (layout, spacing, copy, flow), because taste cannot be automated. This forbids the tempting shortcuts: no `if dev` branch that skips a check, no seeded fixtures that production lacks, no behaviour that differs between local and deployed "to make local testing easier". If something is awkward to test locally, the answer is an injectable fake or a test seam — never a divergent code path. The seam is either a real dependency a consumer also injects, or it stays unexported and is used from a justified root-level test; it is never a public symbol added for the test.

- **A page test is a story on a static site (owner, 2026-12-21, GOPUSH_GATES D1/D6/D8):** whatever needs the page (DOM, focus, a Worker, `webtyp/js`) lives in **`tests/browser/`**, a module of its own (`go.mod`, so `apptest` never enters the library's), and plays `apptest.RunStaticSite(t, ".", apptest.SiteStory{ID, Says, Run})`: it builds `tests/browser/web/browser/main.go` and the Workers its imports reach the way `sitec` builds production, serves the files and drives Chrome as a person (`Session`, `CallPageFunction(name, input)` for a function the page exposes). `RunningSite` has no `StopServer` or `DatabaseURL`: a site has no server, so asking for one does not compile. `gotest` runs that folder as its own pass («browser tests»). No `_test.go` carries `wasm`/`!wasm`: the old tags still in a repo show as `sides ⚠️ N` and the next change to that repo moves those tests to `tests/browser/`. A page test asserts what a person sees (the bar shows, the option is picked), never a library's internal field.
- **One suite, every runtime (owner, 2026-12-21, D7):** a library that runs in several places (`pdf`: server and Web Worker) writes its suite once (`document/conformance.Run(t, Factory{…})`) and runs it in each place against the real piece of that place: natively in `tests/`, and in the page in `tests/browser/` through `RunStaticSite` against what an app imports (`pdf/frontend.Engine` → the TinyGo Worker `sitec` builds). A library with `webworker/main.go` and no `tests/browser/` is incomplete.
- **Frontend/backend testing pattern:**
    - **Root compiles natively; real browser verified via Chrome/E2E:** root packages (including browser libraries over `webtyp/js`) and `backend/` compile and run unit tests natively; real browser behaviour is verified via E2E stories (`apptest`) and headless Chrome (`wasmbrowsertest`, which fails on any uncaught JS `EventExceptionThrown`). Only packages that genuinely split `frontend/` run exclusively in `gotest`'s browser pass. No build tag or `*_wasm.go` suffix in production files.
    - **One pass per side:** `gotest` runs the native passes (vet, style, tests, coverage) over everything but `frontend/`, and the browser pass over `frontend/` (plus browser tests when present).
    - **Shared logic:** a behaviour both sides must keep is one test runner (e.g. `RunAPITests(t)`) called from each side's test, never two copies.
    - **Unified Setup:** Use a single `setup_test.go` to initialize the library/test server once.

- **Diagram-Driven Testing (DDT) & Black-Box Validation:**
    - **Flow Coverage:** Logic flows defined in `docs/diagrams/*.md` MUST have corresponding Integration Tests covering all branches/diamonds.
    - **Visual/Binary Outputs:** Never write tests that perform exact string/byte matching on complex binary formats (e.g., PDFs, SVGs). Floating-point variations make them brittle. Use black-box integration testing that outputs a file to disk (`os.WriteFile`) to be verified visually by the developer.
