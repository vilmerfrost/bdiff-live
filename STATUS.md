# bdiff-live Status

- **Toolchain:** Blood `0.0.23`
- **Status:** **Slice 2 complete & verified** (`bdiff-live scan` + `bdiff-live watch` + `bdiff-live alerts` + `bdiff-live claim-check` + `bdiff-live train-order` + `bdiff-live mcp` + `bdiff-live torture-check`)

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** `bdiff-live scan` read-only multi-worktree text-conflict + signature/flag/schema/manifest scanner | Done | 5 detectors, 15/15 tests passing, `0` lint findings |
| **Slice 0 Adversarial Torture Suite:** `bdiff-live torture-check` | Done | All 3 adversarial suites passing (merge-base math, sneaky Python break-modes, mid-edit `parse_incomplete` + `.git/index.lock` + secret-fence isolation) |
| **Slice 1:** `bdiff-live watch` + `bdiff-live alerts` live FSEvents/inotify daemon & sub-ms alert reader | Done | `pkg/watch` FSEvents/inotify, `~0.19 ms` incremental re-check, `12.0 MB` idle RSS across 16 worktrees, `~0.19 ms` alert query, 19/19 tests passing, `0` lint findings |
| **Slice 2:** `bdiff-live claim-check` + `bdiff-live train-order` + `bdiff-live mcp` | Done | `~0.12 ms` (`116–122 µs`) file-claim heads-up, `bmerge plan --bdiff-json`-compatible ordering & preflight text conflicts with cycle-safe Kahn sort, thin offline stdio MCP server (4 tools, newline + `Content-Length` framing, `BDIFF_OFF=1`), 22/22 tests passing, `0` lint findings, `3/3` torture checks passing, release binary `~1.7 MB` |

## Slice 0 Architecture & Verification

- **Modules:**
  - `worktrees.blood` — parallel batched worktree discovery (`--no-optional-locks`), merged-branch pre-pass, clean-worktree skipping, secret-file fencing (`.env`, `.env.*`, `id_rsa`, `*.pem`, `*.key`, etc. never read/hashed/leaked), and single-process `git cat-file --batch` base-blob loading.
  - `contracts.blood` — lightweight multi-language contract extractor, syntax-completeness checker (`parse_incomplete`), and differ for `.py` (including returned JSON dict literal keys), `.blood`, `.ts`/`.tsx`/`.js`, `.sql` (`CREATE TABLE` + `ALTER TABLE DROP COLUMN`), `.toml`, `.json`, and `.tsv`.
  - `merge3.blood` — strictly read-only in-memory Myers O(ND) 3-way line merge engine distinguishing `CLEAN_AUTO_MERGE` (0 false positives) from `TEXT_CONFLICT` with exact line numbers on both committed and dirty uncommitted files.
  - `collide.blood` — `O(W * F * L)` bucket-indexed 5-detector pairwise collision engine (`merge3`, `signature`, `flag_export`, `schema`, `manifest`) with coupling filters, `parse_incomplete` reporting, and `@derive(std.Json)` report schema.
  - `torture.blood` — self-contained `bdiff-live torture-check [--json]` harness running all 3 adversarial torture suites in isolated temporary git worktree repos.
  - `watch.blood` — persistent `pkg/watch` (FSEvents/inotify) live watcher daemon (`WatchState`), incremental single-worktree/single-file contract cache with zero-fork clean-base fast path, syntax-clean `parse_incomplete` debounce (zero false `SEMANTIC_BREAK` spam), double-layered secret-path fence (ignore rules + pre-read guard), atomic external `--alerts-dir` writer (`index.json`, `summary.json`, `claim_cache.json`, per-lane `lanes/*.json`, append-only `events.jsonl`), and sub-millisecond `bdiff-live alerts` reader.
  - `claim.blood` — sub-2ms non-blocking file-claim heads-up (`bdiff-live claim-check`), reading `watch`'s live alert & contract cache (or falling back to quick read-only scan), proactively catching cross-lane signature/arity/flag/schema breaks on claimed files & imports plus file overlaps/text conflicts, strict secret fencing, and instant 0-byte `BDIFF_OFF=1` exit 0.
  - `train_order.blood` — merge-train ordering & preflight advisor (`bdiff-live train-order`) emitting `bmerge plan --bdiff-json`-compatible JSON (`worktrees`, directed producer->consumer `ordering_hints`, `pre_flight_text_conflicts`, `safe_batch_candidates`, `recommended_order`, `ordering_cycles`) via stable Kahn topological sort with deterministic cycle breaking.
  - `mcp.blood` — thin offline stdio JSON-RPC 2.0 MCP server (`bdiff-live mcp`) exposing `bdiff_scan`, `bdiff_alerts`, `bdiff_claim_check`, and `bdiff_train_order` with both newline-delimited JSON and `Content-Length` framing, `BDIFF_OFF=1` kill switch, and strict secret fencing.
  - `watch_tests.blood` — 4 live watch & alerts integration tests (incremental arity break `<20 ms`, half-saved broken syntax `parse_incomplete` without false `SEMANTIC_BREAK`, clean alert clearing, secret-fence 0-reads/0-leaks, external `--alerts-dir` read-only guard, live kernel FSEvents delivery, and `<2 ms` `bdiff-live alerts` queries).
  - `slice2_tests.blood` — 3 Slice 2 integration & unit test suites proving sub-2ms `claim-check` (cross-lane arity/flag breaks, file overlaps, clean claims, secret fencing, fallback scan, `BDIFF_OFF=1`), `train-order` (`bmerge --bdiff-json` schema compatibility, producer-before-consumer ordering, pre-flight text conflict flagging, conflict-free safe batches, 3-node + self-loop cycle handling), and end-to-end `mcp` JSON-RPC 2.0 round-trips (newline + `Content-Length` framing, all 4 tools, secret fencing, `BDIFF_OFF=1`).
  - `main.blood` — CLI (`bdiff-live scan`, `bdiff-live watch`, `bdiff-live alerts`, `bdiff-live claim-check`, `bdiff-live train-order`, `bdiff-live mcp`, `bdiff-live torture-check`), text/JSON formatters, and timing.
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

### Scan vs. pairwise `git merge-tree` (README chart)

Synthetic repo: 200 Python files, one committed change per lane, one text conflict and one signature break planted. Median (min–max) of 25 rounds on an Apple M5 under other load (load average ~12), Git 2.98.0. `merge-tree` runs `git merge-tree --write-tree` once per lane pair, so it sees committed text conflicts only.

| Active lanes | Pairs | `bdiff-live scan` | Breaks found | `git merge-tree` per pair | Breaks found |
|---:|---:|---:|---:|---:|---:|
| 4 | 6 | `65.3 ms` (52.3–81.7) | 2 of 2 | `50.8 ms` (38.7–57.6) | 1 of 2 |
| 8 | 28 | `88.9 ms` (61.0–104.5) | 2 of 2 | `247.7 ms` (203.1–294.1) | 1 of 2 |
| 16 | 120 | `160.0 ms` (124.7–273.2) | 2 of 2 | `1,238.4 ms` (913.7–1,919.9) | 1 of 2 |

Peak for the 16-lane scan: `8.8 MB` RSS, `1.6 MB` footprint.

### Slice 1 Live Watcher & Alert Reader Benchmarks (macOS, release build)

Synthetic 16-worktree / 200-file Python repo with `bdiff-live watch --debounce-ms 150` watching all 16 worktrees via native macOS FSEvents (`pkg/watch`) and writing atomic alerts to an external `--alerts-dir`:

| Operation | Measured Latency | Memory / Notes |
|---|---:|---|
| Initial 16-worktree snapshot | `113 ms` | Builds in-memory contract cache across all worktrees |
| Idle watcher daemon (`16` attached FSEvents roots) | — | **`12.03 MB` RSS** (`<20 MB` target) |
| Live save breaking function arity (`file_a.py` -> Lane B alert) | **`0.19 ms`** (`189 µs`) | Incremental 1-file re-parse + atomic lane/index/JSONL write (`<20 ms` target) |
| Live save with half-saved broken syntax (`parse_incomplete`) | **`0.17 ms`** (`165 µs`) | Records `parse_incomplete`, `0` false `SEMANTIC_BREAK` alerts |
| Live save fixing `file_a.py` back (alert clears) | **`0.05 ms`** (`48 µs`) | Clears alert + `parse_incomplete` atomically |
| Secret-fenced `.env` write in active worktree | `0` reads / `0` events | Blocked at watcher filter + handler guard; `0` leaks |
| `bdiff-live alerts --alerts-dir PATH --branch NAME` | **`0.19 ms`** (`191 µs`) internal | `6.7 ms` full CLI process spawn; zero git/repo reads |

### Slice 2 Claim-Check, Train-Order & MCP Benchmarks (macOS, release build)

| Operation | Measured Latency | Notes |
|---|---:|---|
| `bdiff-live claim-check` (cross-lane arity/flag break via `--alerts-dir`) | **`0.12 ms`** (`116–122 µs`) internal | `<2 ms` target; catches breaks on claimed files & imports; exit `0` always |
| `bdiff-live claim-check` (unrelated clean claim) | **`0.13 ms`** (`130 µs`) internal | `0`-byte text output; secret-fenced paths skipped with `0` reads/leaks |
| `bdiff-live claim-check` with `BDIFF_OFF=1` | **`0 µs`** | Instant `0`-byte stdout, exit `0` |
| `bdiff-live train-order --json` | `~55 ms` (scan) / `<1 ms` (`--alerts-dir`) | Verified end-to-end with `bmerge plan --bdiff-json`; flags 3-way text conflicts & breaks cycles deterministically |
| `bdiff-live mcp` (4 tools, stdio JSON-RPC 2.0) | `<1 ms` (`alerts`/`claim-check`) | Verified newline-delimited JSON + `Content-Length` framing + `BDIFF_OFF=1` + secret fencing |

*Note: On standard 10–20 worktree repos, `scan` peak memory footprint is `~1.5 MB` (`<30 MB` target) and scan latency is `~40–77 ms`. With Slices 1–2 (`watch`, `alerts`, `claim-check`, `train-order`, `mcp`), incremental re-checks run in `<1 ms` (`~0.19 ms`) at `12 MB` idle RSS, file-claim heads-ups run in `~0.12 ms` (`119 µs`), and merge-train preflight emits `bmerge --bdiff-json`-compatible sequencing directly.*
