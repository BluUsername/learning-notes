# Git Cheatsheet

## GitHub CLI
- What's the grammar of every gh command? (Remember: gh, noun, verb) -- every gh command = gh + noun + verb (gh issue create, gh pr merge)
- What magic words in a PR description auto-close an issue? -- write "resolves #1" in the PR description = issue #1 auto-closes when the PR merges
- How do you skip the interactive prompts / Notepad nonsense? -- flags like --title "..." --body "..." pre-answer the questions, so no prompts/Notepad

## GitHub Actions
- Where must a workflow file live? -- workflow files live in .github/workflows/ — GitHub looks nowhere else
- What does the on: line do? -- the on: line is the trigger list — when the workflow runs. on: [push, pull_request] = runs on pushes AND guards PRs
- When CI goes red, what's your move? -- when CI goes red: click the run, find the failing step, read the FIRST failure — one bug can cascade into many red tests


git clone: Creates a local copy of a remote.
git remote -v: Lists a Git project’s remotes.
git fetch: Fetches work from the remote into the local copy.
git merge origin/master: Merges origin/master into your local branch.
git push origin <branch_name>: Pushes a local branch to the origin remote.