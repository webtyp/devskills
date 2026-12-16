---
name: api-design
description: The design gate for any public API — an ecosystem search first, then five answers (prior art, novice-name test, complexity ledger, where it belongs, what it deletes) written in docs/PLAN.md before coding. Use when adding, changing, renaming or reviewing an exported symbol, CLI surface, file convention or declaration format, or starting a library (new repos only with `gonew`).
---

# API design — the gate

**The typed, explicit code is the harness**: an agent that does not know the library must be correct
from the signatures alone, and the compiler must reject what is wrong. Writing rules: **api-harness**.
What must not survive the change: **zero-debt**.

Applies to a new/changed exported symbol, CLI subcommand or flag, file/directory convention,
declaration format or library — not to unexported code or a fix that changes no signature.
SOLID is enforced where it is checked: **S**, **O** in gate 4; **L**, **I**, **D** in **api-harness**
(publication, rules 8–9). When a rule and a principle disagree, the principle wins.

## Step 0 — search the ecosystem first, before the five answers

Before placing code in `model`, `router`, `crud` or `appkit`, or judging a package server-only: **isomorphic-libraries**. Answer 4 («where») points to the library's `docs/diagrams/PLACEMENT.md` (**documentation**).

The same logic in two repos is a third repo (**zero-debt**), but nobody can obey that without looking. Before designing
anything that adds a library, a module, an exported type or an exported function, **search what already exists** and write the
result in the plan under `## Ecosystem search` (3–6 lines):

1. **List what exists:** `ls ~/Dev/Project/webtyp ~/Dev/Project/veltylabs ~/Dev/Project/veltylabs/modules`, and read the README of every repo whose name is near the idea.
2. **Grep every noun and verb of the idea** over both trees: `grep -rli '<word>' --include=*.go --include=*.md ~/Dev/Project/webtyp ~/Dev/Project/veltylabs`. Search the names you are about to invent (`Fanout`, `Notify`, `Publisher`, `Urgency`, `Currency`, `Key`) and their synonyms (severity/level, queue/outbox, bus/broker/events).
3. **Decide each concept:** **reuse** (import it; the plan names the package), **extend** (what is missing is a plan against *that* repo, never a local copy or a wrapper), or **new** (name the closest existing thing and the concrete reason it does not fit).
4. **New repo → `gonew` only:** `gonew <name> "<description>" --owner <webtyp|veltylabs>` (from `webtyp.com/devflow`; `--owner` is required, never guessed) creates the local git, the GitHub remote, `go.mod`, README, LICENSE, `.gitignore`, the first commit and tag `v0.0.1`; an existing local dir gets `gonew add-remote <path> --owner <owner>`. Never `git init`, `go mod init` or `gh repo create` by hand, and never tell the user to. Its first code already declares errors with `fmt.Err`, runs `langc sync .` and fills `lang.json` (**api-harness** «Messages»), and adds the repo to [framework-map](../framework-map/SKILL.md) and its domain skill. Renaming, moving or deleting a repo updates both in the same change.
5. A plan that creates a library, module or exported name with no `## Ecosystem search` is incomplete: do not dispatch it. Re-run the search when the plan changes scope.

Misses this step exists for: a notification library that re-invented the severity of `msgtype` and the pub/sub of `events`; a money library that planned its own `Fanout` while `events.Fanout` existed.

## The gate — five answers in `docs/PLAN.md`, before coding

A plan that adds or changes public API without them is incomplete: do not dispatch it.
### 1. Prior art

Name **at least three** established frameworks — or, for a product flow (login, booking, payment, sign-up), three
applications **in production** that solve it — what each does, and why this ecosystem differs. **Each one carries the link
to its official documentation, read in this session**; a claim without a link is written as «unverified», never stated
as fact. The default is to follow the standard they share; departing from it needs a reason tied to this ecosystem.
"Nobody else does it this way" is valid only followed by the reason it is right here — an API invented
without looking accumulates novel vocabulary for solved problems.

> *Routes:* file-system (Next.js, Remix) · central manifest (Rails, Django, chi `Mount`) · runtime
> discovery (Spring, NestJS). Only the first two make routes knowable **without running the app** — so
> `config/routes.go` + `Mount(prefix, fn)` is family two, chosen for that property.

### 2. The novice-name test

Read every new name aloud as a sentence a **junior with no context** would say; if it needs the docs
to be understood, it is the wrong name.

- The word the ecosystem already uses: `Mount` is chi's word; `Attach` costs every Go developer a
  lookup for zero gain.
- Intent, not mechanism: `Public()`, not `SetAuthFlag(false)`.
- **A declaration that causes an effect says it in 2–3 words** (owner rule, 2026-11-13): verb + object (+ what kind of value), never a lone word — `AlsoSetsField: "birthdate_estimated"`, not `Sets` or `Marks`. A lone word leaves the reader guessing the intent. English words a Spanish reader recognises (`Sets`, `Field`, `Also`), no jargon or abbreviations.
- **Domain nouns, not abstract containers or geometry:** an interface is named for the domain concept it
  represents (`OpeningHours`, `PatientDirectory`), never for a data structure, storage folder or math
  implementation (`BoundsReader`, `DirectoryReader`). And a suffix must match every method inside: an
  interface that writes (`RegisterPatient`) is not a `*Reader`.
- **One method, one action (SRP):** a contract method never does two things (`FindOrCreatePatient`,
  `LinkPatient`), and an interface never adds redundant existence methods when a lookup already answers it —
  expose only the atomic operations (`FindPatient`, `RegisterPatient`) and let the caller compose them.
- **General concept, not one country's subtype:** when a field or parameter can hold a RUT, passport or
  foreign ID, name it `documentNumber` (`documentType`), never `rut` or bare `document`.
- **Self-describing: 2 to 3 plain words, no jargon, no lookup.** The name says what it DOES or WHAT IT IS in the reader's own terms, literally:
  `model.AddMyBusinessRule` (I write a rule for this action) vs `model.HaveNoBusinessRule` (crud's checks are enough), not `Domain`/`Standard`; `crud.ApplyAndPublish` vs
  `crud.ApplyWithoutPublishing`, not `Announce`/`Silent`. What DOES something (a function, method, option constant, mode) carries a verb: `AddMyBusinessRule`,
  `ApplyAndPublish`, `WaitForReply`. What IS something (type, field, variable) carries the concrete noun: `Entities`, `CurrentUser`, `RuleAnswer`. A single abstract word or a bare adjective
  (`Domain`, `Handler`, `Notice`, `Standard`, `Detached`, `Expect`, `Rule`) fails the test when two readers could disagree on its meaning; a name that needs "what rule? whose?" is not literal yet. Applies to every
  variable, constant, type, method, function, file and flag. If it needs a sentence of docs to be understood, rename it in this change.
- No abbreviation that is not universal in Go (`ctx`, `id` yes; `authz`, `hdlr` no).
- No boolean parameters — `Test(args, false, 0, false, false)` says nothing. Typed options or
  separate methods.

**A wrong name is renamed in this change**, never scheduled: the cost is the number of consumers,
which only grows, and a name in a published tag is frozen there. Defer only for external users who
would break — zero means now.

### 3. The complexity ledger

```
Concepts the developer must learn   +N / −M
Files they must touch to do X       +N / −M
Lines at the call site              +N / −M
Ways to do the same thing           +N / −M   ← must never end positive
```

The last row is absolute — **one intent, one path**. If the new path is better, the old one dies in the
same change: not "deprecated for one version", not behind a fallback. A ledger reported as all-better
is unreviewed.

### 4. Where does it belong

- **When options touch more than one library or contract, evaluate three concrete axes (never the vague word «maintainable»; owner rule, 2026-11-29; use judgment, never repeat mechanically on copy or single-piece UX):** (1) **Coupling** — which option avoids one piece knowing or importing details of another (a lower piece copying a higher one loses); (2) **DRY** — which declares the rule once instead of repeating code, flags or setup in each consumer; (3) **Zero debt** — which fixes the root cause without patches, fallbacks, two parallel paths or a broken default, and lets a future implementation change touch only 1 repo.
- **One concern per library (S).** A second concern moves to the repository that already owns it (search first), else a new repo — never another file or a subpackage of the same repo: a subpackage keeps the concern, and its dependencies, in the same repository. The
  unit is the **repository**: one that exposes a contract *and* ships an implementation has two
  responsibilities — a dependency most consumers never instantiate is the symptom, in the `go.mod`.
- **New capability = new implementation (O).** The second backend or adapter must touch **zero lines**
  of the consumer; if it touches one, fix the contract, never add a branch.
- **Fix at the root, never at the leaf.** A consumer never re-creates a missing symbol, never
  wraps a library to patch its behaviour, never works around a defect one layer down. A defect in
  a base piece **blocks this plan**: declare the dependency on its fix and wait for the published
  tag — never a "known issue", never a local patch with a comment (why: **api-harness** → «Lego pieces»).
- **A missing contract at a boundary is a defect upstream.** If two libraries meet and no type names
  what crosses between them, the type is missing there — never a local intersection.
- **No `internal/` folders** — the signature of a duplicated dependency instead of a contribution
  upstream.
- **The glue is written once, in the library that owns it.** Wiring every application would repeat belongs
  to a piece, not to the applications.
- **Breaking import cycles between layers:** When library A needs capability from library B, but B already depends on A (e.g. `externalcalls` imports `orm`, which imports `crud`), A MUST NOT import B. Instead, A declares a narrow consumer interface (e.g. `crud.CallQueue`), and the composition root (e.g. `appkit`) adapts B to A's contract.

### 5. What does this change delete?

Name it. A change that deletes nothing is either genuinely new capability — say so — or a parallel path
being accumulated.

**Rename before you add.** To satisfy a contract (an interface another module declares), first look for an existing
function that already does the job and **rename or reshape it** to the contract; never write a second function
beside it. The framework only ever gets smaller: breaking its consumers, which then update, is preferred over
keeping two names for one job.

**A contract change is the owner's call.** Adding, renaming or reshaping a method of an interface — the consumer's
or the provider's — is asked to the owner first, with the options and the code at the call sites
(**master-plan** «A design question always carries code»). Never decide it inside a plan.
