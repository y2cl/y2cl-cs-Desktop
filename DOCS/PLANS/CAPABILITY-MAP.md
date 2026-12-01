# Capability Map: y2cl-cs Desktop (from y2cl-cs todo #1049)

Status: **draft for John's review 2026-11-21.** No code or migration until the map and module specs are approved.

## Intent

- **Outcome:** a local Mac desktop app that bundles y2cl-cs screens and adds native capabilities: file management outside the browser, launching other apps, scoped access to local/NAS folders, menu-bar capture, notifications, and a Bridge-like asset manager.
- **Ownership:** y2cl-cs remains the source of truth for todos, products, expenses, people, posts and comments. This app holds only native configuration, local caches/thumbnails if approved, and references to y2cl-cs records.
- **Where it runs:** local Mac app (DMG), Tauri shell, React frontend. API calls go to the configured y2cl-cs backend on the LAN.
- **User:** John, local/internal use.
- **Out of scope for now:** App Store distribution, multi-user, sending email, rewriting the y2cl-cs UI from scratch, syncing y2cl-cs data into a second database.

## Modules

| Module id | Responsibility | Depends on | Child todo |
|---|---|---|---|
| `shell-choice` | Decide Tauri vs Electron, define the native capability boundary and the API/auth route. | — | #1050 |
| `ui-shell` | Bundle the existing React web UI in the desktop shell; local startup, window state, API target config. | `shell-choice` | #1051 |
| `native-files` | Scoped roots, Finder open, file/folder metadata, thumbnails/previews, review-first file actions. | `ui-shell` | #1052 |
| `menu-capture` | Menu bar, global hotkey, selected text/clipboard/URL → todo, due notifications. | `ui-shell` | #1053 |
| `asset-manager` | Bridge-like asset browser with keywords, labels, ratings, collections and links to y2cl-cs records. | `native-files` | #1054 |
| `app-launcher` | Allowlisted app/script launching with confirmations and audit log. | `ui-shell` | #1055 |
| `packaging` | DMG build, Keychain storage, updater, code-signing/notarization plan. | `ui-shell`, `native-files`, `menu-capture` | #1056 |

**Build order:** `shell-choice` → `ui-shell` → `native-files` + `menu-capture` → `asset-manager` + `app-launcher` → `packaging`.

Why: the shell decision controls every later module. Then the app must prove it can open the real y2cl-cs UI and call one API. File access and menu capture can be built in parallel. The asset manager needs file access; the launcher only needs the shell. Packaging comes last.

## Cross-module decisions

1. y2cl-cs data is never copied into this app without a separate approved cache design.
2. The app talks to y2cl-cs through its API. No direct DB writes.
3. Tauri is preferred; Electron is the fallback if speed of reuse wins.
4. Secrets stay in macOS Keychain. Never in bundled JS/config.
5. File access is opt-in per root, not full disk by default.
6. Batch file changes are dry-run/review-first.
7. App/script launching is allowlisted, never arbitrary shell.

## Open questions for module specs

- Auth route for the desktop client: dedicated app password, OIDC/PKCE, or local token exchange.
- Whether the frontend is copied/synced from y2cl-cs or consumed as a built artifact.
- Single-parent vs many-to-many project/umbrella links for #1073.
- Whether nested project umbrellas are allowed.
- Whether assets need a local index database or only sidecar metadata on disk.
- Code signing / notarization timing.

## Unknowns to measure, not guess

- Actual build size and cold start time for the bundled UI.
- Which y2cl-cs API calls need a stable desktop-client token.
- How much of the existing React UI can be reused without change.
