## Git Intro
**Definition**: Git is a distributed version control system it's a program for managing source code and coordinate among developers during software development. It runs locally and handles things like commits, branches, merges, and history.

Brief **Description**:
Git allows developers to save versions of their code, track modifications, create branches for new features, and merge changes safely. Because it is distributed, every user has a full copy of the project history, which makes collaboration faster and more reliable.It is created by Linus Torvalds.Github hosts a copy of that code online, VCS tracks every changes so that we can get back to our previous changes. 

**Features of VCS**
Backup and restore 
Collaboration 
Branches and Merging: users can diverge from the main base of code, experiment and then bring changes back in ling without losing work.
Tracking Activity of Changes.

Brief **History**:
```
Git (2005)
   │
   ├── GitHub (2008) → biggest hosting platform
   │
   └── Self-hosted Git platforms
          │
          ├── Gogs
          │
          └── Gitea (2016)
                 │
                 └── Forgejo (2022)
                        │
                        └── Used by Codeberg
```
## Git Installation
Search Git>download the executable file> only uncheck all the boxes except git for Windows updates> use visual studio code and get default edition> overwrite the default branch name of new repo> unix tools and command prompt> install
Install VSCode
Initialize a folder to reflect your git repository(Set a folder)


| Platform | Type                   | Owner       | Key idea                    |
| -------- | ---------------------- | ----------- | --------------------------- |
| Git      | version control system | open source | track code                  |
| GitHub   | hosting platform       | Microsoft   | biggest developer platform  |
| Gitea    | software               | open source | lightweight self-host Git   |
| Forgejo  | fork of Gitea          | community   | stronger open governance    |
| Codeberg | hosting service        | non-profit  | privacy-focused Git hosting |

## Repository
A Git **repository** is a folder that contains your project files and the complete history of all changes made to those files and it is managed by Git.
A repo usually contains:
- Project files – source code, images, documentation, etc.
- Version history – every change (called commits) saved over time
- Branches – different versions of the project being developed simultaneously
- Configuration files – stored inside the hidden .git folder

Types of Git repositories

1.Local repository
- Stored on your computer
- You work and commit changes locally

2.Remote repository
Hosted online on services like GitHub, GitLab, or Bitbucket, Used for collaboration and backup.


## Git Storage
.git directory contains all the internal Git data — including your commits, branches, logs, config, and other versioning information.It’s essentially the database Git uses to track changes in your project.After this, you can start committing versions using git add and git commit.

Here are your notes condensed into tables with a one-line use case for each command, organized under your numbered headings:

# Commands
## Setup
To set up Git for the first time on your computer (using Git Bash or any terminal), follow these steps in order:

### Git Setup (Step-by-Step)

| Step | Command | Use Case / How to Verify |
| --- | --- | --- |
| 1 | `git --version` | Check if Git is already installed (prints the version number if installed). |
| 2 | `git config --global user.name "Your Name"` | Set the author name attached to your commits. |
| 3 | `git config --global user.email "you@example.com"` | Set the email attached to your commits (use your GitHub/GitLab email). |
| 4 | `git config --global init.defaultBranch main` | Set the default branch name to `main` for new repositories. |
| 5 | `git config --list` | Verify all your saved settings (your name, email, and default branch should appear). |

*Note: If Step 1 says `command not found`, download and install Git first from [git-scm.com](https://git-scm.com/downloads), then reopen Git Bash and continue from Step 2.*

---

### Optional: Connect Your First Project

Once Git is configured, initialize or link a project folder:

| Step | Command | Use Case |
| --- | --- | --- |
| 1 | `cd path/to/your-project` | Navigate into your project folder. |
| 2 | `git init` | Initialize Git in that folder (creates a hidden `.git` folder). |
| 3 | `git remote add origin <repo-url>` | Link your local folder to a remote repository (GitHub, GitLab, etc.). |
| 4 | `git remote -v` | Verify the remote URL was added correctly. |

## Use 
### 1️⃣ Repository setup

| Command | Use Case |
| --- | --- |
| `git init` | Initialize a new local Git repository. |
| `git clone <repository-url>` | Copy a remote repository to your local system. |

### 2️⃣ Checking status & history

| Command | Use Case |
| --- | --- |
| `git status` | Show which files are modified, staged, or untracked. |
| `git diff` | Show the exact line changes made in files. |
| `git log` | View full commit history. |
| `git log --oneline` | View a shortened, one-line-per-commit history. |

### 3️⃣ Adding files

| Command | Use Case |
| --- | --- |
| `git add filename` | Stage a specific file for the next commit. |
| `git add .` | Stage all modified and new files for the next commit. |

### 4️⃣ Commit changes

| Command | Use Case |
| --- | --- |
| `git commit -m "message"` | Save staged changes as a snapshot in Git history with a message. |
| `git commit --amend` | Fix a typo in the last commit message or fold staged changes into it. |

### 5️⃣ Branch management

| Command | Use Case |
| --- | --- |
| `git branch new-branch` | Create a new branch. |
| `git checkout branch-name` | Switch to an existing branch. |
| `git switch branch-name` | Modern command to switch to an existing branch. |
| `git checkout -b new-branch` | Create and switch to a new branch in one step. |
| `git branch -d <branch>` | Delete a branch after it has been merged. |

### 6️⃣ Push & pull (remote repositories)

| Command | Use Case |
| --- | --- |
| `git push origin branch-name` | Upload local commits to a remote repository (GitHub, GitLab, Codeberg). |
| `git push -u origin <branch>` | Push a new branch and link it as upstream so future `git push` calls need no args. |
| `git pull` | Download and integrate remote changes into your current branch. |
| `git fetch` | Download remote changes without applying them to your branch. |

### 7️⃣ Remote repository management

| Command | Use Case |
| --- | --- |
| `git remote -v` | List linked remote repositories and their URLs. |
| `git remote add origin <repo-url>` | Link a new remote repository as `origin`. |

### 8️⃣ Undo mistakes

| Command | Use Case |
| --- | --- |
| `git reset filename` | Unstage a file (moves branch back / rewrites local history). |
| `git restore --staged <file>` | Modern replacement to unstage a file while keeping local edits. |
| `git checkout -- filename` | Discard uncommitted local changes in a file. |
| `git restore <file>` | Modern replacement to discard uncommitted edits in a file. |
| `git reset --soft HEAD~1` | Undo the last commit while keeping your changes. |
| `git revert` | Create a new commit that undoes an earlier commit. |

### 9️⃣ Branch integration

| Command | Use Case |
| --- | --- |
| `git merge branch-name` | Merge another branch into the current one, preserving both histories. |
| `git rebase` | Move your changes on top of another branch for a linear history. |

### 🔟 Stashing temporary work

| Command | Use Case |
| --- | --- |
| `git stash` | Temporarily save unfinished work. |
| `git stash pop` | Restore your most recently stashed work. |

---
## No—only **25 of the 83 unique commands** in the image are already in your earlier tables, leaving **58 missing**.

### Little Advanced commands 
(58)

| Category | Command | Use Case |
| --- | --- | --- |
| Repository Setup | `git help` | Open Git's built-in documentation and command help. |
| Stage & Commit | `git commit -am "message"` | Stage all tracked modified files and commit in one step. |
| Stage & Commit | `git diff --staged` | Show line changes currently staged for the next commit. |
| Stage & Commit | `git restore --staged <file>` | Unstage a file while keeping its changes in your working tree. |
| Branch Management | `git switch -c <branch>` | Modern command to create and switch to a new branch. |
| Branch Management | `git branch -d <branch>` | Safely delete a branch (only if already merged). |
| Branch Management | `git branch -D <branch>` | Force-delete a branch, even if unmerged. |
| Merge & Rebase | `git merge --abort` | Cancel an in-progress merge and restore the pre-merge state. |
| Merge & Rebase | `git rebase -i` | Interactively edit, reorder, squash, or drop commits. |
| Merge & Rebase | `git rebase --continue` | Resume a rebase after resolving conflicts. |
| Merge & Rebase | `git rebase --abort` | Cancel an in-progress rebase and restore the original branch. |
| Merge & Rebase | `git mergetool` | Launch a visual tool to resolve merge conflicts. |
| Remote Operations | `git remote prune origin` | Remove stale tracking refs for deleted remote branches. |
| Remote Operations | `git push --force-with-lease` | Safely force-push (aborts if the remote was updated by others). |
| Remote Operations | `git push -u origin <branch>` | Push a branch and set its default upstream tracking branch. |
| Remote Operations | `git pull --rebase` | Fetch remote changes and replay local commits on top. |
| History & Inspection | `git log --graph` | Show commit history with an ASCII branch/merge graph. |
| History & Inspection | `git show` | Display metadata and diff for a commit (defaults to `HEAD`). |
| History & Inspection | `git diff HEAD` | Show all staged and unstaged changes vs. the last commit. |
| History & Inspection | `git blame <file>` | Show who last modified each line of a file and when. |
| History & Inspection | `git shortlog` | Summarize commit history grouped by author. |
| Undo & Recovery | `git restore <file>` | Discard uncommitted working-directory changes in a file. |
| Undo & Recovery | `git reset --mixed` | Undo commit(s) and unstage changes, keeping working edits. |
| Undo & Recovery | `git reset --hard` | Undo commit(s) and discard staged and working edits. |
| Undo & Recovery | `git reflog` | View `HEAD` movement history to recover lost commits/branches. |
| Undo & Recovery | `git checkout <commit> -- <file>` | Restore a file to its version from an earlier commit. |
| Stash & Temporary Work | `git stash push` | Save uncommitted changes to the stash (supports `-m "msg"`). |
| Stash & Temporary Work | `git stash list` | List all saved stash entries. |
| Stash & Temporary Work | `git stash show` | Inspect the changes stored inside a stash. |
| Stash & Temporary Work | `git stash apply` | Reapply stashed changes without removing them from the stash. |
| Stash & Temporary Work | `git stash drop` | Delete a specific stash entry. |
| Tags & Releases | `git commit --amend` | Edit the last commit message or add staged changes to it. |
| Tags & Releases | `git cherry-pick <commit>` | Apply a specific commit from another branch to your current branch. |
| Tags & Releases | `git rebase --onto` | Move a range of commits onto a different base branch. |
| Tags & Releases | `git merge --squash` | Combine a branch's commits into one staged change without merge history. |
| Tags & Releases | `git tag` | List existing tags or create a lightweight tag. |
| Tags & Releases | `git tag -a <tag> -m "msg"` | Create an annotated tag with metadata and a message. |
| Tags & Releases | `git tag -d <tag>` | Delete a local tag. |
| Advanced Git | `git bisect` | Binary-search commit history to pinpoint which commit introduced a bug. |
| Advanced Git | `git worktree` | Check out multiple branches at once in separate directories. |
| Advanced Git | `git submodule` | Manage another Git repository embedded inside the current repo. |
| Advanced Git | `git clean -fd` | Force-delete untracked files (`-f`) and directories (`-d`). |
| Advanced Git | `git grep <pattern>` | Search tracked files for a text pattern. |
| Advanced Git | `git archive` | Export a repository snapshot as a `.zip` or `.tar` archive. |
| Build & Integration | `git ls-files` | List files tracked in the index and working tree. |
| Build & Integration | `git ls-tree` | Inspect contents of a Git tree object or commit. |
| Build & Integration | `git ls-remote` | List branches, tags, and refs in a remote repository. |
| Build & Integration | `git fsck` | Verify the integrity of Git's internal object database. |
| Build & Integration | `git gc` | Clean up unnecessary files and optimize the local repository. |
| Build & Integration | `git show-ref` | List all local references (branches, tags, remotes) and hashes. |
| Build & Integration | `git update-ref` | Update a Git reference pointer directly (plumbing command). |
| Collaboration & Cleanup | `git fetch --all` | Fetch updates from all configured remote repositories. |
| Collaboration & Cleanup | `git branch -r` | List remote-tracking branches. |
| Collaboration & Cleanup | `git branch --merged` | List branches already merged into the current branch. |
| Collaboration & Cleanup | `git branch --no-merged` | List branches not yet merged into the current branch. |
| Collaboration & Cleanup | `git push origin --delete <branch>` | Delete a branch on the remote repository. |
| Collaboration & Cleanup | `git fetch --prune` | Fetch updates and prune deleted remote-tracking refs. |
| Collaboration & Cleanup | `git tag --delete <tag>` | Delete a local tag (long form of `git tag -d`). |


## ⭐ Daily workflow

| Step | Command | Use Case |
| --- | --- | --- |
| 1 | `git clone repo` | Copy the remote repository to your local system. |
| 2 | `git checkout -b feature-branch` | Create and switch to a new branch for your work. |
| 3 | `git add .` | Stage all modified and new files. |
| 4 | `git commit -m "Add feature"` | Save staged changes to history with a message. |
| 5 | `git push origin feature-branch` | Upload your branch and commits to the remote repository. |

### Top 10 daily commands

| Command | Use Case |
| --- | --- |
| `git clone` | Copy a remote repository to your local system. |
| `git status` | Show modified, staged, and untracked files. |
| `git add` | Stage changes for the next commit. |
| `git commit` | Save staged changes to repository history. |
| `git push` | Upload local commits to a remote repository. |
| `git pull` | Download and integrate remote changes into your current branch. |
| `git branch` | List, create, or manage branches. |
| `git checkout` | Switch branches or discard file changes. |
| `git merge` | Merge another branch into your current branch. |
| `git log` | View commit history. |


