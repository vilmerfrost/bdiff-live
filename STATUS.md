# bdiff-live Status

- **Version:** `1.8.0`
- **Toolchain:** Blood `0.0.28`
- **Status** — The `20/20` torture gate (`88/88` unit and integration tests) covers active exports, remote scans and claims, migration collisions, manifest keys, landed peers and bounded claims, packed refs across 120 lanes, cache validity, partial failures, agent diagnostics, peer-only directory-prefix matching, file/directory ancestor-path conflicts, branch-only watch discovery, and parallel in-process Git index status probing.

### Changes in 1.8.0

- Pin `bsafe` and `btelemetry` 0.4.0. Add `claim-check --handle` for bprep. The receipt contains hashed identifiers, counts and a verdict.
- Match claim paths structurally on exact `/` boundaries in both directions (`p == q`, `q` inside `p/`, or `p` inside `q/`) across live scans, watch cache, landed history and leases, with symlink ancestor resolution and repo `core.ignorecase` support.
- Add parallel in-process Git index (v2/v3) `TREE` + `lstat` + directory probing (`fast_status.blood`) to eliminate redundant `git status` spawns on clean worktrees and narrow dirty/untracked worktrees to scoped pathspecs (`10x–15x` faster on 30-worktree 3,000-file repos).

### Changes in 1.7.0

- Infer caller scope from Git and report coverage. Compare active branches, group clean tips, stream path records and reuse immutable comparisons. Require qualified evidence for common symbols. Add advisory leases, strict exits and MCP aliases.

### Changes in 1.6.0

- Count clean landed peers and inactive unmerged tips in `historical_skipped`. Use `--include-historical` to include older tips and inspect landed tip paths against the first parent. Display live conflict locations first when limiting warnings.
- Resolve divergent heads after checking status. Pass `core.quotepath=false` only for path output so Git shims can route object queries.
- Keep watch snapshots available for unrelated text claims beside lockfile, generated and binary changes. Upgrade to Blood 0.0.28 and btelemetry 0.2.0.

### Changes in 1.5.3

- Resolve linked checkouts, subfolders and packed refs without a Git process. All readers share the common Git directory hash. Claims and train ordering reject stale or incomplete snapshots. The daemon checks worktree registry changes and renews a five-second heartbeat.
- Use global budgets for version loading and large scans. Report unchecked lanes and binary paths. Keep dirty merged worktrees in the one-day window. Let Git enumerate nested untracked files. Preserve partial results with an explicit error on an unreadable peer.
- Store shared content once and prune old revisions on saves. Log alert lists only on change. Local overlap messages include state, hunk ranges and peer folder. JSON is compact. MCP accepts file aliases and defaults to the current directory.

## Milestones

| Milestone | Status | Notes |
|---|---|---|
| Repo bootstrap & architecture | Done | Standalone Blood package + `DESIGN.md` / `PLAN.md` |
| **Slice 0:** `bdiff-live scan` read-only multi-worktree text-conflict + signature/flag/schema/manifest scanner | Done | 5 detectors, 15/15 tests passing, `0` lint findings |
| **Slice 0 Adversarial Torture Suite:** `bdiff-live torture-check` | Done | All 3 adversarial suites passing (merge-base math, sneaky Python break-modes, mid-edit `parse_incomplete` + `.git/index.lock` + secret-fence isolation) |
| **Slice 1:** `bdiff-live watch` + `bdiff-live alerts` live FSEvents/inotify daemon & sub-ms alert reader | Done | `pkg/watch` FSEvents/inotify, `~0.19 ms` incremental re-check, `12.0 MB` idle RSS across 16 worktrees, `~0.19 ms` alert query, 19/19 tests passing, `0` lint findings |
| **Slice 2:** `bdiff-live claim-check` + `bdiff-live train-order` + `bdiff-live mcp` | Done | `~0.12 ms` (`116–122 µs`) file-claim heads-up, `bmerge plan --bdiff-json`-compatible ordering & preflight text conflicts with cycle-safe Kahn sort, thin offline stdio MCP server (4 tools, newline + `Content-Length` framing, `BDIFF_OFF=1`), 22/22 tests passing, `0` lint findings, `3/3` torture checks passing, release binary `~1.7 MB` |
| **Round 2 Deep Adversarial Torture & Concurrency Stress Pass:** `bdiff-live torture-check --all` (`8/8 PASS`) | Done | Expanded torture suite from `3/3` -> `8/8 PASS` (`27/27` tests, `0` lint findings): 9-worktree high-churn `watch` with `23,000+` concurrent `alerts`/`claim-check` reads (`0` corrupt JSON, `0` ghost alerts), hostile 20 MB NUL blob + invalid UTF-8 + broken/loop symlinks (`13.9 MB` RSS), multi-language sneaky breaks (TS interface fields in template literals, Blood fn arity + struct fields, multi-line schema-qualified SQL `ALTER TABLE ... DROP COLUMN`, Python required keyword-only `*, req` vs defaulted `*, opt=1`), 8-lane complex `train-order` graph + `bmerge --bdiff-json` schema validation, and 300-req MCP JSON-RPC hammer (`38 µs` `alerts` p50, `120 µs` `claim_check` p50, `0` secret leaks) |
| **154-Worktree Scale Hardening & Lockfile/Oversized Fast-Path:** `bdiff-live torture-check --all` (`9/9 PASS`) | Done | Eliminated real-world 154-worktree diverged-base hang (`>1m44s` & `>2.4 GB` RSS -> **`~4.6–5.0 s`** & **`~297 MB`** footprint across `270k+` file entries) and halved 157-worktree monorepo scan latency (`8.8 s` / `211 MB` -> **`4.2–4.6 s`** / **`105 MB`**): pure-object-DB `git diff-tree` deduplicated by head, content-addressed blob pool with chunked pipe-deadlock-free `cat-file --batch-check`/`--batch`, O(1) `LOCKFILE_CONTENTION` & `FILE_OVERLAP` skip for lockfiles / `*.min.js` / `*.map` / `>256 KB` files (`--max-file-kb`, `--include-lockfiles`), triangular Myers trace + precomputed O(V) variant hunk diffing + bounded pairwise merge3, cached coupling checks, streaming SIGPIPE-safe stdout, and Torture 9 (`30` worktrees × `536 KB` `package-lock.json` in **`83–119 ms`**); `29/29` tests, `0` lint findings |

## Slice 0 Architecture & Verification

- **Modules:**
  - `worktrees.blood` — parallel batched worktree discovery (`--no-optional-locks`), merged-branch pre-pass, clean-worktree skipping, secret-file fencing (`.env`, `.env.*`, `id_rsa`, `*.pem`, `*.key`, etc. never read/hashed/leaked), and single-process `git cat-file --batch` base-blob loading.
  - `contracts.blood` — lightweight multi-language contract extractor, syntax-completeness checker (`parse_incomplete`), and differ for `.py` (including returned JSON dict literal keys), `.blood`, `.ts`/`.tsx`/`.js`, `.sql` (`CREATE TABLE` + `ALTER TABLE DROP COLUMN`), `.toml`, `.json`, and `.tsv`.
  - `merge3.blood` — strictly read-only in-memory Myers O(ND) 3-way line merge engine distinguishing `CLEAN_AUTO_MERGE` (0 false positives) from `TEXT_CONFLICT` with exact line numbers on both committed and dirty uncommitted files.
  - `collide.blood` — `O(W * F * L)` bucket-indexed 5-detector pairwise collision engine (`merge3`, `signature`, `flag_export`, `schema`, `manifest`) with coupling filters, `parse_incomplete` reporting, and `@derive(std.Json)` report schema.
  - `torture.blood` — self-contained `bdiff-live torture-check [--all] [--json]` harness running all 20 adversarial & concurrency stress torture suites in isolated temporary git worktree repos.
  - `watch.blood` — persistent `pkg/watch` (FSEvents/inotify) live watcher daemon (`WatchState`), incremental single-worktree/single-file contract cache with zero-fork clean-base fast path, syntax-clean `parse_incomplete` debounce (zero false `SEMANTIC_BREAK` spam), double-layered secret-path fence (ignore rules + pre-read guard), atomic external `--alerts-dir` writer (`index.json`, `summary.json`, `claim_cache.json`, per-lane `lanes/*.json`, append-only `events.jsonl`), and sub-millisecond `bdiff-live alerts` reader.
  - `claim.blood` and `claim_scope.blood` check dirty peers and recent unmerged tips. Live claims select named paths and explicit source references before loading peer content. Use `--all` for clean tips older than 14 days and `--verbose` for more than 5 warnings per peer or 20 total.
  - `train_order.blood` — merge-train ordering & preflight advisor (`bdiff-live train-order`) emitting `bmerge plan --bdiff-json`-compatible JSON (`worktrees`, directed producer->consumer `ordering_hints`, `pre_flight_text_conflicts`, `safe_batch_candidates`, `recommended_order`, `ordering_cycles`) via stable Kahn topological sort with deterministic cycle breaking.
  - `mcp.blood` — thin offline stdio JSON-RPC 2.0 MCP server (`bdiff-live mcp`) exposing `bdiff_scan`, `bdiff_alerts`, `bdiff_claim_check`, and `bdiff_train_order` with both newline-delimited JSON and `Content-Length` framing, `BDIFF_OFF=1` kill switch, and strict secret fencing.
  - `watch_tests.blood` — 14 live watch & alerts integration tests (incremental arity break `<20 ms`, half-saved broken syntax `parse_incomplete` without false `SEMANTIC_BREAK`, clean alert clearing, secret-fence 0-reads/0-leaks, external `--alerts-dir` read-only guard, live kernel FSEvents delivery, `<2 ms` `bdiff-live alerts` queries, dynamic `.gitignore`/`.git/info/exclude` resync, and `<common>/config`, `<common>/config.worktree`, and per-worktree `config.worktree` `core.filemode` resync with immediate pre-poll cache invalidation; external `include.path` files outside `.git` require a fresh `scan` or watcher restart).
  - `slice2_tests.blood` — 4 Slice 2 integration & unit test suites covering cached and live `claim-check` (cross-lane arity/flag breaks, file overlaps, clean claims, secret fencing, fallback scan, `BDIFF_OFF=1`), `train-order` (`bmerge --bdiff-json` schema compatibility, producer-before-consumer ordering, pre-flight text conflict flagging, conflict-free safe batches, 3-node + self-loop cycle handling), and end-to-end `mcp` JSON-RPC 2.0 round-trips (newline + `Content-Length` framing, all 4 tools, secret fencing, `BDIFF_OFF=1`).
  - `main.blood` — CLI (`bdiff-live scan`, `bdiff-live watch`, `bdiff-live alerts`, `bdiff-live claim-check`, `bdiff-live train-order`, `bdiff-live mcp`, `bdiff-live torture-check`), text/JSON formatters, and timing.
  - `diff_tests.blood` — 26 unit, real multi-worktree git integration, and Round 1–2 adversarial torture tests covering all 5 detectors, clean auto-merge 0-false-positive verification, `--json` round-trip, secret-fence isolation, `parse_incomplete`, strict read-only verification, and all 8 torture suites.

## Adversarial Torture Suite (`./bdiff-live torture-check --all`) — `20/20 PASS`

| Suite | Result | Verified Invariants |
|---|---|---|
| `torture_1_merge_base_math` | PASS | `main` advances 5 commits (`100 -> 105`); stale Lane A (`@100`) & fresh Lane B (`@105`) each diff strictly against own `merge-base`; `0` false conflicts |
| `torture_2_sneaky_python` | PASS | Defaulted kwarg `def f(x, y=None)` yields `0` false arity alerts for `f(1)`; renamed returned JSON dict key (`old_key`) caught as `SEMANTIC_BREAK`; removed CLI `--flag` caught as `FLAG_BREAK` |
| `torture_3_mid_edit_and_secret_fence` | PASS | Half-saved syntax-broken `.py` & `.blood` emit `parse_incomplete` without crashing; simulated `.git/index.lock` & `.git/index` untouched byte-for-byte; dirty `.env`, `.env.local`, `id_rsa`, `secret.pem` skipped (`5` secret-fenced files, `0` leaks) |
| `torture_4_high_churn_watch_and_concurrent_readers` | PASS | 9 worktrees under 51 rapid edit/rename/delete/restore churn cycles while concurrent threads hammer `alerts` + `claim-check` (`23,430` reads during active writes; `67 µs` avg `alerts`, `126 µs` avg `claim-check`); `0` crashes, `0` partial/corrupt JSON reads, `0` ghost alerts |
| `torture_5_hostile_files_20mb_binary_symlinks` | PASS | `20 MB` minified/NUL-byte blob, invalid UTF-8 `.py`, broken symlink, and symlink directory loop skipped safely by both `scan` (`64 ms`) and live `watch` (`46 ms`) via `lstat` + `O_NOFOLLOW`; `0` crashes, `0` hangs, **`13.9 MB` RSS** (`<30 MB`) |
| `torture_6_multi_language_sneaky_breaks` | PASS | Caught all 5 sneaky cross-lane breaks with `0` false positives: TS exported interface field (inside template literal), Blood `fn` arity + struct field removal, multi-line schema-qualified SQL `ALTER TABLE ... DROP COLUMN`, and Python required keyword-only `def f(x, y=1, *, req)` caught while defaulted `def g(x, *, opt=1)` stays `0` FP |
| `torture_7_train_order_complex_graph_and_bmerge_compat` | PASS | 8-lane complex graph (3-lane producer->consumer chain + diamond dependency + 2-lane cycle + 3-way text conflict) terminates deterministically, emits valid `bmerge plan --bdiff-json` schema, orders all producers ahead of consumers, breaks cycle deterministically, and isolates all 3 conflicting lanes across separate safe batches |
| `torture_8_mcp_hammer_and_secret_fence` | PASS | 300 rapid JSON-RPC 2.0 requests (valid `bdiff_scan`/`bdiff_alerts`/`bdiff_claim_check`/`bdiff_train_order`, malformed JSON, bad `Content-Length`, secret-fenced `.env`/`*.pem`/`id_rsa` args across all 4 tools, `BDIFF_OFF=1`); `0` crashes, `0` secret leaks, strict fail-open, **`20 µs` `alerts` p50** and **`42 µs` `claim_check` p50** (`<1 ms`) |
| `torture_9_lockfile_contention_30_worktrees` | PASS | 30 worktrees (mix of committed & dirty) all modifying a `536 KB` `package-lock.json` finish in **`83–119 ms`** (`<200 ms`) with `29` linear-topology `LOCKFILE_CONTENTION` alerts, `0` Myers `TEXT_CONFLICT` diffs, `0` hangs |
| `torture_10_cross_host` | PASS | Two repositories exchange active manifests in both directions. Each scan reports four shared paths, one signature break, two migration collisions and three manifest keys. |
| `torture_11_sql_ddl_forms` | PASS | Two lanes collide through `CREATE UNLOGGED TABLE`, `CREATE TEMPORARY TABLE IF NOT EXISTS`, a `DROP TABLE` list and DDL behind `'C:\'`. |
| `torture_12_landed_claims` | PASS | Live and cached claims count clean landed peers, keep dirty and unmerged work visible, and report repeated file overlaps once. The historical option adds landed tip paths in the CLI and MCP. |
| `torture_13_claim_scale` | PASS | 64 peers, 31 historical skips, 25 active warnings, 20 shown by default, 26 groups with both overrides, including 31 identical clean tips. Unrelated paths stay out of analysis. The check measures live latency and suite RSS. |
| `torture_14_peer_versions` | PASS | 120 lanes, late required argument and caller, text conflicts, bounded comparisons and packed refs. |
| `torture_15_watch_freshness` | PASS | New worktree, expired cache, merge order, oversized file, linked caller, shared blobs and event volume. |
| `torture_16_peer_discovery` | PASS | Dirty merged peers, 40 nested files, binary overlap, pruned and corrupt peers, MCP aliases and compact JSON. |
| `torture_17_agent_cli` | PASS | Shared default, unknown lane, symlinked absolute path, committed ranges and exit 2 diagnostics. |
| `torture_18_scoped_tips` | PASS | 99 peers, 2,048 unrelated paths, grouped tips, qualified calls, Git scope, coverage, cache reuse and a 512 MiB RSS limit. |
| `torture_19_claim_handle` | PASS | Decode conflict, invalid repository and disabled receipts. Check strict exits and exclude home paths and sensitive labels. |
| `torture_20_prefix_and_fast_status` | PASS | Peer-only directory claims without trailing slashes (untracked, committed, dirty, watch cache, symlinked checkouts), exact `/` boundary negative controls, nested subdirs and ancestor paths, leaf vs ancestor symlink normalization (including peer-worktree symlinks), repeated `core.ignorecase` + worktreeConfig overrides, retargeted tracked symlinks, literal leading/trailing whitespace Git filenames (`" "`, `" leading.py"`, `" . "`), file/directory ancestor-path conflicts (`A/p` vs `B/p/child` committed & untracked + `p` vs `p2/child` control across `scan`, `watch --once`, live `watch`), unmerged local branches without checkouts in `watch` with `refs/heads` / `packed-refs` refresh and `< 1 ms` warm `claim-check`, live watch cache parity (`chmod +x`, `chmod u-x`, symlinks, `MM` staged-restored files, peer `git switch --detach`, excluded assets under bare prefixes, tracked file-to-directory replacement, dynamic `.gitignore`/`.git/info/exclude` unignore/re-ignore resync, dynamic `<common>/config`, `<common>/config.worktree`, and per-worktree `config.worktree` `core.filemode` resync — external `include.path` files outside `.git` require a fresh `scan` or watcher restart), empty `--files` selector refusal, non-Git refusal and flag hygiene, and fast index status probing. |

### Scale & 154-Worktree Hardening Fixes Landed
- **Pure-object-DB `git diff-tree` + content-addressed blob pool (`worktrees.blood`):** Replace per-worktree `git diff --name-status` (which re-statted 154 working trees and read `270k+` duplicate committed files from disk) with deduplicated `git diff-tree --stdin -r --no-renames -z` + `blobs: Map<str, str>` keyed by git blob SHA / content hash.
- **Chunked pipe-deadlock-free `cat-file --batch-check` + `--batch` (`worktrees.blood`):** Cap per-invocation stdin strictly below OS pipe buffers (`32 KB` << `64 KB`) so thousands of blob specs can never deadlock `write_all`, size-check before fetching (`>256 KB` skipped with zero payload read), and stream directly into `blobs` without double-copying.
- **O(1) lockfile / generated / oversized skip (`worktrees.blood`, `contracts.blood`, `collide.blood`, `main.blood`):** Skip lockfiles (`package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`, `uv.lock`, `Cargo.lock`, `poetry.lock`, `Gemfile.lock`, `composer.lock`, `package.lock`, `go.sum`, etc.), `*.min.js`/`*.min.css`/`*.map`, and files `>256 KB` from expensive 3-way line-diffing by default, emitting linear `O(W)` `LOCKFILE_CONTENTION` / `FILE_OVERLAP` alerts with zero disk/blob reads; add `--max-file-kb N` and `--include-lockfiles` opt-in CLI flags.
- **Triangular Myers trace + O(V) precomputed variant hunks + bounded pairwise `merge3` (`merge3.blood`, `collide.blood`):** Store only `2d+1` active diagonals per step (8x–93x less Myers RAM), group owners by content variant so Myers runs once per distinct variant (`O(V)`) instead of `O(W^2)`, and bound pairwise `merge3` per file & total cleanly.
- **Deduplicated contract extraction, zero-alloc token lookup & cached coupling (`contracts.blood`, `collide.blood`):** Skip test/fixture files before contract parsing, memoize contract diffs and `parse_incomplete` by SHA, deduplicate reference indexing by unique `(path, sha)`, reorder path coupling before full-text scans with `(file, owner, doc)` memoization, and stream stdout in 16 KB chunks for clean `SIGPIPE` / large-alert handling.

### Round 2 Hardening Fixes Landed
- **`lstat` + `O_NOFOLLOW` hostile-file guard (`worktrees.blood`, `watch.blood`):** Check `lstat` kind and byte length before opening/allocating; read with `read_regular_bounded_nofollow`; full-buffer NUL check; never insert ghost `current_content: None` entries for binary/oversized/invalid-UTF-8/symlink files; prune cached descendants on directory deletion/rename.
- **Python required keyword-only parameter tracking (`contracts.blood`, `collide.blood`):** Track `req_kwonly` params after `*` / `*args` and extract call-site `passed_kwargs` / `**kwargs` spreads so `def f(x, y=1, *, req)` catches `f(1, 2)` and `f(1, opt=2)` while `def g(x, *, opt=1)` keeps `0` false positives.
- **TypeScript template literals & multi-line SQL (`contracts.blood`, `collide.blood`):** Index `.field` references inside TS backtick template interpolations (`` `${obj.field}` ``); support multi-line, multi-clause, schema-qualified `ALTER TABLE [ONLY] [IF EXISTS] [schema.]tbl DROP COLUMN ...` and multi-line embedded SQL queries.
- **Deterministic `train-order` & hardened O(N) MCP server (`train_order.blood`, `mcp.blood`, `claim.blood`):** Lexicographically sort implicit candidate branches for identical `live_scan` vs `alerts_dir` output; redact/block secret-fenced paths across ALL 4 MCP tools & error messages; cursor-based `O(N)` framing buffer with `4 MB` `Content-Length` cap; thread-safe `run_claim_check_cached_fs` fast path with canonical checkout roots and packed local refs.

## Anonymized Benchmarks (macOS, release build)

| Workload | Total Worktrees | Active Scanned | Clean Skipped | Changed Files Analyzed | Latency | Peak Footprint / Max RSS |
|---|---:|---:|---:|---:|---:|---:|
| Synthetic multi-lane repo (200 files) | 16 | 5 | 11 | 5 | `77 ms` | `1.5 MB` footprint / `8.4 MB` RSS |
| Synthetic lockfile contention gauntlet (`536 KB` `package-lock.json`) | 31 | 30 | 1 | 30 | **`83–119 ms`** | `29` `LOCKFILE_CONTENTION` alerts, `0` Myers diffs |
| Large real-world multi-worktree repo A (read-only, mixed dirty/ahead) | 157 | 65 | 92 | 717 | **`4.2–4.6 s`** (down from `8.3–8.8 s`) | **`105 MB`** footprint (down from `211 MB` RSS) |
| Large real-world multi-worktree repo B (read-only, stale base `3,182` commits behind) | 154–155 | 154–155 | 0 | `270k–272k` | **`4.6–5.0 s`** (down from **hang `>1m44s`**) | **`297–323 MB`** footprint (down from `>2.4 GB` RSS) |

*See [BENCHMARKS.md](BENCHMARKS.md) for the full breakdown.*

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
| `bdiff-live claim-check` (cross-lane arity/flag break via `--alerts-dir`) | **`0.12 ms`** (`116–122 µs`) internal | `<2 ms` target; catches breaks on claimed files & imports; exit `0` even with conflicts, `2` when `--repo` cannot be scanned |
| `bdiff-live claim-check` (unrelated clean claim) | **`0.13 ms`** (`130 µs`) internal | `0`-byte text output; secret-fenced paths skipped with `0` reads/leaks |
| `bdiff-live claim-check` with `BDIFF_OFF=1` | **`0 µs`** | Instant `0`-byte stdout, exit `0` |
| `bdiff-live train-order --json` | `~55 ms` (scan) / `<1 ms` (`--alerts-dir`) | Verified end-to-end with `bmerge plan --bdiff-json`; flags 3-way text conflicts & breaks cycles deterministically |
| `bdiff-live mcp` (4 tools, stdio JSON-RPC 2.0) | `<1 ms` (`alerts`/`claim-check`) | Verified newline-delimited JSON + `Content-Length` framing + `BDIFF_OFF=1` + secret fencing |

*Note: On standard 10–20 worktree repos, `scan` peak memory footprint is `~1.5 MB` (`<30 MB` target) and scan latency is `~40–77 ms`. With Slices 1–2 (`watch`, `alerts`, `claim-check`, `train-order`, `mcp`), incremental re-checks run in `<1 ms` (`~0.19 ms`) at `12 MB` idle RSS, file-claim heads-ups run in `~0.12 ms` (`119 µs`), and merge-train preflight emits `bmerge --bdiff-json`-compatible sequencing directly.*
