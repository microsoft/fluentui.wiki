# What to look for
This is a living list of things we look for in PRs to maintain a uniform, high standard across our codebase.
* Avoid usage of `any`. Use alternate methods like type overloading instead.
* Use JSDoc syntax for commenting. Always comment methods to explain their purpose, arguments, and output. In loops too, comment to explain what's being looped and what's being found/what operation's being done inside and why.
* Make sure to use `const` instead of `let` if a variable isn't being modified.
* If there's an opportunity to check for a null, do it. Try to catch null pointer exceptions.
* Use generics instead of union types when writing methods that take in & return arguments with different types.
* Variable/method/etc naming should be readable and consistent in language throughout a file/set of files.
* Spacing vs tabbing should be consistent - can usually be solved with Prettier.
* Lambda usage: appropriate is method will be passed as a callback so that `this` gets the right context.
* Give yourself enough time to review. The general wisdom is that it will take 1-2 hours per 200 lines of code.