# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/2.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.5.0] - 2026-12-28

### Fixed

- The sync at the end of a session now completes, in a background process. Claude Code used to cut it short after 1.5 seconds, and the lock it left could make the next session skip its own sync.
- A session that starts while the previous one is still syncing waits for it, up to ten seconds, and shows what that sync had to say.
- A file edited while a sync runs is no longer overwritten. The pulled changes wait for the next sync.
- The skill's steps to keep a synced file local ran in an order chezmoi refuses: the file was ignored first, then could no longer be forgotten, and stayed in the repo. It is now forgotten first.
- The skill's description was not valid YAML for a strict parser.

### Added

- A project's `.claude/workflows/`, `.claude/agent-memory/`, and `.claude/agent-memory-local/` folders now sync when the project's Git does not track them.
- When a sync at session start brings files, Claude Code reloads its skills, so a skill added on another machine can be used right away.
- The skill covers the post-quantum age keys that chezmoi 2.75 generates: with such a key, every machine needs 2.75 or later. Existing keys keep working.

### Changed

- `SKILL.md` is less than a third of its former length. The setup, conflict, and troubleshooting procedures moved to `references/`, and general Git and SSH advice was cut.

## [1.4.2] - 2026-12-08

### Fixed

- Dropping a project from the sync, as the skill described it, did not hold while a machine still listed a clone of it: deleting the project's folder from the source repo was not enough, since that machine added the files back at its next sync. The skill now leaves a `.chezmoiignore` holding `*` in that folder, or has each machine take the project off its list.

### Changed

- With nothing changed in the VS Code or GitHub CLI folder, the sync skips its chezmoi calls for that folder, as it already did for projects, and it starts fewer processes overall. A folder holding a file added by hand is still checked at every sync.

## [1.4.1] - 2026-12-04

### Fixed

- When chezmoi 2.74 or later refuses an age key that other users can read, which it does outside Windows, the sync now says so and gives the `chmod 600` fix. It used to point to `chezmoi doctor`. The skill also sets those permissions when it restores the key on a new machine, where a pasted key got 644.

## [1.4.0] - 2026-10-25

### Fixed

- Resolving a conflict no longer loses the other edits this machine had already committed. The realignment on the remote dropped them, and the next sync set those files back to the remote version; the skill now adds them back before syncing.
- The conflict steps work in Git Bash on Windows, which rewrote the `origin/main:<path>` argument of `git show` into a Windows path.
- On Windows, the sync works when `MSYS_NO_PATHCONV` is set in the environment. Before, no project, VS Code, or gh folder could be applied.
- When a project, VS Code, or gh folder fails to apply, the message gives the command that shows why for that folder, with `--dry-run`. It used to suggest a plain `chezmoi apply -v`, which applies the home folder instead, over local edits not synced yet.

### Added

- The conflict message names the first file in conflict.
- The skill explains how to rename a project folder on every machine without raising a conflict on each of its files.

## [1.3.1] - 2026-10-23

### Fixed

- Changes pulled into the source repo outside the hook, by `chezmoi update`, a hand `git pull`, or a sync cut short after its pull, are now applied at the next sync. Before, a project or the home folder could stay behind until another machine changed the same files.
- A file a project stops tracking in its Git syncs again. Before, the line the hook had written to the project's `.chezmoiignore` when the project started tracking it kept it out for good, and the other machines lost it when their `git pull` of the project deleted it. The hook now keeps that list in `.tracked`; a line an earlier version left in `.chezmoiignore` has to be deleted by hand.

## [1.3.0] - 2026-10-23

### Added

- VS Code extensions sync: what one machine installs or removes follows on the others, and a new machine only gains extensions. An extension that fails to install, such as one built for another OS, is named once and skipped there.
- A project's `.mcp.json` now syncs when the project's Git does not track it.

### Changed

- The hook starts fewer processes, which shortens a sync on Windows, and skips the apply in the home folder when there is nothing to apply.

### Fixed

- A file deleted on one machine no longer comes back everywhere when the apply of that deletion fails on another: the next sync applies it instead of taking the file for a new one.
- Deleting a file whose name holds `[`, `*`, `?`, or `{`, such as `a[1].md`, no longer blocks the sync on the other machines, or deletes files there whose names match it as a pattern.
- A failed push after VS Code extension changes is now reported like any other push.

## [1.2.0] - 2026-10-23

### Added

- The Markdown files at the top of `~/.claude`, such as the ones `CLAUDE.md` imports, and the status line script now sync.
- A new file over 1 MB is left out and named once, so large files don't bloat the repo with a full encrypted copy at each edit.
- The skill covers settings and scripts that only work on one OS: absolute paths in `settings.json`, scripts added on Windows without the executable bit, and macOS-only SSH options such as `UseKeychain`.

### Fixed

- `~/.ssh` and `~/.claude` no longer land as 755 folders on Linux and macOS when the first machine runs Windows.
- `~/.claude/skills/.trash/`, and the `.git/`, `node_modules/`, `.venv/`, and editor swap or backup files inside a skill, no longer sync.
- A root renamed in the source repo, for example by `chezmoi chattr`, no longer blocks every following sync.
- The hook finds chezmoi when Claude Code starts with a minimal PATH, as an app launched from the macOS Dock does, and says so when it still cannot.
- A failed pull or push names its cause: uncommitted changes in the source repo, or a credential Git cannot ask for, instead of "offline?".

## [1.1.0] - 2026-10-22

### Added

- The setup puts the sync on hold until it is finished, so another session cannot sync a new machine before its files have been reviewed.
- The skill explains how to drop a deleted or abandoned project from the sync.

### Changed

- The setup asks every question, and lists the project files the first sync would take, before it creates the source repo.

### Fixed

- `__pycache__/`, `.DS_Store`, and `Thumbs.db` files no longer sync.
- A sync with nothing to do runs faster when projects hold many files their Git ignores, or when a home folder such as `~/.config/git` does not exist.

## [1.0.0] - 2026-10-22

### Added

- Initial release.

[Unreleased]: https://github.com/qiaeru/skill-dotfiles-sync/compare/v1.5.0...HEAD
[1.5.0]: https://github.com/qiaeru/skill-dotfiles-sync/compare/v1.4.2...v1.5.0
[1.4.2]: https://github.com/qiaeru/skill-dotfiles-sync/compare/v1.4.1...v1.4.2
[1.4.1]: https://github.com/qiaeru/skill-dotfiles-sync/compare/v1.4.0...v1.4.1
[1.4.0]: https://github.com/qiaeru/skill-dotfiles-sync/compare/v1.3.1...v1.4.0
[1.3.1]: https://github.com/qiaeru/skill-dotfiles-sync/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/qiaeru/skill-dotfiles-sync/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/qiaeru/skill-dotfiles-sync/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/qiaeru/skill-dotfiles-sync/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/qiaeru/skill-dotfiles-sync/releases/tag/v1.0.0
