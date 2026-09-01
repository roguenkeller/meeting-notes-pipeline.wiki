# Meeting Notes Pipeline

Record a voice memo, name it, drop it in a folder. Ten minutes later the
transcript is a text file filed under the right account in your private notes
repo, committed and pushed.

Transcription runs locally with faster-whisper. No audio and no meeting content
leaves the machine.

**Setting it up?** The [README](https://github.com/roguenkeller/meeting-notes-pipeline)
is the execution guide — two paths, AI-assisted or DIY. This wiki is the detail
behind it.

---

## Pages

| Page | What it covers |
|---|---|
| [How It Works](How-It-Works) | The pipeline end to end, and what each file does |
| [Naming Convention](Naming-Convention) | The memo title format — the entire user interface |
| [Authentication](Authentication) | SSH host aliases, multiple GitHub accounts, why pushes fail silently |
| [Configuration](Configuration) | Every environment variable and install-time knob |
| [Troubleshooting](Troubleshooting) | Symptom to cause to fix |
| [Privacy and Data Handling](Privacy-and-Data-Handling) | What stays private, and how it is enforced |
| [Handoff Notes](Handoff-Notes) | What is not obvious from the code |

---

## The shape of it in one screen

```
   Voice Memos app
        │  name it "YYYY-MM-DD - Account - Description", drag it out
        ▼
   <notes-repo>/VoiceMemoInbox/          ← gitignored, raw audio
        │
        │  transcribe_inbox.py           ← every 10 min, via launchd
        │    • ffmpeg  → 16 kHz mono wav
        │    • faster-whisper → text     ← fully local
        │    • parse title → account + filename
        ▼
   <notes-repo>/contoso/2026-06-29 - Contoso - Discovery Call.txt
        │                       audio moves to VoiceMemoInbox/_archive
        │  sync_notes.sh
        ▼
   git add / commit / push  →  your private GitHub repo
```

## Requirements

macOS, because scheduling is `launchd`. Plus Homebrew, `ffmpeg`,
`faster-whisper`, git, and a private GitHub repo for the notes themselves.
