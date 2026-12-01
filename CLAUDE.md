# CLAUDE.md

## Project

y2cl-cs Desktop is a local Mac desktop app platform for y2cl-cs. It bundles the existing y2cl-cs React UI into a Tauri shell and adds native capabilities the browser cannot provide: scoped file/folder access, Finder/app launching, menu-bar capture, notifications, Keychain-backed credentials, and a Bridge-like asset manager.

The web app and its database remain the source of truth. This app is a native client and capability layer, not a second y2cl-cs and not a separate data store for y2cl-cs records.

Started from y2cl-cs todo **#1049**. Child todos: **#1050–#1056**.

## Trigger phrases

Say these in chat and I'll run the matching steps:

- "Create PR" / "create pr": version bump, changelog, MEMORY summary, commit and push, docs publish, then the Forgejo link. **Not enabled until John creates the remote repo and explicitly approves publishing.**
- "session end", "wrapping up", "let's stop here": session summary to MEMORY.md, then stop any dev servers started this session.
- "tidy memory": consolidate MEMORY.md on a copy. Nothing is replaced until John says yes.
- "tidy logs": read ERRORS.md and MISTAKES.md and list duplicated, superseded or resolved entries with reasons. Nothing changes until John says yes to each item.

## Rules

Always read `CLAUDE.md`, `README.md` and `MEMORY.md` at the start of a project session. Read `ERRORS.md` and `MISTAKES.md` before suggesting an approach to a similar problem.

Never open responses with filler phrases. Start with the answer.

Match response length to task complexity. Simple questions get direct, short answers. Complex tasks get full, detailed responses. Never pad with restatements.

Before any significant task, show 2–3 ways to approach it and wait for John to choose.

If uncertain about a fact, date, statistic or technical detail, say so explicitly before including it. Never fill gaps with plausible-sounding information.

Ask, don't assume. If intent, architecture or requirements are unclear, ask before writing code.

Simplest solution first. Do not add abstractions or flexibility that were not requested.

Only modify files, functions and lines directly related to the current task. Do not refactor, rename, reorganize, reformat or "improve" unrelated code. Mention worthwhile fixes in a note at the end; do not touch them.

Before deleting files, overwriting existing code, dropping records or removing dependencies: stop, list exactly what is affected, and ask for confirmation in the current message.

Before reverting with `git checkout`, `git restore` or `git reset`, run `git status` on that file. Undo only the intended edit if there are other uncommitted changes.

For any UI change, verify two ways: read saved data back from the API or local state, and look at the rendered screen. A screenshot or a 200 response alone does not count.

Before calling a metered or rate-limited external API, check what is stored locally first. For undocumented endpoints, probe with a HEAD request or small ranged GET and save the raw response before parsing. Tell John the expected cost before any call that spends quota.

When adding or changing configuration or secrets, use the python-configuration skill where applicable. Settings are typed and loaded from environment variables. Moving a value out of a config file is a change: show the plan and wait.

When code opens a file, database connection or other resource, use the python-resource-management skill. Release resources on success and error.

When writing batch or sync logic, use the python-error-handling skill: one failed item is recorded and reported, and the rest of the batch still runs.

Before finishing Python changes, run the python-anti-patterns checklist on the diff and list any flags. Fix only flags part of the current task.

The following require explicit in-session confirmation: deploying, pushing, running migrations/schema changes, external API calls, changing CI config, and commands with irreversible side effects.

