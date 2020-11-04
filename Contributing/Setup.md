This document describes how to set up your development environment and contribute changes to the Fluent UI project. This document assumes basic working knowledge with Git and related tools. We are providing instructions specific to this project.

- [Basic setup](#basic-setup)
  - [Development environment](#development-environment)
  - [Building (without contributing)](#building-without-contributing)
- [Contributing changes](#contributing-changes)
  - [Creating your own fork](#creating-your-own-fork)
  - [Git configuration](#git-configuration)
  - [Making changes](#making-changes)
  - [Updating from master](#updating-from-master)

# Basic setup

## Development environment

- Make sure you have a **GitHub** account. If not, [create one](https://github.com/join).
- Install [**Node.js LTS**](https://nodejs.org/en/) (12 as of writing).
  - Optional: If you're developing across multiple repos or branches with varying Node version requirements, you may want to use [`nvm-windows`](https://github.com/coreybutler/nvm-windows) (Windows) or [`nvm`](https://github.com/nvm-sh/nvm) (Mac/Linux) to install and manage Node versions. See more detailed instructions on the [Legacy Branches page](Legacy-Branches#node-version-setup).
- Install [**Yarn 1**](https://classic.yarnpkg.com/) (not Yarn 2).
  - the easiest way is to run `npm install -g yarn@1`
- Install **[Git](https://git-scm.com/)**.
- For code editing we like **[Visual Studio Code](https://code.visualstudio.com/)** but any editor of your preference is fine.
  - If you use VS Code, we recommend the **[Prettier plugin](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)**.
- For Git branch management, some team members like **[SourceTree](https://www.atlassian.com/software/sourcetree)** (others just use the command line or VS Code).

### Verify your environment works

Open a command line and run these:

* Run `node -v` to check your node version. It should be 12.x.x (where "x" is some number). 10.x should still work for now, and 14.x may work, but we recommend 12.x since it's the current LTS version.

* Run `npm -v` to check your npm version. If your version is below 6, run `npm install -g npm@6.x.x` (literal "x" characters here) to update it.

* Run `yarn -v` to check your yarn version. If it is below 1.15.0, run `npm install -g yarn@1.x.x` (literal "x" characters here) to update it. *(Do not install Yarn 2.)*

* Go to a folder and run `code .` to open the folder in VS Code. If you don't have VS Code in your path, you can open VS Code and press `F1` or `ctrl+shift+P` (`cmd+shift+P`), type `path`, and select the `Install 'code' command in PATH` option.

* Run `git --version` to make sure you have Git installed.

## Building (without contributing)

If you do not wish to contribute changes, for `@fluentui/react` version 8 please follow the instructions on the [`@fluentui/react` README](https://github.com/microsoft/fluentui/blob/master/packages/react/README.md#building-the-repo) page for how to clone and build the main repo. Else, keep reading.

# Contributing changes

## Creating your own fork

To contribute changes back to the **fluentui** repository, start by creating your own fork of the repository. This is essential to keep the number of branches on the main repository to a minimum. There are lots of developers in this project, and creating lots of branches on the main repository does not scale. In your own fork, you can create as many branches as you like.

1. Ensure you are logged in to GitHub. For the sake of this document, let's assume your username is **johndoe**.
2. Navigate to the **[microsoft/fluentui](https://github.com/microsoft/fluentui)** repository in the same browser session.
3. Click on the **Fork** button at the top right corner of the page.
4. Create the fork under your account. Your GitHub profile should now show **fluentui** as one of your repositories.
5. On your device, change to an appropriate directory and clone your fork of the **fluentui** repository, e.g. `https://github.com/johndoe/fluentui.git`. Notice how your GitHub username is in the repository location.

```
git clone https://github.com/johndoe/fluentui.git
```

## Git configuration

### General settings

We recommend setting up the following Git configuration. In the command line, run:

- `git config --global user.name "Your Name"` - set your name to appear in commits
- `git config --global user.email "you@example.com"` - set your email to appear in commits (if a Microsoft employee, we prefer that you use your Microsoft email; you can also set this per-repo by omitting the `--global` flag)
- Optional: `git config --global push.default current` - when running `git push`, only include the current branch by default
- Optional: `git config --global core.editor "code --wait"` - to set VS Code as your Git commit editor (assumes you have VS Code in your `PATH`)

### Setting the upstream remote

Before starting to contribute changes, please set your upstream remote to the primary **fluentui** repository.

When you initially run `git remote -v`, you should see only your fork (the "origin") in the output list.

```
git remote -v

    origin  https://github.com/johndoe/fluentui.git (fetch)
    origin  https://github.com/johndoe/fluentui.git (push)
```

Add the primary **fluentui** repository as the "upstream" remote:

```
git remote add upstream https://github.com/microsoft/fluentui.git
```

Now running `git remote -v` should show the upstream repository also:

```
git remote -v

    origin  https://github.com/johndoe/fluentui.git (fetch)
    origin  https://github.com/johndoe/fluentui.git (push)
    upstream        https://github.com/microsoft/fluentui.git (fetch)
    upstream        https://github.com/microsoft/fluentui.git (push)
```

At this point you are ready to start branching and contributing back changes.

## Making changes

For a more detailed walkthrough of this process, see the [Development Workflow](Development-Workflow) page.

### Creating a branch

Create a branch from your fork for your code changes. If you prefer not to use Git on the command line, we recommend using [**SourceTree**](https://www.sourcetreeapp.com/) for working in your repo. (VS Code also has good Git integration, including viewing and staging changed files.)

### Building

Next, build the code.

```
cd fluentui
yarn
yarn build
```

Generally for subsequent runs (unless you clean your repo) you can just run:
```
yarn start
```

After you've successfully built for the first time, start making your changes.

[See this page for details about the development workflow.](Development-Workflow)

### Making a pull request

Before creating a pull request, be sure to run `yarn change` (in `master`/`7.0`) or `npm run change` (in `5.0`/`6.0`) and provide a high-level description of your change, which will be used in the release notes. Please read the [Change-Files](Change-Files) document for more details.

Once you are happy with the changes and want to merge them into the main **fluentui** project, [create a pull request](https://github.com/microsoft/fluentui/pulls) from your branch to the `master` branch in `microsoft/fluentui`.

Members on the **fluentui** core team will help merge your changes.

## Updating from master

### Merging upstream master into your fork master

From time to time, your fork will get out of sync with the upstream remote. Use the following commands to get the master branch of your fork up up to date.

```
git checkout master
git pull upstream master
git push
```

### Merging upstream master into your current branch

Use these commands instead if you would like to update your *current* branch in your fork from the upstream remote.

```
git pull upstream master
git push
```