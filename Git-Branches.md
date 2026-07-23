# Git Branches

All development happens on **branches**, never straight on the shared branches.
You make a branch, do your work on it, then open a pull request to merge it back.
This keeps everyone's work separate until it's ready.

The branch we build on is **`dev`**. Your work starts from dev and, once
reviewed, goes back into dev. From there it's promoted on to beta and eventually
production — see
[Environments and Deployments](https://github.com/Clayton-TV/claytontv/wiki/Environments-and-Deployments)
for the full journey.

## Start from an issue

Work is tracked in **GitHub issues** on the
[Delivery board](https://github.com/orgs/Clayton-TV/projects/6). Pick up (or
raise) the issue you're working on first — it gives you an issue number, which
you'll use in your branch name and pull request.

## Create your branch

Make sure you're up to date with dev, then branch off it:

```bash
git checkout dev
git pull
git checkout -b claytontv/<issue>/<slug>
```

Name branches **`claytontv/<issue>/<slug>`** — the issue number and a couple of
words describing the work, so anyone can tell at a glance what a branch is for.
For example, `claytontv/348/deployment-docs`. Everything you commit while on this
branch stays on this branch.

## Do the work and commit

Commit as you go. Small, self-contained commits are easier to review than one
giant one:

```bash
git add <files>
git commit -m "Short description of the change"
```

## Push and open a pull request

Push your branch up to GitHub:

```bash
git push
```

If it's a brand-new branch, git will print a command to create it on GitHub — run
that, or just confirm when prompted. Then open the
[repository](https://github.com/Clayton-TV/claytontv) and create a **pull request
from your branch into `dev`**. Mention the issue in the description (e.g.
`Closes #348`) so the two stay linked.

**CI must be green before it's merged.** Opening the PR runs the checks
automatically — tests, linting, type-checking. If any go red, fix them and push
again; the checks re-run on each push. Once they pass and someone's reviewed it,
the PR is merged into dev and your work is on its way.

## Switching between branches

If you've got changes that don't belong to the branch you're moving to, commit or
stash them first, then switch:

```bash
git checkout <branch-name>
```

## Seeing what's on a branch

`git log` lists the commits on your current branch. `git log dev` shows a named
one.
