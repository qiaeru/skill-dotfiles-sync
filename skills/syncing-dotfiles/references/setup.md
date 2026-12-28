# Setting up a machine

Once the source repo exists, any Claude Code session that starts or ends on this machine syncs. Both procedures therefore create `dotfiles-sync.hold` in the source repo's `.git` as soon as there is one, and remove it last. To resume a setup left on hold, start again at the review: step 5 for a first machine, step 4 for another one.

## Install chezmoi

Use the system's package manager (`winget install twpayne.chezmoi`, `brew install chezmoi`), or the official script into `~/.local/bin` where Linux has no recent package. Its age support is built in. If the command is not found afterward, open a new session. On Windows, the hook also needs the Git Bash of Git for Windows.

chezmoi 2.75 and later generate post-quantum keys (`age1pq1…`), which older versions refuse with "malformed recipient": with such a key, every machine needs 2.75 or later. An older `age1…` key works with every version, so there is no need to replace it.

## First machine

1. Install chezmoi.
2. Ask, in one go: the name of the private repo (suggest `dotfiles`), which domains to sync, and which folders hold the projects whose untracked files should travel. If `~/.gitconfig` holds values that must differ per machine, move them now ([git.md](git.md)). Then list what the first sync would take from those projects, a superset of the allow-list:

   ```bash
   for r in <folder>/*/; do
     git -C "$r" ls-files --others --exclude=node_modules -- ':(glob)**/CLAUDE.md' \
       ':(glob)**/CLAUDE.local.md' ':(glob)**/AGENTS.md' ':(glob)**/.mcp.json' ':(glob)**/.claude/**' ':(glob)**/.vscode/**' |
       sed "s|^|$r|"
   done
   ```

   Point out credentials (keys, tokens, service-account JSON) and generated files, and ask which stay local.
3. Generate the key with `chezmoi age-keygen -o ~/.config/chezmoi/key.txt`. Have the person store the content of `key.txt` in their password manager now: every other machine needs it, and without it the repo cannot be decrypted. It never goes into Git.
4. Write `~/.config/chezmoi/chezmoi.toml` (the same path on Windows), with the whole public key from the `# public key:` line of `key.txt`:

   ```toml
   encryption = "age"
   [age]
     identity = "~/.config/chezmoi/key.txt"
     recipient = "age1..."
   ```

5. Create the source repo. Git must not convert line endings in the ciphertext, hence the `.gitattributes`:

   ```bash
   chezmoi init
   src=$(chezmoi source-path)
   touch "$src/.git/dotfiles-sync.hold"
   git -C "$src" checkout -q -b main 2>/dev/null || true
   echo '* -text' > "$src/.gitattributes"
   git -C "$src" add .gitattributes && git -C "$src" commit -q -m "chore: init"
   ```

   Then write the answers of step 2. A home domain left out goes to `$src/.chezmoiignore` as its root (`.ssh`, or `.gitconfig` and `.config/git`). For VS Code or the GitHub CLI, see [vscode.md](vscode.md) and [github-cli.md](github-cli.md). A project file that stays local goes to `$src/.dotfiles-sync/projects/<name>/.chezmoiignore`, as a path relative to the project. The project folders go to `~/.config/dotfiles-sync/projects` ([projects.md](projects.md)).
6. Create the private remote. With `gh` authenticated: `gh repo create <name> --private --source "$src" --remote origin --push`. Otherwise have the person create an empty private repo, then add it as `origin` and run `git -C "$src" push -u origin main`. It must be private even though the files are encrypted, because file names, dates, and machine names are not.
7. Remove the hold and sync. Show the person the list of synced files (`chezmoi managed --include=files`, and `git -C "$src" ls-files .dotfiles-sync`) and ask whether any should stay local.

## Another machine

At the first sync, a local file that also exists in the repo but was never applied here wins, and replaces the repo's version on every machine. Files this machine lacks are only fetched. Hence the review before that sync.

1. Install chezmoi, in a version that accepts the key.
2. Have the person paste the content of `key.txt` from their password manager into `~/.config/chezmoi/key.txt`. Outside Windows, run `chmod 600` on it: chezmoi 2.74 and later refuse a key other users can read. Write the same `chezmoi.toml` as on the first machine.
3. Clone without applying, and hold the sync at once: `chezmoi init <repo-url> && touch "$(chezmoi source-path)/.git/dotfiles-sync.hold"`. Ask where this machine keeps its projects and write its own `~/.config/dotfiles-sync/projects` ([projects.md](projects.md)); the folders under `$src/.dotfiles-sync/projects` name the ones the repo already holds.
4. Show what would change: `chezmoi diff` on each home root the repo holds (`.claude`, `.gitconfig`, `.config/git`, `.ssh`), then the tree form of `diff` for VS Code, the GitHub CLI, and each project already cloned here. For each local file that differs, ask which version wins. A `~/.gitconfig` that differs only by machine-specific values is the case [git.md](git.md) solves, and for `settings.json` see [claude-code.md](claude-code.md). Back up the local files that will be replaced and say where the copies are.
5. If `chezmoi source-path ~/.ssh ~/.claude` names a folder without `private_`, run `chezmoi chattr +private` on that root, or the apply opens it to other users here. Then apply the repo versions the person chose, with `chezmoi apply <path>` or its tree form. A file left out keeps its local version, and the sync sends it to the other machines.
6. Remove the hold and sync. Files present only on this machine join the repo at that point.
