There are lots of npm run scripts inside the package.json as well as tasks inside `/scripts` folder. These can overwhelming. This page hopefully will demystify and help you understand these better.

# Repo wide commands
In general, we abstract away the tooling behind npm run scripts. This way, we can avoid forcing develops to have global tools to be installed other than what was already available from node.js.

## `npm install`: run after `git clone` and `git pull`

First off, the most common command is `npm install`. It is what should be run immediately after each `git pull` or `git merge` to get your repo back into a consistent state that allows for development. Since most of our development work is on OUFR, this command will build projects UP TO OUFR for you.

## `npm start`: the innerloop for `office-ui-fabric-react`

Much of our development happens inside the OUFR package, we make it very easy to begin developing there. Simply run `npm start`. Note this starts a `webpack-dev-server` only on OUFR. This command relies on some portions of the projects to be built. If this command fails to find some files, likely you'll need to just run `npm install` and retry again.

## `npm run build`: rebuilds everything in production mode

When you want an output of what the final production mode build looks like, run `npm run build`.

## `npm run buildfast`: incremental build

When you've built before and want to just simply build all that had changed, run `npm run buildfast`.

## `npm run change`: create change files

After you've checked into a local branch some changes. You'll need to check in a changefile which a file that instructs `Rush` to understand how to increment the semantic version (semver) upon publish. This is equivalent to `rush change`.

## `npm run update-snapshots`: update `jest` snapshots

We use `jest` snapshot heavily in our repository. In fact all the examples are snapshotted. So, even the most granular change within our component code will probably require an update to the snapshots. These updates are expected to be checked in along with the component code.

## `npm run update-api`: update `api-extractor` snapshots

In order for Fabric to have a consistent API that is semver friendly, our developers need a way to make sure any public API changes are vetted in our PR review process. When a public API is changed, you will need to run `npm run update-api` to update that snapshot. These updates need to be reviewed and checked in along with the API code changes themselves. 

## `npm run rush-update`: updates the lock files for when dependencies are modified

Sometimes during development, npm package dependencies are modified in some `package.json` file. Be sure to run `npm run rush-update` to install these new dependencies and update the dependency version lock files. These updated lock files *should* be checked in along with the `package.json` file.

`npm run generate` is an alias to this command

## `npm run create-component`: Template to create new components

Run this command to create a new component with the help of a template.

See the [New Component](New-Components) page for details on how this works.

## `npm run create-package`: Template to create a new package

There is no need to copy existing package when a new package to be created inside the Fabric repo. Run `npm run create-package` to create a package. This is conceptually similar to the `create-component` command above.

## `npm run codepen`: Verify pre-committed changes with fast innerloop against codepen

In our bug templates, we encourage bug reporters to submit codpen examples. It is sometimes very nice to be able to directly use those examples against in-development code. Run this command `npm run codepen` to generate several `<script>` tags to be pasted in the HTML portion. This command fires up a `webpack-dev-server` along with an `ngrok` instance to provide a proxy tunnel into that server from the codepen site.

# Package specific commands
There are some commands that are only for individual packages during development.

## `npm run build`

This is just like the build command for the repo, but targeted within a single package. It can take in some flags like `npm run build -- --production`. Note that since this is a npm run script, any flags passed in should be separated with a `--`.

## `npm run clean`

Cleans the package build artifacts. Combined with the `npm run build` command, this has the effect of a rebuild.

## `npm run update-snapshots`

You can update `jest` snapshots one package at a time. Though it is recommended to just do this at the repo level.

## `npm run update-api`

You can also update the API snapshots one package at a time. Again, it is recommended that you would run this at the repo root level.

## `npm start`

Innerloop development of any of the packages other than OUFR would require you to run `npm start` at the right package. Note that `npm` recognizes `start` as a command and means exactly the same thing as `npm run start`.

## `npm run start-test`

This enables an innerloop development of `jest` tests. It fires up `jest` in watch mode, and by default will only run tests that it detected has changed according to what files had been modified.

When you are focusing on a single unit test file, you can use the `jest` test file pattern feature to scope the run to make it faster:

`npm run start-test footest` 

## `npm run just`

Fabric uses the [`just`](https://github.com/kenotron/just-task) build system. All build, test, lint tasks are defined as `just` tasks. These tasks are sequenced in parallel and series in a deterministic way according to the definition inside `/scripts/just-task.js`. To run some of these tasks individually, you can call it this way:

`npm run just ts:commonjs` 

or 

`npm run just jest-watch`
 