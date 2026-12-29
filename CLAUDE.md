# CLAUDE.md — `bdiff-live`

1. **Rule #1 (`blood guide` first):** Run `blood guide`, `blood guide std`, `blood guide packages`, `blood guide ffi`, and `blood guide list` BEFORE writing Blood code. Never guess Rust or Zig syntax.
2. **Read repo conventions:** Follow [AGENTS.md](AGENTS.md) and `../bloodtools/skills/blood-engineering/SKILL.md`.
3. **Dogfood local `bloodtools` on `PATH`:** Actively use `bbrain`, `bcomp run -- ...` (compresses by default even in non-TTY shells; `--raw`/`--verbatim` for raw), `bsynth scan --repo . --json`, `bdiff-live`, and `bloodtools doctor` during development.
4. **Blood `0.0.26` laws:** Keep new or edited functions `<= 450` lines with minimal `needs` (convention; only `btest`'s torture suite checks it mechanically, at `<= 500` lines for `fn`/`pub fn` in its own top-level files); keep `provide { std.sys.Host }` in `main.blood` and tests only; send `<= 32 KB` then drain `stdout` when feeding `git cat-file --batch`.
5. **Shipping gate:** Pass `blood check && blood lint && blood test` (`0` lint findings) and `./bdiff-live torture-check --all --json` (`13/13`). Zero PII/private paths. Never touch `logo/` or `LICENSE`.
- Check #12 keeps landed peers quiet and dirty or recently unmerged peers visible. Refresh on base changes and retain one file warning per peer and path plus distinct contract findings.
- Version 1.5.2 adds check #13 with 64 peers. Check status before skipping clean tips older than 14 days. Apply the path and import filter before loading blobs. `--all` restores older tips. `--verbose` removes the limits of 5 warnings per peer and 20 in total. Keep live, cached and MCP counts consistent.
- Check `export-active --json` and repeated `--merge-remote` in `scan` and `claim-check`. Keep exports below 50 KB and free of source text and fenced paths. Check #10 covers both directions, SQL targets and manifest keys. Check #11 covers the SQL DDL forms and string literals that could hide a statement.
