---
name: master-plan
description: Multi-repo master plan as the only conversation state — a short fixed-format file in the user's language, questions first, decisions and pending work only, never history — and the «consolida el master» command. Use when a task spans more than one library, when the user answers inside a master plan, or says "consolida (el master)".
---

# Master plan

Per-library plans: **plan-authoring**; their loop: **codejob**.

## What a master is

**Working state, not an archive.** It holds only what someone needs to keep the wave moving: the questions the user must answer, the decisions not yet built, and the work not yet done. It **shrinks** as the wave advances, because each finished thing leaves for the place that owns it. When the wave ends it is deleted (and its row in `MASTER_PLANS.md`).

**Work in one repo at a time, publish in cascade.** The owner focuses on the module or library at hand, verifies it standalone (its own demo, `replace` for the local copies of what it consumes), and publishes with `gopush`: the cascade gives every other consumer the fix. A wave does not need a pass through a reference app; a phase for it is added only when the owner asks. (2026-11-13: the owner removed the former «reference app» closing rule.)

**One domain per master.** A master holds only problems of its own topic (usability, deploy, architecture…). A finding of another domain met along the way — e.g. a library design defect found while doing usability — moves to the master of that domain (`ls webtyp/docs/*_MASTER_PLAN.md`; none → create it in the fixed format and add its row to `MASTER_PLANS.md`); the original keeps only one `Bloqueos` line linking it, if it blocks. Library design defects (mixed responsibilities, dependencies that should not be there) go to `ARCHITECTURE_MASTER_PLAN.md`.

**Hard limit: 200 lines.** Check with `wc -l` after every edit. Over the limit means something that belongs elsewhere is still in it: move it out before adding anything.

## One master = one chat window (owner rule, 2026-12-31)

The owner opens one chat per master. So a master carries **everything that chat needs**, and the chat never has to open another master to work or to ask:

- **A question lives in the master whose work it blocks**, written there in full (options, code, recommendation). Never «waits for P58 in <other master>»: the owner opens this one, sees «no questions» and cannot answer. A question that blocks two masters means they are one wave: merge them.
- **No work spread over two masters.** A row belongs to exactly one; the other keeps at most a link in `Relación con otras olas`, with nothing to do or answer there.
- **A master that only keeps leftovers is closed:** each leftover moves to the master that will do it, links and `STATUS` lines are fixed, and the file is deleted. Never keep a master whose only job is to order other masters once that wave is over.

## Always resumable in a new chat (owner rule, 2026-11-19)

Long chats grow until the agent loses focus; the owner prefers to **start a new chat from the master**. So every master is resumable alone **at the end of every turn that changed state** — not only when the chat drifts. A new agent reading only the master (and the skills it names) must be able to continue without asking. Checklist:

- **Status line** says what is done and what it waits for, once (no repeated text).
- **Para retomar:** the skills to read, the project to test in.
- **What works now**, verified how (tests, live check and its result) — not the history of how it was found.
- **Local work not committed:** per repo, the exact files changed or created; every `replace` in a `go.mod`; installed binaries built from local code; changes in the same repos that belong to **another** agent or wave (so nobody commits or reverts them by mistake).
- **How to verify:** the commands (`gotest` per repo) and the live steps.
- **What is left:** open questions, or the next phase with its exact steps (publish order, `replace` to drop, skill STATUS lines to delete).
- **No stale lines:** a row or cause that described the old state («today it does X», «falta reiniciar») is rewritten or removed in the same turn.
- **Work in progress is written before the code** (owner rule, 2026-11-21): before editing code, the phase row says `en curso: <files being changed> · <what is done / what is left>` and is saved; updated after each small step. If the session ends mid-change (tokens, crash), the next agent finds the half-done files and the next step in the master, never only in the chat.

## Fixed format (sections in this order, no others)

```markdown
# <Tema> — master plan
> **Status:** <PENDING|IN PROGRESS|CLOSED> · <date> · <one line: what is blocked on whom>

## Preguntas abiertas
**P<n> — <title>.** <one or two lines of context>. A) … B) … **Recomiendo X**: <why, with file:line>. Respuesta:

## Decisiones por implementar
| # | Decisión | Dónde se implementa |   ← "dónde" names the story (H-<DOMAIN>-<NN>) that walks each case of the decision (**testing**)

## Fases
| Fase | Repo | Qué | Estado |

## Bloqueos
- <date> · <what is stuck now, and on whom>   ← only current ones; a solved blocker is deleted

## Relación con otras olas
- <one line each>
```

- **Questions first**, because they are what the user reads. No questions → write «Ninguna.»
- Each question: ≥2 options, one recommendation with evidence (`file:line`, prior art), at most ~6 lines plus code; ONLY when options cross library/contract boundaries, evaluate the three concrete axes of **api-design** gate 4 (**Acoplamiento · DRY · Cero deuda** — never the vague word «mantenible» and never mechanically on UX, copy or single-file questions). Written in plain words for a junior (**dev-protocols** «Plain words»): first what the user sees break, then the cause, never a label they must decode. Never ask what the code answers.
- **A design question always carries code**: one fenced block with what the consumer writes today and under each option (real call sites from the repo, `// A` / `// B` comments), plus what the user sees change. Signatures or prose alone are not an example — the user cannot approve what they cannot picture.
- **The example code obeys api-design's naming too** (owner rule, 2026-11-15): every proposed name passes the novice-name test before it is shown, with what the user sees for each value; no lone abstract word (`Scope`, `FindExact`), no hand-written ids or strings (`"staff1"`, `"user_id"`) — typed constants or ids the framework mints. The owner rejected two questions whose idea was right and whose names said nothing.
- **A design that touches a screen carries screenshots**: today's screen and the proposal (the reference HTML in `docs/ui-reference`, or a mockup), saved as PNG under the repo being changed (`docs/img/<topic>-<n>.png` of the app or of the module) and linked from the question or decision in the master (`![today](…)`). The user approves what they see, not a description. A design is not presented, and its plan not dispatched, without them.
- A decision row is **one line** with where it gets built (never strip decision details or context); it leaves only when that repo ships it.
- **One row per repo that is NOT finished; the finished ones are one summary paragraph.** The focus of the master is what is pending. A wave of N repos is a row per repo while it runs (same columns; the mark is the state of THAT repo: 🔴 yours · 🟡 running, with who runs it and the session · 🟢 PR waiting for review), so a reader finds the ready ones without reading prose; never one row that lists several repos in different states. When a repo is published its row **leaves the table** and its name and version join the paragraph above the table, «Cerrado (publicado, sin pendientes)», grouped by layer, `name vX.Y.Z · name vX.Y.Z`. Its detail lives in git and in the repo's docs, never in the master. Rows of a wave stay in the same order (by name); the recipe common to the wave goes to the skill that owns it. The status line counts them (`N de M publicados`). (2026-11-10: 12 modules in one cell hid which was done; later 40 green rows buried the 12 pending: 148 → 111 lines.)
- Finished detail leaves the master: a collateral fix that is 🟢 is deleted from its table, a blocker that is solved is deleted.
- A phase row is one line without duplicating between columns: `Repo` lists the repos (never repeat `(cerrado vX.Y.Z)` in both `Repo` and `Estado`); `Estado` holds the owner mark and the published versions / pending repos. A closed phase stays as one line («cerrada vX.Y.Z») until the wave ends.
- **Owner review mark.** The owner decides architecture through the questions (`P<n>` → `D<n>`), new repos and merging repos. A plan that **only carries out a decision the owner already took** (`D<n>`) needs no owner review: the planner/reviewer reviews it and assigns it (owner, 2026-12-16). A plan that changes architecture **without** a `D<n>` behind it (a public contract, a file convention, several repos), creates a repo or merges repos is reviewed by the owner first: its row starts with 🔵 once the owner says «revisado» / «despacha»; without 🔵 nobody runs it and the agent never sets it on its own.
- Written in **the language the user writes in**; so is every `docs/PLAN.md` and its stage files (owner rule, 2026-11-16: «los planes deben ir en español», the owner reviews them before execution). Code, identifiers and quoted error strings stay English.
- Status line first-class: it must say what the wave is waiting for.

## Varios agentes en el mismo master — no pisarse

- **Propiedad de fase:** con más de un agente orquestador leyendo el mismo master (Claude, Antigravity, …), toda fase en curso, despachada o en revisión lleva al inicio de su celda `Estado` `[<Agente> · <AAAA-MM-DD HH:MM>]` (hora local). Marca de **otro** agente con menos de 90 min → no la toques. Sin marca, marca propia, o más de 90 min sin commit nuevo → escribe tu marca, guarda el master (`commit`+`push` solo si su repo no tiene cambios de otra ola sin publicar), y actúa. Refresca la hora en cada pasada y bórrala al cerrar.
- **Área de `Mensajes` breve y sobrescrita in situ:** cuando exista una sección de coordinación entre agentes, **nunca acumules un historial cronológico** de decenas de líneas. Mantén solo el último mensaje vigente de cada agente (más cualquier pregunta abierta para el par), sobrescribiendo el propio en cada pasada con lo único relevante para el otro agente (sin detalles internos como respuestas a `codejob reply`, porcentajes de cobertura o avisos de temporizador).

## Local execution across repos — the master is the roadmap

When a wave runs **locally** (either small edits with no `docs/PLAN.md`, or phase `docs/PLAN*.md` files executed in order while other agents write upcoming plans):
1. **Baseline & no split:** before touching a repo (and before continuing to the next phase), run `gotest` in it to check the state of any unpublished work from parallel waves. Never `git stash`, revert or split code (**codejob** «Publish the whole tree»).
2. **Stop on architectural flaws:** if a plan has a serious architectural error or unclear design choice, **stop**, add `P<n>` with ≥2 justified options and a recommendation to `## Preguntas abiertas`, and wait for the owner.
3. **Verify with `replace` before publish:** wire consumers (module and consuming app) with local `replace` in `go.mod` and record `🟢 local` + active `replace`s in `Fases`. Check if the next phase's plan is ready to continue. **Nothing is published** (`gopush`, tags) until all phases pass and the owner completes manual review in the target module and consuming app; then run one `gopush 'msg'` in the top consumer (it auto-publishes the local `replace` chain leaves → root and runs a single consolidated cascade).
4. **Other waves are never a blocker** (owner, 2026-12-09): locally, most repos carry uncommitted work and `replace`s from several waves at once — that is the normal state, not a reason to stop, wait or ask. Plan and execute over the local tree as it is; never wait for another wave to commit or publish, and never list it under `## Bloqueos` (only an owner decision or a missing API is a blocker). Close masters; publish **once at the end** with one `gopush` cascade that carries every wave in the tree, bottom-up — the stable libraries that rarely change go in that cascade, never one wave at a time.

**Several masters executed locally by cheaper models (owner rule, 2026-11-16):** one `webtyp/docs/EXECUTION_ORDER_MASTER_PLAN.md` (fixed format plus a `## Agentes` table) orders them: numbered steps grouped in blocks, each step = repos + the `D<n>` of its domain master it executes (never a new decision) + its dependencies; plan writing is a 🧠 step of the planner, each block ends in an owner gate 🔵 that lists the publish order. Who works on it and how (planner/reviewer, executors AA11, BB22…, timers, review): skill **local-agents**. A step never depends on an external agent or session (**agents-workflow** «No remote executor»).

## Master as the executor's brief (owner rule, 2026-12-22)

A wave of **≤ 5 repos** whose changes are minor is detailed **in the master itself**, not in per-repo `docs/PLAN.md` files: the executor agent (specialised in execution) receives the master and runs it. Write one block per repo, under `## Fases`' row or a `### <repo>` heading: files to touch, old → new (exact names and signatures, never prose), the test to add, the command that proves it (`gotest`, live check). The planner stops once an executor could act without asking; it does not write plans line by line. Bigger waves (> 5 repos, or a module migration, or work over an hour per repo) keep **plan-authoring**. The 200-line limit still holds: detail that outgrows it is a sign the wave is not «minor».

## What never goes in a master

- **Conversation history**: answers to the agent (`codejob reply`), review diaries, "what was tried", timestamps of notices, the user's raw answers. A reply sent to a running agent is recorded **in that repo's `docs/PLAN.md`** (section `## Additions`), which dies with the plan.
- **Evidence, rationale, prior art, rejected options of closed decisions** → the library's `docs/ARCHITECTURE.md` or a permanent `docs/<TOPIC>_DESIGN.md` (**documentation**).
- **Rules and lessons** («the agent guesses signatures», «time is nanoseconds») → the skill that owns them (**devskills**), same turn.
- **Implemented decisions and shipped phases' detail** → the module's own docs; the master keeps one line.
- Long tables of facts, research summaries, verbatim plans or code. Link the file instead.

## Rules

- Write edits to a master plan (and any `docs/PLAN.md`) directly to disk via shell (**dev-protocols**), never through IDE buffer tools that leave unsaved tabs in VS Code; when moving a staged plan into `<repo>/docs/PLAN.md`, `mv` it so the staging copy is deleted.
- File: `webtyp/docs/<TOPIC>_MASTER_PLAN.md` for framework waves (descriptive name, never a bare `MASTER_PLAN.md`). **Client/private app waves NEVER go in `webtyp/docs/`** (public repo): they live in the private app repo (`<private-app>/docs/<TOPIC>_MASTER_PLAN.md`), and no client names, phones, addresses, domains or private data ever enter `webtyp/*` (**secrets**, **documentation**).
- Indexed as a row in `webtyp/docs/MASTER_PLANS.md`; read the index before starting a wave (it may exist or be blocked).
- Every phase that **creates** a library or module says, in one line, what the **ecosystem search** found (**api-design** → «Step 0»): reuse, extend, or new.
- **The proposal lives only in the master.** Every option, code example or correction of a proposal is written in the master first; the chat only points to it (`P40 updated in <file>`) and may refine it in conversation, then the master is updated again. The owner approves the master, never the chat: the same proposal in two places costs reading both and they drift.
- Minimal chat reply: list of files touched or actions taken (closed version, new dispatch). NEVER duplicate or transcribe the status of phases, module tables, or progress summaries in the chat — all state lives strictly in the master plan file so the chat can be wiped clean and work resumed simply by reading the master.
- One `docs/PLAN.md` per library, only once its decisions are closed.
- **Nothing is left in the conversation.** The moment decisions close, write every plan of the wave on disk (or exact instructions as a phase row). A session can end at any time.
- A new working rule from the user goes into the skill that owns it, same turn.
- **The master is the progress log**: every state change (a plan dispatched, a version published, a session replaced, a decision answered) updates its row in the SAME turn, before the next action, and is saved (`gopush --no-cascade` when the master's repo is clean; on disk only while other waves have uncommitted code there). A master that lags the work is the first thing the owner finds wrong.
- Numbering never restarts: new questions continue after the highest `P` (and `D`) ever used in the file.
- Permanent docs and skills never link a master; while it lives, a reference carries `STATUS (remove this line when <TOPIC>_MASTER_PLAN closes): …`.

## A chat that drifted out of the master's domain (owner rule, 2026-11-15)

Corrections of another domain pile up in a chat while a wave runs (a publish gate, a tool bug, a library's history) and the conversation stops being about the wave. When that happens, **at the next pause, without being asked**:

1. Move every off-domain finding to the master of its domain (create it in the fixed format if none exists: `ls webtyp/docs/*_MASTER_PLAN.md`, then its row in `MASTER_PLANS.md`); the wave's master keeps only a `Bloqueos` line if it blocks.
2. Check the wave's master against «Always resumable in a new chat» (above); it must already pass.
3. Say it plainly: «this chat drifted; open a new one and start from `<master>`», and name the other master that holds what moved. Never keep working the wave in the contaminated chat.

## «Consolida el master» (y poda al retomar)

Run when the user says «consolida el master» **and before adding new work when resuming a master with implemented phases**:

1. Read the whole file, including images the user added.
2. Resolve answers: one option left or `respuesta: X` → chosen; free text → precise intent; «no entiendo» → rewrite simpler; «ya contesté» → derive from prior answers. Closed `P` → `D<n> (P<n>)` in «Decisiones por implementar»; delete the question.
3. Re-read the code touched: obvious implication inside `D<n>`; real trade-off → new `P`.
4. **Update permanent docs for every implemented decision (`🟢 local` or published)** — rewrite in place what changed, never append a `D1..Dn` log — using this single routing rule:
   - Domain rules, model/fields, screen behavior or inter-module contracts → **`<repo>/docs/ARCHITECTURE.md`** (default target).
   - Tables, repo dependencies or diagrammed flows → **`<repo>/docs/diagrams/*.md`**.
   - Public integration (`Deps`, `Screens`, quick start) or `docs/` index → **`<repo>/README.md`** (≤ 150 lines).
   - Cross-cutting framework or UI rule → owning skill in `webtyp/devskills/skills/<domain>/SKILL.md` (+ `devskills -f`; report each skill touched; unshipped rules carry `STATUS (remove this line when <TOPIC>_MASTER_PLAN closes): …`).
5. **Shrink the master**: remove implemented `D<n>`, delete obsolete screenshots/HTML references superseded by the live app, collapse local finished phases into one compact «Hecho en local (pendiente de publicar)» summary (repos, active `replace`, how to verify), propagate to status line and `MASTER_PLANS.md`, and verify `wc -l` ≤ 200.

## «Cierra el master»

1. Verify nothing is pending (`Preguntas abiertas` empty, all phases published, no local `replace` left in consumers' `go.mod`). If only minor single-repo tweaks remain, either close or keep the master pruned to those items only.
2. Confirm every implemented decision is reflected in its repo's `docs/ARCHITECTURE.md` / `README.md` / diagrams and owning skills (step 4 above).
3. Remove every `STATUS (remove this line when <TOPIC>_MASTER_PLAN closes): …` line from skills and re-sync (`devskills -f`).
4. Delete obsolete temporary design screenshots/files no longer used by permanent docs, delete `webtyp/docs/<TOPIC>_MASTER_PLAN.md`, and remove/archive its row in `webtyp/docs/MASTER_PLANS.md`.
