# local-whisper-obsidian — context

## Now (2026-12-08)
PROTOTYPE v0.5.0. Core pipeline, native install (systemd user unit), and Docker work.
macOS path is unverified; test coverage is narrow (`build_note`, `process_file`).

## Next
- [ ] Model is reloaded for every file: the watcher spawns a new Python process per file. Consider a long-running worker.
- [ ] Startup scan is not recursive (`find -maxdepth 1`) while live watching is: files in subfolders that arrived during downtime are skipped.
- [ ] macOS: `wait_for_stable` can loop forever if the file is deleted mid-wait (`stat` → `-1`); verify fswatch filters on real macOS.

## Not now
- GPU support (CTranslate2 CPU by design).
- New audio formats beyond `.m4a .mp3 .wav .ogg .opus .webm .flac`.

## Open questions
- Is the Docker variant a priority relative to the systemd user unit?

## Decisions
- No retry queue: failures are only logged; no `.md` is written, so the file is retried on the next startup scan.
- Version lives in git tags + `CHANGELOG.md` only.

## Related
- Consumer of the transcripts: `whisper-ollama-enricher` (separate repo).
