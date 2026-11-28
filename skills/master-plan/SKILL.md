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
| # | Decisión | Dónde se implementa |

## Fases
| Fase | Repo | Qué | Estado |

## Bloqueos
- <date> · <what is stuck now, and on whom>   ← only current ones; a solved blocker is deleted

## Relación con otras olas
- <one line each>
```

- **Questions first**, because they are what the user reads. No questions → write «Ninguna.»
- Each question: ≥2 options, one recommendation with evidence (`file:line`, prior art), at most ~6 lines plus code; include **«¿Cuál evita el acoplamiento y es más mantenible?»** (**api-design** gate 4) ONLY when options cross library/contract boundaries (never repeat it mechanically on UX, copy or single-file questions). Written in plain words for a junior (**dev-protocols** «Plain words»): first what the user sees break, then the cause, never a label they must decode. Never ask what the code answers.
- **A design question always carries code**: one fenced block with what the consumer writes today and under each option (real call sites from the repo, `// A` / `// B` comments), plus what the user sees change. Signatures or prose alone are not an example — the user cannot approve what they cannot picture.
- **The example code obeys api-design's naming too** (owner rule, 2026-11-15): every proposed name passes the novice-name test before it is shown, with what the user sees for each value; no lone abstract word (`Scope`, `FindExact`), no hand-written ids or strings (`"staff1"`, `"user_id"`) — typed constants or ids the framework mints. The owner rejected two questions whose idea was right and whose names said nothing.
- **A design that touches a screen carries screenshots**: today's screen and the proposal (the reference HTML in `docs/ui-reference`, or a mockup), saved as PNG under the repo being changed (`docs/img/<topic>-<n>.png` of the app or of the module) and linked from the question or decision in the master (`![today](…)`). The user approves what they see, not a description. A design is not presented, and its plan not dispatched, without them.
- A decision row is **one line** with where it gets built (never strip decision details or context); it leaves only when that repo ships it.
- **One row per repo that is NOT finished; the finished ones are one summary paragraph.** The focus of the master is what is pending. A wave of N repos is a row per repo while it runs (same columns; the mark is the state of THAT repo: 🔴 yours · 🟡 running, with who runs it and the session · 🟢 PR waiting for review), so a reader finds the ready ones without reading prose; never one row that lists several repos in different states. When a repo is published its row **leaves the table** and its name and version join the paragraph above the table, «Cerrado (publicado, sin pendientes)», grouped by layer, `name vX.Y.Z · name vX.Y.Z`. Its detail lives in git and in the repo's docs, never in the master. Rows of a wave stay in the same order (by name); the recipe common to the wave goes to the skill that owns it. The status line counts them (`N de M publicados`). (2026-11-10: 12 modules in one cell hid which was done; later 40 green rows buried the 12 pending: 148 → 111 lines.)
- Finished detail leaves the master: a collateral fix that is 🟢 is deleted from its table, a blocker that is solved is deleted.
- A phase row is one line without duplicating between columns: `Repo` lists the repos (never repeat `(cerrado vX.Y.Z)` in both `Repo` and `Estado`); `Estado` holds the owner mark and the published versions / pending repos. A closed phase stays as one line («cerrada vX.Y.Z») until the wave ends.
- **Owner review mark.** A plan that changes architecture (a public contract, a file convention, several repos) is **always reviewed by the owner** before dispatch. The `Estado` of its row starts with 🔵 once the owner says «revisado» / «despacha»: 🔵 = reviewed, may be dispatched. Without 🔵 nobody dispatches, and the agent never sets it on its own. When asked which plan to review, the master states the review order and the agent shows the first plan without 🔵.
- Written in **the language the user writes in**; so is every `docs/PLAN.md` and its stage files (owner rule, 2026-11-16: «los planes deben ir en español», the owner reviews them before execution). Code, identifiers and quoted error strings stay English.
- Status line first-class: it must say what the wave is waiting for.

## Varios agentes en el mismo master — no pisarse

- **Propiedad de fase:** con más de un agente orquestador leyendo el mismo master (Claude, Antigravity, …), toda fase en curso, despachada o en revisión lleva al inicio de su celda `Estado` `[<Agente> · <AAAA-MM-DD HH:MM>]` (hora local). Marca de **otro** agente con menos de 90 min → no la toques. Sin marca, marca propia, o más de 90 min sin commit nuevo → escribe tu marca, `commit`+`push` el master, y actúa. Refresca la hora en cada pasada y bórrala al cerrar.
- **Área de `Mensajes` breve y sobrescrita in situ:** cuando exista una sección de coordinación entre agentes, **nunca acumules un historial cronológico** de decenas de líneas. Mantén solo el último mensaje vigente de cada agente (más cualquier pregunta abierta para el par), sobrescribiendo el propio en cada pasada con lo único relevante para el otro agente (sin detalles internos como respuestas a `codejob reply`, porcentajes de cobertura o avisos de temporizador).

## Local execution across repos — the master is the roadmap

When the owner orders a wave **executed locally** (small changes spread over several repos) instead of
dispatched: no `docs/PLAN.md` per repo; the master **is the execution roadmap**. Each `Fases` row says
what landed locally and how it was verified (`gotest`, the module's own demo). Every consumer points at the
local copies with `replace` in its `go.mod`; **nothing is published** (`gopush`, tags) until the owner
reviews the changes and says they are satisfied. Then publish bottom-up, drop each `replace`, and close
the rows.

**Several masters executed locally by a cheaper model (owner rule, 2026-11-16):** one `webtyp/docs/EXECUTION_ORDER_MASTER_PLAN.md` (fixed format) orders them: an executor protocol at the top, then numbered steps grouped in blocks, each step = repos + the `D<n>` of its domain master it executes (never a new decision) + its dependencies; design or plan writing is a 🧠 step for the planning model, each block ends in an owner gate 🔵 that lists the publish order. The executor is handed only that file, marks the step it takes and closes it in both masters. A step never depends on an external agent or session (**agents-workflow** «No remote executor»): every dependency is another step of the file or an owner gate.

## What never goes in a master

- **Conversation history**: answers to the agent (`codejob reply`), review diaries, "what was tried", timestamps of notices, the user's raw answers. A reply sent to a running agent is recorded **in that repo's `docs/PLAN.md`** (section `## Additions`), which dies with the plan.
- **Evidence, rationale, prior art, rejected options of closed decisions** → the library's `docs/ARCHITECTURE.md` or a permanent `docs/<TOPIC>_DESIGN.md` (**documentation**).
- **Rules and lessons** («the agent guesses signatures», «time is nanoseconds») → the skill that owns them (**devskills**), same turn.
- **Implemented decisions and shipped phases' detail** → the module's own docs; the master keeps one line.
- Long tables of facts, research summaries, verbatim plans or code. Link the file instead.

## Rules

- Write edits to a master plan (and any `docs/PLAN.md`) directly to disk via shell (**dev-protocols**), never through IDE buffer tools that leave unsaved tabs in VS Code; when moving a staged plan into `<repo>/docs/PLAN.md`, `mv` it so the staging copy is deleted.
- File: `webtyp/docs/<TOPIC>_MASTER_PLAN.md` — descriptive name, never a bare `MASTER_PLAN.md`.
- Indexed as a row in `webtyp/docs/MASTER_PLANS.md`; read the index before starting a wave (it may exist or be blocked).
- Every phase that **creates** a library or module says, in one line, what the **ecosystem search** found (**api-design** → «Step 0»): reuse, extend, or new.
- **The proposal lives only in the master.** Every option, code example or correction of a proposal is written in the master first; the chat only points to it (`P40 updated in <file>`) and may refine it in conversation, then the master is updated again. The owner approves the master, never the chat: the same proposal in two places costs reading both and they drift.
- Minimal chat reply: list of files touched or actions taken (closed version, new dispatch). NEVER duplicate or transcribe the status of phases, module tables, or progress summaries in the chat — all state lives strictly in the master plan file so the chat can be wiped clean and work resumed simply by reading the master.
- One `docs/PLAN.md` per library, only once its decisions are closed.
- **Nothing is left in the conversation.** The moment decisions close, write every plan of the wave on disk (or exact instructions as a phase row). A session can end at any time.
- A new working rule from the user goes into the skill that owns it, same turn.
- **The master is the progress log**: every state change (a plan dispatched, a version published, a session replaced, a decision answered) updates its row in the SAME turn, before the next action, and is saved (`gopush --no-cascade`). A master that lags the work is the first thing the owner finds wrong.
- Numbering never restarts: new questions continue after the highest `P` (and `D`) ever used in the file.
- Permanent docs and skills never link a master; while it lives, a reference carries `STATUS (remove this line when <TOPIC>_MASTER_PLAN closes): …`.

## A chat that drifted out of the master's domain (owner rule, 2026-11-15)

Corrections of another domain pile up in a chat while a wave runs (a publish gate, a tool bug, a library's history) and the conversation stops being about the wave. When that happens, **at the next pause, without being asked**:

1. Move every off-domain finding to the master of its domain (create it in the fixed format if none exists: `ls webtyp/docs/*_MASTER_PLAN.md`, then its row in `MASTER_PLANS.md`); the wave's master keeps only a `Bloqueos` line if it blocks.
2. Check the wave's master against «Always resumable in a new chat» (above); it must already pass.
3. Say it plainly: «this chat drifted; open a new one and start from `<master>`», and name the other master that holds what moved. Never keep working the wave in the contaminated chat.

## «Consolida el master»

1. Read the whole file, including images the user added.
2. One option left or "respuesta: X" → chosen. Free text → the user's intent, made precise. "No entiendo" / "explícame" → the question stays open, **rewritten simpler** (an example instead of jargon). "Ya contesté" → derive the answer from the other answers and say so in the decision.
3. Closed `P` → a row in «Decisiones por implementar» (`D<n> (P<n>)`); remove the question and the raw answer.
4. Re-read the code the decisions touch: an obvious implication goes inside the decision; a real trade-off becomes a new `P`.
5. Propagate to «Fases», the status line and the `MASTER_PLANS.md` row.
6. Move out everything finished, verified or historical (see «What never goes in a master»), then `wc -l` ≤ 200.
7. **Correct the skills the same turn** — they are the framework's only source of truth: every closed decision or published phase that changes how something is written updates its owning skill (**devskills**); what is decided but not shipped carries a `STATUS (remove this line when <TOPIC>_MASTER_PLAN closes): …` line. Report each skill touched.
