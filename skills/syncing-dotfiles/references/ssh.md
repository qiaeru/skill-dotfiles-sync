# SSH: ~/.ssh

`config.d/` is a convention: it only works with `Include config.d/*` at the top of `~/.ssh/config`. The hook marks the `.ssh` and `.claude` source folders `private_`, so chezmoi writes them as 700 on Linux and macOS whatever OS added them first.

A synced `config` reaches every OS, and OpenSSH stops at an option it does not know. For macOS's `UseKeychain`, put `IgnoreUnknown UseKeychain` at the top of the file. Write key paths as `~/.ssh/<key>`, since an absolute path breaks on the other machines.

## Private keys

Advise against syncing them first. With one key per machine, a lost laptop means revoking one key, not every key the person owns. A synced private key is only as safe as the age key: whoever holds `key.txt` and the repo holds the SSH key too.

If the person still wants a key on every machine:

1. Check that it has a passphrase (`ssh-keygen -y -P "" -f ~/.ssh/<key>` fails if it has one), and if not, suggest that the person add one with `ssh-keygen -p -f ~/.ssh/<key>` in their own terminal.
2. Add it, and mark it private. chezmoi on Windows records no file mode, so without the attribute the key would land on Linux and macOS readable by all, and SSH would refuse it:

   ```bash
   chezmoi add --encrypt ~/.ssh/<key>
   chezmoi chattr +private ~/.ssh/<key>
   ```

3. Sync.

If `ssh` on Windows reports "UNPROTECTED PRIVATE KEY FILE", reset the ACL to the owner alone, in PowerShell:

```powershell
icacls "$env:USERPROFILE\.ssh\<key>" /inheritance:r /grant:r "${env:USERNAME}:F"
```

To stop syncing a key, run `chezmoi forget --force ~/.ssh/<key>` and sync. The other machines keep their copy; delete it there by hand if it should go.

## known_hosts and authorized_keys

Every machine appends to `known_hosts`, so a synced one raises a conflict whenever two machines meet a new host between two syncs. Say so before adding it. `authorized_keys` lists who may log in to a machine: sync it only if every machine accepts the same logins, and confirm with the person first.
