# bdiff-live — Master Execution Plan (Slice 0 -> Slice 2)

> **Purpose:** Self-contained, agent-executable build plan for `bdiff-live` so any fresh session can pick up the next slice immediately.
>
> **Companion docs:** [DESIGN.md](DESIGN.md) · [STATUS.md](STATUS.md)

---

## Non-Negotiable Rules (Every Slice)
1. **Strictly read-only on target repos/worktrees:** Never mutate working trees, git indices, branches, or commits.
2. **Ultra-fast & dirt-cheap compute:** Only inspect files changed relative to each worktree's base (`git diff` / dirty files) — NEVER parse unchanged files in a 2,000-file repo! Target `<50 ms` full scan across 10–20 worktrees and `<30 MB` RSS.
3. **High signal, zero spam:** Every collision alert must name exact `(lane_a, file_a:line, change)` and `(lane_b, file_b:line, reference)`. No vague guesswork.
4. **Alert, never deadlock:** Non-blocking diagnostic output (`text` + `--json`) suitable for hooks, coordinators, and merge-train preflight.
5. **Public-repo hygiene:** Zero private client names, hostnames, secrets, or personal absolute paths committed to the repo.

---

## Slice 0 — Multi-Worktree Snapshot Scanner & Semantic Collision Engine (`bdiff-live scan` — NEXT)
**Goal:** Build `bdiff-live scan --repo PATH [--base main] [--json]` in Blood `0.0.23` that discovers all active git worktrees of a repo, computes each worktree's exact changed symbols/signatures/fields + dirty files in milliseconds, detects **all 5 collision classes** pairwise across active worktrees, and proves extreme speed + accuracy on synthetic multi-worktree collision fixtures AND real local worktrees (read-only).

### 0.1 Worktree Discovery & Delta Extraction (`worktrees.blood`)
- Discover active git worktrees (`git worktree list --porcelain` or reading `.git/worktrees/*`) cleanly, capturing `(path, branch, head_sha, merge_base)`.
- For each active worktree (skipping clean worktrees with 0 ahead commits and 0 dirty files in `<1 ms`!):
  - Collect exact modified/added/deleted files relative to base (committed + uncommitted dirty files).
  - Read ONLY those changed files (base version vs current worktree version) — keeping CPU & RAM tiny even on massive repos.

### 0.2 Fast Multi-Language Contract Diff & Reference Matcher (`contracts.blood`)
- Lightweight, zero-bloat Blood parser extracting contract items for `.py`, `.blood`, `.ts`/`.tsx`/`.js`, `.sql`, and `.toml`:
  - **Functions / methods:** `(name, min_args, max_args, file, line)` -> detect `REMOVED`, `RENAMED`, `ARITY_CHANGED` between base and worktree.
  - **Structs / classes / interfaces / SQL columns / CLI `--flags`:** detect removed/renamed exported fields, columns, and flags.
- **Cross-worktree matcher (`collide.blood`):**
  - **1. File overlap & real 3-way conflict check:** when Worktree A and Worktree B both modify the same file, run read-only `git merge-tree --write-tree` (or 3-way hunk overlap check for dirty files) to classify `CLEAN_AUTO_MERGE` vs `TEXT_CONFLICT` with exact conflicting file paths!
  - **2. Semantic contract break check:** for every `REMOVED` or `ARITY_CHANGED` contract in Worktree A, scan Worktree B's modified files (and reverse-imported callers) for live calls/references -> emit exact `SEMANTIC_BREAK` alert with `(lane_a, file_a:line, before -> after)` vs `(lane_b, file_b:line, call_site)`.
  - **3. Shared manifest contention check:** flag two lanes modifying overlapping keys/rows in shared config files (`gate.toml`, `package.json`, `links.tsv`, etc.).

### 0.3 Verification & Live Benchmark
- Thorough unit/integration tests (`diff_tests.blood`) creating real temporary multi-worktree git repos proving detection of:
  1. Direct text merge conflict between 2 worktrees,
  2. Clean non-overlapping edits to the same file (`0` false positives!),
  3. Python function arity change in Lane A breaking a call in Lane B (different files!),
  4. Blood/TS symbol or CLI `--flag` removal in Lane A breaking Lane B,
  5. SQL/JSON field removal breaking sibling lane,
  6. `--json` schema round-trip & read-only invariant (zero repo mutations).
- `blood check`, `blood lint`, `blood test`, `blood build --release -o ./bdiff-live`.
- Run `./bdiff-live scan --repo <real-local-repo>` read-only to measure real latency (`ms`), active worktrees scanned, and peak RSS; record anonymized benchmarks in `STATUS.md`.

---

## Slice 1 — Live FSEvents/inotify Watcher Daemon (`bdiff-live watch`)
- Persistent `<20 MB` RAM Blood daemon (`pkg/watch`) watching active worktrees with debounced syntax-clean checks (`~10 ms` per save).
- Writes compact per-worktree alert files / JSONL event stream so hooks and coordinators see breaks within seconds without polling.

---

## Slice 2 — `parent-lock claim` & Merge-Train Preflight Integration
- 1-line heads-up on `parent-lock claim` when another active lane has mutated an imported contract.
- Merge-train ordering advisor (recommends merging Producer Lane A before Consumer Lane B automatically).
