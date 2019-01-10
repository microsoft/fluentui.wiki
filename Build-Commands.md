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

 