# y2cl-cs Desktop

Local Mac desktop platform for y2cl-cs. This is a **skeleton only** right now — no implementation is approved yet.

The goal is a Tauri desktop app that bundles the existing y2cl-cs React UI and adds native capabilities the browser cannot provide: scoped file/folder access, Finder and app launching, menu-bar capture, notifications, Keychain-backed credentials, and a Bridge-like asset manager.

## Links

- Umbrella todo: **#1049** in y2cl-cs Todos
- Child todos: **#1050–#1056**
- Related research: #883, #1023, #1024, #1043
- Capability map: `DOCS/PLANS/CAPABILITY-MAP.md`
- Spec (draft): `DOCS/PLANS/SPEC-desktop-platform.md`
- Plan (draft): `DOCS/PLANS/PLAN-desktop-platform.md`

## Current state

- Local git repo initialized on `main`.
- Project rules in `CLAUDE.md` (created by John 2026-11-21).
- Memory/log files and BookStack publish config created.
- Frontend and Tauri shell placeholders created.
- No dependencies installed, no remote repo, no pushes, no credentials read or stored.

## Next gate

John reviews the capability map and spec. After approval, the plan and child todos can be worked one at a time.
