---
name: secrets
description: Where secrets live in the webtyp ecosystem — production secrets only in the destination's store (GitHub Actions, Worker), personal and development secrets in each person's webtyp/keyring, entered through the webtyp/app wizard; never in .env, the repo, a plan, a shell command or the chat. Built for teams. Use when a project needs a token, key, password or client credential, when writing deploy docs or a plan that mentions one, or when tempted to tell the user to paste or `export` a value.
---

# Secrets

A secret is any value that grants access: API tokens, private keys, client secrets, passwords, webhook/HMAC keys, `DEV_AUTOLOGIN` credentials.

## Where it lives — built for a team

- **Production secret → only the destination's store** (GitHub Actions secrets, Worker secrets; self-hosted server: `/opt/<app>/secrets/*`). **Nobody keeps a copy**, so two people never overwrite each other with a stale value.
- **Personal or development secret → that person's `webtyp/keyring`** (OS credential store; browser: WebCrypto): their Cloudflare bootstrap token, their own dev credentials. Never shared between people.
- **Not a secret: the local development database.** Postgres on `localhost` with its default user and password grants nothing anyone outside the machine can use; it is written as-is in the app's local-development doc so a new machine can rebuild `.env`. **Production database credentials are never chosen nor seen by a person**: `selfupdate install` generates them on the server.
- **Never** in `.env`, a committed file, a `docs/PLAN.md`, a log line, a test fixture or a chat message.
- **`.env` is for configuration, never for secrets** (owner, 2026-12-24): a value that is not a secret and must change without recompiling (the server's SSH address, a port, a feature switch) lives in the project's `.env` (gitignored), read with `webtyp.com/env` (`env.LookupAt(key, root/.env)` from a tool). It is plain configuration: a wizard may write it, a doc may show it.

## Rules

- **Destinations are write-only**: a production secret is never recovered, it is **rotated** (create a new one, replace). Whether it exists is read from destination metadata (names, `updated_at`), never from the value.
- **A person types a value once, into the `webtyp/app` wizard** (a `Sensitive` step). Docs and agents never say "add `X=...` to `.env`", "`export X=...`" or "`gh secret set X`" with a value.
- **Tooling delivers it**, from the wizard straight to the destination's API. A hand copy into a dashboard is acceptable only when the provider has no API (say so, with the screen and field).
- **The project declares which secrets it needs** (`config/deploy.go`); the framework creates, asks for and delivers them. A library never hardcodes a list of secret names.
- **An agent never asks for, reads back or prints a secret value.** It names the key, says what it is, where it comes from and what breaks without it (skill **documentation**), guides the person step by step through any manual provider screen, and points them to the wizard to type the value.
- **Offboarding rotates nothing**: remove the person from the Cloudflare account and the GitHub organization; per-project tokens belong to the account.
- **Private client data (phones, addresses, real domains, clinical/business details) never enters public repos (`webtyp/*`)**: master plans, docs, screenshots or fixtures containing client data live exclusively in that client's private repo; in `webtyp/*` use RFC 2606 (`example.com`, `acme`) and synthetic fixtures (**documentation**).
- A secret found in `.env`, git history or a doc is a finding: report it, rotate it.
- **A secret never reaches the browser.** The release build (`sitec`) searches every `.js` it emits for the value of each secret `config/deploy.go` declares (the environment variable named as the `Key`, else the project keyring) and fails naming the `Key`. It cannot see production values (the destination is write-only), so code still never holds one: the server reads it at run time.
- Tests generate their own throwaway keys (`asym.GenerateKeyPair()`, random bytes); never a real secret.

Flow: `webtyp/docs/diagrams/DEPLOY_SECRETS_FLOW.md`. Tooling: the deploy wizard (`webtyp/deploy`, design in `deploy/docs/DEPLOY_WIZARD_DESIGN.md`); `.env` may hold the `KEY=keyring://` marker read by the app's SECRETS tab.
