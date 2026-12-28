# bdiff-live Benchmarks

All real-world benchmarks are **strictly read-only** and anonymized for public-repo hygiene. Measured on macOS (Apple Silicon, Blood `0.0.25` release build `./bdiff-live`).

## Real-World Multi-Worktree Scale Benchmarks (Before vs. After)

| Workload (Read-Only) | Total Worktrees | Active | Changed File Entries | Before | After | Peak Footprint |
|---|---:|---:|---:|---|---|---|
| Real-world monorepo A (mixed dirty + ahead branches) | 157 | 65 | 717 | `8.34–8.79 s` (`211 MB` RSS) | **`4.21–4.69 s`** | **`105–108 MB`** (`2.0x` lower) |
| Real-world monorepo B (all branches `~3,182` commits ahead of stale `main`, incl. lockfiles) | 154–155 | 154–155 | `270,297–272,493` | **Hung `>1m44s`** (`>2.4 GB` RSS + pipe deadlock risk) | **`4.66–5.03 s`** (`>20x` faster, `0` hangs) | **`297–323 MB`** (`>8x` lower) |
| Torture 9: 30 worktrees touching `536 KB` `package-lock.json` | 31 | 30 | 30 | `O(W^2)` Myers diff explosion | **`83–119 ms`** (`<200 ms`) | `<30 MB` (`29` `LOCKFILE_CONTENTION`, `0` Myers diffs) |

*Note: On 154–157 worktree repositories on macOS APFS under heavy concurrent machine load (load average `18–30`), `~2.9–3.5 s` of wall time is the OS/APFS floor of parallel `git status` across 154+ working trees (`~385,000` `lstat` syscalls). Blood discovery + collision analysis after `git status` runs in `~0.4–0.9 s`.*

## Synthetic Scan vs. Pairwise `git merge-tree`

Synthetic repo: 200 Python files, one committed change per lane, one text conflict and one signature break planted (median / min–max of 25 rounds):

| Active lanes | Pairs | `bdiff-live scan` | Breaks found | `git merge-tree` per pair | Breaks found |
|---:|---:|---:|---:|---:|---:|
| 4 | 6 | `65.3 ms` (52.3–81.7) | 2 of 2 | `50.8 ms` (38.7–57.6) | 1 of 2 |
| 8 | 28 | `88.9 ms` (61.0–104.5) | 2 of 2 | `247.7 ms` (203.1–294.1) | 1 of 2 |
| 16 | 120 | `160.0 ms` (124.7–273.2) | 2 of 2 | `1,238.4 ms` (913.7–1,919.9) | 1 of 2 |

Peak for the 16-lane scan: `8.8 MB` RSS, `1.6 MB` physical footprint.

## Live Daemon, Alerts, Claim-Check & MCP Latency

| Operation | Measured Latency | Notes |
|---|---:|---|
| `bdiff-live watch` idle daemon (16 attached FSEvents roots) | — | `12.0 MB` RSS |
| Live incremental re-check on save (`file_a.py` arity break) | **`0.19 ms`** | Single-file re-parse + atomic JSON/JSONL update |
| `bdiff-live alerts` internal query (under 58k concurrent reads) | **`23 µs`** avg | `0` corrupt JSON reads, `0` ghost alerts |
| `bdiff-live claim-check` internal query | **`38 µs`** avg | Non-blocking exit `0`, `0 µs` under `BDIFF_OFF=1` |
| `bdiff-live mcp` (`bdiff_alerts` / `bdiff_claim_check`, 300-req hammer) | **`20 µs` / `42 µs`** p50 | Newline + `Content-Length` framing, strict secret fencing |
| Hostile 20 MB NUL blob + invalid UTF-8 + broken/loop symlinks (`torture_5`) | **`22 ms`** scan / **`22 ms`** watch | **`14.0 MB` RSS** (`<30 MB`) |

## Adversarial Torture Suite (`./bdiff-live torture-check --all`)

The original nine checks ran in about 5 s with 29 unit and integration tests. The current gate adds a cross-host test for a total of 10 torture checks.
