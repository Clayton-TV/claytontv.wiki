# Git Branches

# WIP: these instructions need checking to make sure they are correct!

## Introduction

To separate out the development work from the current main branch, development is undertaken in separate branches.

## Creating a branch

Run `git checkout -b <branch-name>` to create a new branch and check that out. Whilst on this branch, this is the branch that git commits will go to.

The branch name should be derived from the task or issue being addressed, and you can include your username if appropriate.

## Switching between branches

If you have outstanding changes that are not related to the branch you are switching to, either commit these or stash them before switching.

Run `git checkout <branch-name>`

## Merging commits to Main

Push the commits on your branch to GitHub using `git push`. If the branch does not already exist in the remote (GitHub) repository, it may ask you about creating the branch there - so confirm that you wish to.

Open the [github project](https://github.com/Clayton-TV/claytontv) and create a pull request from your branch.

## Commit history

Use `git log <branch-name>` to list the commits on the specified branch.




