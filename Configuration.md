# Configuration

## Runtime variables

Read by the scripts. `install.sh` bakes `NOTES_REPO` into the LaunchAgent.

| Variable | Default | Meaning |
|---|---|---|
| `NOTES_REPO` | parent of `scripts/` | Which notes repo to file into, commit, and push. |
| `WHISPER_MODEL` | `small.en` | `tiny.en`, `base.en`, `small.en`, `medium.en`. Bigger is more accurate and slower. |

The `NOTES_REPO` fallback — the parent of the `scripts/` folder — exists so the
original layout keeps working, where `scripts/` lived *inside* the notes repo. A
fresh install should keep the pipeline in its own clone and let `install.sh` set
the variable.

## Install-time knobs

Passed as environment variables to `install.sh`.

| Variable | Default | Meaning |
|---|---|---|
| `LABEL` | `com.notes-sync` | LaunchAgent label and plist filename. |
| `INTERVAL` | `600` | Seconds between runs. |
| `LOG_FILE` | `~/Library/Logs/notes-sync.log` | Where output goes. |

---

## Running two pipelines side by side

Work and personal, for example. Two clones, two labels, two notes repos:

```bash
LABEL=com.notes-sync-personal ./install.sh ~/personal-notes
```

Distinct labels are what keep them independent — same label means the second
install replaces the first.

---

## Choosing a whisper model

`small.en` is the balance point. `medium.en` is noticeably better and noticeably
slower on CPU; `tiny.en` is fast enough to feel instant and makes mistakes you
will notice in names and numbers.

The model downloads once, on first use, and is cached. Changing the model means
one more download.

```bash
WHISPER_MODEL=medium.en python3 scripts/transcribe_inbox.py
```
