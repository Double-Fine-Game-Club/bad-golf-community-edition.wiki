# General Git Guide
From the wiki: Git is a distributed revision control and source code management system with an emphasis on speed.  

A git repository contains every change that has ever been committed to the repo.  However, only the most recent version of each file is available to the git user to use and edit.  To use git, you must download it first from [git-scm.com](http://git-scm.com/downloads).  Git is a command line tool but there exist a number of user friendly applications like the [GitHub app](http://windows.github.com/) and [Git Tortoise](https://code.google.com/p/tortoisegit/) that can make using Git easier.  More instructions for setting up git can be found [here.](https://help.github.com/articles/set-up-git)

Workflow:

1. Fork

2. Clone

3. Edit & Commit (repeat as needed)

4. Pull & Resolve Conflicts (perform regularly)

5. Push

6. Pull Request


## Issues!
Issues are created whenever a change is requested for the project.  This includes all of implementing a feature, fixing a bug, creating a model, and writing documents for this Wiki.  An issue consists of a subject for the issue and a description where full details can be provided about what the issue wants resolved as well as attachments.  Issues also provide a place for contributers to discuss a best solution to the issue.  Each issue is automatically given an issue number by GitHub e.g. `#24`.

## Forking and Cloning
A GitHub repository can be cloned or forked to make a complete copy of the repository.  To fork: GitHub has a fork button in the top-right corner that will fork the repository for you and store the copy under your personal GitHub repositories.  To clone: GitHub has a git url pointing to the repository you are visiting on the middle-right part of the webpage (main repo page).  This projects url is `https://github.com/Double-Fine-Game-Club/bad-golf-community-edition.git`.  Use `git clone <url>` to create a local copy of the repository on your computer.

## Committing Changes
To create a commit, each of your modified files must be added or 'staged' using `git add <file>` or `git add -A`.  Each commit must also have a message describing what changes have been made to the files.  To add the commit and the commit message use `git commit -m "Added Commiting Changes section to Wiki"`.  Commits should be made frequently so as to save each small change you make.  Commits are saved forever and but can also be fully undone.

## Pulling, Fetch/Merging and Pushing
From here the user is free to edit the local files and have no effect on the Repo.  In order for the changes made locally to have an effect, you must push your commits to your online Repo.  If your Repo is a fork of someone elses repository, you can then create a pull request for the Repo you forked from to review and accept.  

## Pull Requests

## Branching

# Bad Golf Community Edition Specific Notes

## 23rd of February history changes

**If you have forked after the 23rd of February, specifically after [4bd119a714441c46483768fd59a88bd246163b25](https://github.com/Double-Fine-Game-Club/bad-golf-community-edition/commit/4bd119a714441c46483768fd59a88bd246163b25), you can safely ignore this.**

**Similarly if you haven't pulled since before [82af6a751edcba4235e154bb38daef7ed97a28a4](https://github.com/Double-Fine-Game-Club/bad-golf-community-edition/commit/82af6a751edcba4235e154bb38daef7ed97a28a4), you can ignore it too.**

Due to accidental commits of large files which belonged in the asset sources repository, we've made things a bit awkward for everybody with downstream forks. Though the files were removed (even before they were pushed to the repository), they still exist in the git history, increasing its size unnecessarily. Through this process, we were able to nearly half the repository size.

Unfortunately, this is going to break pull requests and require you to re-make any commits which haven't made it upstream (or use [git cherry-pick](http://git-scm.com/docs/git-cherry-pick) and create patches to manually apply if you're up to doing that). Anybody with knowledge of a simpler workflow for navigating this sort of thing is welcome to chime in!

The following assumes you have an "remote" called `upstream` as described at the first section of [this page](https://help.github.com/articles/syncing-a-fork).

`git stash` (if you have any uncommitted changes)


`git rebase <branchname> --onto 82af6a751edcba4235e154bb38daef7ed97a28a4` (If working from a local branch replace <branchname> with the branch's name, otherwise remove it)

`git pull upstream master`

`git push`


`git stash pop` (if you stashed uncommitted changes before)

From there, continue working as normal! Grumbliness about this situation can be thrown in Cheeseness' direction <3