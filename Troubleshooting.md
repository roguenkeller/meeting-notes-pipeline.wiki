# Troubleshooting

Start here:

```bash
tail -50 ~/Library/Logs/notes-sync.log
```

---

### Nothing happens; the log is empty

The agent is not loaded.

```bash
launchctl list | grep notes-sync
```

If it is absent, re-run `./install.sh ~/notes`. Note that a `StartInterval` agent
only fires while you are logged in — it is not a cron daemon.

### `faster-whisper isn't installed yet`, but you installed it

launchd runs with a minimal environment and may resolve a different `python3`
than your shell does.

```bash
which python3
```

Then hard-code that path in `scripts/sync_notes.sh`:

```bash
PYTHON="/opt/homebrew/bin/python3"
```

### `ffmpeg couldn't read <file>; skipping`

The file stays in the inbox on purpose so nothing is lost. Usually a partial
copy — the memo was still being written when the agent fired, and it will be
picked up on the next tick. If it persists across several runs the file is
genuinely corrupt; convert it by hand and drop the result back in.

### `!! PUSH FAILED - committed locally but not on GitHub`

The transcript is safe; it is committed. This is auth or network.

```bash
git -C ~/notes push
```

If SSH is the problem, see [Authentication](Authentication) — a passphrase-locked
key is the usual cause, because a background job cannot answer the prompt. Once
fixed, the backlog pushes itself on the next run: the script retries unpushed
commits even when nothing new has been transcribed.

### Transcripts land in `misc/`

The title did not parse. See [Naming Convention](Naming-Convention). The
separator must be exactly ` - ` and the date `YYYY-MM-DD`.

### Transcription is slow, or inaccurate

Trade one for the other with `WHISPER_MODEL`. See [Configuration](Configuration).

### A memo was transcribed twice

It should not be — processed audio moves to `VoiceMemoInbox/_archive`. If a file
is back in the inbox, something re-copied it there.

### The audio got committed to git

Stop and fix this before pushing. The notes repo's `.gitignore` must contain
`VoiceMemoInbox/` and the audio extensions — copy `templates/notes-repo.gitignore`
over it. If audio was already pushed, removing it from history is a rewrite, not
a delete; treat it as a leak.

---

## Testing a change safely

Use a throwaway label and a local bare remote, so nothing real is touched:

```bash
LABEL=com.notes-sync-e2etest LOG_FILE=/tmp/e2e/test.log ./install.sh /tmp/e2e/notes
```

```bash
LABEL=com.notes-sync-e2etest ./uninstall.sh
```

**Always pass a throwaway `LABEL`.** The default is the label a real install
uses, so testing without it unloads the working agent.
