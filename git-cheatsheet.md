# Git & GitHub Cheatsheet

A reference for the full git/github workflow, ordered to follow the natural
lifecycle: start a repo → understand remotes → push your work up →
pull others' work down → branches → the GitHub CLI and Actions on top.

---

## 1. Starting a repository

There are two ways to begin, depending on whether the project already exists.

**Clone an existing repo** (make a local copy of something already on GitHub):
```
git clone <url> [folder-name]
```
- The first argument is the remote location — a URL or a filepath.
- The second argument is optional: the name for your local folder. Omit it and
  Git names the folder after the repo.

**Create a brand new repo from scratch** (you have a local folder, nothing on GitHub yet):
```
git init                                         # turn the current folder into a git repo
git add .                                         # stage all files
git commit -m "first commit"                      # take the first snapshot
git branch -M main                                # rename the default branch to main
gh repo create <name> --public --source=. --push  # create it on GitHub and push
```
These five steps are one-time setup. After the repo exists, you only ever
use the daily cycle (section 3).

---

## 2. Remotes and `origin`

A **remote** is a version of your repository hosted somewhere else — usually on
GitHub, though technically it can be any location (a URL or a shared filepath).

When you clone a repo, Git automatically saves the address you cloned from and
nicknames it **`origin`**. This is why commands like `git push origin main` work
without you retyping the full address — `origin` is a shortcut for "the place
this came from".

```
git remote -v        # list all remotes for this repo (names and their addresses)
```
The `-v` stands for "verbose" — it shows the full URLs, not just the names.
Each remote appears twice: once for `fetch` (pulling down) and once for
`push` (sending up).

---

## 3. The daily cycle — sending your work up

The three commands you will run most often:
```
git add .                  # stage your changes (mark them for the next snapshot)
git commit -m "message"    # save a snapshot locally, with a description
git push                   # upload your commits to the remote (origin)
```

**The first time you push a new branch**, Git doesn't yet know where it belongs
on the remote, so you set the link once:
```
git push --set-upstream origin <branch-name>
```
After that, a plain `git push` is enough for that branch.

Useful shortcut: `git commit -a -m "message"` combines staging and committing,
but only for files Git is *already tracking*. Brand-new files still need
`git add` first.

---

## 4. Getting other people's work — bringing changes down

When teammates push changes to the remote, you need to bring them into your
local copy. This is the reverse of pushing, and it comes in two halves:

- **`git fetch`** — downloads the latest work from the remote, but does **not**
  change your working files. It quietly updates Git's record of the remote
  (e.g. `origin/main`) so you can see what's changed before applying it.
- **`git merge origin/main`** — merges the fetched work into your current branch.
  This is the step that actually updates your files.
- **`git pull`** — a convenience command that does both at once
  (`fetch` followed by `merge`).

Use `fetch` + `merge` when you want to inspect incoming changes before applying
them; use `pull` when you just want to sync up.

---

## 5. Branches

A branch is an independent line of work, so you can develop a feature or fix
without touching `main` until it's ready.
```
git checkout -b <branch-name>   # create a new branch and switch to it
git checkout <branch-name>      # switch to an existing branch
git branch                      # list local branches (* marks the current one)
git branch -M main              # rename the current branch to main
```

> **master vs main:** older Git defaults to `master`; GitHub (and modern
> convention) uses `main`. They are the same concept — just a naming change.
> `git branch -M main` renames one to the other.

---

## 6. GitHub CLI (`gh`)

The `gh` tool performs GitHub website actions (issues, pull requests, repos)
from the terminal. The grammar is consistent: **`gh` + noun + verb**.

```
gh issue create --title "..." --body "..."    # open an issue
gh pr create --title "..." --body "..."        # open a pull request
gh pr merge                                    # merge a pull request
gh issue status                                # list issues relating to you
gh repo set-default                            # choose the default repo for this folder
gh repo create <name> --public --source=. --push   # create a repo on GitHub and push
```

Two things worth remembering:
- Writing **`resolves #1`** (or `closes #1` / `fixes #1`) in a pull request's
  description links it to issue #1, and merging the PR closes that issue
  automatically.
- **Flags** like `--title` and `--body` pre-answer the questions `gh` would
  otherwise prompt for, skipping the interactive editor entirely.

---

## 7. GitHub Actions (continuous integration)

GitHub Actions run automated workflows (such as your test suite) when certain
events happen in your repo.

- Workflow files are written in YAML and **must live in `.github/workflows/`** —
  GitHub looks nowhere else.
- The **`on:`** line defines the triggers. For example, `on: [push, pull_request]`
  runs the workflow on every push *and* on every pull request (which turns the
  workflow into a merge gate: checks must pass before merging).
- The job runs on a fresh virtual machine each time, so the steps are typically:
  check out the code → set up the language → install dependencies → run tests.
- **When a workflow fails (goes red):** open the failed run, find the failing
  step, and read the *first* failure in the log. A single underlying bug often
  causes many tests to fail at once, so start at the top.