---
name: security-audit-flow
description: Security audit and pentesting workflow across webtyp — deterministic S-* pentest gate (gotest -pentest), structured code audits (diff review, unit review via webtyp/security-audit-skill), and isolated google/mantis PoC validation. Use when running security audits, diff reviews, unit reviews, S-* pentesting, or mantis validation.
---

# Security Audit Flow

1. **Deterministic gate (`gotest -pentest`):** run `webtyp/apptest` (`RunPentest`, `S-*`) + `govulncheck ./...`, tracked in `## Pentesting (S-*)` of `docs/TESTS.md` (**testing**). Mandatory before production.
2. **Structured code audit (`webtyp/security-audit-skill`):** run **Diff review** on sensitive changes and **Unit review** (`--baseline --stale-only`) before major releases inside `webtyp/security-audit-skill/containers/run.sh`, passing `--org-context <path>/webtyp-org-context.md`. Never copy the fork into `devskills`; link `skills/security-audit` as a vendor skill.
3. **Autonomous PoC sandbox (`webtyp/devflow/mantis/`):** run `google/mantis` in isolated Docker (`read_only`, no external network or host credentials) on demand for `needs_validation` findings or critical modules.
4. **Closing rule (**bug-fix-flow**):** turn every confirmed finding into a red `S-<AREA>-<NN>` story in `apptest` (or the owning module) first, then fix it so `docs/TESTS.md` turns green.

See [framework-map](../framework-map/SKILL.md), **testing**, **bug-fix-flow**, **sign-in-and-permissions**, and **secrets**.
