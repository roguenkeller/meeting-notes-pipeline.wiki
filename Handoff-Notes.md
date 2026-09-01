# Handoff Notes

Things worth knowing that are not obvious from reading the code.

### The naming convention is the entire user interface

There is no config file mapping accounts to folders. The folder *is* field two of
the memo title, slugified. A new account needs no setup. This is also why a typo
in the account name silently creates a new folder.

### `sync_notes.sh` is deliberately quiet when idle

It exits early when `git status --porcelain` is empty, so the log stays readable
across the ~144 runs a day the ten-minute interval produces. But it still checks
for unpushed commits before exiting, which is how a stranded backlog recovers
without anyone noticing it was stranded.

### Do not put `gh auth switch` back in

An earlier version switched `gh` accounts on every run. With more than one sync
agent on the machine, two firing at once raced each other. Authentication is now
structural, through an SSH host alias on the notes repo's remote. See
[Authentication](Authentication).

### Do not let the push result go unchecked

The script used to print "Pushed" unconditionally. Days of failures hid behind
that line. The `if git push; then ... else` is load-bearing.

### The transcript header is load-bearing if you ever index these

`Account:` and `Source:` make a flat directory of text files greppable and let
you trace a transcript back to its recording in `_archive`.

### Scripts must be committed executable

Git must record `install.sh`, `uninstall.sh`, `scripts/sync_notes.sh` and
`scripts/transcribe_inbox.py` as `100755`. A script committed `100644` fails with
permission denied for anyone running it the documented way, and the defect is
invisible on Windows, where the bit does not exist.

```bash
git ls-files -s | awk '$1=="100644"{print $4}' | while read -r f; do head -c2 "$f" | grep -q '^#!' && echo "NOT EXECUTABLE: $f"; done
```

Fix with `git update-index --chmod=+x <path>`, which works everywhere, rather
than `chmod`, which does nothing observable on Windows.

### `_archive` is the only copy of the original audio

Nothing backs it up. If the transcript is wrong and the audio is gone, the
meeting is gone.

### There is no CI, and no unit tests

Nothing here compiles, and a meaningful test needs a Mac with `ffmpeg`,
`faster-whisper` and `launchd`. Verification is the end-to-end run described in
[Troubleshooting](Troubleshooting) — always with a throwaway `LABEL`.
