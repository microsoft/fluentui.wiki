# Legacy Branches

As part of the [contribution process changes during `@fluentui/react` version 8 beta](https://github.com/microsoft/fluentui/issues/15222), some changes will need to be made in or cherry-picked to the `7.0` branch (it will also be used for fixes in version 7 once version 8 releases). This page explains how to make changes in `7.0`.

Note that while code is being moved around, we encourage contributors to **wait to submit any PRs which aren't urgently needed** due to the amount of churn that will be happening in the master branch. (Exception: PRs related to `@fluentui/react-northstar` and `@fluentui/web-components` are okay since these packages are mostly isolated from the code moves.)


## Table of Contents
1. [Setting up for v7 branch development](#setting-up-for-v7-branch-development)
2. [Branch Setup](#branch-setup)
3. [Cherry Picking](#cherry-picking)
4. [Summary By Timeframe and Package](#summary-by-timeframe-and-package)

## Setting up for v7 branch development

### Option 1: Making a separate clone
To make a separate clone for development based off the `7.0` branch:
1. `cd` to an appropriate folder(such as the one above your main clone's root folder)
2. Grab the clone URL for your fork from GitHub
3. Choose a name for your new clone's folder (e.g. `fluentui7`)
4. Clone the repo, supplying the folder name as an additional argument, and `cd` into the folder:
```
git clone https://github.com/microsoft/fluentui.git fluentui7`
cd fluentui7
```

### Option 2 (advanced): Making a separate worktree
Git's worktree feature allows multiple working copies of a repo to share the same underlying Git store. Worktrees are powerful but a bit more complicated to set up and maintain, and not all tools handle them properly (VS Code and SourceTree do reasonably well). See [this article on worktrees](https://spin.atomicobject.com/2016/06/26/parallelize-development-git-worktrees/) for more information on setup and pros/cons.

### Option 3 (not recommended): Using the same clone
If you prefer to use the same clone for developing against multiple major release branches (and don't want to use worktrees), use the `scrub` script to clean up when switching between major releases. This script permanently removes all node_modules, build output, and other untracked files or uncommitted changes.

**_Commit or stash any changes you want to keep_**, then run `yarn scrub`

## Branch setup

There are various ways to set up your own copy of the legacy release branch. One option is as follows (assuming you have an `upstream` remote configured per the [setup instructions](https://github.com/microsoft/fluentui/wiki/Setup#setting-the-upstream-remote)):
```
git fetch upstream
git checkout upstream/7.0
git checkout -b 7.0
git push -u origin
```

> This means:
> 1. Fetch changes from `upstream` github.com/microsoft/fluentui. 
> 2. Create a local branch based on the main `7.0` branch
> 3. push changes

With this approach, you can use the same commands as usual to update the branch or create additional branches off of it; just replace `master` with `7.0`


## Cherry-picking
In this example, we'll cherry-pick a commit ce137b9 from 'master' into '7.0'.

As part of the cherry-pick process, ideally you should delete and re-generate the change files to ensure they point to the right commits.

1. Run git fetch upstream to ensure you have all the latest commits
2. Find the SHA1 (short or full version) of the commit you'd like to cherry-pick (example: ce137b9 or ce137b9b03de9bb25ab6e2f86cf1786598122b9b)
3. Check out your copy of '7.0' and ensure it's up to date:
    ```
    git checkout 7.0
    git pull upstream 7.0
    git push
   ```
4. Create a new branch (use any name): `git checkout -b cherry-pick-example`
5. Start the cherry-pick but don't commit: `git cherry-pick ce137b9 --no-commit`
6. Resolve any merge conflicts and stage those files
7. Make note of the messages in the change files, then unstage and delete the change files (easiest to do in VS Code or SourceTree)
8. Run `git commit` to finish committing
9. Run `yarn change` to generate new change files
10. Run `git push -u origin` to push the branch

## Summary by timeframe and package



|  | v8 beta prep | v8 beta release | v8 official release|
| -------- | -------- | -------- | -------- |
| `@fluentui/react-northstar` contributors    | `master`     | `master`    | `master`|
| `@fluentui/web-components` contributors | `7.0` (to continue daily release cadence) | `master`| `master`|
| contributors to **all other packages**| **Non-urgent changes should wait**. Urgent changes go to `7.0` branch, and maintainers will cherry-pick to `master` when beta prep work is done (Changes in `master` *will NOT be published* during this time.)| All changes go to `master` first; contributor cherry-picks to `7.0` only if needed. (Both branches published daily.)| All changes go to `master` first; contributor cherry-picks to `7.0` only if needed for v7([same process as v6 fixes](https://github.com/microsoft/fluentui/wiki/Legacy-Branches/ae38672b320bc56e09e257b27e6f10bcbbb355f5#cherry-picking))|



