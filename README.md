<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/wordmark-dark.svg">
  <img src="logo/wordmark-light.svg" alt="bdiff-live" height="56">
</picture>

## Version 1.8.0

For a bprep pipeline, run `bdiff-live claim-check --files src/ --handle`.
This writes one `bsafe.handle.HandleEnvelope` of kind `diff` to stdout.
Decode it with `bsafe.handle.decode_envelope`. The JSON payload reports
`version`, `disabled`, `error`, `files_checked`, `excluded_files` (fenced paths),
`historical_skipped` and `total_warnings`. The receipt hashes checkout and claim
identifiers. It omits file names, branch names and diagnostic text.

`ok` requires a nonempty check with no errors, fenced paths or warnings.
A disabled check still exits 0. Conflicts exit 1 only with `--fail-on-conflict`.
An incomplete scan exits 2. `--handle` takes precedence over `--json`.
Use `--json` alone for full details. This release pins `bsafe` and `btelemetry` 0.4.0.

Use `claim-check` with no files for the default `--from-git` scope. It includes committed branch changes since the merge base, staged and unstaged changes, and untracked files. Repeat `--files` (or pass comma-separated paths) to override inference with files or directory prefixes. Path matching uses exact `/` boundaries in both directions, so `--files src` matches peer changes under `src/` even when `src/` exists only on a peer, and never falsely matches `src2/` or `src_other.txt`.

```sh
bdiff-live claim-check --json
bdiff-live claim-check --files src/ --files README.md --fail-on-conflict
bdiff-live claim --hold --files src/
bdiff-live claim --release
```

A hold replaces this checkout’s advisory lease for 30 minutes. Both `claim --hold --files src` and `claim --hold --files src/` reserve `src` and future files such as `src/new.txt` using exact `/` boundaries, even before `src` exists on disk. Release removes it. Other checkouts see `CLAIM_HELD` until release or expiry. Git status remains independent of leases. `claim-check` and `scan` exit 0 by default, 1 for findings with `--fail-on-conflict`, and 2 for an incomplete check or invalid arguments.

Live checks prefer registered worktrees and include recent unmerged local branches without a checkout. Dirty worktrees stay distinct. Clean peers at the same tip share one result with `peer_count`. Claims compare the caller with each peer. Use `scan` for all pairs. Text conflicts rank above file overlaps. For common names such as `main`, `run` and `Refused`, require a matching import or qualified reference. JSON `evidence` carries the local source line. A source-free remote manifest supplies only the file, line and call shape, so common names are suppressed there.

JSON reports include `elapsed_ms`, `cache_age_ms`, `cache_hits`, `stale_peer_count`, `severity` and `omitted_count`. The `coverage` object records `requested_scope`, `effective_scope`, `scanned`, `excluded`, `omitted` and `partial_reason`. Claims count path selectors and omitted warnings. Scans count peers. The effective claim scope lists safe paths. The shared Git directory holds leases in `bdiff-live-claims` and disposable object metadata in `bdiff-live-v170`. Ancestry uses base and tip IDs. Filtered path lists also depend on the requested paths and consumer content. Working-tree changes are always probed on live runs.

Use `bdiff-live claim-check --files AGENTS.md` before splitting work. `claim-check`, `scan` and `export-active` use the current directory unless you set `--repo`. Scan totals include active, stale, clean, branch-filtered and unavailable worktrees. Unavailable includes bare, prunable and missing checkouts.

If Git cannot read a peer, `scan`, `claim-check` and `export-active` exit 2 and identify the peer. A missing `.git` marker counts as unavailable. Permission errors do not.

Use `bdiff-live COMMAND --help` for usage. Invalid flags, repeated single-value options and missing inputs such as `alerts --repo` without a path exit 2 with the relevant help command.

bdiff-live compares the git worktrees of one repository and reports the changes that will break each other, before anyone merges. It is a single native [Blood](https://blood-lang.org) binary and only reads your worktrees.

Run `scan` for a single check, or leave `watch` running and let agents ask before they edit a file.

| Command | What it does |
|---|---|
| `scan` | Checks the active worktrees once. It skips worktrees idle for 7 days and clean merged peers. Claims retain dirty edits at every age. `--active-only` states that default, `--include-stale` checks everything and `--max-age DAYS` changes the limit. |
| `watch` | Keeps checking as files change and prints the shared alerts directory first. Override it with `--alerts-dir`. |
| `alerts` | Reads that folder. Filter with `--branch` or `--worktree`. Unknown branches get a note on stderr. |
| `claim-check` | Tells an agent whether another lane already touches the files it wants to edit. |
| `train-order` | Suggests an order for merging the branches. [bmerge](https://github.com/vilmerfrost/bmerge) can read its `--json` output. |
| `mcp` | Offers the same checks to any MCP client. |

## What git misses

Lane 1 adds a required argument to `charge()`. Lane 2 writes a new call to the old version, in a different file. `git merge-tree` merges the two without a conflict, and the result is broken. The scan names both lines (output trimmed):

```console
$ bdiff-live scan --repo .
[SEMANTIC_BREAK] (signature) lane-1 app/billing.py:1 <-> lane-2 app/worker.py:5
  A (lane-1): charge(user_id, amount) (2 args) -> charge(user_id, amount, currency) (3 args)
  B (lane-2): charge(7, 100)
```

| Alert | One lane | The other lane |
|---|---|---|
| `FILE_OVERLAP` | modifies a claimed file | needs a path check, including binary or unavailable text |
| `TEXT_CONFLICT` | edits some lines | edits the same lines, committed or not |
| `SEMANTIC_BREAK` | removes a function or changes its arguments | still calls the old one |
| `FLAG_BREAK` | removes a CLI flag or an export | still uses it |
| `SCHEMA_BREAK` | removes a SQL column, field or key | still reads it |
| `MANIFEST_CONTENTION` | edits an entry in a shared config file | edits the same entry |

It reads Python, Blood, TypeScript, JavaScript, SQL, TOML, JSON and TSV. Files that look like secrets, such as `.env` and `*.pem`, are never opened.

## Before an agent edits a file

By default, `claim-check` checks dirty worktrees and clean peers with unmerged commits from the last 14 days. The window uses the tip’s commit time. A fresh checkout of an old tip stays quiet. Staged, unstaged and untracked changes count at any age. A missing timestamp keeps the peer in scope.

The `historical_skipped` count includes clean peers already in the base or claiming branch (`--branch`, otherwise `HEAD`) and clean unmerged peers outside the window. An explicit `--base` selects the sole comparison target. Dirty changes on a landed branch are compared with its own tip. A `TEXT_CONFLICT` shows both file names and line numbers and takes priority when the warning list fills up.

Use `--all` for older unmerged tips. `--include-stale` aliases `--include-historical` on claims. Use `--include-historical` for those tips plus paths changed by each clean landed peer’s tip commit relative to its first parent. This runs a live check and labels landed paths `HISTORICAL_OVERLAP` after current findings. It does not replay the branch’s entire history. Repository-wide `scan` keeps its own age rules and accepts `--include-stale`.

```sh
bdiff-live claim-check --files src/api.py --json
bdiff-live claim-check --files src/api.py --include-historical --verbose
```

Each peer gets one file warning per claimed path. Distinct contract changes count separately. Text and JSON show up to 5 warnings per peer and 20 overall. JSON includes `historical_skipped`, `total_warnings`, `shown_warnings` and `truncated`. When the list is truncated, the hint explains how to see the rest. Use `--verbose` to remove both display limits. The MCP tool accepts the booleans `all`, `include_historical` and `verbose`.

Live claims filter Git status and changed paths before reading peer files. They check the named paths and explicit imports or file references in claimed source. Use `scan` for repository-wide checks such as a schema change in a migration whose filename the consumer never mentions.

`claim-check` infers the caller in both main and linked checkouts. It uses the caller’s committed and local edits for three-way comparisons and never lists the caller as a peer. Without `--base`, it skips clean peer tips already merged into the caller. Use `--branch` to override it. An absolute path can point into any worktree of this repository. A relative path uses the caller’s subfolder if the file exists there and is absent at the root.

`watch`, `alerts`, `claim-check`, `train-order` and MCP share a default directory under `TMPDIR` (or `/tmp`) keyed by the common Git directory. Run `bdiff-live watch` and use `bdiff-live alerts --branch NAME` from another checkout. The first watch line includes the directory, under `alerts_dir` for JSON. A custom directory needs the same override on readers.

The watcher tracks registered worktrees as well as unmerged local branches without checkouts, and refreshes when the base, worktree registry, Git excludes, repository Git config (`<common>/config`, `<common>/config.worktree`, per-worktree `config.worktree`, and `[include]` / `[includeIf ...]` `path = ...` files referenced from them up to depth 4), or local branch refs (`refs/heads` / `packed-refs`) change. Both `scan` and `watch` detect file/directory ancestor-path conflicts (for example file `p` vs directory path `p/child`, normalized case-insensitively when `core.ignorecase` is true) on exact `/` boundaries. Claims and train ordering scan live if the snapshot is incomplete, belongs to another repository, has a different base, sees updated branch refs, or lacks a heartbeat within five seconds. `watch --once` leaves a snapshot for `alerts` only. Claims also scan live for lockfiles, binary, generated, oversized and ignored targets. A watch snapshot can still answer unrelated text claims when a peer changes only lockfiles, generated files or binary assets. Each event records the alert count. Unchanged alerts are omitted from `events.jsonl`.

MCP defaults `repo` to the server working directory. `bdiff_live_claim_check` and `bdiff_live_scan` alias `bdiff_claim_check` and `bdiff_scan`. Both claim tools infer omitted paths by default. With `from_git: false`, supply `files`, `paths`, `path` or `file`. Missing paths in that mode and explicitly empty inputs return `isError`. Both tools accept `include_stale`, `merge_remote` and `fail_on_conflict` (sets `isError` on findings). Local file overlaps show the peer directory, commit state and available line ranges. A zero line means that no location is known.

```console
$ bdiff-live claim-check --repo . --branch feature --files main.blood
bdiff-live heads-up: [FILE_OVERLAP] main already modifies claimed main.blood (uncommitted, lines 40-52, in /path/to/checkout)
```

This took about 20 ms on a small repository, or about 0.12 ms with `--alerts-dir` and a running `watch`. Warnings exit 0 unless `--fail-on-conflict` is set. Without a match, stdout stays empty for hooks and one `clear` line goes to stderr. If the specified repository is missing or git can't scan it, `claim-check` prints the reason and exits with 2, since "could not check" is not the same as "no conflicts".

`BDIFF_OFF=1` or `BDIFF_LIVE_OFF=1` turns `claim-check` and `mcp` off. `claim-check --json` then prints valid JSON with `"disabled":true` and exits with 0. `scan` still runs.

## Scan benchmarks

Median of 25 rounds on an Apple M5 that was also running other work. The test repository has 200 Python files, and each lane has one committed change. `merge-tree` runs `git merge-tree` once for every pair of lanes. Shorter bars are better. Each panel uses its own scale.

<!-- picture -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/numbers-dark.svg">
  <img src="docs/numbers-light.svg" alt="4 lanes, 6 pairs: git merge-tree 51 ms, bdiff-live 65 ms. 8 lanes, 28 pairs: bdiff-live 89 ms, git merge-tree 248 ms. 16 lanes, 120 pairs: bdiff-live 160 ms, git merge-tree 1.24 s." width="760">
</picture>
<!-- end picture -->

Git was faster with 4 lanes. Each repository held two breaks: bdiff-live found both, and `git merge-tree` found the text conflict only. The 16-lane scan peaked at 8.8 MB of memory.

Very large setups are still slow: a real repository with 144 worktrees took 4 to 12 seconds, most of it in `git status`. [All measurements](STATUS.md#anonymized-benchmarks-macos-release-build)

## Compare active lanes across hosts

```sh
bdiff-live export-active --repo . --base main --host east --json > /tmp/east.json
# Copy the JSON to the other machine, then run these there.
bdiff-live scan --repo . --merge-remote /tmp/east.json --json
bdiff-live claim-check --repo . --files src/api.py --merge-remote /tmp/east.json --json
```

Repeat `--merge-remote` for more hosts. Use distinct host labels and the same base ref. The default label is the short hostname with unsafe characters replaced. The export contains active lanes, branch and commit IDs, relative paths, contract and call metadata, migration targets and changed keys with value fingerprints. It excludes fenced files, file bodies and worktree directories. A manifest must fit below 50 KB. Use `--branches` to narrow a large export. Invalid, duplicate or incompatible remote lanes fail the scan.

Remote lanes use `host:lane` labels. Shared remote paths generate `FILE_OVERLAP`. Only local pairs have enough source for a three-way merge. The scanner compares exported signatures against calls in either direction. A remote claim requires a live repository and bypasses the alerts cache.

`MIGRATION_COLLISION` reports a shared 14-digit prefix on new SQL migrations or changes to the same table in ALTER, DROP or CREATE TABLE statements, including `TEMPORARY`, `UNLOGGED` and `IF [NOT] EXISTS` forms and every table of a `DROP TABLE a, b` list. A backslash before a quote ends a string in some databases and not in others, so such files are read both ways. `MANIFEST_CONTENTION` compares changed keys with different resulting values in the same file, including the scanned repository’s ci/gate.toml, `ci/gate-inputs.d/*.toml`, `pyproject.toml`, `package.json` scripts and dependencies, and `package.blood` fields and named dependencies.

The release gate is `./bdiff-live torture-check --all` (`20/20`, `88/88` unit and integration tests; ~20–25 s on macOS Apple Silicon). It creates its own Git fixtures and can run from outside a repository.

## Build

```sh
blood check && blood lint && BLOOD_NO_VERDICT_CACHE=1 blood test              # needs Blood 0.0.28 and git
blood build --release -o bdiff-live    # makes ./bdiff-live, ~3.5 MB
```

Run `./bdiff-live scan --repo PATH`. Add `--base BRANCH` if your lanes do not start from `main`, and `--json` for scripts. By default a scan that finds breaks exits with 0, so scripts should read `alerts` in the compact JSON. If one peer is unreadable, `scan` and `claim-check` retain the other results, name the peer in `error` and exit 2. A vanished checkout counts as unavailable.

Discovery includes nested untracked files. A scan fetches up to 1,500 Git blobs. Above 32 active lanes it checks up to 512 version pairs across the scan. Unchecked pairs get path warnings. Missing text cannot establish a contract removal. Scoped live claims load every relevant version.

## Local usage log

Each finished call appends one JSON line to `~/.cache/bloodtools/telemetry.jsonl` through [btelemetry](https://github.com/vilmerfrost/btelemetry): the subcommand, the repository folder name, duration, peak memory, stdout bytes and exit code. It never records arguments, paths or output, and nothing leaves the machine. `watch` and `mcp` add their line when they exit. Set `BLOODTOOLS_TELEMETRY=0` to turn it off, or `BLOODTOOLS_TELEMETRY_FILE=PATH` to move it.

[Design](DESIGN.md) · [Plan](PLAN.md) · [Status](STATUS.md)

## License

[MIT](LICENSE)
