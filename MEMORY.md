# y2cl-cs Desktop Memory Log

**Where to look:** current work is in the 2026-11 section below. Older months are in `memory/<month>.md`. New session summaries go at the top of the current-month section.

## Index

Current month (2026-11): 3 entries below.

---

## Session summary — 2026-11-21 (skeleton created; nothing pushed)

### Worked on
Y2cl-cs todo #1049. John approved a local skeleton only, using y2cl-mail's project setup as the model.

### Completed
- Local git repo created at `/Users/jhorsley3/Code/y2cl-Scripts/y2cl-cs-Desktop`.
- Logs and `bookstack-publish.json` created.
- Capability map, draft spec and draft plan created in `DOCS/PLANS/`.
- Frontend and Tauri shell placeholders created.
- `CLAUDE.md` created by John after the protected-file gate blocked the assistant write.

### In progress
- Nothing implemented. The capability map and spec are drafts for John's review.
- No remote repo, no push, no dependencies installed.

### Decisions made
- Tauri is preferred over Electron for the desktop shell.
- y2cl-cs remains the source of truth; this app is a native client/capability layer.
- File access is scoped, file changes are review-first, launching is allowlisted.

### Next session priorities
1. John reviews the capability map and spec.
2. John answers the open auth/frontend-reuse questions.
3. T1 (#1050) writes the shell decision.

---

## Decision — 2026-11-21: local skeleton, no implementation yet

**What was decided:**
- New standalone local repo, not inside y2cl-cs.
- Tauri shell with React frontend, no separate backend initially.
- No remote repo or BookStack publishing without explicit approval.

**Why:** John wants the y2cl-mail-style project rules from day one, but the feature set is large enough to need a reviewed spec first.

**What was rejected and why:**
- Building inside y2cl-cs: this is a separate desktop platform with native capabilities.
- Electron-first: Tauri is smaller and fits the native file/Keychain/tray goals.
- Starting implementation before spec approval: too many independent capabilities and unresolved auth questions.

---

## Decision — 2026-11-21: protected CLAUDE.md file is created by John

**What was decided:**
- `CLAUDE.md` is a protected project-instruction file. The assistant tried to write it twice and was blocked by the tool approval gate both times.
- John created the file himself from the assistant's draft. The assistant did not route around the gate with terminal or script writes.

**Why:** chat approval does not satisfy the tool-level protected-file prompt, and silence is not consent.

**What was rejected and why:**
- Retrying the same `write_file` call: the gate timed out twice.
- Writing the same content through terminal/execute_code: that would bypass an explicit safety control.
