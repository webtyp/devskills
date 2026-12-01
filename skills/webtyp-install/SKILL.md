---
name: webtyp-install
description: Installing the webtyp binary from GitHub Releases for Linux, macOS, or Windows, checking prerequisites (Go, Git, optional TinyGo), and verifying PATH. Use when installing or setting up webtyp on a machine.
---

# webtyp-install — install the webtyp binary

## Prerequisites
- **Required:** `go` (1.27.4 or later; install with [`webtyp/goinstall`](https://github.com/webtyp/goinstall): `sudo bash scripts/install.sh 1.27.4`) and `git` on `PATH` (no Node, no npm, no `goesm` binary: it is linked into `webtyp`).
- **Optional:** `tinygo` — only required by modules that compile lazy WebAssembly Web Workers (e.g. `webtyp/pdf`); installed automatically into `~/.webtyp/tinygo/` via [`webtyp/tinygo`](https://github.com/webtyp/tinygo) (no manual setup needed).

## Download for the current OS / arch
Base URL: `https://github.com/webtyp/app/releases/latest/download`

| OS / Arch | Asset |
|---|---|
| Linux amd64 / arm64 | `webtyp-linux-amd64` · `webtyp-linux-arm64` |
| macOS amd64 / arm64 | `webtyp-darwin-amd64` · `webtyp-darwin-arm64` |
| Windows amd64 | `webtyp-windows-amd64.exe` |
| Checksums | `checksums.txt` |
| Signature of the checksums | `checksums.txt.sigstore.json` |

**Trust:** the release workflow of `webtyp/core` (`release.yml`) signs `checksums.txt` keyless with Sigstore for its tag; `webtyp update` and `webtyp-installer` refuse a release without that signature (`webtyp.com/update/keyless`). Releases of `webtyp/app` are immutable: nothing changes after publication. A manual download checks the signature with `cosign verify-blob --bundle checksums.txt.sigstore.json --certificate-identity https://github.com/webtyp/core/.github/workflows/release.yml@refs/tags/<tag> --certificate-oidc-issuer https://token.actions.githubusercontent.com checksums.txt`, then the hash against `checksums.txt`.

### Linux / macOS
```bash
OS=$(uname -s | tr '[:upper:]' '[:lower:]')
ARCH=$(uname -m | sed 's/x86_64/amd64/;s/aarch64/arm64/')
ASSET="webtyp-${OS}-${ARCH}"
BASE="https://github.com/webtyp/app/releases/latest/download"
BIN_DIR="$(go env GOPATH)/bin"; mkdir -p "$BIN_DIR"
curl -fsSL "$BASE/$ASSET" -o "$BIN_DIR/webtyp"
curl -fsSL "$BASE/checksums.txt" | grep "$ASSET"
chmod +x "$BIN_DIR/webtyp"
```
Verify SHA-256 of `$BIN_DIR/webtyp` (`sha256sum` / `shasum -a 256`) against `checksums.txt`.

### Windows (PowerShell)
```powershell
$binDir = Join-Path (go env GOPATH) "bin"; New-Item -ItemType Directory -Force $binDir | Out-Null
$dest = Join-Path $binDir "webtyp.exe"
Invoke-WebRequest "https://github.com/webtyp/app/releases/latest/download/webtyp-windows-amd64.exe" -OutFile $dest
(Get-FileHash $dest -Algorithm SHA256).Hash
```
Compare with `checksums.txt` and ensure `$binDir` is on `PATH`.

## Verify & update
- Run `webtyp` (prints help). Updates: `webtyp update` or **UPDATE** tab in `webtyp dev`. Running projects & MCP: **webtyp-app**.
