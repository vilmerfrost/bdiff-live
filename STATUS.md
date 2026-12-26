# bdiff-live Status

- **Toolchain:** Blood `0.0.23`
- **Status:** **Slice 0 complete & torture-verified** (`bdiff-live scan` + `bdiff-live torture-check`)

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** `bdiff-live scan` read-only multi-worktree text-conflict + signature/flag/schema/manifest scanner | Done | 5 detectors, 15/15 tests passing, `0` lint findings, release binary `~830 KB` |
| **Slice 0 Adversarial Torture Suite:** `bdiff-live torture-check` | Done | All 3 adversarial suites passing (merge-base math, sneaky Python break-modes, mid-edit `parse_incomplete` + `.git/index.lock` + secret-fence isolation) |
| **Slice 1:** `bdiff-live watch` debounced live FSEvents/inotify daemon | Next | `~10 ms` per save, `<20 MB` RAM, non-blocking alerts |
| **Slice 2:** Claim heads-up + merge-train sequencing advisor | Planned | Recommends producer-before-consumer merge order |

## Slice 0 Architecture & Verification

- **Modules:**
  - `worktrees.blood` — parallel batched worktree discovery (`--no-optional-locks`), merged-branch pre-pass, clean-worktree skipping, secret-file fencing (`.env`, `.env.*`, `id_rsa`, `*.pem`, `*.key`, etc. never read/hashed/leaked), and single-process `git cat-file --batch` base-blob loading.
  - `contracts.blood` — lightweight multi-language contract extractor, syntax-completeness checker (`parse_incomplete`), and differ for `.py` (including returned JSON dict literal keys), `.blood`, `.ts`/`.tsx`/`.js`, `.sql` (`CREATE TABLE` + `ALTER TABLE DROP COLUMN`), `.toml`, `.json`, and `.tsv`.
  - `merge3.blood` — strictly read-only in-memory Myers O(ND) 3-way line merge engine distinguishing `CLEAN_AUTO_MERGE` (0 false positives) from `TEXT_CONFLICT` with exact line numbers on both committed and dirty uncommitted files.
  - `collide.blood` — `O(W * F * L)` bucket-indexed 5-detector pairwise collision engine (`merge3`, `signature`, `flag_export`, `schema`, `manifest`) with coupling filters, `parse_incomplete` reporting, and `@derive(std.Json)` report schema.
  - `torture.blood` — self-contained `bdiff-live torture-check [--json]` harness running all 3 adversarial torture suites in isolated temporary git worktree repos.
  - `main.blood` — CLI (`bdiff-live scan --repo PATH [--base main] [--json]`, `bdiff-live torture-check [--json]`), text/JSON formatters, and timing.
  - `diff_tests.blood` — 15 unit, real multi-worktree git integration, and adversarial torture tests covering all 5 detectors, clean auto-merge 0-false-positive verification, `--json` round-trip, secret-fence isolation, `parse_incomplete`, and strict read-only verification.

## Adversarial Torture Suite (`./bdiff-live torture-check`)

| Suite | Result | Verified Invariants |
|---|---|---|
| `torture_1_merge_base_math` | PASS | `main` advances 5 commits (`100 -> 105`); stale Lane A (`@100`) & fresh Lane B (`@105`) each diff strictly against own `merge-base`; `0` false conflicts |
| `torture_2_sneaky_python` | PASS | Defaulted kwarg `def f(x, y=None)` yields `0` false arity alerts for `f(1)`; renamed returned JSON dict key (`old_key`) caught as `SEMANTIC_BREAK`; removed CLI `--flag` caught as `FLAG_BREAK` |
| `torture_3_mid_edit_and_secret_fence` | PASS | Half-saved syntax-broken `.py` & `.blood` emit `parse_incomplete` without crashing; simulated `.git/index.lock` & `.git/index` untouched byte-for-byte; dirty `.env`, `.env.local`, `id_rsa`, `secret.pem` skipped (`5` secret-fenced files, `0` leaks) |

## Anonymized Benchmarks (macOS, release build)

| Workload | Total Worktrees | Active Scanned | Clean Skipped | Changed Files Analyzed | Latency | Peak Footprint / Max RSS |
|---|---:|---:|---:|---:|---:|---:|
| Synthetic multi-lane repo (200 files) | 16 | 5 | 11 | 5 | `77 ms` | `1.5 MB` footprint / `8.4 MB` RSS |
| Large real-world multi-worktree monorepo (read-only) | 144 | 62 | 82 | 709 (`30` secret-fenced skipped) | `4.1–12.5 s` (144-wt `git status` bound) | `~195 MB` RSS (across 62 active lanes / 709 files) |

*Note: On standard 10–20 worktree repos, peak memory footprint is `~1.5 MB` (`<30 MB` target) and scan latency is `~40–77 ms`. On extreme 144-worktree monorepos, wall time is dominated by parallel `git status` filesystem stat sweeps across 144 checkouts; Slice 1 (`bdiff-live watch`) will eliminate polling `git status` entirely via live FSEvents/inotify.*
