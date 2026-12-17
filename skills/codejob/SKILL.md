---
name: codejob
description: Running a docs/PLAN.md through codejob — the required frontmatter and its keys, the explicit commands (dispatch, pull, reply, close), gopush vs codejob, the 15-plan concurrency limit, and _temp/ for source the executor cannot see. Use when dispatching, pulling, closing or publishing.
---

# codejob — the plan loop

> **No agent configured (2026-11-16):** `dispatch`/`reply`/`approve` have nobody to talk to; plans run locally (**agents-workflow** «No remote executor»). `pull` and `close` still work for a PR left by a dead session.

`gopush` publishes. `codejob` runs the loop (only for work that pays a plan: **agents-workflow** «Cost rule»; a minor change is edited locally and published with `gopush`) (`dispatch → running → reviewing → review → close`), driven by `STATUS` in the plan's own frontmatter, and calls `gopush` when closing.

## Frontmatter — first line of `docs/PLAN.md` is `---`, or dispatch fails

```markdown
---
PLAN: "feat: what this plan implements"
TAG: v0.2.0
EXECUTOR: jules
REVIEWER: none
---

> Read AGENTS.md at the repo root before any change.
> **Finish by yourself:** when the delivery check passes, commit, push and open the pull request. Never ask whether to
> proceed or finalize — nobody answers, and a session that waits ends without your work.
```

| Key | Writer | Meaning |
|---|---|---|
| `PLAN` | agent (required) | Commit message on close |
| `TAG` | agent | Explicit version; omitted → auto-bump |
| `EXECUTOR` / `CORRECTOR` | agent | Implementer (default `jules`) / who applies review feedback (default executor) |
| `REVIEWER` | agent | Agent posting a GitHub review; `none` → human only |
| `REVIEW_GUIDE` | agent | Extra review criteria file |
| `STATUS`, `SESSION`, `REVIEW_SESSION`, `ROUND`, `PR` | **machine only** | Never hand-edited |

Full spec: `devflow` repo, `docs/CODEJOB.md`.

## Commands — nothing acts without its verb

| Command | Does | Valid when STATUS is |
|---|---|---|
| `codejob` | read-only status + suggested next command | any |
| `codejob dispatch` | sends the plan to the EXECUTOR (run it when the user says "despacha") | absent / `dispatch` |
| `codejob pull` | checks the PR branch out **in the same local repo** (never `gh repo clone` / `gh pr checkout`); re-run to fast-forward after a correction | `running`, `reviewing`, `review` |
| `codejob reply "text"` / `codejob approve` | answers / approves the agent session; the text sent is also appended to that repo's `docs/PLAN.md` under `## Additions` (never to a master) | `running` |
| `codejob close "msg" [tag]` | merge + `gopush` + delete `docs/PLAN.md` (local) | `review` |

Cloud setup: the human merges the PR and the Action publishes. Never call `--ci` by hand.

## When the agent stops — "Jules was unable to complete the task", a failed session, a question

Never leave it waiting. Read its last messages (`codejob pull` prints them), then:

| What happened | Do |
|---|---|
| The work is done and it asks permission (to commit, push, open the PR) | `codejob reply` telling it to commit, push and open the PR now |
| It asks something the plan should have answered | answer with exact structures (`codejob reply`), then add that answer to the plan so the next dispatch does not ask |
| More than 3 hours elapsed or spinning in regression loops | **cancel/close the session and rewrite**: if an agent takes >3 hours or spins in logic regressions, it is a direct symptom that the plan lacked detail in the *how* (steps too broad or ambiguous). Stop patching with endless replies: abort the session, rewrite the plan with exact structures/conversions and divide it into smaller, granular stages before dispatching again |
| "Unable to complete" / failed with no usable work | **review the plan**: find what made it stop (an ambiguous step, a guessed API, a missing tool or version, a command that fails); fix the plan, reset its frontmatter to undispatched (remove `STATUS`/`SESSION`), and `codejob dispatch` again |
| Failed twice on the same plan, and it is **small/simple** (≤2 files, one clear concept) | rewrite it as exact rows (file, old → new, command) for the executor; the planning agent never finishes it (**agents-workflow** «Role») |
| Failed twice on the same plan, and it is **large or touches an unfamiliar pattern** (many files, a shared chassis, a reactive/architectural model the executor has to infer) | do not finish it locally and do not ask the user — **split it**: rewrite as the smallest safe slice (e.g. new types with zero wiring), dispatch that, and queue the rest as follow-up plans once it lands. Smaller, narrower plans succeed more often with a cheaper/weaker executor model than one large one |

## Publish with

| You did… | Publish |
|---|---|
| Docs or a 1-file fix, no plan | `gopush 'msg'` |
| Dispatched plan | `codejob close 'msg'` or merge the PR |
| Plan executed locally | `gopush 'msg'` |

Never put `gopush` or `codejob` inside a plan.

A long `codejob close`/`gopush` (its cascade) runs as the harness's background task, never with `&` inside a shell call: when that call returns the cascade is killed half-way and leaves dependents with an uncommitted `go.mod` (2026-10-29: `appkit`, `auth`, `sitetheme`, `mikrotik`).

**Never publish with git**: no `git commit`, `git push`, `git tag` or `gh pr merge` by hand. `gopush` publishes; `codejob close` commits uncommitted review corrections, merges and publishes. Reading with git (`git show`, `git diff`) is fine.

**Publish the whole tree, never split it** (owner, 2026-11-30): uncommitted work in the repo that is not yours (another agent, another wave) is published with yours. Never `git stash`, move or leave aside part of the tree to publish only your change: set-aside work gets lost. Name both in the commit message.

## Concurrency

- ≤ 15 plans `running` at once; one plan per repo (park the next as `docs/PLAN_<TOPIC>.md`).
- Plans in `review`/`reviewing` do not count.
- **After dispatching, ask the owner whether to set a review timer and how often** (never set or skip it on your own; a master saying another agent reviews is context for the question, not the answer). If yes, the timer runs `codejob` (read-only) and `codejob pull` in every repo with a plan in flight and applies **plan-review** to each delivered PR; remove it when no plan is in flight. Never poll in a tight loop.

## Source the executor cannot see — `_temp/`

Copy only the files the plan needs to `<repo>/_temp/<source-repo>/<same path>` (never `.env`, `docs/`, `data/`, `config/`; grep for secrets). `_` makes Go ignore it. The plan's last stage deletes `_temp/` (`test ! -e _temp`).

## gopush and local `replace`

**Always, for any change that spans repos of the ecosystem** (`webtyp/*`, `veltylabs/*`) — a one-file fix, a local execution, or a pulled PR before `codejob close`: the consumer points at the local copy with `replace webtyp.com/<dep> => ../<dep>` in its `go.mod`, and the change is verified there (`gotest`, the app running) **before anything is published**. Never publish to find out whether it works. **Do not remove the `replace` by hand or calculate dependency order manually**: run `gopush 'msg'` in the top consumer and `gopush` publishes the unpublished `replace` chain in topological order automatically.

- `gopush` on the dependency runs a cascade over every dependent in the workspace: it **removes the `replace` of the module just published**, `go get <dep>@<tag>`, `go mod tidy`, runs the `gotest` gate (reverting `go.mod`/`go.sum` on failure).
- Then: **clean tree and no other `replace` left** → publishes the dependent too (commit + tag + push). **Uncommitted work or `replace`s for other modules** → *deps-only*: commits just `go.mod`/`go.sum`, pushes **without a tag**, stops there; replaces of unrelated modules are left in place (so that commit can carry them until their module is published). **That commit also takes whatever is staged** (`git rm`, `git add`): leave work in progress unstaged in every dependent while a cascade runs, or a half change lands on `main` (a `git rm` of a file still called elsewhere pushed a `main` that did not compile). A deps-only commit is first compiled alone (last commit + new `go.mod`/`go.sum`, `go vet`); if it needs the dependent's uncommitted work, `gopush` refuses it with «deps only would not compile without the uncommitted changes» — then publish that dependent's whole tree (ask the owner when the work is not yours).
- **Workspace wave by default (`devflow/go_workspace_wave.go`, `go_replaces_chain.go`, `go_replaces.go`).** `gopush 'msg'` (without `--no-cascade`, `--keep-replaces`, or explicit `[tag]`) discovers all unpublished workspace repos (skipping active `CODEJOB` sessions), builds topological levels, publishes each level in parallel (`GoTestHostSlots()`), and runs **one consolidated cascade** at the end (`gotest -t 60 -skip-race -no-badges`, `GOPROXY=direct`, `verifiedVersions` cache). A clean repo whose `HEAD` has no tag is always tagged and pushed (never exits `0` without tagging unless `HEAD` is already tagged); a failed gate is cached by git state so unchanged repos are not re-tested across consecutive runs. `--no-cascade` or `[tag]` scopes publishing to the current repo and its `replace` chain.
- A dependent whose **own `go.mod`/`go.sum` is uncommitted** → *updated locally*: the bump is written beside those edits, nothing is committed, no gate; it is published with that work (a failure restores the exact bytes).
- **Always cascade.** Uncommitted work in a dependent — yours or someone else's — is never a reason for `--no-cascade`: `gopush` does not publish that dependent, it only updates its dependency (deps-only, above). Skipping the cascade leaves every dependent on the old version (2026-12-04: sitec v0.2.119 left 12 dependents behind). `--no-cascade` only when the owner asks for it. A cascade that did not run (skipped, interrupted) is recovered with `gopush --cascade-only` in the published module: it updates every dependent to the tag at HEAD and publishes nothing.

