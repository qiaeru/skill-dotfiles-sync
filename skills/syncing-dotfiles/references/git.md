# Git: ~/.gitconfig and ~/.config/git

`~/.git-credentials` holds tokens in clear and belongs to one machine's credential helper. Refuse to add it.

## Values that differ per machine

`core.autocrlf`, `credential.helper`, `core.sshCommand`, `gpg.program`, a `user.signingkey` per machine, and any absolute path must not travel. Prefer a local include over a template, since the hook keeps capturing the shared file:

1. Move those values to `~/.gitconfig.local`, which is outside the allow-list.
2. Add to the end of `~/.gitconfig`, so the local values win:

   ```ini
   [include]
     path = ~/.gitconfig.local
   ```

3. Create a `~/.gitconfig.local` on every other machine. Git skips a missing include, so a machine without one still works.

A file that an `includeIf` names, such as `~/.config/git/work`, is outside the allow-list too: add it by hand if it should travel.

## The sync's own Git

The hook pulls and pushes with the person's Git config. A broken `~/.gitconfig` pulled from another machine can make the next sync fail; fix the file locally, then sync.
