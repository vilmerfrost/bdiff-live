# AGENTS.md — `bdiff-live`

## Rule #1 — ALWAYS Run `blood guide` First
Before writing or editing Blood code, run:
- `blood guide` (core syntax, 5 laws, workflow)
- `blood guide std` (typed stdlib signatures)
- `blood guide packages`, `blood guide ffi`, `blood guide list` (all 16 compiler topics)

Never guess Rust, Zig, or Go syntax.

## Engineering Skill
Read `../bloodtools/skills/blood-engineering/SKILL.md` (or [bloodtools.bloodpkgs.org/docs/](https://bloodtools.bloodpkgs.org/docs/)) for the full Blood `0.0.25` engineering laws and shipping gate.

## Blood `0.0.25` Hard Laws
- Keep functions `<= 450` lines and trim unused `needs { ... }` effect rows (prevents cold `--release` OOM).
- Keep `provide { std.sys.Host }` strictly in `main.blood` and `test` blocks — never inside exported library functions.
- Run `blood check && blood lint && blood test` (`0` lint findings) after edits (auto-syncs disk).

## Dogfood Local `bloodtools` (Already on `PATH`)
- `bbrain index --db /tmp/bdiff-live.bbrain.db --repo . --json` then `bbrain query --db /tmp/bdiff-live.bbrain.db "<symbol or concept>" --json` for `< 5 ms` navigation
- `bcomp run -- blood test` to compress verbose test/build output before reading it
- `bsynth scan --repo . --json` for `< 100 ms` race/lock/crash hazard checks before commit
- `bdiff-live scan --repo . --base main --json` / `bdiff-live claim-check --files <paths> --repo . --json` to dogfood worktree collision checks
- `bloodtools doctor` to verify toolchain and installed suite health

## Repo-Specific Notes (`bdiff-live`)
- Run `./bdiff-live torture-check --all --json` (`9/9` torture checks) after worktree, contract, merge3, watch, or MCP edits.
- Chunk `stdin` writes `<= 32 KB` (or interleave I/O) when feeding `git cat-file --batch` on macOS to avoid `64 KB` Darwin pipe deadlocks.
- Never touch `logo/` or `LICENSE`. Stay 100% public-repo safe: zero personal local paths, private IPs, client names, or secrets.
