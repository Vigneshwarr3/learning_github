# Learning GitHub

Notes I'm collecting while learning Git and GitHub through this repository.

## Getting started

| Command | What it does |
| --- | --- |
| `git clone URL [localname]` | Clones a repo created on github.com. Optionally provide a `localname` for the folder; otherwise the directory is named after the repo. |
| `git status` | Shows the current state of the local repo: untracked files, files in the staging area, etc. |

## Branches

| Command | What it does |
| --- | --- |
| `git branch -m [branch name]` | Renames the branch you are currently working on. |

> **TODO:** Figure out how to create a branch. Is it only done on github.com?

## Staging and committing

| Command | What it does |
| --- | --- |
| `git add` | Tells Git that new files or edits belong to the repo, moving them to the tracked/staged state. |
| `git add -u .` | Stages updated files in the current directory (and below). |
| `git add -u :/` | Stages updated files in the whole repository. |
| `git commit -m [commit message]` | Commits the staged changes locally. This does **not** push them to the remote repo on github.com. |

> `-u` is short for `--update`.

## Inspecting and undoing changes

| Command | What it does |
| --- | --- |
| `git diff` | Shows changes that were made or edited but not yet added or committed. |
| `git restore [filename]` | Discards changes in the working directory. `git checkout` also works, but it is the older, more confusing way, so prefer `restore`. |
| `git log` | Lists all commits and their IDs. Useful for rolling back far into the past. |
| `git show HEAD` | Shows the description and changes of just the last commit. |
