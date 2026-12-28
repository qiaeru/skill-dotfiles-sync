# Troubleshooting

Claude Code shows nothing from a sync at the end of a session. A message given only once waits for the next session start, and the hook repeats the others as long as the cause lasts.

## Messages from the hook

- "chezmoi is not on the PATH this session got": Claude Code was started with a minimal PATH, as an app launched from the macOS Dock or some Linux desktops is. The hook already looks in `~/.local/bin`, `~/bin`, `/opt/homebrew/bin`, and `/usr/local/bin`; put a symlink to `chezmoi` in one of them.
- "Git could not log in to the remote without a prompt": the hook cannot type a passphrase or a password. Set up `ssh-add`, `gh auth setup-git`, or a credential helper until `git -C "$(chezmoi source-path)" fetch` works with no prompt, then sync.
- "chezmoi refuses the age key because other users can read it": run `chmod 600` on the `identity` file named in `~/.config/chezmoi/chezmoi.toml`, then sync.
- "could not add", or "could not capture local edits": run `chezmoi doctor`, then `chezmoi encrypt` on any file. "malformed recipient" means a post-quantum key (`age1pq1…`) and a chezmoi older than 2.75: upgrade it.
- "pull refused: the source repo has uncommitted changes": a change the hook does not own, such as a hand edit or another dotfile managed with chezmoi. Show `git -C "$src" status`, commit or discard with the person, then sync.
- "left out N new file(s) over 1 MB": age ciphertext does not delta-compress, so every edit of a large file stores a full copy in the repo. If the file should travel anyway, add it by hand, and it syncs from then on. The hook names each large file once per machine.
- "files changed here during the sync": nothing to fix. The hook kept the local edits and applies the pulled changes at the next sync; run one to have them now.
- "git commit failed": Git has no `user.name` or `user.email`, or a run cut short left `$src/.git/index.lock`. Delete that file only when no git process is running.

For any other error, run the sync with `bash -x` and read where it stops; `chezmoi doctor` checks the chezmoi side. When a sync does nothing at all, look for `$src/.git/dotfiles-sync.lock`: a run killed midway leaves it, and the hook clears it after five minutes.

## Lost or leaked key

A lost key leaves the repo unreadable, but every machine still holds its files in clear.

1. On one machine, generate a new key and update `chezmoi.toml` ([setup.md](setup.md), first machine, steps 3 and 4).
2. In the source repo, delete the source paths of the four home roots (`chezmoi source-path <root>` gives each), every `*.age` file under `.dotfiles-sync/` (keep the `.chezmoiignore` files), and `.chezmoiremove`. Commit and sync: everything in the allow-list is added again under the new key.
3. Add again the files that were added by hand, such as a private key.
4. Install the new key on the other machines.

After a leak, also rotate every secret a synced file holds, SSH private keys first (new key, public key replaced on GitHub and the servers): the old ciphertext stays in the Git history.
