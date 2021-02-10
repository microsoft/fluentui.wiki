# Table of Contents

- [Goals](#goals)
- [Phase 1: Preparation](#phase-1--preparation)
  - [GitHub set up](#github-set-up)
  - [Background Research](#background-research)
  - [Component Spec](#component-spec)
- [Phase 2: Implementation](#phase-2--implementation)
- [Phase 3: Integration](#phase-3--integration)
- [Best Practices](#best-practices)
  - [Props interface](#props-interface)

# Goals

This article outlines the steps to follow to make a component that converges the existing components between Fabric and Northstar.

Converging is more than just combining the implementations of the Fabric and Northstar components. We're also taking the opportunity to:

- Clean up the API and align it with the APIs used for similar components across the industry.
- Add support for FluentUI concepts:
  - Composition - The basic logic of the component is separated from the styling so that a user can re-compose the component to create their own modified version of the component.
  - Slots - Subelements of the component can be replaced by the user
  - Tokens
- Make sure there is a defined upgrade path from Fabric and Northstar to the converged component.

# Phase 1: Preparation

## GitHub set up

### GitHub Epic

Create a GitHub Issue for your component, with the label `Type: Epic`. This will be used to track the convergence progress on this component. This should be the source of truth and most up to date information on convergence status **please keep this up to date as you make progress**.

- Issue Template: [Create new Convergence Epic Issue](https://github.com/microsoft/fluentui/issues/new?title=%5BComponentName%5D%20Convergence&body=%23%20Preparation%3A%0A-%20%5B%20%5D%20Open%20UI%20Research%20complete%0A%20%20-%20%5Blink%20to%20https%3A%2F%2Fopen-ui.org%2F%5D%0A-%20%5B%20%5D%20Comparison%20on%20v8%20and%20v0%20complete%0A%20%20-%20%5Blink%20to%20issue%5D%0A-%20%5B%20%5D%20Gather%20open%20GitHub%20issues%20related%20to%20component%20in%20epic%20issue%0A%20%20-%20%5Blink%20to%20issue%5D%0A-%20%5B%20%5D%20react-%2A%20package%20scaffolded%0A%20%20-%20%5Blink%20to%20package%5D%0A-%20%5B%20%5D%20Component%20Spec%20authored%20and%20reviewed%0A%20%20-%20%5Blink%20to%20spec%20in%20component%20package%5D%0A-%20%5B%20%5D%20%2A%2ADeliverable%3A%2A%2A%20Reviewed%20component%20spec%20%0A%0A%23%20Implementation%0A%5Blink%20to%20react-%2A%20package%20folder%5D%0A-%20%5B%20%5D%20Implement%20component%0A-%20%5B%20%5D%20Add%20storybook%20stories%0A-%20%5B%20%5D%20Add%20tests%20-%20Conformance%2C%20Unit%2C%20and%20VR%0A-%20%5B%20%5D%20Write%20README.md%20covering%20basic%20usage%0A-%20%5B%20%5D%20Write%20initial%20MIGRATION.md%20guide%20%28include%20v8%20and%20v0%29%0A-%20%5B%20%5D%20%2A%2ADeliverable%3A%2A%2A%20Experimental%20component%20ready%20for%20partner%20use%0A%0A%23%20Validation%0A-%20%5B%20%5D%20Add%20and%20validate%20in%20UI%20Builder%0A-%20%5B%20%5D%20Add%20and%20validate%20in%20docs%20site%0A-%20%5B%20%5D%20Validate%20with%20token%20pipeline%0A-%20%5B%20%5D%20Validate%20in%20product%0A-%20%5B%20%5D%20Finalize%20migration%20guide%0A%20%20-%20%5B%20%5D%20Author%20codemods%20%0A-%20%5B%20%5D%20%2A%2ADeliverable%3A%2A%2A%20Preview%20component%20ready%20for%20broader%2F3rd%20party%20use&labels=Type:%20Epic)
- Example Issue: [Separator Convergence #15759](https://github.com/microsoft/fluentui/issues/15759)

### Component package

There should be a package in the fluentui repo for the component, named like `react-componentname` (e.g. [`react-button`](https://github.com/microsoft/fluentui/tree/master/packages/react-button)). If the package doesn't exist yet, you can create a new one.

```bash
$ yarn create-package
```

Within the package, you can create a sub folder for the component. (Note: this command is pending PR [#16197](https://github.com/microsoft/fluentui/pull/16197)):
```bash
$ yarn create-component
```

Each package should generally contain one component, and any variants. For example, `react-button` contains `Button`, `MenuButton`, `SplitButton`, and `ToggleButton`, which are all variants of each other.

Make sure that the the README.md file is accurate and up to date for the component you are working on. Indicate the status as:

- WIP - Under active development not ready for use except in co-development situations
- Experimental - Ready for close partners surface may undergo significant changes
- Preview - Ready for public partners still a v0.x release surface may change between minors
- Stable - Ready for production use. v1.0 release breaking changes will be part of major releases

## Background Research

Before writing the spec, you should make sure to do some research to figure out the requirements for this control, and help inform the API design and implementation.

### Design Spec

Make sure there's a specification for the visual and interaction design for this component. Work with designers to get the process started if not, so that the spec is ready by the time you're ready to start implementing the component.

### Existing Fabric and Northstar versions

The Goal here is to identify important functionality/props that we should carry forward and record this comparison in an GitHub issue. It's also generally valuable as the component author that you take a deep look at what is already there are understand it.\
We do this by looking at three areas:

#### 1. Documentation

- [Fabric/v8 documentation](https://developer.microsoft.com/en-us/fluentui#/controls/web)
- [Northstar/v0 documentation](https://fluentsite.z22.web.core.windows.net/)

#### 2. Implementations

- [Fabric/v8 Fabric components: `packages/react/src/components`](https://github.com/microsoft/fluentui/tree/master/packages/react/src/components) - Note there are some independent packages as well
- [Northstar/v0 components: `packages/fluentui/react-northstar/src/components`](https://github.com/microsoft/fluentui/tree/master/packages/fluentui/react-northstar/src/components)

#### 3. Issues

Create a query for open GitHub issues related to this component, link notable ones that we should address in the converged component

- Example search: [`is:issue is:open tooltip`](https://github.com/microsoft/fluentui/issues?q=is%3Aissue+is%3Aopen+tooltip)

### Open UI Research

The [Open UI](https://open-ui.org/) project is working on standardizing UI component names and structures, but it is still in the early stages. If the component you're converging doesn't already have a research page on Open UI, you should do a survey of other established UI platforms and contribute it to Open UI to help with the standardization effort. This research will help inform the converged component's API, and help the Open UI effort to eventually create a standard for UI platforms.

Creating or updating an Open UI component research page is especially useful as an education and preparation tool for Fluent UI developers. You can find information on contributing here at https://open-ui.org/contribute. Fluent UI developers can participate in Open UI beyond creating or updating a component research page, but it is not required for Fluent UI development.

### Find open issues on GitHub

Create a query for open GitHub issues related to this component, and link it in the Epic issue for the component.
For example, a query for Tooltip might be [`is:issue is:open tooltip`](https://github.com/microsoft/fluentui/issues?q=is%3Aissue+is%3Aopen+tooltip).

- Here's an example issue: [☂ Tooltip: open issues to resolve in converged approach #15102](https://github.com/microsoft/fluentui/issues/15102)

## Component Spec

### Resources

- Start with the [Spec Template](Spec-Template)
- Refer to the [Best Practices](#best-practices) while designing the component

Write the spec in a file named `SPEC.md` in the component's folder. The spec should document your research above, and outline the proposed API, structure, and usage of the component.

The spec should include the following:

- Link to the GitHub epic issue
- Relevant background research
  - Details about what exists today in Fabric/v8 and Northstar/v0
  - Link to the Open UI research
  - Any relevant customer asks based on the open issues
- The proposed API: the set of props, slots, and tokens for the component.
  - Ideally you'd write the component's `.types.ts` file and use that directly as the API proposal.
- A few examples of code using the component. These could take the form of what would eventually be in an example from the documentation.
- A plan for migration from the v8 and v0 versions of the component.

### Spec Review

The reviewers will help to double check the spec, and the API is consistent with other Fluent UI controls. The review is _not_ intended to check every aspect of the design to ensure that the control works for all use cases--you are still accountable to create a high quality design for the control.

To get a review started:

- Create a pull request that contains `SPEC.md` and `.types.ts` (if applicable).
  - If you have any open questions, call them out with a comment on the PR.
  - Assign all of the core spec reviewers. Your PR should get signed off by at least one of these reviewers to be considered complete:
    - Levi (levithomason)
    - Miro (miroslavstastny)
    - Ben (behowell)
    - David (dzearing)
  - Anyone can provide input or feedback on Specs
- If needed, create a spec review meeting or use Spec Review - Office Hours to walk through the spec, and include a link to the PR in the meeting invite.
  - If you have access to the Fluent UI Internal Teams channel, post a link to the spec in the Convergence channel so people know to look at the spec. At-mention the reviewers to ensure it's on their radar.
- The spec does not have to be final with all issues or open questions resolved before merging the first draft.
  - If the open questions are large enough to warrant their own discussion, consider creating separate issues to track those open questions.

# Phase 2: Implementation

Once the first draft of the spec has been reviewed, you can get started on the implementation. This includes:

- The implementation of the control itself. You can follow examples of other converged components for the structure of the implementation, such as:
  - [Button](https://github.com/microsoft/fluentui/tree/master/packages/react-button/src/components/Button)
  - [Avatar](https://github.com/microsoft/fluentui/tree/master/packages/react-avatar/src/components/Avatar)
- Storybook stories in the react-examples package. You can get started by looking at existing storybook stories:
  - [Button examples](https://github.com/microsoft/fluentui/tree/master/packages/react-examples/src/react-button/Button)
  - [Avatar examples](https://github.com/microsoft/fluentui/tree/master/packages/react-examples/src/react-avatar/Avatar)
- Conformance tests that the component's API meets the standards for FluentUI
- Unit tests for the component's behavior
- Snapshot tests to verify the component's DOM structure doesn't change unexpectedly
- Visual regression (Screener) tests. For example:
  - [Button VR tests](https://github.com/microsoft/fluentui/blob/master/apps/vr-tests/src/stories/Button.stories.tsx)
- Documentation
  - Documentation comments in code for all public APIs
  - A `README.md` file in the component package
  - Documentation page on the docsite (\* once the docsite is available)
  - Initial migration guide from v8 and v0

# Phase 3: Integration

### Validation

The converged component can't be considered fully complete until it is validated in a real product. Work with a partner team to make sure that they can use it in their product.

### Migration guide

Make sure the migration guide from v8 and v0 is complete. Also write codemods to automate the migration process whenever possible.

### UI Builder

Make sure the component is supported in the UI builder tool.

_[TODO link to UI builder]_

### Token Pipeline

Make sure that the component's usage of tokens is compatible with the design tokens being delivered through the token pipeline.

# Best Practices

## Props interface

- A component's Props interface should extend `React.AllHTMLProperties<HTMLElement>`. It is expected by the customer that html attributes should be passed through to the root element.
- The interface should have an `as` prop of type `React.ElementType` to render the root element as an alternative element type.

For example:

```ts
export interface ExampleComponentProps
  extends React.HTMLAttributes<HTMLElement> {
  /**
   * The root element type of this component.
   *
   * @defaultvalue div (TODO update with the correct default for this component)
   */
  as?: React.ElementType;
}
```

### Context

When rendering a component (e.g. `<Link />`), it is expected that html attributes are passed through to the root element:

```jsx
// React input:
<Link as="a" data-automation-id="123"/>
// HTML output:
<a data-automation-id="123" />
```

However not all attributes are valid on all types of html elements.

```jsx
// React input:
<Link as="button" href="https://..." />
// **INVALID** HTML output:
<button href="https://..." />
```

Unfortunately, TypeScript does not have a way to make props interfaces extend different types depending on the property values. This is why we extend `HTMLAttributes` - at least this way, `href` is considered valid input; it will just be ignored when `getNativeProps` parses out valid `button` props which get spread on the root element.
