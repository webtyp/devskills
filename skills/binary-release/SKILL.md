---
name: binary-release
description: The one way every webtyp binary is released and trusted — gorelease.BinaryRelease generates each repository's .github/workflows/release.yml (build every cmd/ for update.ReleaseTargets, checksums.txt, keyless Sigstore signature, one immutable release), nothing is released from a developer machine, and every consumer (self-update, installer, install.sh/ps1, actions that download a binary) verifies with update.ReleaseOf before running it. Use when a repository publishes or downloads a webtyp binary, adds a cmd/, writes an install script or an action, or touches gorelease, update or update/keyless.
---

# Binary release — one scheme for all of webtyp

Declared once; every piece reads it, none repeats it.

| What | Single source |
|---|---|
| Workflow file, platforms, asset names, checksums and bundle names | `update`: `ReleaseWorkflowFile`, `ReleaseTargets`, `AssetName(cmd, t)`, `ChecksumsAsset`, `ChecksumsBundleAsset` |
| Who may sign, as data and as a shell command | `update.ReleaseOf("<owner/repo>")`, `.Identity(tag)`, `.CosignVerify(cosign, bundle, data, tag)`; `update.CosignInstallerAction` |
| The release workflow | `gorelease.BinaryRelease{Commands, PublishTo, PrivateModules, MovesActionTag, Image}.Workflow()` |
| A container image in the release | `Image`: the Dockerfile copies `dist/<cmd>-linux-amd64`; `image.txt` (`update.ImageAsset`) names it pinned by digest inside the signed checksums; consumers read it with `update.PinnedImage` and never pull a moving tag (`selfupdate.ResolveSupervisorImage`) |
| Verifying in Go | `keyless.Verify(sums, bundle, update.ReleaseOf(repo), tag)` (`webtyp.com/update/keyless`) |
| Where webtyp itself is published and who signs it | `installer.WebtypTool` (the self-update reads it too) |

## Rules

- **Publishing:** a repository with binaries writes `.github/workflows/release.yml` only from `gorelease.BinaryRelease`, kept in sync by a test (`ghaction.SyncWorkflow`) — the definition lives in that test, not in the library, so the library binary does not import `gorelease`. Each pushed `v*` tag (gopush) releases. **Never from a machine:** `gorelease [tag]` publishes only app images; there is no local binary release.
- **The release is created once, whole** (`gh release create`, never `upload --clobber`); public repositories have **immutable releases** on.
- **Consuming:** anything that downloads a webtyp binary checks the bundle for **that repository's release workflow and that tag** before running it, then the sha256 against `checksums.txt`. Missing signature = refuse (closed by default). Go code: `keyless.Verify`; scripts and actions: `update.ReleaseOf(repo).CosignVerify(...)` (actions install cosign with `update.CosignInstallerAction`; `install.sh`/`install.ps1` download a cosign version pinned by sha256 in `installer/bootstrap.go`).
- **Generated, never hand-edited:** `release.yml`, `action.yml`, `install.sh`, `install.ps1` come from Go and a test regenerates them.
- **Every installed binary updates itself** (owner, D40 2026-12-24): before doing its work it resolves its own latest release, verifies it (`keyless.Verify` + checksum) and replaces itself with `update.Swap` (rollback on failure), then re-runs with the same arguments — the way `webtyp` does. A binary that needs a person to reinstall it is a defect.
- **Root on a server = named, typed operations, never a generic `sudo`** (owner, D39/D40): the binary declares in code the exact command lines that need root (absolute path + exact arguments) and writes them as one sudoers drop-in (0440, checked with `visudo -cf` before it is put in place); the first install is the only time a person types the password. A new operation arrives with the next self-update, never as a hand edit on the server. Tools run them over SSH with `sudo -n` and show every line (`selfupdate` is the reference).
- No release-signing key exists: nothing to store in **secrets**. Residual risk: whoever can edit a repository's workflows signs as it — protect tags and review `.github/workflows`.
