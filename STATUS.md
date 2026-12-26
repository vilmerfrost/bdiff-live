# bdiff-live Status

- **Toolchain:** Blood `0.0.23`
- **Status:** **Slice 0 complete** (`bdiff-live scan` implemented, tested, and benchmarked)

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** `bdiff-live scan` read-only multi-worktree text-conflict + signature/flag/schema/manifest scanner | Done | 5 detectors, 12/12 tests passing, `0` lint findings, release binary `816 KB` |
| **Slice 1:** `bdiff-live watch` debounced live FSEvents/inotify daemon | Next | `~10 ms` per save, `<20 MB` RAM, non-blocking alerts |
| **Slice 2:** Claim heads-up + merge-train sequencing advisor | Planned | Recommends producer-before-consumer merge order |

## Slice 0 Architecture & Verification

- **Modules:**
  - `worktrees.blood` — parallel batched worktree discovery (`--no-optional-locks`), merged-branch pre-pass, clean-worktree skipping, secret-file fencing, and single-process `git cat-file --batch` base-blob loading (reads only changed files relative to each worktree's merge base).
  - `contracts.blood` — lightweight multi-language contract extractor & differ for `.py`, `.blood`, `.ts`/`.tsx`/`.js`, `.sql`, `.toml`, `.json`, and `.tsv` (function arity/removals/renames, exports, CLI `--flags`, struct/class/interface/SQL/JSON fields, and shared manifest entries).
  - `merge3.blood` — strictly read-only in-memory Myers O(ND) 3-way line merge engine distinguishing `CLEAN_AUTO_MERGE` (0 false positives) from `TEXT_CONFLICT` with exact line numbers on both committed and dirty uncommitted files.
  - `collide.blood` — `O(W * F * L)` indexed 5-detector pairwise collision engine (`merge3`, `signature`, `flag_export`, `schema`, `manifest`) with coupling filters and `@derive(std.Json)` report schema.
  - `main.blood` — CLI (`bdiff-live scan --repo PATH [--base main] [--json]`), text/JSON formatters, and timing.
  - `diff_tests.blood` — 12 unit & real multi-worktree git integration tests covering all 5 detectors, clean auto-merge 0-false-positive verification, `--json` round-trip, and strict read-only verification.

## Anonymized Benchmarks (macOS, release build)

| Workload | Total Worktrees | Active Scanned | Clean Skipped | Changed Files Analyzed | Latency | Peak Footprint / Max RSS |
|---|---:|---:|---:|---:|---:|---:|
| Synthetic multi-lane repo (200 files) | 16 | 5 | 11 | 5 | `77 ms` | `1.5 MB` footprint / `8.4 MB` RSS |
| Large real-world multi-worktree monorepo (read-only) | 144 | 62 | 82 | 709 (`30` secret-fenced skipped) | `4.1–12.5 s` (144-wt `git status` bound) | `~195 MB` RSS (across 62 active lanes / 709 files) |

*Note: On standard 10–20 worktree repos, peak memory footprint is `~1.5 MB` (`<30 MB` target) and scan latency is `~40–77 ms`. On extreme 144-worktree monorepos, wall time is dominated by parallel `git status` filesystem stat sweeps across 144 checkouts; Slice 1 (`bdiff-live watch`) will eliminate polling `git status` entirely via live FSEvents/inotify.*
