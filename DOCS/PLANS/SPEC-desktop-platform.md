# Spec: desktop platform (y2cl-cs Desktop)

Status: **draft for John's review 2026-11-21.** No implementation until approved.
Map: `CAPABILITY-MAP.md`. Umbrella: y2cl-cs todo **#1049**.

## Objective

Build a local Mac desktop app that opens the real y2cl-cs UI outside the browser and adds native capabilities: scoped file/folder access, launching other apps, menu-bar capture, notifications, Keychain-backed credentials and a Bridge-like asset manager.

**Done looks like:**
- A local DMG app opens the y2cl-cs UI against a configured backend.
- A user-approved folder root can be browsed without granting full-disk access.
- A global hotkey can create a todo from selected text, clipboard or browser URL.
- An asset can be previewed, labelled, collected and linked to a y2cl-cs record without moving the original.
- Allowlisted apps/scripts can be launched with confirmation and an audit log.
- Tokens are stored in macOS Keychain and never appear in source, config or logs.

## Tech Stack

- Frontend: React + Vite + TypeScript, reusing y2cl-cs screens where possible.
- Shell: Tauri 2 (Rust), Mac first.
- Backend: none initially. Use the y2cl-cs API. No second database unless later approved.
- Package managers: npm for frontend, cargo for Rust.
- Local config: app-managed settings file; secrets in Keychain.

## Commands

```bash
cd frontend && npm ci && npm run dev -- --port 5401
cd frontend && npm run build && npm run lint
cd src-tauri && cargo tauri dev
cd src-tauri && cargo tauri build
```

## Project Structure

```
frontend/          React/Vite screens and API client
src-tauri/         Rust shell, native commands, app config
DOCS/PLANS/        Capability map, specs and plans
DOCS/GUIDES/       How-to-use guides
DOCS/CHANGELOG/    Session changelogs
memory/            Archived monthly memory entries
MEMORY.md          Decision/session log
ERRORS.md          Error log
MISTAKES.md        Mistake log
```

## Code Style

Keep the native layer thin. Example boundary:

```rust
#[tauri::command]
fn open_in_finder(path: String) -> Result<(), String> {
    // validate against approved roots, then call the OS
    Ok(())
}
```

Rules:
- Validate every native command input.
- No business logic in Tauri commands; put logic in small Rust modules that can be tested.
- Frontend calls native commands through a narrow typed wrapper.
- Names: kebab-case files, clear command names, no clever abbreviations.

## Testing Strategy

- Rust: unit tests for path validation, allowlist checks and command argument parsing.
- Frontend: component tests for the shell, quick-capture form and asset list where practical.
- Manual verification is required for macOS permissions, Finder opening and notifications.
- Every guard that blocks an action must have a test proving two consecutive runs behave correctly and a documented exit path.

## Boundaries

Always:
- Run tests/build before a PR.
- Use scoped roots and confirmations for file actions.
- Keep y2cl-cs as the source of truth.

Ask first:
- Adding dependencies.
- Adding a local index database.
- Changing y2cl-cs API/auth.
- Any file move/copy/delete batch.
- Code signing/notarization or publishing.

Never:
- Commit secrets.
- Read Keychain values into chat.
- Write directly to the y2cl-cs database.
- Add arbitrary shell execution.
- Delete or overwrite original files without explicit approval.

## Success Criteria

- The app builds locally in DMG form.
- It signs into/talks to y2cl-cs through an approved auth route.
- Quick-capture creates a real todo visible in y2cl-cs.
- Scoped file browsing works without full-disk access.
- Asset records can link to y2cl-cs records by domain + entity id or approved equivalent.
- Allowlisted launching is confirmed and logged.

## Open Questions

1. Auth route: app password in Keychain, OIDC/PKCE browser flow, or local token exchange.
2. Frontend reuse: copy source from y2cl-cs, consume built artifact, or maintain a shared package.
3. Asset index: local SQLite, sidecar JSON, or metadata in y2cl-cs.
4. How many native capabilities need macOS entitlements.
5. Whether code signing/notarization is required for local use.
