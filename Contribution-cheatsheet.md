## Getting set up

You need the right software and setup.

https://github.com/microsoft/fluentui/wiki/Setup

* Git
* Node
* VS Code (or other editor of choice)
* Sourcetree (optional)

You need to fork (press fork on the repo)

You need to clone the fork and set up your `upstream` remote:

```
git clone https://github.com/{yourgithubalias}/fluentui
cd fluentui
git remote add upstream https://github.com/microsoft/fluentui.git
```

## Building

https://github.com/microsoft/fluentui#building-the-repo

A clean full build usually involves these steps:

`yarn` - install everything.

At this point you have options:

At the root:

`yarn build` - build everything.
`yarn buildto {package}` - build up to a package.
  * `yarn buildto @fluentui/react`

You can also change directories to any package under `packages/*` and run `yarn build` to build individual things, though keep in mind that this may require dependencies to be built first (refer to `buildto`)

The repo has a few important top-level folders:

`/scripts/` - Contains shared build tools
`/packages/` - Contains all shared packages
`/apps/` - Contains app projects which aren't intended to be published packages (website, test apps, etc)

*Note that under `/packages/` we will be doing housecleaning to separate platforms to make things easier to find from within.*

## Let's make a fix

More details here: https://github.com/microsoft/fluentui/wiki/Development-Workflow
* Getting ramped up with your build environment
* Let's make a change
* Review process
* Looking at build errors and getting a passing build
* How to get help

### What contracts do we adhere to and consider

We follow semantic versioning:

* patches - Changes which are backwards/forwards compatible.
* minors - New features
* majors - Breaking changes (removal of features) - avoid this without coordinating a major release.

We make sure that we follow these things:

* A11y standards. If there is a standard to follow we follow it.
* High contrast OS support. We currently add high contrast media query overrides in styling to fall back to system colors in HC OS mode.
* Focus rectangles are always hidden unless the user interacts with keyboard. (`useFocusRects` hook helps.)
* Recently we introduced `isConformant` test abstraction to validate general expectations for React components in tests.

What affects the contract:

* API surface
* DOM shape
* CSS rules
* Behaviors
* Performance or load-order characteristics
* Top level import file names and paths

What are not:

* File names and paths
* File name casing

### What's a good fix vs bad?

#### Good fixes

  * Don't break contracts without the right semantic versioning.
  * Have little performance implications.
  * Have thorough tests (functional, snapshot, perf, visual regression as appropriate.)
  * Have great documentation.
  * Improvements that are backwards compatible
  * Changes that with low overhead that make the feature more complete

#### Bad fixes

  * Anything which breaks the contract without following semantic versioning
  * Things which benefit a specific scenario but penalize others
  * Things which someone couldn't look at and explain
    * Hacky prop additions like `enableRootElementFocusFixOverride`
    * Inconsistent prop additions `onChange(value, value2)` instead of `onChange(ev, value)`.
  * Introduction of unvetted 3rd party dependencies that will affect downstream partners without any guidance on how they should deal with it.
  * Undocumented features

### A few details

If you're modifying API, your build will fail because we use a tool called `api-extractor.` To update api contracts you must run `yarn update-api` in the corresponding project.

If you're changing the dom shape, your build may fail if there are snapshot tests validating this (almost always there are.) To update snapshots, you must run `yarn update-snapshots` in the corresponding project.

If you're adjusting project dependencies, you may need to run `yarn` at the root to update the yarn lockfile. PLEASE be careful not to introduce unwanted dependencies here, and in particular, do not add untrusted 3rd party dependencies without consulting owners/leads.

### Before submitting, check these

- [ ] It builds
- [ ] Tests pass
- [ ] Lint passes
- [ ] You have adequate test coverage

### Submitting a fix

1. Create your branch on your fork
2. Push changes to it
3. **Important:** Run `yarn change` to create a changefile. This command will detect which packages changed and ask you if it's a patch/minor/major and what your release notes are. You answer these, it creates a json file which you will need to push to your branch.
  * Note you may need to add `yarn change -b upstream/master` if you're on a Mac so that the tool compares your changes against the right branch.
  * The comments you include in the change file will show up in the release notes for the package. Please write meaningful things such as:

> MyComponent: added `foo` property to allow customers to apply foo  styling.

4. Go to your fork and to the PRs section to submit a PR
5. Please fill out the title and description to be meaningful and include screenshots as needed.

Bad:

![](https://i.imgur.com/PTePJSq.png)

Good:

![](https://i.imgur.com/SEaFS1L.png)

6. Know who is responsible for reviewing your change and reach out to them. Check the owners. Check assignments. Make sure they know you're waiting by talking with them over Teams chat; it will ensure your changes make sense and get and merged. Communicating is really important here, as things can be dismissed/ignored when we don't understand each others' needs.

### Things you might find after you submit

#### Performance regressed

#### Bundle size regressed

Adding large amounts of code, or even a few imports that seem innocent, to a component can regress bundle for everyone. The build may complain about this. There are ways to compensate for this.

Can the feature be separated from the component? This might require the component to have more configurability, but sometimes separating out a hook or component, or adding a prop to inject the override can avoid penalizing everyone.

Can you reduce bundle elsewhere? Sometimes repeat code can contribute to bloat. Can you find ways to reduce repeat code?

### What about breaking changes?

First, try not to break. It creates disruption for everyone. Can you deprecate old, and support old and new? (Search for `warnDeprecations` usage.)

If you need to break things, stage a `/next` folder. Duplicate code in there. You can opt into the breaking change in your product by referring to the path import.

When the major changes have been vetted and are final, we will coordinate a major release. Please work with leads to coordinate the release of the /next updates.


### Packaging and versioning within the repo

Historically we have released "suite" packages only. We are moving to a sub-package model over time, where individual components live within their own package and use their own versioning. This means that major releases of one component don't require a major release of another unrelated one.

Suite packages will still export a set of sub packages and will not take major re-exported dependency changes without major releasing themselves. This is done on a less frequent cadence to avoid too much required churn on partners.

## See nightly builds

https://uifabric.visualstudio.com/UI%20Fabric/_build?definitionId=104

## Getting help

1. Use the Microsoft 1ES extension:
https://docs.opensource.microsoft.com/tools/browser.html

2. Be familiar with the CODEOWNERS list
https://github.com/microsoft/fluentui/blob/master/.github/CODEOWNERS

3. Use Teams chat to:
  * Ping codeowners directly for help
  * Ping the assigned owner for the issue/PR for help
  * Ask the community for help

4. Not getting traction? Ask leads for help:
  * React - Justin Slone (EM), Paul Gildea (PM)
  * Web components - Chris Holt (EM)

