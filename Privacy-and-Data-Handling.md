# Privacy and Data Handling

The notes repo holds real customer meeting content — names, pricing, roadmaps,
internal strategy. The tooling repo is public. Keeping those two facts compatible
is a standing requirement, not a preference.

---

## The rules

* **The notes repo is private. Always.** Never flip it, and never push
  transcripts to the tooling repo.
* **Raw audio is never committed.** `VoiceMemoInbox/` and every audio extension
  are gitignored by `templates/notes-repo.gitignore`. Verify before the first
  commit:

  ```bash
  git -C ~/notes status
  ```

* **Transcription is local.** faster-whisper runs on the machine. Swapping in a
  hosted transcription API changes the data-handling story completely — that is a
  decision to make deliberately, not a performance tweak.
* **The public repo carries no meeting content.** Not a transcript, not a
  fragment, not a real customer name, not an account folder listing. Examples in
  the documentation use fictional placeholders (Contoso, Northwind Traders),
  because a list of real customer names *is* the client list even with no content
  attached.

## Before committing to the public repo

```bash
git diff --cached
```

Confirm: no meeting content, no real customer names, no absolute paths
containing your username, no keys.

## What lives where

| | Repo | Visibility |
|---|---|---|
| Scripts, installer, docs | `meeting-notes-pipeline` | public |
| Transcripts, account folders | your notes repo | **private** |
| Raw audio | `VoiceMemoInbox/` on disk only | never committed |

`_archive` grows forever. It is gitignored, so it only costs disk. Prune it when
you care — but remember it is the only copy of the original recordings.
