# Plan: desktop platform (y2cl-cs Desktop)

Spec: `SPEC-desktop-platform.md` (draft). Umbrella todo: **#1049**. Status: **draft; no implementation approved.**

## Order and why

The shell decision comes first because it controls every later module. Then the app must prove it can open the real y2cl-cs UI and call one API. File access and menu capture can then be built in parallel. The asset manager needs file access; the launcher only needs the shell. Packaging comes last.

## Tasks

**T1 (#1050). Choose shell and native boundary**
- Decide Tauri vs Electron with rationale.
- List native capabilities, macOS permissions and the API/auth route.
- Verify: written decision added to MEMORY.md and this plan updated.

**T2 (#1051). Local UI shell**
- Vite/React skeleton with a configurable y2cl-cs API target.
- Tauri window opens the app; one read-only API call proven.
- Verify: `npm run build`, `npm run lint`, `cargo tauri dev` opens the window and reads data.

**T3 (#1052). Scoped native files**
- Approved-root picker, path validation, Finder open, metadata read.
- No full-disk access by default. No silent writes.
- Verify: Rust unit tests for path guards; manual Finder/open check.

**T4 (#1053). Menu capture and notifications**
- Menu bar, global hotkey, selected text/clipboard/URL → todo.
- Read-only today panel; due notifications.
- Verify: created todo appears in y2cl-cs; notification fires in a controlled test.

**T5 (#1054). Asset manager module**
- Browse approved roots, thumbnails, keywords, labels, ratings, virtual collections.
- Link asset to y2cl-cs record; never move the original.
- Verify: links read back from the API; original file hashes unchanged.

**T6 (#1055). App/script launcher**
- Allowlist, per-action confirmation, audit log.
- No arbitrary shell.
- Verify: unlisted action refused; listed action confirmed and logged.

**T7 (#1056). Packaging**
- DMG build, Keychain token storage, updater plan.
- Decide code signing/notarization.
- Verify: clean DMG opens on this Mac and retains settings after restart.

## Checkpoints

- After T2: stop and show John the running shell before adding native power.
- After T3/T4: stop before any file write or real todo creation in broad tests.
- After T5: stop before adding a local index database.
- After T7: stop before any remote publishing.
