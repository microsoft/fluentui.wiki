> 🚨🚨 **This page is primarily about `@fluentui/react-components` ("v9") and `@fluentui/react` ("v8") and related packages.** 🚨🚨&nbsp; [See this page for `@fluentui/react-northstar` ("v0").](https://github.com/microsoft/fluentui/blob/master/packages/fluentui/e2e/README.md)

## Overview

Some scenarios, particularly those relating to focus management, cannot be realistically/reliably tested with jsdom. In these cases we use [Cypress](https://docs.cypress.io/) for testing with a real browser. ([See this page for other types of tests.](Testing))

On top of Cypress, we use [Cypress component testing](https://docs.cypress.io/guides/component-testing/introduction) with [`@cypress/react`](https://github.com/cypress-io/cypress/blob/master/npm/react/README.md) to enable directly mounting the components within the test file, rather than running tests against Storybook or some other URL.

We also use [`cypress-real-events`](https://github.com/dmtrKovalenko/cypress-real-events/blob/develop/README.md) in some cases to directly fire events using the Chrome dev tools protocol, which enables some additional event types beyond what Cypress provides and could be considered more realistic.

## Recommended reading

Cypress has excellent documentation. Rather than repeating everything here, it's recommended that you check out their introductions to some key topics:

- [High-level overview](https://docs.cypress.io/guides/overview/why-cypress)
- [How it compares to other testing tools](https://docs.cypress.io/guides/overview/key-differences)
- **[Introduction to testing with Cypress](https://docs.cypress.io/guides/core-concepts/introduction-to-cypress) (highly recommended)**
  - Note that with Cypress component testing, we use `@cypress/react`'s `mount()` instead of `cy.visit()` (but most other things should be the same)
- **[Retry-ability](https://docs.cypress.io/guides/core-concepts/retry-ability) (highly recommended)**
- [Return values and aliases](https://docs.cypress.io/guides/core-concepts/variables-and-aliases)

## Running tests

To start Cypress for a particular package, `cd` to the package folder and run `yarn e2e`. By default it will start an interactive test run in a browser; you can specify `--mode run` for a headless run like in CI.

(Implementation details: The `e2e` command is defined under `bin` in `scripts/package.json` so that it's available to all packages. It runs a [wrapper script](https://github.com/microsoft/fluentui/blob/master/scripts/cypress.js) that provides helpful options and mimics config extension.)

## Writing tests

### Structure

Tests are located as follows:

- v9: in the component package's `e2e` folder, `packages/react-<component>/e2e/<ComponentName>.e2e.tsx`
- v8: in `react-examples`: `packages/react-examples/<package-name>/<ComponentName>/e2e/<ComponentName>.e2e.tsx`

Within each file, the tests are structured similarly to Jest or Mocha using `describe()` and `it()`, with optional before/after hooks. Cypress also supports modifying test configuration (such as viewport size or retries) per `describe()` or `it()`. [More details on test structure and options here.](https://docs.cypress.io/guides/core-concepts/writing-and-organizing-tests#Writing-tests)

### Critical differences from Jest

Cypress commands are **[asynchronous](https://docs.cypress.io/guides/core-concepts/introduction-to-cypress#Commands-Are-Asynchronous)**: the code inside your `it()` queues the commands to be run later. The link has some good examples of how this affects the way you write tests.

Most commands are also **[retry-able](https://docs.cypress.io/guides/core-concepts/retry-ability)**: they'll automatically re-run until they succeed (up to the timeout).

Assertions with `.should()` (next section) are also asynchronous and retry-able.

### Asserting

The assertion syntax in Cypress is a bit different than Jest. It uses [Chai-style assertions](https://docs.cypress.io/guides/references/assertions#BDD-Assertions), and most often, you'll write assertions with `.should()` due to the asynchronous nature of Cypress commands and their retry-ability. A few examples:

```js
cy.get('#greeting').should('have.text', 'hello world');
cy.contains('hello world').should('exist');
cy.get('li.selected').should('have.length', 3);
cy.focused().should('have.text', 'click me');
```

You can find [more examples of common assertions here](https://docs.cypress.io/guides/references/assertions#Common-Assertions).

#### 🚨 Be careful about negative assertions!

Especially with the async/retried nature of Cypress commands, there are [many ways a negative assertion might pass when you don't expect it](https://docs.cypress.io/guides/references/assertions#Negative-assertions). It's best to only use negative assertions to verify that a specific condition is _no longer present_ after an action.

For example: suppose you're testing a menu and want to verify that an option is _not_ present. Since Cypress actions and assertions are run asynchronously, the code below could easily pass _even if the menu hasn't finished opening yet!_

```js
cy.contains('Button that opens menu').click();
cy.contains('Not an option').should('not.exist'); // is the menu even open yet? ¯\_(ツ)_/¯
```

Instead, you need to wait for the menu to open before testing that the option is absent:

```js
cy.contains('Button that opens menu').click();
cy.contains('Good option').should('exist'); // menu is open
cy.contains('Not an option').should('not.exist'); // and this option isn't included
```

On a similar note: if the component runs some kind of action after mount (such as FocusTrapZone bringing focus into the zone), verify that the action is finished and the initial expected state is present before starting interactions for the actual test.

### Interacting with elements

For interactions, you have a choice of [Cypress's built-in interaction methods](https://docs.cypress.io/guides/core-concepts/interacting-with-elements) or [cypress-real-events](https://github.com/dmtrKovalenko/cypress-real-events/blob/develop/README.md). There are pros and cons to each of these approaches.

|                                          | Built-in                       | cypress-real-events                    |
| ---------------------------------------- | ------------------------------ | -------------------------------------- |
| Example APIs **(not a full list)**       | `cy.click()`, `cy.type()`, etc | `cy.realClick()`, `cy.realType()`, etc |
| Type of events fired                     | simulated                      | real (via Chrome dev tools protocol)   |
| Can press tab key                        | ❌                             | ✅                                     |
| Can hover                                | ❌                             | ✅                                     |
| Extra validation or user emulation steps | ✅                             | maybe                                  |

Generally we prefer using real events, but it's possible that you could run into a case where the [additional validation of Cypress's events](https://docs.cypress.io/guides/core-concepts/interacting-with-elements) could provide value: for example, verifying that the clicked element is visible or waiting for animation to finish.

## Tips and common issues

### Think like a user

When writing tests, think about **how would a user view and interact with the component?** For example:

- Prefer querying by text or label rather than className
- Rather than manually calling `.focus()` on an element, prefer clicking it, or focusing and activating it with the keyboard

### Verify that the expected state exists before verifying something is absent

Mentioning this again because it's a very easy trap to fall into. [See "Asserting" above for details.](#asserting)

Also, if the component runs an action on mount, verify that the action is finished before doing anything else.

### `cy.contains()` will match substrings

Suppose you have this HTML:

```html
<div>
  <label>a field <input type="text" /></label>
  <button>a</button>
</div>
```

If you want to get the button but you do `cy.contains('a')`, it will give you the label instead!

One way around this is to use more informative, specific text, but there's also `cy.contains(selector, text)` which allows narrowing by a CSS selector before looking for text: for example, `cy.contains('button', 'a')`.

### Testing that nothing is focused

Use `cy.focused().should('not.exist')`, NOT an assertion about `body`. Even though `document.activeElement` is probably `body` in that case, Cypress gets the focused element using `:focus`, which never goes to `body`.

### Waiting

Cypress does provide a `cy.wait(ms)` method, but it's best if you can think of an actual UI condition to wait for instead.
