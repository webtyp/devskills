---
name: sign-in-and-permissions
description: The sign-in and permissions domain of webtyp — signing in (the modes an app chooses, each an auth.Authenticator), who the caller is (the crud entity me), sessions and sign-out (auth/authority), permissions (rbac), role administration (access) — its packages, who imports whom, each one's single job and the defects still open. Use before touching auth, rbac, access, user, webauthn or jwt, or any sign-in, permission or "who am I" code in appkit or layout.
---

# Sign-in and permissions — signing in, who the caller is, what they may do

Map of the whole framework: [framework-map](../framework-map/SKILL.md). Last link: the code (`go doc webtyp.com/auth/authority`).

```mermaid
flowchart TD
    appkit[appkit: builds each chosen auth.Mode with Ports; names none] --> authority
    appkit --> access
    appkitui[appkit/browser: fills view.Session] --> authority
    appkitui -.Browser.SignIn: the screens the app lists.-> entry[auth/<mode>/entry: Screen, browser only]
    layout[layout: draws view.Session] --> view[view: User, Entries, SignOut]
    access[access: roles and who holds them] --> rbac[rbac: may this user do this]
    access --> authority
    authority[auth/authority: users, identities, sessions, me, sign-out, Ports] --> auth[auth: Mode, Ports, contracts]
    authority --> cookie[auth/session/cookie]
    trusted[auth/trusted_ip: RUT, its screen, first setup on the LAN] --> auth
    passkey[auth/passkey: keys, its screen, first setup by one-time code] --> auth
    passkey --> webauthn[webauthn: passkey ceremonies]
    password[auth/email_password: the password hash] --> auth
    oauth[auth/oauth2 + providers] --> auth
    cf[auth/cfaccess] --> jwt[jwt]
    ca[auth/clientassertion] --> jwt
    local[auth/local: dev scenarios] --> auth
    auth --> securityevent[securityevent]
    auth --> user[user: stable identity value]
    rbac --> user
```

| Package | Its one job |
|---|---|
| `user` | the stable identity value every piece shares |
| `auth` | the contracts: `Mode` (a sign-in mode as the app chooses it), `Ports` (what every mode receives), `ModeWithTables`, `Authenticator`, `SessionStrategy`, the identity and session ports |
| `auth/authority` | what every mode shares: users, identities, sessions, the crud read `me` (and `ReadMe` for the browser), sign-out; knows no mode |
| `auth/session/cookie` | the session cookie strategy |
| `auth/trusted_ip`, `auth/passkey`, `auth/devicepermit/backend`, `auth/email_password`, `auth/oauth2`, `auth/cfaccess`, `auth/clientassertion`, `auth/local` | one sign-in mode each: its routes and its data (`devicepermit` keeps the shared DTO/header contract at the root, `Mode` in `devicepermit/backend`, and Web Crypto signing in `devicepermit/frontend`). Its browser screen lives in `auth/<mode>/entry` (`entry.Screen`, a `view.EntryScreen` func), never in the mode's package, so the server and the edge cannot reach the UI; the app lists the screens in `config/browser.go`: `browser.Browser{…, SignIn: []view.EntryScreen{trustedipentry.Screen}}` (`passkey/entry` imports WebAuthn, which exists only in a browser: only the browser main reaches it, never a tag) |
| `auth/oauth2` (rules) | only people the app already has sign in; `oauth2.WithSignUp()` lets a new provider account create its user (an identity provider such as `iam`). Every flow uses PKCE S256: a provider implements `AuthCodeURL(state, challenge)` and `ExchangeCode(code, verifier)`. A verified e-mail links to the existing user; an unverified one never does |
| `webauthn`, `webauthn/frontend`, `jwt` | passkey types/errors (`webauthn`), browser ceremonies (`webauthn/frontend`), token signing (`jwt`) — used by modes, not by apps |
| `rbac` | whether a user may do an action on a resource; roles, grants, the implicit `RoleAuthenticated` |
| `access` | administration of roles and who holds them, with its screens (`access/ui`) |

## Rules

- **An app chooses its server modes in `config/services/backend.go` (`backend.Backend.SignIn []auth.Mode`)** — never on `appkit.App` — and its browser entry screens in `config/screens/browser.go` (`browser.Browser.SignIn []view.EntryScreen`, plus `SecondFactor: passkeyentry.SecondFactor` when step-up MFA is used); `appkit` never names a mode
  (no enum, no switch). The passkey ceremonies arrive via `Browser.Device` → `view.BrowserDeps.Device`, and the screen asks for them with `d.Device.(webauthn.PasskeyDevice)`; `config` never imports `webauthn/frontend`. The framework keeps the fewest, safest modes: `passkey` is the recommended mode from
  outside, `trusted_ip` for devices inside a closed network such as a clinic. No mode is implied by default.
- **First passkey enrollment requires a one-time invitation** (`passkey.PathInvite`, 10-digit code, 15 min TTL, 5 attempts max, bound to `UserId`, stored as SHA-256 hash) or unified first-admin setup (`trusted_ip` + `passkey`). Removing/revoking a passkey calls `StepUpIssuer.RevokeStepUp(userID)`.
- **Second-factor sessions are short-lived and bound to the main session** (`auth.Config.SecondFactorIdle` defaults to 15 min, `SecondFactorMax` to 2 h; `resolve` accepts step-up only while the main session of the same `UserID` is active). On 401 `router.ChallengeMFARequired`, `rpc.Error.Challenge` triggers `view.SecondFactor` inline in `crudview` and `access/ui`.
- **Main-session inactivity is bounded and presence-aware:** `backend.Server.SessionIdleMinutes` defaults to **30 min** and is clamped to **`[15, 30]` min** (values outside fail to start, never disabled). `platformd` opens an *"Are you still there?"* countdown modal **2 min** before expiry, refreshes the server session (`view.Session.KeepAlive`) while the user is genuinely active, syncs activity across tabs via `dom.OnUserActivity`, and non-DOM peripherals (such as `gamepad` or `photocapture`) report presence with `dom.ReportUserActivity()`.
- **`authority` knows no mode.** A mode's data (the RUT and LAN devices of `trusted_ip`, the password hash of
  `email_password`) and its first-run steps live in the mode's package.
- **A mode ships both halves**: its routes and the browser screen that calls them (**api-harness** rule 11).
- **Who the caller is reaches the layout through `view.Session`** (user and `SignOut`); the layout never names a route,
  an operation or `auth`. Flow: `auth/docs/diagrams/SIGN_IN.md`.
- «Anyone signed in may…» is a grant to `rbac.RoleAuthenticated` declared by the module that owns the resource.
- **A role's grants come from code**: each `model.Role` has a `ModuleUse` per module (`Overrides`), `rbac.GrantsForUse` turns it into grants and `appkit` applies them with `rbac.SetGrants`, which also takes away what the role no longer has. Staff who only consult a module (the organisation's own data for reception) get `model.ReadsOnly`.
- **The client's address is `auth.ClientIP(ctx, proxies)`, never a header read by hand.** Behind a reverse proxy the app lists it in `auth.Config.Proxies` (`auth.TrustedProxies{CIDRs, Header}`); the zero value trusts no header. On Cloudflare Workers nothing is listed: the edge fills `RemoteAddr` from `CF-Connecting-IP`.
- **Only `authority` decides whether a user may get a session**: `CreateSession` refuses a user who is not `auth.StatusActive` (`auth.ErrSuspended`); a mode never checks `Status` itself and answers a failed issue with `auth.WriteIssueError`. Taking someone's access away is `SuspendUser` (it also ends their sessions); a module reaches it through its own port (`staff_manager`: `SignInAccounts.SuspendSignIn`, wired by `appkit`).

- **A person a module adds gets their own sign-in account from the app's mode, never from the creator.** The module declares `SignInAccounts{GiveSignIn(credential, name) (userID, error)}` in its `interfaces.go`; the app passes `backend.Deps.SignInAccounts`, which reaches the first mode whose authenticator implements `auth.GivesSignIn` (`trusted_ip` does, by RUT). Never copy `CurrentUser.UserID` into the new person's `UserId`.
  STATUS (remove this line when TEST_DOMAIN_MASTER_PLAN closes): `GivesSignIn`/`SignInAccounts` are local, unpublished (D13); staff_manager is the first user.

## Open defects (each leaves when fixed)

- One repo holds the contract, `authority` and seven modes (**api-design** gate 4); splitting it is ARCHITECTURE M3.
- Modes no framework consumer uses: `email_password`, `cfaccess` (none); `oauth2`, `local`, `clientassertion` (only an app).
