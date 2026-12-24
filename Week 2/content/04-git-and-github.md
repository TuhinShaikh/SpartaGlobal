# Week 2 — Git and GitHub

## Learning objectives

- Distinguish a local Git repository from a GitHub remote.
- Recall the demonstrated status, commit, and push workflow.

## Key concepts

- Git records changes in a local repository.
- GitHub hosts a remote repository.
- A commit and a push are separate actions.

## Detailed notes

- `git status` reports the branch and working-tree state.
- Stage intended changes, commit them with a useful message, and push local commits to the configured remote.
- A local commit does not automatically upload anything to GitHub.
- `.gitignore` excludes generated files and machine-specific settings. The lecture discusses excluding compiled `target` output and IDE-local files.
- The transcripts introduce branches, merges, conflicts, and pull requests but do not give a complete resolution procedure.
- The class recommends committing after work is working and tested.

## Equations and units

Not applicable.

## Worked examples

1. Inspect the working tree with `git status`.
2. Stage the intended source/configuration changes.
3. Create a local commit using the demonstrated `git commit -m "..."` form.
4. Push with `git push` to the configured remote.

The remote URL and branch setup are not included here because they were not preserved as a complete procedure.

## Diagrams

![Local commit and remote push](figures/git-local-remote.svg)

Caption: Generated schematic of the local commit and push distinction described in the lecture.

## Common mistakes / assumptions

- A commit is local; it is not equivalent to a push.
- Do not version generated build output or local IDE state as shared source.
- A merge conflict requires resolving competing changes; the course excerpt does not specify a one-size-fits-all resolution.

## Quick revision summary

Check status, stage intended changes, commit locally, then push to the remote.

## Self-test questions

1. What does `git status` report?
2. What is the difference between a commit and a push?
3. Why use `.gitignore`?

## Sources

Summarized from the Week 2 Git/GitHub classroom transcripts. The transcripts and `.gitignore` files were removed as requested.
