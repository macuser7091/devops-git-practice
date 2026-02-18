# Git commands for DevOps


### git configure & setup
- `git config --global user.name <username>` This command is used forconfigure username
- `git config --global user.email <email>` This command is used fo configure email
- `git config --list` to verify or check your configuration

### Basic Workflow git commads
- `git init` This command initialize a folder to git repository
- `git add <filename>` untracked to staging (filename only)
- `git add . ` untracked to staging (all files)
- `git commit -m "message"` make your files staging to tracked
- `git restore <filename>` used to restore deletes file

### viewing logs & changes
- `git status` show changes file or untracked files
- `git log` shows commit logs/history
- `git log --oneline` shows one line commit history

### git branching commands
- `git checkout -b dev` create a new branch (create and switch to new branch)
- `git checkout <branchname>` to switch branch
- `git switch <branchname>` to switch branch
- `git branch` shows list of all branches
- `git branch main` create a new branch named 'main' (only create a new branch not switch to new branch)
- `git merge dev` this command used to merged dev into main (Note: agar aapko dev branch ko main me merge krna hai to pehle main branch me jana pdega then use this command)
- `git rebase origin main` is used when changes is required according to the remote.
- `git rebase main` This command is used when changing required according to local.
- `git merge dev --squash`

### some other git commands
- `git clone <repo-url>` used to clone repository
- `git remote -v` used to list the current remote repositories associated with your local Git repository
- `git stash` This command temporarily saves uncommitted local changes (both staged and unstaged) to a stack
- `git cherry-pic <commit_id>` allows you to apply specific commits from one branch onto the current branch without merging the entire history
- `git stash pop` this command is used to re-apply the most recently stashed changes to your current working directory and index, and then delete that specific stash entry from the stash list in a single operation
- `git stash apply` (not recomended)


