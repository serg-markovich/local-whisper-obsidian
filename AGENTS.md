# local-whisper-obsidian — agent rules

Public repo. Voice memo → faster-whisper (CPU, local) → Markdown note in an Obsidian vault.
One Python module (`src/transcribe.py`) + three Bash watchers; no framework, no DB, no packaging.

## Never
- Never change the note frontmatter (`date`, `type`, `source`, `status`, `language`, `audio`, `tags`) without updating `build_note`, tests, and README together — it is a public contract for Obsidian.
- Never change idempotency: `<stem>.md` next to the audio is the only "already processed" signal.
- Never change CLI exit codes (`1` file not found, `2` transcription error) without updating tests and docs.
- Never import `faster_whisper` at module level: tests and imports must not load the model.
- Never let a single failed file crash a watcher loop: log and continue.
- Do not add `pyproject.toml`, frameworks, a DB, or GPU support without asking.

## Commands
- Verify (lint + tests; creates `.venv` from `requirements-dev.txt` on first run): `make verify`
- Single file: `python src/transcribe.py path/to/voice.m4a --model small --language auto`
- `make install` changes the system (sudo apt, venv, systemd user unit): run only when asked.
- `make test` / `make lint` use the installed venv and need a prior `make install`; agents use `make verify`.

## Where things live
- `src/transcribe.py` — all logic: lazy model (`Transcriber`), `build_note`, `process_file`, CLI `main`.
- `bin/watch-{linux,macos,docker}.sh` — event adapters only: config, path checks, startup scan, locks, call the CLI. No note logic here.
- `systemd/`, `docker/`, `Makefile` — packaging and lifecycle. Env vars: README configuration tables.

## Code conventions
- Python: type hints on public functions, stdlib `logging` to stdout, explicit `encoding="utf-8"`.
- Shell: `set -euo pipefail`, quote variables, exit early on missing config or paths.
- New audio format → update `SUPPORTED_EXTENSIONS` in `src/transcribe.py` **and** the regex in all three watchers.
- Watcher env contract: `WHISPER_SRC`, `WHISPER_ENV`, `MODEL`, `LANGUAGE`, `SCAN_PATHS` (optional `WHISPER_CONFIG`); a fresh `make install` must work without manual env setup.
- macOS paths are untested by the author: mark macOS changes as needing verification on real macOS.

## Done means
- `make verify` passes.

## Context
`CONTEXT.md` is read at session start (see Workspace baseline). Key sections:
- §Now / §Next — current state and next steps
- §Decisions — do not reverse without asking

## Workspace baseline
- Docs and commits in English. Conventional Commits (`feat:`, `fix:`, `docs:`, `ci:`, `chore:`).
- Never read, print, or commit `.env`, keys, or tokens.
- Small, scoped changes; do not refactor unrelated code.
- Behavior change → add or update a test where the repo has tests; user-visible change → update docs.
- Do not push, merge, tag, or release unless asked. Cloud/remote session: work on a branch, open a PR.
- Session: start by reading this repo's `CONTEXT.md` §Now / §Next, even for a concrete task. At the end, if state
  changed, update §Now / §Next and propose deleting finished items; delete only after the owner confirms.
