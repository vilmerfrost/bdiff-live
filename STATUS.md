# bdiff-live Status

- **Toolchain:** Blood `0.0.23`
- **Status:** Bootstrapped — ready for **Slice 0 (Multi-Worktree Collision & Semantic Contract Scanner)**

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** `bdiff-live scan` read-only multi-worktree text-conflict + signature/flag/schema break scanner | Next | Target: `<50 ms` across 10–20 worktrees, `<30 MB` RSS, zero false positives |
| **Slice 1:** `bdiff-live watch` debounced live FSEvents/inotify daemon | Planned | `~10 ms` per save, `<20 MB` RAM, non-blocking alerts |
| **Slice 2:** Claim heads-up + merge-train sequencing advisor | Planned | Recommends producer-before-consumer merge order |
