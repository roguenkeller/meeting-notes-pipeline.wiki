# How It Works

Two scripts and one scheduler. The scheduler runs the sync script every ten
minutes; the sync script runs the transcriber, then commits and pushes if
anything changed.

---

## The files

| File | Role |
|---|---|
| `scripts/transcribe_inbox.py` | Step 1. Transcribes and files new audio. Idempotent — skips anything already done. |
| `scripts/sync_notes.sh` | Step 2. Runs step 1, then commits and pushes **only if something changed**. |
| `launchd/com.notes-sync.plist.template` | Runs `sync_notes.sh` at login and every 10 minutes. |
| `install.sh` | Checks dependencies, renders the template with your real paths, loads the agent. |
| `uninstall.sh` | Unloads and removes the agent. Leaves your notes alone. |
| `templates/notes-repo.gitignore` | The `.gitignore` your private notes repo must use. |
| `SETUP-WITH-AI.md` | The copy-paste prompt for setting this up with an assistant. |

---

## Step 1 — transcribe_inbox.py

1. Scans the inbox for audio (`.m4a .mp3 .wav .aac .qta .mp4 .caf`).
2. Normalizes each file to 16 kHz mono WAV with `ffmpeg`. This is why ffmpeg is
   a dependency — Voice Memos containers are not what whisper wants.
3. Transcribes with faster-whisper on CPU, `int8` compute, English.
4. Parses the memo title into an account and a filename. See
   [Naming Convention](Naming-Convention).
5. Writes the transcript with a header, into a folder named for the account.
6. Moves the source audio into `VoiceMemoInbox/_archive`.

The archive move is what makes it idempotent — processed audio is no longer in
the inbox, so a second run finds nothing.

### The transcript header

```
# 2026-06-29 - Contoso - Discovery Call
Account: Contoso
Source: 2026-06-29 - Contoso - Discovery Call.m4a

<transcript text>
```

`Account:` and `Source:` make a directory of flat text files greppable, and let
you trace any transcript back to the recording still sitting in `_archive`.

---

## Step 2 — sync_notes.sh

1. Sets a `PATH` that includes Homebrew, because launchd starts with a minimal
   environment that finds neither `git` nor `python3` nor `ffmpeg`.
2. Runs the transcriber.
3. Exits early if `git status --porcelain` is empty — **but first** checks for
   commits that exist locally and not on the remote, and retries the push if it
   finds any. That is how a backlog stranded by an earlier failure recovers on
   its own once the cause is fixed.
4. Stages everything, and names the commit after the transcripts just added:
   `notes: add 2026-06-29 - Contoso - Discovery Call`. Falls back to a timestamp
   when nothing was added but something changed.
5. Pushes, and **checks whether the push succeeded**.

That last point is not decoration. An earlier version printed success
unconditionally, and days of failures went unnoticed behind it. If you modify
this script, keep the check.

---

## Scheduling

`install.sh` renders `launchd/com.notes-sync.plist.template` into
`~/Library/LaunchAgents/`, substituting the label, script path, interval, log
path, and notes-repo path, then loads it with `launchctl`.

`StartInterval` fires only while you are logged in. `RunAtLoad` makes it also run
once at login. Output goes to `~/Library/Logs/notes-sync.log` by default.
