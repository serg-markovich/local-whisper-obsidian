# PLAN — local-whisper-obsidian

## Goal

Local voice → text → Obsidian note pipeline: faster-whisper on CPU, no cloud, no API keys, no subscriptions. Voice memos sync into a folder; the service transcribes them into structured Markdown notes.

## Status

PROTOTYPE (v0.5.0) — the core pipeline, install flow, and Docker deployment work; macOS remains unverified and test coverage is narrow.

## Next steps

- [ ] Verify and finish the macOS path (fswatch; systemd commands do not apply there — the Makefile uses nohup + a PID file).
- [ ] Extend test coverage (narrow, per the README).
- [ ] TODO: extract remaining steps from `CONTEXT.md`.

## Not now

- GPU support — not supported by design (CTranslate2 CPU).
- New audio formats beyond the supported set (.m4a/.mp3/.wav/.ogg/.opus/.webm/.flac).

## Open questions

- Is the Docker variant a priority relative to the systemd user unit?

## Links

- [AGENTS.md](../AGENTS.md), [CONTEXT.md](../CONTEXT.md), [docs/unraid.md](../docs/unraid.md), [CONTRIBUTING.md](../CONTRIBUTING.md)
- Related: `../whisper-ollama-enricher/` (consumes its transcripts); `../_hub/context/`.
