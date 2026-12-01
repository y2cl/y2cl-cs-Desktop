# y2cl-cs Desktop Error Log

Approaches that took more than a couple of tries, and what actually worked. Newest first.

---

## 2026-11-21 — Protected-file approval does not accept chat approval

**What didn't work:** two `write_file` attempts to create `CLAUDE.md`; the tool's approval prompt timed out each time, even after John approved in chat.

**What worked instead:** John created the file manually from the drafted content.

**Note for next time:** treat protected agent-instruction files as needing their own in-tool approval. Do not retry or route around a blocked write; give John the content to paste, or wait for a fresh tool-level approval.
