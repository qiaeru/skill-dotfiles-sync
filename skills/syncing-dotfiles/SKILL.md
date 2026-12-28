---
name: syncing-dotfiles
description: Set up, repair, or explain the encrypted sync of dotfiles across machines through chezmoi (~/.claude, Git and SSH config, project files kept out of Git, VS Code and gh settings). Use when adding a machine or a project folder, fixing a sync conflict, syncing an SSH key, or excluding a file.
---

# Syncing dotfiles

The plugin's hook runs a sync when a session starts, and in the background when one ends. It captures local edits, additions, and deletions into the chezmoi source repo, encrypted with age, commits, pulls, applies, and pushes. It tells a local change from a pulled one by comparing each file with the last version chezmoi wrote on this machine. This skill covers what the hook cannot do alone.

The person may not know chezmoi or age. Run the commands yourself, say in a sentence what each step does, and stop to ask only where the choice is theirs: the repo name, which version of a file wins, what to exclude, whether a private key syncs.

Read the matching reference before acting:

- [references/setup.md](references/setup.md): the first machine, another machine, or a setup left unfinished ("on hold");
- [references/conflict.md](references/conflict.md): "the same file changed on two machines";
- [references/troubleshooting.md](references/troubleshooting.md): any other message from the hook, a lost or leaked key;
- [references/claude-code.md](references/claude-code.md), [references/git.md](references/git.md), [references/ssh.md](references/ssh.md), [references/projects.md](references/projects.md), [references/vscode.md](references/vscode.md), [references/github-cli.md](references/github-cli.md): a file of that domain.

## Sync by hand

```bash
bash "${CLAUDE_PLUGIN_ROOT}/hooks/sync.sh"
```

"Sync" in the references means this command. It prints nothing when there is nothing to report, otherwise one line of JSON. Never use `chezmoi update` or a bare `chezmoi apply` instead: they overwrite local edits the hook has not captured yet, and skip the projects, VS Code, and gh.

## Check the state first

```bash
command -v chezmoi git gh
src=$(chezmoi source-path) && git -C "$src" status -sb && ls "$src/.git" | grep dotfiles-sync
chezmoi managed --include=files | grep -E '^\.(claude|gitconfig|config/git|ssh)' | head -20
ls "$src/.dotfiles-sync/projects"; cat ~/.config/dotfiles-sync/projects
```

No chezmoi, or a source repo with none of these files, means a first setup. `dotfiles-sync.hold` means a setup to resume. A branch ahead of or behind `origin` means a sync that could not finish.

## What syncs

New files are picked up from this allow-list only, so a sensitive file a tool adds later is missed, not leaked:

| Domain | Picked up automatically |
| --- | --- |
| Claude Code | in `~/.claude`: `settings.json`, `keybindings.json`, every top-level `*.md`, `statusline*`, and every file under `skills/`, `agents/`, `commands/`, `hooks/`, `rules/`, `output-styles/`, `workflows/`, `agent-memory/`, `themes/` |
| Git | `~/.gitconfig`, `~/.config/git/config`, `~/.config/git/ignore`, `~/.config/git/attributes` |
| SSH | `~/.ssh/config`, every file under `~/.ssh/config.d/`, `~/.ssh/*.pub` |
| Projects | at any depth and only when the project's Git does not track them: `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, `.mcp.json`, `.claude/settings.json`, `.claude/settings.local.json`, every file under `.claude/` `skills/`, `agents/`, `commands/`, `hooks/`, `rules/`, `output-styles/`, `workflows/`, `agent-memory/`, `agent-memory-local/`, and `.vscode/` `settings.json`, `launch.json`, `tasks.json`, `extensions.json`, `*.code-snippets` |
| VS Code | `settings.json`, `keybindings.json`, every file under `snippets/`, and the installed extensions |
| GitHub CLI | `config.yml`, never `hosts.yml` |

Skipped everywhere: `.credentials.json`, `credentials.json`, `.env`, `.env.*`, `__pycache__/`, `.git/`, `node_modules/`, `.venv/`, `.DS_Store`, `Thumbs.db`, `*.swp`, `*~`, symlinks, `~/.claude/skills/synced/`, `~/.claude/skills/.trash/`, new files over 1 MB, and what the plain glob lines of `.chezmoiignore` match.

Any other file under `~/.claude`, `~/.config/git`, or `~/.ssh` (a private key, `known_hosts`) syncs once added by hand with `chezmoi add --encrypt <path>`; from then on, the hook carries its edits and its deletion. The hook never touches dotfiles outside these folders, such as a `.bashrc` in the same chezmoi repo, which stay managed with plain chezmoi.

## Trees

Projects, VS Code, and the GitHub CLI sit at different paths on each machine, so each is a chezmoi source of its own inside the source repo: `.dotfiles-sync/projects/<folder name>/`, `.dotfiles-sync/vscode/`, `.dotfiles-sync/gh/`. A chezmoi command on one of their files needs both paths, which the references call the tree form:

```bash
chezmoi --source "$src/.dotfiles-sync/<tree>" --destination "<folder on this machine>" <command>
```

## Keep a file out of the sync

- Deleting a synced file deletes it on every machine at their next sync. Say so before deleting one.
- To keep a file local on every machine, run `chezmoi forget --force <path>`, which leaves the disk alone, then add the path relative to the home folder to `$src/.chezmoiignore` (globs allowed, or a whole root such as `.ssh`), and sync. Keep that order: chezmoi refuses to forget a path it already ignores. In a tree, use the tree form of `forget` and that tree's own `.chezmoiignore`, with paths relative to its folder. If another machine may hold unsynced edits to the file, sync there first, or it ends up in conflict.
- A file whose content must differ per machine becomes a template: `chezmoi chattr +template <path>`, then `chezmoi edit <path>` with `{{ if eq .chezmoi.os "windows" }}` blocks. The hook no longer captures edits to it, so later changes go through `chezmoi edit` and a sync. For Git, prefer the include in [references/git.md](references/git.md).
- `/plugin disable dotfiles-sync` pauses the sync and leaves the files where they are.
