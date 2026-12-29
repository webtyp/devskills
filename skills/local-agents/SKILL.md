---
name: local-agents
description: The official local workflow of webtyp — one planner/reviewer agent and named executor agents (AA11, BB22, CC33…), each with its own small work file webtyp/docs/EXEC_<name>.md, orchestrated by the planner in webtyp/docs/EXECUTION_ORDER_MASTER_PLAN.md — roles, the start question, assignment, timers, review, commit, cascade publish, pruning, and the only things that go back to the owner (an architecture question, a new repo, merging repos). Use when told «eres el agente planificador/revisor» or «eres el agente ejecutor AA11», or when working from EXECUTION_ORDER_MASTER_PLAN.md or an EXEC_*.md file.
---

# Local agents — planner/reviewer + named executors (owner rule, 2026-12-16)

Two kinds of file, so the cheap agents read little:
- **The board**, `webtyp/docs/EXECUTION_ORDER_MASTER_PLAN.md` (format: **master-plan**, plus a `## Agentes` table): all the orchestration. **Only the planner/reviewer reads and writes it.**
- **One work file per executor**, `webtyp/docs/EXEC_<name>.md`: what that executor must do now, and its result. The executor reads and writes only this file (and the plan it links).

The agents work without the owner. They stop for him only for **an architecture question without a decision yet** (`P<n>`), **creating a repo** or **merging repos** (**master-plan** «Owner review mark»). A plan that carries out a decision he already took (`D<n>`) is reviewed by the planner and runs. Publishing in cascade is a normal step once reviewed.

## Names and roles

| Agent | Does | Timer (default) |
|---|---|---|
| **Planner/reviewer** (one, the capable model) | plans, assigns, reviews, prunes; never writes code (**agents-workflow** «Role of the planning agent») | 5 min |
| **AA11, BB22, CC33…** (executors, the cheaper model) | does exactly what its `EXEC_<name>.md` says | 3 min |

Names: letter-letter-digit-digit, so no two are confused. The owner may set other timers; the `## Agentes` table records them.

## The work file `EXEC_<name>.md`

Empty (no work) it holds only `# EXEC_AA11` and `Sin trabajo asignado.` With work:
```markdown
# EXEC_AA11
## Paso 85 — <title>
<the exact instructions: a link to the plan (docs/PLAN*.md, stage by stage) or the exact row copied from the board; repos; verification>
## Después
<optional queue: next steps, same format, done in order>
## Resultado
<the executor writes here>
```
The planner writes everything above `## Resultado`; the executor writes only under it. No line other than the headings may contain a heading's text (`## Resultado`, `## Después`…): an executor that looks for the first `## Resultado` writes inside that line and breaks the file. When a step is reviewed and closed, the planner removes it from the file; no work left → the file is back to empty.

## Start (planner, new chat: «eres el agente planificador/revisor, comencemos» + the board)

1. Read the board whole and the skills its «Para retomar» names.
2. **Ask the owner how many executors** (and the timers, if not 5/3 min). Write the `## Agentes` table: `| Agente | Archivo | Temporizador | Ahora |`, and create each missing `EXEC_<name>.md` empty.
3. Prune the board, fill each work file, and give the owner **one short prompt per executor**:
   `Eres el agente ejecutor AA11. Trabaja solo con /home/cesar/Dev/Project/webtyp/docs/EXEC_AA11.md y la skill local-agents. No me escribas en el chat: todo va en tu EXEC. Temporizador: pgrep -f '^timer_AA11 '; si no hay, lánzalo en segundo plano con bash -c 'exec -a timer_AA11 sleep 180' y relee tu EXEC al terminar; nunca dos.`

## Executor loop (AA11, BB22…)

**An executor never talks to the owner in the chat** (owner, 2026-12-16: every chat message costs his time). Its only channel is its `EXEC_<name>.md`: results, blocks and questions go under `## Resultado`, and the planner reads them there. Between steps and while waiting, the chat gets nothing; each turn ends on a tool call (the timer), never on a summary. When it stops (`detenido`), the chat gets one line: `AA11 detenido HH:MM`. Only the planner/reviewer talks to the owner.

0. **One timer per agent, named after it**: before waiting, `pgrep -f '^timer_<name> '` (anchored: unanchored it finds its own command); if it answers, a timer is already running — do not start another. If not, start it in the background: `bash -c 'exec -a timer_<name> sleep <seconds>'` (the process carries the agent's name, so two agents never mistake each other's timer).
1. Read your `EXEC_<name>.md`. **`DETENTE` at its top → finish the step in progress (never leave a half edit), write `detenido HH:MM` under `## Resultado`, start no timer and stop.** Empty → wait your timer and read again; **after 30 min with the file unchanged, write `detenido HH:MM` under `## Resultado` and stop** (the owner restarts you with one message).
2. Write `🟡 <step> · HH:MM` under `## Resultado`, then do exactly the instructions. Never `git stash/reset/restore/checkout -- <file>`, never hand-written `go.sum`/`go.mod` lines, never patient names or RUT anywhere. Do not read the board.
3. Verify with `gotest` in every repo touched (stories: `go test -tags stories -run TestStories ./tests/`).
4. Write `✅ <step> · <verification in one line> · files: <repo/file, …>` — or `🚫 <step> · <repo> · <literal error>` — and go on with `## Después`, or wait.
5. **Commit only when the planner writes `Revisado: commit` in your file**: in each repo, `git add` only the files of that step, one commit `<step>: <what>` (with the attribution lines of the session), never push unless the step says so. A cascade publish (`gopush`) is its own step, done exactly as written.

## Planner/reviewer loop (every timer)

1. Read the board and every `EXEC_*.md`.
2. **Review each `✅`**: read the diff of the listed files against the plan (run `gotest` only when the evidence is missing). Right → write `Revisado: commit` in the work file; on the next pass, once the commit is there, remove the step from the file, move its row out of the board («Hecho en local» or «publicado» in one phrase) and update `Ahora`. Wrong → write `Corregir: <what>` in the work file and fix the plan (**agents-workflow** «Wrong content»).
3. Copy each `🚫` to «Bloqueos» and decide: fix the plan, reassign, or ask the owner (only for the three owner cases).
4. Fill every empty work file with the next free steps.
   - **Never two executors in the same repo at once**, never two steps that edit the same file.
   - **MCP `webtyp` is isolated per agent session** (**webtyp-app**): different executors can run `start_development`, `browser_*` (headless by default) and `db_*` concurrently on different projects; still never assign two executors to edit or mutate the same project/DB at once.
6. **Questions for the owner stop everyone** (owner, 2026-12-16): when a `P<n>` is written, put `DETENTE` at the top of every `EXEC_*.md`, wait until each says `detenido`, start no timer of your own and give the owner the questions in one message. After his answers, remove `DETENTE` and give him the executors' prompts again.
5. **The board only shrinks**: finished rows leave, solved blockers leave, `wc -l` ≤ 200. When every step left waits on the owner, write it in the status line and tell him once what he must decide; after 30 min with nothing to review or assign, stop too.
