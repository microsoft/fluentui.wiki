> 🚨🚨 **This page is primarily about `@fluentui/react-components` ("v9") and `@fluentui/react` ("v8") and related packages.** 🚨🚨&nbsp; [See this page for `@fluentui/react-northstar` ("v0").](https://github.com/microsoft/fluentui/blob/master/packages/fluentui/e2e/README.md)

Some scenarios, particularly those relating to focus management, cannot be realistically/reliably tested with jsdom. In these cases we use [Cypress](https://docs.cypress.io/) for testing with a real browser. ([See this page for other types of tests.](Testing))

To launch Cypress, we use a [wrapper script](https://github.com/microsoft/fluentui/blob/master/scripts/cypress.js) that provides helpful options and mimics config extension. This wrapper script is invoked as `yarn e2e` (the alias is defined under `bin` in `scripts/package.json` so that it's available to all other packages) and has the following options relevant to local runs:

- `--mode` (required): `run` for a headless run, `open` for an interactive run
- `--port`: Port number storybook is running on, if not 3000

Tests are located as follows:

- For v9:
  - Test files are in each component package's `e2e` folder: `packages/react-<component>/e2e/<ComponentName>.e2e.ts`
  - Currently tests can only run against stories from the "official" storybook
- For v8:
  - Test files are all under `react-examples`: `packages/react-examples/<package-name>/<ComponentName>/e2e/<ComponentName>.e2e.ts`
  - Tests can use either E2E-specific stories or doc site examples. E2E-specific stories are under `packages/react-examples/<package-name>/<ComponentName>/e2e/<ComponentName>.<StoryName>.stories.tsx` and will only be loaded in the storybook if the query param `?e2e=1` is present.

More content coming soon.

gotchas/interesting

- may have to refresh cypress-controlled browser to get story updates (it will automatically re-run on test updates but not always story updates)
- chai-style assertions https://www.chaijs.com/api/bdd/
- use real events (especially keys, clicks) https://github.com/dmtrKovalenko/cypress-real-events
- some types of assertions automatically retry
- how to do other things besides wait()
- be careful with negations (they have notes about that)
- prefer querying items by text with `contains()` but be sure it's unique (substrings will match) and/or make the query more specific by including an element type
- very timing-sensitive...
- testing that nothing has focus: `cy.focused().should('not.exist')` (even if `document.activeElement` is `body` it won't get `:focus`)

writing a test

- is there a doc site example it makes sense to test against? if so use that; otherwise add Whatever/e2e/Whatever.Something.stories.tsx
