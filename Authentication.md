# Authentication

The pipeline pushes over whatever remote the notes repo already has. It does
**not** call `gh`, and it does not care which `gh` account is active.

That is deliberate. An earlier version switched `gh` accounts on every run, and
that raced the other sync agents whenever two fired at the same time. Do not
reintroduce it.

---

## Multiple GitHub accounts on one Mac

Give each account its own key and host alias in `~/.ssh/config`:

```
Host github-work
    HostName github.com
    IdentityFile ~/.ssh/id_ed25519_gh_work

Host github-personal
    HostName github.com
    IdentityFile ~/.ssh/id_ed25519_gh_personal
```

Then point the notes repo at the alias rather than at `github.com`:

```bash
git -C ~/notes remote set-url origin git@github-work:YOU/notes.git
```

The right key is now chosen structurally, by which remote the repo uses, instead
of by whichever account happens to be logged in. Nothing about the pipeline has
to know which is which.

Verify the alias resolves and the key is accepted:

```bash
ssh -T git@github-work
```

It should greet you by username.

---

## The key must be unlocked without a prompt

This is the failure that wastes the most time, because it is silent.

A background `launchd` job has no terminal. If the SSH key has a passphrase and
is not in the agent, the push blocks on a prompt nobody can answer, and fails.
The transcripts still commit locally, so nothing is lost — but nothing reaches
GitHub either, and the only sign is a line in the log.

```bash
ssh-add --apple-use-keychain ~/.ssh/id_ed25519_gh_work
```

`--apple-use-keychain` stores the passphrase in the login keychain so the key is
available to background jobs after a reboot.

---

## HTTPS instead

HTTPS works. `install.sh` warns when it sees an HTTPS origin, because a stored
credential that expires produces the same silent failure as a locked key, and
the SSH alias approach is more predictable across two accounts. If you use
HTTPS, make sure the credential helper actually holds a token:

```bash
git config --show-origin --get-all credential.helper
```
