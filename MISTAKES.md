# y2cl-cs Desktop Mistakes Log

Mistakes made during sessions: what happened, root cause, prevention. Newest first.

---

## 2026-11-21 — Assumed chat approval would cover a protected-file write

**What happened:** the assistant tried to write `CLAUDE.md` after John approved it in chat, but the tool-level protected-file prompt still timed out. A second attempt had the same result.

**Root cause:** protected agent-instruction files use a separate approval gate; chat approval is not that gate.

**Prevention:** for protected files, ask John to create the file or approve the tool prompt itself. Never retry after a timeout and never route around the gate through another tool.
