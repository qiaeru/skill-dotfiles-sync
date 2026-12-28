# GitHub CLI: config.yml

The folder is `$GH_CONFIG_DIR` when set, otherwise `%APPDATA%\GitHub CLI` on Windows and `~/.config/gh` elsewhere. A machine without it skips the domain.

`hosts.yml`, next to `config.yml`, often holds the OAuth token in clear. Refuse to add it by hand: each machine logs in with `gh auth login`.

To leave the GitHub CLI out on every machine, write `*` to `$src/.dotfiles-sync/gh/.chezmoiignore` and sync.
