# bdiff-live Architecture & Design

## Core Thesis

Catch **cross-lane semantic collisions and hidden merge conflicts in ~10 ms at `<30 MB` RAM** across 2–20+ parallel git worktrees — using **one ultra-lightweight native Blood `0.0.23+` binary** that alerts affected lanes *while they are still coding*, never blocking on save.

---

## The Ceiling It Solves

File locks stop two agents from editing the **same file**, but they are completely blind when:
- **Lane A** renames a function or changes its parameter count in `file_a.py` while **Lane B** calls the old signature in `file_b.py`.
- **Lane A** removes or renames a CLI flag, exported symbol, JSON field, or SQL column that **Lane B** depends on.
- **Lane A** and **Lane B** already have a real 3-way text merge conflict on a shared file (e.g. `gate.toml`, `package.json`, `links.tsv`) that won't surface until 30 minutes later at the merge train.

---

## Design Principles (Extreme Speed & Tiny Compute)

1. **Alert, never block on save:** Zero lockouts while an agent is mid-edit. Debounce saves until files parse cleanly; surface crisp 1-line alerts to the affected lane / coordinator and warn before boarding the merge train.
2. **Incremental, event-driven, `<30 MB` RAM:** Never re-scan whole repos. Only re-parse the 1–5 changed files per worktree (diffing each worktree strictly against its merge base!).
3. **5 High-Signal Collision Detectors:**
   1. **Live 3-way text conflict radar** (`git merge-tree --write-tree` pairwise across dirty/ahead worktrees sharing modified files — skips non-overlapping worktree pairs in `0 µs`!).
   2. **Function / method signature break detector** (Python `.py`, Blood `.blood`, TypeScript/JS `.ts`/`.tsx`/`.js`: exported/top-level function removed, renamed, or required-arity changed in Lane A while referenced/called in Lane B's diff or touched files).
   3. **CLI flag / route / export removal detector** (`--flag`, exported const/type/class removed in Lane A while referenced in Lane B).
   4. **Schema / JSON / SQL key break detector** (SQL column, struct/interface field, or dict key removed/renamed in Lane A while referenced in Lane B).
   5. **Shared manifest / config contention detector** (two lanes editing overlapping entries in `gate.toml`, `package.json`, `links.tsv`, etc.).
4. **Read-only on target worktrees:** Never modifies any worktree, index, or branch.
