# Complete Git Commands Reference

## 1. SETUP & CONFIGURATION

### Initial Configuration

| Command | Description | When to use |
|---------|-------------|-----------|
| `git config --global user.name "Name"` | Sets your global username | First time setup on a new machine |
| `git config --global user.email "email@example.com"` | Sets your global email | Required for commits to show author info |
| `git config --global color.ui auto` | Enables colored output | Makes CLI easier to read |
| `git config --global --list` | Shows all global config | To verify your current settings |
| `git config --list` | Shows local + global config | To check repo-specific settings |

---

## 2. REPOSITORY INITIALIZATION & CLONING

### Create or Clone Repositories

| Command | Description | When to use |
|---------|-------------|-----------|
| `git init` | Initializes a new Git repo | Starting a new project from scratch |
| `git clone <url>` | Clones a remote repo | Joining an existing project |
| `git clone --depth 1 <url>` | Shallow clone (latest commit only) | When you want to save bandwidth on large repos |
| `git clone -b <branch> <url>` | Clones a specific branch | To checkout a non-default branch immediately |

---

## 3. STATUS & INSPECTION

### Check Repository State

| Command | Description | When to use |
|---------|-------------|-----------|
| `git status` | Shows working directory status | Before every add/commit; constantly |
| `git status --short` | Condensed status output | Quick check of changes |
| `git log` | Shows commit history | To review what was committed and when |
| `git log --oneline` | Condensed commit history | Quick overview of recent commits |
| `git log --graph --all --decorate --oneline` | Visual branch history | To understand branch structure |
| `git log --follow <file>` | Shows history including renames | When a file was renamed |
| `git log -p` | Shows commits with full diffs | To see exact changes made |
| `git log --author="Name"` | Filter by author | To find commits by specific person |
| `git log --since="2 weeks ago"` | Filter by date | To find recent work |
| `git show <commit>` | Shows specific commit details | To inspect one commit deeply |
| `git show <commit>:<file>` | Shows file at specific commit | To see historical version of file |
| `git diff` | Shows unstaged changes | Before staging; to review what changed |
| `git diff --staged` | Shows staged changes | Before committing; review staged work |
| `git diff <branch1> <branch2>` | Compares two branches | Before merging to see what's different |
| `git diff HEAD~1 HEAD` | Compares last two commits | To review most recent change |
| `git diff <commit1> <commit2>` | Compares any two commits | To inspect specific commit changes |
| `git diff --stat` | Shows only file statistics | Quick summary of what changed |
| `git blame <file>` | Shows author per line | To find who made a specific change |
| `git reflog` | Shows all HEAD movements | To recover from mistakes; undo resets |

---

## 4. STAGING & COMMITTING

### Adding and Committing Changes

| Command | Description | When to use |
|---------|-------------|-----------|
| `git add <file>` | Stages a specific file | When adding individual files |
| `git add <dir>/` | Stages all files in directory | When adding entire folders |
| `git add -A` | Stages all changes (new, modified, deleted) | When all changes should be in next commit |
| `git add .` | Stages all changes in current directory | Safe version when in specific folder |
| `git add -p` | Interactive staging (chunk by chunk) | When you want to stage only parts of file |
| `git reset <file>` | Unstages a file (keeps changes) | If you added wrong file; to review before commit |
| `git reset --mixed` | Unstages all files (default) | After staging too much |
| `git reset --soft HEAD~1` | Undo last commit, keep changes staged | To fix last commit message or add more work |
| `git reset --hard HEAD~1` | Undo last commit, discard all changes | DANGEROUS: Only when sure you want to lose work |
| `git reset HEAD~<n>` | Undo last N commits, keep changes | To redo multiple commits |
| `git commit -m "message"` | Creates commit with inline message | For simple, short messages |
| `git commit` | Creates commit, opens editor | For longer, detailed commit messages |
| `git commit -a` | Stages tracked files and commits | Shortcut when all changes should be committed |
| `git commit --amend` | Modifies the last commit | To fix last commit or add forgotten files |
| `git commit --amend --no-edit` | Amend without changing message | When only adding forgotten files |
| `git rm <file>` | Removes file and stages deletion | When deleting tracked files |
| `git rm --cached <file>` | Unstages and removes from tracking | To stop tracking without deleting file |
| `git mv <old> <new>` | Renames/moves file and stages change | To track file rename properly |

---

## 5. BRANCHING

### Creating, Switching, and Managing Branches

| Command | Description | When to use |
|---------|-------------|-----------|
| `git branch` | Lists local branches | To see what branches exist locally |
| `git branch -a` | Lists all branches (local + remote) | To see all available branches |
| `git branch -r` | Lists remote branches only | To see remote branches |
| `git branch <name>` | Creates new branch | Before starting new feature |
| `git branch -d <name>` | Deletes merged branch | To clean up after merging |
| `git branch -D <name>` | Force-deletes branch | When you want delete unmerged branch |
| `git branch -m <old> <new>` | Renames local branch | When branch name is wrong |
| `git branch -m <new>` | Renames current branch | Quick rename of current branch |
| `git branch -v` | Shows branches with last commit | To see what each branch has |
| `git branch --merged` | Lists merged branches | To see what's already integrated |
| `git branch --no-merged` | Lists unmerged branches | To see what still needs to merge |
| `git checkout <branch>` | Switches to branch | To move between features |
| `git checkout -b <name>` | Creates and switches to branch | Most common; for new work |
| `git checkout -b <name> origin/<name>` | Creates local tracking branch | When cloning remote branch |
| `git checkout -- <file>` | Discards changes to file | When you want to revert file edits |
| `git checkout -` | Switches to previous branch | Quick toggle between two branches |
| `git switch <branch>` | Switches to branch (newer syntax) | Modern alternative to checkout |
| `git switch -c <name>` | Creates and switches (newer syntax) | Modern alternative to checkout -b |

---

## 6. MERGING & REBASING

### Integrating Changes Between Branches

| Command | Description | When to use |
|---------|-------------|-----------|
| `git merge <branch>` | Merges branch into current branch | After PR approval; combining feature into main |
| `git merge --no-ff <branch>` | Force merge commit (no fast-forward) | To always create merge commit for clarity |
| `git merge --squash <branch>` | Squash all commits before merging | When you want one commit instead of many |
| `git merge --abort` | Cancels merge in progress | If conflicts are too complex |
| `git rebase <branch>` | Replays current commits on top of branch | To linearize history (use carefully!) |
| `git rebase -i HEAD~<n>` | Interactive rebase last N commits | To squash, reorder, or edit commits |
| `git rebase --continue` | Continues after resolving conflicts | During interactive rebase conflict resolution |
| `git rebase --abort` | Cancels rebase in progress | When rebase goes wrong |
| `git pull` | Fetches and merges remote changes | To update current branch from remote |
| `git pull --rebase` | Fetches and rebases instead of merge | For linear history when updating |
| `git merge-base <branch1> <branch2>` | Finds common ancestor | To identify divergence point |

---

## 7. REMOTE OPERATIONS

### Working with Remote Repositories

| Command | Description | When to use |
|---------|-------------|-----------|
| `git remote -v` | Lists configured remotes with URLs | To verify remote configuration |
| `git remote add <name> <url>` | Adds new remote | When adding additional remote repos |
| `git remote remove <name>` | Removes remote | When no longer need remote |
| `git remote set-url <name> <url>` | Changes remote URL | When repo URL changes or switch HTTPS↔SSH |
| `git remote show <name>` | Shows details about remote | To see tracking info for remote |
| `git fetch` | Downloads all remote changes | To get updates without merging |
| `git fetch <remote>` | Fetches specific remote | When you have multiple remotes |
| `git fetch --prune` | Fetches and removes deleted remote branches | To clean up after others delete branches |
| `git push` | Pushes commits to remote | After committing; to share work |
| `git push -u origin <branch>` | Pushes and sets upstream tracking | First push of new branch |
| `git push origin <branch>` | Pushes specific branch | When tracking not yet set |
| `git push origin --delete <branch>` | Deletes remote branch | To clean up remote |
| `git push --force` | Force pushes (overwrites remote) | DANGEROUS: Only on unshared branches |
| `git push --force-with-lease` | Safer force push | Prevents overwriting others' work |
| `git push --all` | Pushes all branches | When pushing multiple branches |
| `git push --tags` | Pushes all tags | When sharing releases |
| `git pull origin <branch>` | Pulls specific remote branch | When tracking multiple branches |
| `git pull --rebase origin <branch>` | Pulls with rebase instead of merge | For linear history |

---

## 8. STASHING

### Temporarily Storing Changes

| Command | Description | When to use |
|---------|-------------|-----------|
| `git stash` | Saves changes temporarily | When interrupted; need to switch branches |
| `git stash save "message"` | Stashes with description | To remember what you stashed |
| `git stash list` | Lists all stashes | To see what's saved |
| `git stash show` | Shows latest stash changes | To preview before applying |
| `git stash show -p` | Shows patch of stash | To see full diff |
| `git stash pop` | Applies and removes stash | When ready to restore work |
| `git stash pop stash@{n}` | Pops specific stash | To restore particular stash |
| `git stash apply` | Applies stash without removing | When you want to keep stash |
| `git stash apply stash@{n}` | Applies specific stash | To restore without removing |
| `git stash drop` | Removes latest stash | When no longer needed |
| `git stash drop stash@{n}` | Removes specific stash | To clean up old stashes |
| `git stash clear` | Removes all stashes | DANGEROUS: Deletes everything stashed |
| `git stash branch <name>` | Creates branch from stash | When stash has conflicts with current branch |

---

## 9. TAGGING

### Creating Release Markers

| Command | Description | When to use |
|---------|-------------|-----------|
| `git tag` | Lists all tags | To see releases |
| `git tag <name>` | Creates lightweight tag | For simple markers |
| `git tag -a <name> -m "message"` | Creates annotated tag | For releases with metadata |
| `git tag <name> <commit>` | Tags specific commit | To retroactively tag old commits |
| `git show <tag>` | Shows tag details | To see what's in a release |
| `git tag -d <name>` | Deletes local tag | When tag is wrong |
| `git push origin <tag>` | Pushes specific tag | When sharing release |
| `git push origin --tags` | Pushes all tags | When pushing multiple releases |
| `git push origin --delete <tag>` | Deletes remote tag | To remove from shared repo |

---

## 10. UNDOING CHANGES

### Reverting and Undoing Work

| Command | Description | When to use |
|---------|-------------|-----------|
| `git revert <commit>` | Creates new commit undoing changes | Safe way to undo pushed commits |
| `git revert HEAD` | Undoes last commit (creates new commit) | When you need to undo last change |
| `git revert <commit1>..<commit2>` | Reverts range of commits | When multiple commits need undoing |
| `git reset <commit>` | Moves HEAD to commit (default: --mixed) | To undo commits and unstage |
| `git reset --soft <commit>` | Undoes commits, keeps changes staged | To redo commits or combine them |
| `git reset --mixed <commit>` | Undoes commits, unstages changes | Default behavior |
| `git reset --hard <commit>` | Undoes commits, loses all changes | DANGEROUS: Only when sure |
| `git clean -fd` | Removes untracked files and directories | When you want clean working directory |
| `git clean -fX` | Removes ignored files only | When you accidentally added to .gitignore |
| `git checkout -- <file>` | Reverts file to last commit | When local edits should be discarded |

---

## 11. PICKING & CHERRY-PICKING

### Selective Commit Application

| Command | Description | When to use |
|---------|-------------|-----------|
| `git cherry-pick <commit>` | Applies specific commit to current branch | When you need one fix without full merge |
| `git cherry-pick <commit1> <commit2>` | Applies multiple commits | When cherry-picking several specific commits |
| `git cherry-pick <start>..<end>` | Applies range of commits | When cherry-picking consecutive commits |
| `git cherry-pick --continue` | Continues after resolving conflicts | During cherry-pick conflict resolution |
| `git cherry-pick --abort` | Cancels cherry-pick | When cherry-pick goes wrong |

---

## 12. ADVANCED INSPECTION

### Deep Diving into History

| Command | Description | When to use |
|---------|-------------|-----------|
| `git bisect start` | Starts binary search for bug | When you need to find which commit broke things |
| `git bisect bad` | Marks current commit as bad | During bisect; tells git this has the bug |
| `git bisect good <commit>` | Marks commit as good | During bisect; tells git this is fine |
| `git bisect run <test>` | Automates bisect with script | When you have automated test |
| `git bisect reset` | Ends bisect session | When done finding problematic commit |
| `git grep <pattern>` | Searches code in repository | To find specific text in history |
| `git grep <pattern> <branch>` | Searches in specific branch | When searching specific version |
| `git rev-list --all --count` | Counts all commits | For statistics |
| `git rev-parse <commit>` | Resolves commit reference to hash | When you need exact commit hash |
| `git rev-parse HEAD` | Gets current commit hash | To get full commit SHA |
| `git rev-parse --short HEAD` | Gets short commit hash | To get abbreviated SHA |

---

## 13. REWRITING HISTORY

### Dangerous: Modifying History

| Command | Description | When to use |
|---------|-------------|-----------|
| `git filter-branch --tree-filter 'command' HEAD` | Rewrites all commits with filter | When you need to remove file from entire history |
| `git filter-branch --index-filter 'git rm --cached file' HEAD` | Removes file from all commits | To remove sensitive data from repo |
| `git filter-branch -- --all` | Filters all branches | When making repo-wide changes |
| `git rebase -i HEAD~n` | Interactive rebase for squashing/editing | To clean up commit history before push |
| `git commit --amend --author "Name <email>"` | Changes commit author | When author info is wrong |
| `git update-ref -d refs/original/<branch>` | Cleans up rebase backups | After successful rebase/filter |

---

## 14. PATCHING

### Creating and Applying Patches

| Command | Description | When to use |
|---------|-------------|-----------|
| `git diff > changes.patch` | Creates patch from uncommitted changes | To share uncommitted work |
| `git diff <branch1> <branch2> > diff.patch` | Creates patch between branches | To compare branches as patch |
| `git format-patch -1 <commit>` | Creates patch file from commit | For submission to mailing lists |
| `git format-patch -3` | Creates patches for last 3 commits | When exporting multiple commits |
| `git apply changes.patch` | Applies patch to working directory | When receiving patches from others |
| `git apply --check changes.patch` | Checks if patch applies cleanly | Before actually applying patch |
| `git am < patch.txt` | Applies patch as commit | When patch includes metadata |

---

## 15. WORKTREES

### Multiple Working Directories

| Command | Description | When to use |
|---------|-------------|-----------|
| `git worktree list` | Lists all worktrees | To see multiple checkouts |
| `git worktree add <path> <branch>` | Creates new worktree | To work on multiple branches simultaneously |
| `git worktree add -b <name> <path>` | Creates new worktree with branch | When you need new branch in new directory |
| `git worktree remove <path>` | Removes worktree | When done with that working directory |

---

## 16. CLEANING & MAINTENANCE

### Repository Housekeeping

| Command | Description | When to use |
|---------|-------------|-----------|
| `git gc` | Garbage collection and optimization | Periodically; or when repo performance degrades |
| `git gc --aggressive` | Aggressive optimization | On large repos; saves more space |
| `git reflog expire --expire=now --all` | Clears reflog | After filter-branch; to clean backups |
| `git prune` | Removes unreachable objects | After reflog expire; frees space |
| `git clean -fd` | Removes untracked files | To clean working directory |
| `git clean -fdX` | Removes ignored files | To remove build artifacts |
| `git fsck` | Checks repository integrity | When suspect corruption |
| `git fsck --lost-found` | Finds unreachable commits | To recover deleted commits |

---

## 17. SEARCH & BLAME

### Finding Changes and Authors

| Command | Description | When to use |
|---------|-------------|-----------|
| `git blame <file>` | Shows commit/author per line | To find who made a specific change |
| `git blame -L <start>,<end> <file>` | Blames specific lines | When only interested in part of file |
| `git log -S "<string>"` | Finds commits changing string | When you need to find when code changed |
| `git log -p --all -S "<string>"` | Shows patches with string changes | To see the exact change and context |
| `git log --grep="message"` | Finds commits by message | To search commit descriptions |

---

## ENTERPRISE WORKFLOW EXAMPLE

### For your private repository with team collaboration:

```bash
# Initial setup
git clone git@github.com:org/project.git
cd project

# Create feature branch
git checkout -b feature/user-auth
# ... make changes ...
git add .
git commit -m "Add user authentication"

# Push to remote
git push -u origin feature/user-auth

# Other team members pull and review
git fetch origin
git checkout feature/user-auth

# After PR approval, merge to main
git checkout main
git pull origin main
git merge --no-ff feature/user-auth
git push origin main

# Clean up
git branch -d feature/user-auth
git push origin --delete feature/user-auth
```

---

## QUICK REFERENCE BY TASK

### Daily Workflow
- Clone: `git clone <url>`
- Check status: `git status`
- Create branch: `git checkout -b feature/name`
- Make changes: edit files → `git add` → `git commit`
- Push: `git push -u origin feature/name`
- Update: `git pull` or `git fetch && git rebase`

### Before Pushing
- Review: `git log --oneline -5`
- Check diffs: `git diff main` (compared to target)
- Squash if needed: `git rebase -i HEAD~3`

### When Things Go Wrong
- Undo last commit: `git reset --soft HEAD~1`
- Discard changes: `git checkout -- <file>`
- Recover: `git reflog` then `git reset --hard <commit>`
- Undo push: `git revert <commit>` then `git push`

---

## IMPORTANT NOTES

⚠️ **Commands that rewrite history** (use only on local, unshared branches):
- `git reset --hard`
- `git rebase -i`
- `git filter-branch`
- `git push --force`

✅ **Safe alternatives for shared repos**:
- Use `git revert` instead of `git reset` on pushed commits
- Use `git merge` instead of `git rebase` on shared branches
- Prefer `git push --force-with-lease` if you must force push

🎯 **Best practices for teams**:
- Always create feature branches
- Use pull requests for code review
- Protect `main`/`master` branch (require PRs and reviews)
- Keep commits small and focused
- Write clear commit messages
- Squash commits before merging if they're "WIP" commits
