# Git and GitHub

Git keeps local project history. GitHub hosts a remote copy. A commit stays local until it is pushed.

## Basic flow

1. `git status` — check the branch and working tree.
2. Stage the changes you want to keep.
3. `git commit -m "message"` — save them in local history.
4. `git push` — send local commits to the configured remote.

Use `.gitignore` for generated files such as compiled output and local IDE settings. The class also introduced branches, merges, conflicts, and pull requests; the material did not cover a full conflict-resolution workflow.

![Git commit and push](figures/git-local-remote.svg)

*Diagram: Commit is local; push updates the remote.*

*Source: Week 2 Git class material.*
