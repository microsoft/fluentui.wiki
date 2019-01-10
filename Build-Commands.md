There are lots of npm run scripts inside the package.json as well as tasks inside `/scripts` folder. These can overwhelming. This page hopefully will demystify and help you understand these better.

## `npm install`: run after `git clone` and `git pull`

First off, the most common command is `npm install`. It is what should be run immediately after each `git pull` or `git merge` to get your repo back into a consistent state that allows for development. Since most of our development work is on OUFR, this command will build projects UP TO OUFR for you.

## `npm start`: the innerloop for `office-ui-fabric-react`

Much of our development happens inside the OUFR package, we make it very easy to begin developing there. Simply run `npm start`. Note this starts a `webpack-dev-server` only on OUFR. This command relies on some portions of the projects to be built. If this command fails to find some files, likely you'll need to just run `npm install` and retry again.

## `npm run build`: rebuilds everything in production mode

When you want an output of what the final production mode build looks like, run `npm run build`.

## `npm run buildfast`: incremental build

When you've built before and want to just simply build all that had changed, run `npm run buildfast`.