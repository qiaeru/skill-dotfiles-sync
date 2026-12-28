# Claude Code: ~/.claude

## Never sync

Refuse to add these by hand, and explain what would break or leak:

- `~/.claude.json`: OAuth and MCP tokens and machine state, rewritten by every session;
- `~/.claude/.credentials.json`: the login itself;
- `~/.claude/plugins/`: caches and machine-absolute paths. Plugins come back on their own, since Claude Code reinstalls them from the `enabledPlugins` and `extraKnownMarketplaces` of `settings.json`;
- `~/.claude/projects/`: session history and per-path memory, keyed by the absolute path of each repo.

## settings.json

It travels whole, so a value that only makes sense on one machine breaks the others: an `env` entry with an absolute path, a hook that calls a Windows or macOS program. Look for such values in the diff when a machine joins, and move a per-machine environment variable to that machine's shell profile or system environment. Avoid making `settings.json` a template: Claude Code rewrites the file itself, and the hook does not capture edits to a template.

When the joining machine has its own `settings.json`, a union of the keys (permissions, `enabledPlugins`, `env`) is usually what the person wants. Write the merged file locally, apply the other files, and let the sync capture the merge.

## Scripts in skills

chezmoi on Windows records no file mode, so a script added there lands without the executable bit on Linux and macOS. After the first sync of a Windows machine, run `chmod +x` on the scripts that need it on a Unix one, then sync, which records the bit. A script saved with CRLF fails on Unix too (`bad interpreter: /bin/bash^M`): convert it to LF.

## Subagent memory

Subagents write to `agent-memory/` on their own, here and in projects. When two machines run the same subagent between two syncs, its `MEMORY.md` ends up in conflict. If that happens often, offer to exclude the folder.
