This page outlines the major commands used for development in the Fabric repo **master branch**.

(For versions before **7.79**, [see this page](Build-Commands-(before-7.79)).)

(For the **5.0** and **6.0** branches, [see this page](Build-Commands-(5.0,-6.0-Branches)).)

- Quick references
  - [Repo-wide commands](#quick-reference-repo-wide-commands)
  - [Package-specific commands](#quick-reference-package-specific-commands)
- [Repo-wide commands](#repo-wide-commands)
  - [Install and build](#install-and-build)
  - [Before check-in](#before-check-in)
  - [Troubleshooting](#troubleshooting)
  - [Advanced: adding packages/components](#advanced-adding-packagescomponents)
- [Package-specific commands](#package-specific-commands)

### Quick reference: repo-wide commands

These commands should be run from the root of the Fabric Git repo.

You can see all the available commands by looking at the `scripts` section of the [root `package.json`](https://github.com/OfficeDev/office-ui-fabric-react/blob/master/package.json).

| Command | Explanation |
|------------|------------|
|[`yarn`](#yarn-install)|Install dependencies and build most code|
|[`yarn start`](#yarn-start-repo)|Start demo site and inner development loop for `office-ui-fabric-react`|
|[`yarn build`](#yarn-build-and-yarn-buildfast)|Run a build on all packages|
|`yarn build:prod`|Runs a production build on all packages|
|`yarn buildci`|Runs build, lint, test and bundle <br/>**This command approximates CI build steps and is useful for validating your changes locally** |
|`yarn buildci:prod`|Runs production versions of build, lint, test and bundle |
|[`yarn buildto`](#yarn-build-and-yarn-buildto)|Run a build up to a certain package|
|`yarn clean`|Cleans package build output.|
|[`yarn codepen`](#yarn-codepen)|Use a local build in codepen|
|[`yarn change`](#yarn-change)|Create change files|
|`yarn lint`|Runs lint on all packages|
|`yarn test`|Runs unit tests on all packages|
|[`yarn update-snapshots`](#yarn-update-snapshots-repo)|Update Jest snapshots for all packages|
|[`yarn update-api`](#yarn-update-api-repo)|Update API review file for `office-ui-fabric-react`|
|[`yarn update-a11y`](#yarn-update-a11y-repo)|Update accessibility snapshots for `office-ui-fabric-react`|
|[`yarn scrub`](#yarn-scrub)|Revert the repo to a clean state *(commit or stash your changes first)*|
|[`yarn create-component`](#yarn-create-component)|Create a new experimental component|
|[`yarn create-package`](#yarn-create-package)|Create a new package|

### Quick reference: package-specific commands

These commands can be used in an individual package during development. You must `cd` to the package's folder before running the commands.

Most packages support the commands outlined below. You can see all the available commands for a package by looking at the `scripts` section of its `package.json`.

(**Do not run plain `yarn` (install) in an individual package.** This should only be run at the repo root.)

| Command | Explanation |
|------------|------------|
|[`yarn start`](#yarn-start-package)|Start inner development loop for current package|
|[`yarn build`](#yarn-build-package)|Build and run tests for current package|
|[`yarn clean`](#yarn-clean)|Clean up build output for current package|
|[`yarn update-snapshots`](#yarn-update-snapshots-package)|Update Jest snapshots for current package|
|[`yarn update-api`](#yarn-update-api-package)|Update API review file for current package|
|[`yarn start-test`](#yarn-start-test)|Start inner development loop for Jest tests|
|[`yarn just <taskname>`](#yarn-just)|Run an individual task|

# Repo-wide commands

In general, we abstract away the tooling behind `yarn` scripts. This way, we can avoid forcing developers to have global tools to be installed, other than what was already available from node.js.

You can see all the available commands by looking at the `scripts` section of the [root `package.json`](https://github.com/OfficeDev/office-ui-fabric-react/blob/master/package.json).

## Install and build

### `yarn` (install)

`yarn` installs dependencies. It should be run immediately after each `git pull` or `git merge` to get your repo back into a consistent state that allows for development. 

If you've added/updated any dependencies, running `yarn` will automatically install those and add them to `yarn.lock`. Updates to this file *must* be checked in with your other changes.

### `yarn builddemo`

Since most of our development work is on `office-ui-fabric-react` (OUFR), this command will build **up to OUFR**: packages it depends on, OUFR itself, and `fabric-website-resources` which powers `yarn start`. (Note: This is the same as running `yarn buildto fabric-website-resources --min`).

### `yarn start` (repo)

After running `yarn builddemo`, you are ready to start innerloop development!

To see a demo app with the OUFR components and much of our development happens inside the OUFR package. We make it very easy to begin developing there. Simply run `yarn start`. Note this starts  `webpack-dev-server` only on OUFR. This command relies on certain other projects having been built. If it fails to find some files, stop the command, run `yarn builddemo`, and try `yarn start` again.

### `yarn build` and `yarn buildfast`

`yarn build` does a full rebuild in production mode.

`yarn buildfast` builds only projects that changed.

### `yarn buildto`

`yarn buildto [project]` is a command for building dependent packages up to a certain package. That means the specified package and its dependencies would be built. The project name can be just a substring. For example:

`yarn buildto office` would build `office-ui-fabric-react` package and its dependencies. If more than one project is matched, all the matched packages and their dependencies would be built in reverse topological order.

#### Common options

These options work with either `build`, `buildfast`, or `buildto`, and can be combined together. Note that since these are `yarn` scripts, you must include a `--` after the script name but before any options: e.g. `yarn buildfast -- --min`.

- `--min`: Build but don't run tests, e.g. `yarn buildfast -- --min`

- `--production`: Do a production-mode build, e.g. `yarn buildfast -- --production`

### `yarn codepen`

In our bug templates, we encourage bug reporters to submit codepen examples. It is sometimes helpful to directly run those examples against in-development code. Run `yarn codepen` to generate several `<script>` tags to be pasted in the HTML section of the codepen. This command fires up a `webpack-dev-server` along with an `ngrok` instance to provide a proxy tunnel into the local server from the codepen site. (Note that the URL will only work as long as the `yarn codepen` command is running.)

## Before check-in

### `yarn change`

After you've checked changes into a local branch, you'll need to create change file(s) using `yarn change` and then commit them. A change file tells [beachball](https://github.com/microsoft/beachball) how to increment each package's semantic version (semver) upon publish. The message in the change file will be included in the package release notes, so make it brief but informative.

### `yarn update-snapshots` (repo)

We use Jest snapshots heavily in our repository. In fact, all the examples are snapshotted. So, even the most granular change within our component code will probably require an update to the snapshots. These updates are expected to be checked in along with the component code.

This command can either be run at the repo root to update all projects' snapshots, or in an individual project to update that project's snapshots.

### `yarn update-api` (repo)

To ensure Fabric has a consistent API that is semver-friendly, we need a way to make sure any public API changes are vetted in our PR review process. When a public API is changed, you will need to run `yarn update-api` to update the API review file (generated by `api-extractor`). These updates need to be reviewed and checked in along with the API code changes themselves. 

This command can either be run at the repo root to update the OUFR API file, or in an individual project to update that project's API file.

## Troubleshooting

### `yarn scrub`

**WARNING: Commit or stash any changes you want to keep before running this command!**

This command **permanently removes** all `node_modules`, build output, and other untracked files or uncommitted changes. It can sometimes help resolve strange build or install errors.

**Always** run this command when switching between major release branches (`master`, `6.0`, `5.0`) due to install structure differences and the significant number of changed files. (It shouldn't be needed if you're just switching between an official branch like `master` and one of your own branches.)

## Advanced: adding packages/components

### `yarn create-component`

Use this command to create a new experimental component from a template.

See the [New Component](New-Components) page for details on how this works.

### `yarn create-package`

Use this command to create a new package inside the Fabric repo using a template: `yarn create-package your-package-name`. This is conceptually similar to the `create-component` command above, and it's a much more reliable approach than copying files manually.

# Package-specific commands

These commands can be used in an individual package during development. You must `cd` to the relevant package's folder before running the commands.

You can see all the available commands for a package by looking at the `scripts` section of its `package.json`: for example, to see the commands for the `experiments` package, look at [`packages/experiments/package.json`](https://github.com/OfficeDev/office-ui-fabric-react/blob/master/packages/experiments/package.json).

**Do not run plain `yarn` (install) in an individual package.** This should only be run at the repo root.

### `yarn build` (package)

Build and run tests for the current package. In most packages, it accepts the `--min` and `--production` flags used by the repo-wide build commands. Note that since this is a `yarn` script, you must include a `--` in the argument list before any flags: `yarn build -- --min`.

### `yarn clean`

Cleans the package build artifacts. Combined with the `yarn build` command, this has the effect of a rebuild.

### `yarn update-snapshots` (package)

Update `jest` snapshots for a particular package. (Not available in all packages.)

### `yarn update-api` (package)

Update the API review file for a particular package. (Not available in all packages.)

### `yarn start` (package)

Start an inner development loop for a particular package. (Not available in all packages.)

### `yarn start-test`

This command (not available in all packages) starts an "inner loop" for `jest` tests. It fires up `jest` in watch mode, and by default will only run tests that it detects are relevant to modified files.

To focus on a single file, you can include a filename pattern in the command to make it faster:

`yarn start-test TextField` 

### `yarn just`

Fabric uses the [`just`](https://github.com/kenotron/just-task) build system. All build, test, and lint tasks are defined as `just` tasks. These tasks are sequenced in parallel and series in a deterministic way according to the definition inside the project's `just-task.js`. 

To run only an individual task, you can use `yarn just`. Some (non-comprehensive) examples:
- `yarn just ts`
- `yarn just ts:commonjs`
- `yarn just lint`
- `yarn just jest`

Open the project's `just.config.js` and/or the repo-wide `scripts/just.config.js` to see the available task names.