# General Git Guide

This needs writing! :D
## Issues!

## Forking and Cloning

## Committing Changes

## Pulling, Fetch/Merging and Pushing

## Pull Requests


# Bad Golf Community Edition Specific Notes

## 23rd of February history changes

Due to accidental commits of large files which belonged in the asset sources repository, we've made things a bit awkward for everybody with downstream forks. Though the files were removed (even before they were pushed to the repository), they still exist in the git history, increasing its size unnecessarily. Through this process, we were able to nearly half the repository size.

`git stash` (if you have any uncommitted changes)


`git fetch`

`git rebase <branchname> --onto 82af6a751edcba4235e154bb38daef7ed97a28a4` (If working from a local branch replace <branchname> with the branch's name, otherwise remove it)

`git pull upstream master`

`git push`


`git stash pop` (if you stashed uncommitted changes before)

From there, continue working as normal! Grumbliness about this situation can be thrown in Cheeseness' direction <3