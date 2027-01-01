# AGENTS.md — `bdiff-live`

## Rule #1 — ALWAYS Run `blood guide` First
Before writing or editing Blood code, run:
- `blood guide` (core syntax, 5 laws, workflow)
- `blood guide std` (typed stdlib signatures)
- `blood guide packages`, `blood guide ffi`, `blood guide list` (all 16 compiler topics)

Never guess Rust, Zig, or Go syntax.

## Engineering Skill
Read `../bloodtools/skills/blood-engineering/SKILL.md` (or [bloodtools.bloodpkgs.org/docs/](https://bloodtools.bloodpkgs.org/docs/)) for the full Blood `0.0.30` engineering laws and shipping gate.

## Blood `0.0.30` Hard Laws
- Keep new or edited functions `<= 450` lines with minimal `needs` (convention; only `btest`'s torture suite checks it mechanically, at `<= 500` lines for `fn`/`pub fn` in its own top-level files; prevents cold `--release` OOM).
- Keep `provide { std.sys.Host }` strictly in `main.blood` and `test` blocks — never inside exported library functions.
- Run `blood check && blood lint && blood test` (`0` lint findings, `88/88` tests) after edits (auto-syncs disk).

## Dogfood Local `bloodtools` (Already on `PATH`)
- `bbrain index --db /tmp/bdiff-live.bbrain.db --repo . --json` then `bbrain query --db /tmp/bdiff-live.bbrain.db "<symbol or concept>" --json` for `< 5 ms` navigation (`bbrain` expands `~/` via `$HOME` and auto-creates parent dirs)
- `bcomp run -- blood test` to compress verbose test/build output before reading it (compresses by default even in non-TTY agent shells; `--raw`/`--verbatim` for raw; `--boundary tool-result` still supported)
- `bsynth scan --repo . --json` for `< 100 ms` race/lock/crash hazard checks before commit
- `bdiff-live scan --repo . --base main --json` / `bdiff-live claim-check --files <paths> --repo . --json` to dogfood worktree collision checks
- `bloodtools doctor` to verify toolchain and installed suite health

## Repo-Specific Notes (`bdiff-live`)
- Check `export-active --json` and repeated `--merge-remote` in `scan` and `claim-check`. Keep exports below 50 KB and free of source text and fenced paths. Check #10 covers both directions, SQL targets and manifest keys. Check #11 covers the SQL DDL forms and string literals that could hide a statement.
- Run `./bdiff-live torture-check --all --json` (`20/20` torture checks) after worktree, contract, merge3, watch, or MCP edits.
- Check #12 covers landed peers, stale watch snapshots and repeated warnings. Keep dirty changes relative to the peer tip. Claims group file warnings by peer and path. An explicit `--base` overrides the implicit claimant target.
- Check #19 decodes `claim-check --handle` with `bsafe` 0.4.0. Keep paths, branch names and diagnostics out of the receipt. Scrub before encoding, preserve strict exits and keep disabled or incomplete checks from reporting `ok`.
- Check #20 verifies structural directory-prefix and ancestor claim matching (`--files src` catches peer-only untracked, committed, dirty and watch-cached `src/foo.blood` without a trailing slash; rejects `src2/` and `src_other.txt` on exact `/` boundaries; matches nested subdirs, ancestor paths, symlinked checkouts, leaf symlinks without dereferencing, relative peer-worktree symlinks, repeated `core.ignorecase` + worktreeConfig overrides, retargeted tracked symlinks, literal leading/trailing whitespace Git filenames like `" "`, `" leading.py"`, `" . "`, and trailing-whitespace worktree paths like `../side `), file/directory ancestor-path conflicts (`A/p` vs `B/p/child` committed & untracked + `p` vs `p2/child` control across `scan`, `watch --once`, live `watch`), unmerged local branches without checkouts in `watch` with `<common>/refs/heads` / `packed-refs` refresh and `< 1 ms` warm cached `claim-check`, live watch cache parity (`chmod +x`, `chmod u-x` owner execute bit on `0755` files, retargeted and unlinked tracked symlinks, `MM` staged-restored files, peer `git switch --detach`, excluded assets like `pkg/package-lock.json`/`.png`/`.tmp` under bare prefix claims, tracked file-to-directory replacement preserving ` D one` + `?? one/child`, tracked files matched by `.gitignore`, dynamic `.gitignore`/`.git/info/exclude`/external `core.excludesFile` unignore/re-ignore resync, dynamic `<common>/config`, `<common>/config.worktree`, and per-worktree `config.worktree` `core.filemode` resync (external `include.path` files outside `.git` require a fresh `scan` or watcher restart), and immediate post-`SIGTERM`/`SIGINT`/`SIGKILL` snapshot invalidation via `watcher_pid` liveness and clean signal shutdown), empty `--files` selector item refusal, `watch --repo missing --once --json` exit 2, non-Git refusal and flag hygiene, and the parallel in-process Git index status probe (`fast_status.blood`).
- Check #18 covers 99 peers, 2,048 unrelated paths, RSS below 512 MiB, tip grouping, qualified calls and Git scope. Default `claim-check` to `--from-git`. Explicit `--files` paths and prefixes override it. Compare active peers, preserve dirty edits and group identical clean tips. Keep `--include-stale`, `--fail-on-conflict`, JSON `coverage` (bsafe ScopeCoverage), evidence and MCP aliases aligned. Test `claim --hold` and `claim --release` across checkouts. Preserve the caller’s committed diff when filtering peers merged into the caller. Hold existing directories as prefixes even without a trailing slash. Both MCP claim names require explicit paths when `from_git` is false.
- In 1.8.0, `claim-check` probes status before counting clean landed peers and clean unmerged tips older than 14 days in `historical_skipped`. `--all` restores old unmerged tips. `--include-historical` also reports clean landed tip paths against the first parent, after live findings. Use `include_historical` in MCP. Keep dirty peers of all ages. Filter changed paths against claims and explicit source references before loading blobs. Check #13 covers 64 peers, historical_skipped, the 5-per-peer and 20-total warning limits, --verbose, --all and memory use. Preserve the same age and output rules in the watch cache and MCP.
- Use `git_cmd` for object queries so shims can route `merge-base` and `rev-parse`. Only `git_path_cmd` adds `-c core.quotepath=false`. Keep the watch heartbeat valid for unrelated text when lockfiles, generated files or binaries are skipped. Send claims for those paths to live discovery, including binaries detected from content.
- Send `<= 32 KB`, then drain `stdout` before writing the next batch when feeding `git cat-file --batch` or `git diff-tree --stdin` to avoid `64 KB` pipe deadlocks on macOS and Linux. Preserve `~20 ms` live `--repo` (`0.12 ms` cached `--alerts-dir`) `claim-check` latency.
- Kill switch: `BDIFF_OFF=1` or its alias `BDIFF_LIVE_OFF=1` stops `claim-check` (exit `0`; empty stdout in text mode, valid JSON with `"disabled":true` under `--json`) and MCP only. It does NOT stop `scan`.
- A clean text `claim-check` keeps stdout empty and prints one verdict line on stderr. It never calls a secret path clear.
- `claim-check` exits `0` by default or `1` for conflicts with `--fail-on-conflict`, but exits `2` with a reason (`error` in `--json`, `isError` over MCP) when the specified repository is missing or git cannot scan it. Never turn "could not check" into "0 conflicts".
- `scan` skips worktrees idle for 7 days and clean merged peers. Claims retain dirty edits at every age. `--active-only` states that default (and undoes an earlier `--include-stale`); `--include-stale` checks everything and `--max-age DAYS` changes the limit.
- Check #14 covers 120 lanes, uncapped scoped claims, missing text, per-lane overlap warnings and packed refs. Keep the 1,500-blob and 512-pair large-scan budgets.
- Check #15 covers linked roots, hunk locations, shared watch blobs, event deduplication and cache invalidation. Claims and train ordering require a recent heartbeat, matching base, common Git directory and worktree registry. Stop advertising snapshots on watcher exit.
- Checks #16 and #17 cover nested untracked files, binary paths, dirty merged lanes, partial errors, MCP aliases and CLI diagnostics. Keep matches when a peer is unreadable and exit 2. Reserve usage hints for bad arguments.
- Telemetry: `main` records one `btelemetry` event per finished call and counts stdout in `CountedStdio`, so write stdout only through `std.sys.Stdio`. Add a new subcommand to `telemetry_cmd` as a constant and never pass arguments as labels. `cli_telemetry_bdiff_live` checks the release binary. The shared log may also contain `bshim` and `bgit` child events.
- Never touch `logo/` or `LICENSE`. Stay 100% public-repo safe: zero personal local paths, private IPs, client names, or secrets.

Build with `blood build --release -o bdiff-live` before the release test run. The `cli_contract_bdiff_live` test exercises that binary when present. It checks `--help` and an unknown flag on every subcommand.
