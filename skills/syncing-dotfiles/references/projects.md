# Projects: files kept out of their own Git

The hook carries the files a project keeps out of its Git, such as `CLAUDE.md`, `CLAUDE.local.md`, or `.claude/`, between machines, encrypted like the rest, even when the project folder sits at a different path on each one.

## The list of project folders

Each machine has its own `~/.config/dotfiles-sync/projects`, which never syncs. One path per line, `~/` allowed, and on Windows a `C:\...` path works too:

```text
# A folder of repos: each subfolder with a .git is a project.
~/Documents/GitHub
# A single repo outside that folder.
~/work/client-app
```

A project is known by its folder name, so `C:\Users\me\Documents\GitHub\foo` on one machine and `~/dev/foo` on another are the same project. Ask the person for the folders on each machine and write the file there; the folder names must match across machines. When two listed projects share a name, only the first one syncs, and the hook says so at each run. A clone renamed on one machine is a different project.

## Rename a project

Rename the folder on one machine and sync there: the hook adds the project's files under the new name. On each other machine, sync before renaming the clone, so that the old name receives the latest files, then rename and sync again. A machine that renames its clone before pulling the new name sends its own copy of every file under that name, and the hook reports a conflict on each file both copies hold, since two ciphertexts of the same path never merge. Once every machine has renamed its clone, drop the old name as described below.

## What syncs

At any depth in the project, and only when the project's Git does not track the file: `CLAUDE.md`, `CLAUDE.local.md`, `AGENTS.md`, `.mcp.json`, `.claude/settings.json`, `.claude/settings.local.json`, every file under `.claude/skills/`, `.claude/agents/`, `.claude/commands/`, `.claude/hooks/`, `.claude/rules/`, `.claude/output-styles/`, and in `.vscode/` the files `settings.json`, `launch.json`, `tasks.json`, `extensions.json`, and `*.code-snippets`. Nothing under `node_modules/` syncs, nor `.env` or `credentials.json` files. A tracked file travels with the project's own Git, so the hook leaves it alone.

To sync another kind of file, the allow-list in `hooks/sync.sh` (`project_file`) has to change; adding it by hand with chezmoi does not work here, since each project is its own chezmoi source.

## A fresh clone

After `git clone` on a machine whose list covers the folder, the next sync brings the project's files. A clone is fresh until its first sync (the hook leaves a marker in the clone's `.git`), and in a fresh clone a missing file is fetched, never taken for a deletion, even when an older clone stood at the same path. If Claude Code was already open in that project, the files it reads at startup, such as `CLAUDE.md`, apply from the next session; running the sync by hand before opening the project avoids that.

Deleting a whole project folder deletes nothing on the other machines. Deleting one synced file inside it does.

## Drop a project

A deleted or abandoned project keeps its files in the source repo, and any machine with a clone of that name gets them back. Deleting `.dotfiles-sync/projects/<name>` is not enough while a machine's list still covers a clone of that name: its next sync adds the clone's files back. Drop the project in one of two ways, and the files stay in every existing clone either way:

- For every machine at once, replace the contents of `.dotfiles-sync/projects/<name>` in the source repo with a single `.chezmoiignore` holding the line `*`, then sync. That folder stays in the repo, and every machine skips the project. This is the only way when a list names a folder of repos, since such a line cannot leave one repo out.
- When each machine lists the project on a line of its own, delete that line from `~/.config/dotfiles-sync/projects` on every machine, then delete `.dotfiles-sync/projects/<name>` in the source repo and sync.

## A file the project starts tracking

When a synced file gets committed to the project's Git, the hook stops managing it and writes its path to `.dotfiles-sync/projects/<name>/.tracked` in the source repo, so a machine that has not pulled the project yet does not add it back. The file stays on every disk, and from then on travels with the project.

When the project stops tracking it (`git rm --cached`), the hook syncs it again, since the project's history shows it was tracked once, and drops its line from `.tracked`. A machine whose `git pull` of the project deleted the file gets it back at its next sync. Earlier versions of the hook wrote these paths to the project's `.chezmoiignore` instead: a line there that names a file the project no longer tracks keeps that file out of the sync for good, so delete the line, then sync.
