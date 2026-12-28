# Resolving a conflict

Both machines changed a file between two syncs, and Git cannot merge ciphertext. The hook stops before applying anything and repeats its message at each session; nothing is overwritten meanwhile.

1. List the files changed on both sides, and those changed only here, which step 3 needs:

   ```bash
   src=$(chezmoi source-path); git -C "$src" fetch -q
   ours=$(git -C "$src" diff --name-only origin/main...HEAD | sort)
   theirs=$(git -C "$src" diff --name-only HEAD...origin/main | sort)
   echo "both:"; comm -12 <(echo "$ours") <(echo "$theirs")
   echo "only here:"; comm -23 <(echo "$ours") <(echo "$theirs")
   ```

2. For each file changed on both sides, compare the remote version with the local file, show the person the difference, and merge with them. Write the result to the local file.

   - Remote version: `git -C "$src" show origin/main:<path> | chezmoi decrypt`. In Git Bash, prefix that one `git` command with `MSYS_NO_PATHCONV=1`, or `origin/main:<path>` is rewritten into a Windows path. Never export the variable: chezmoi would then receive broken paths.
   - Local file: `chezmoi target-path "$src/<path>"`. In a tree, it is the same relative path inside the project or app folder, with `dot_` read as `.` and `encrypted_` and `.age` dropped.
   - `known_hosts` merges as a sorted union of the lines. `.chezmoiremove` needs nothing. `.chezmoiignore` is plain text: keep its merged lines for step 3.

3. Realign with `git -C "$src" reset --hard origin/main`. This drops the local sync commits and leaves the home folder alone, but the next sync takes the files of those commits for unchanged here and sets them back to the remote version. So before syncing, add back each file of the "only here" list with `chezmoi add --encrypt <target>` (tree form for a tree), including a file added by hand since the last successful sync. Skip `.chezmoiremove`, `.chezmoiignore`, and the paths whose target no longer exists. Then write the merged `.chezmoiignore`.
4. Sync. A file deleted here since the last successful sync comes back: tell the person, and delete it again.
