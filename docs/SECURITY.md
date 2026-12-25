# Threat model: Codex Usage Menubar

## What we protect

1. **The user's Codex login.** The app uses it indirectly and must never touch it.
2. **The user's trust in a menu bar app** that starts a program in the background.
3. **The release identity:** Developer ID certificate and notary credentials.

## How it works

The app starts the user's own `codex app-server --stdio`, asks for rate limits, and shows the answer. Codex handles login and networking.

## Trust boundaries and rules

| Boundary | Rule |
|---|---|
| App → Codex credentials | Never read, copy, store or log tokens or Codex config files |
| App → `codex` program | Launch it directly with fixed arguments, never through a shell. Search only the documented locations |
| Codex → app | Treat replies as unreliable: decode into fixed types, time out after 10 seconds per request, show errors as plain text |
| App → internet | No requests of its own. It only opens the usage page in the browser on click |
| App → disk | No database, cache or usage log |
| Logs | Mark error details private; they can contain local paths |

## Must hold

1. Call read-only methods only. Nothing that starts a Codex session, spends credits or changes the account.
2. Stop the subprocess on failure and during sleep. Leave no orphan or zombie processes. On quit we rely on Codex exiting when its input closes; that is not verified.
3. Launch at Login is off until the user turns it on.
4. Public builds are signed, hardened, notarized and checked by `script/package_release.sh`. Credentials stay in the keychain, not the repo.
5. No third-party packages without a strong reason.

## Accepted risks

- **We trust the user's `PATH` and `CODEX_CLI_PATH`.** Someone who can change them or replace the `codex` file already controls the account.
- The app is not sandboxed, because it must start the user's CLI. Do not add sandbox entitlements without testing that.
- The protocol is undocumented and may break. That is a reliability risk, not a security one.
- Usage numbers are visible to anyone who can see the screen.

## Do not over-engineer

No need to encrypt usage numbers, verify the `codex` signature, or add a password.

## Ask Kelvin first

Any network request, telemetry, auto-updater, new Codex method, or stored data. Each one also needs a change to [PRIVACY.md](../PRIVACY.md).

## Reporting a problem

Open a GitHub issue asking for a private contact. Do not include tokens, account details or exploit steps.
