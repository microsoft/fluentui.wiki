**These notes are a work in progress and will not be final until we approach release.**

## Summary

Fluent UI React version 8 (v8) is a little different than previous releases: we view it as an incremental release that will set up customers, partners, and contributors for the team's collective vision of improving the baseline components used in all Microsoft 365 experiences. Going forward we will be making smaller, easier to consume releases of Fluent UI.

Prior to the official release, you can start testing version 8 by installing the `beta` npm tag: `npm install @fluentui/react@beta`.

For a more detailed list of changes and features included in this release, see the [migration guide](Version-8%3A-Migration-guide).

Highlights:

1. **This is an incremental release**
    * No major visual changes
    * Limited API surface changes (mainly Button)
    * [Package restructuring](#package-restructuring) paves the way for smoother updates in the future
2. **[React strict mode support](#react-strict-mode-support)**
    * Unblocks use of [React strict mode](https://reactjs.org/docs/strict-mode.html) while developing applications
    * Unblocks adoption of [React concurrent mode](https://reactjs.org/docs/concurrent-mode-intro.html) once it's released
    * Converted some components to function components and removed deprecated lifecycle methods on the rest
3. **[Improved Button](#button-component)**
    * Smaller bundle size, better render perf
    * Introduction of design tokens and slots - looking for feedback!
4. `[IN PREVIEW]` **[Composition utilities](##in-preview-composition-utilities)**
    * A way of building components
    * Allows recomposing Fluent UI components without wrapping them
    * Used internally in Button
    * Still in preview--check it out and give feedback!

*Note: "v8" here refers to "version 8," not the v8 JavaScript engine.*

## Timeline
*Note: These dates are our best estimations.*

| Milestone | Date |
| -------- | -------- |
| v8 beta release  | Now available! |
| v8 official release  | (tentative) November 30, 2020 |

## What's in v8?

Note that this is **still subject to change before the official release.** Related work is tracked [here](https://github.com/microsoft/fluentui/projects/36).

### Package restructuring

As part of this release, we're starting to restructure our packages to pave the way for future updates.

#### `[Breaking]` Package renaming `office-ui-fabric-react` to `@fluentui/react`

Starting in v8, the `office-ui-fabric-react` name has been discontinued and you will need to install `@fluentui/react` instead. Note that as a consequence of some related changes, **deep imports are no longer supported.** [More details and migration tips here.](Version-8%3A-Migration-guide#package-renames)

#### `[Breaking]` `@uifabric` to `@fluentui` package renames

The `@uifabric` packages have been moved to the `@fluentui` scope, and in some cases renamed to better align with current conventions. [More details and migration tips here.](Version-8%3A-Migration-guide#uifabric-package-renames)

We plan to provide a codemod (not yet implemented) to help with picking up the renames, but in the meantime you can find the mapping between old and new names in the link above.

### React strict mode support

#### Full [strict mode](https://reactjs.org/docs/strict-mode.html) support for all suite components

In components exported by the main `@fluentui/react` suite package, we've removed usage of all features that are unsupported in strict mode, such as legacy React lifecycle APIs (`UNSAFE_*`) and `ReactDOM.findDOMNode`. This should unblock testing with strict mode, as well as adoption of [concurrent mode](https://reactjs.org/docs/concurrent-mode-intro.html) once it's released.

There may still be some more subtle strict/concurrent mode issues with components which can't be found just in a search for deprecated APIs (such as unsafe side effects in render lifecycles). If you encounter one of these, please file an issue.

(Exception: There are still a few components in `@fluentui/react-experiments` which use `UNSAFE_` methods, as well as the `@fluentui/react/lib/compat` Calendar and DatePicker. These were lower priority to fix due to their experimental or deprecated status. If you have a dependency on an experimental component and need strict/concurrent mode, please file an issue.)

#### `[Breaking]` Function component conversion

Some components have been converted from class components to function components (and the remaining components may be converted in a minor version).  In general this will not result in a significant change to the component API surface. However, there are a few important implications, [outlined in detail here](Version-8%3A-Migration-guide#function-component-conversions).

Main points:
- Class extension of components is no longer supported (exception: Picker components, BaseComponent)
- Changes to how the `ref` prop works.
- `ReactDOM.findDOMNode` is not supported for function components
- Directly accessing components' `state` is no longer supported
- More components properly implement controlled/uncontrolled behavior and standard onChange signatures

### Button component

Our button components have a long history and debt. In order to truly improve them, we are essentially re-writing them. We're doing so with a lens of formalizing a styling API that we plan to adopt in more and more components over time. This comes with a set of breaking changes.

The new Button is faster, smaller, and easier to customize. By default, Buttons now have no opinion about icons, menuing, or split button behavior, which has led to large bundle and performance hits for the most common cases in the past.

Please see the [`@fluentui/react-button` package README](https://github.com/microsoft/fluentui/blob/master/packages/react-button/README.md) for details about improvements and a migration guide.

If you would like to continue using the previous button components for now, update your imports to reference `@fluentui/react/lib/compat/Button`.

### Theming changes

We know that the number of possible theming approaches and lack of clear guidance has been confusing to Fabric/Fluent UI React users in the past, so for version 8 we've added `ThemeProvider` as a unified approach to applying and accessing themes.

Please see [this wiki page](How-to-apply-theme-to-Fluent-UI-React-components) and/or the [`@fluentui/react-theme-provider` package README](https://github.com/microsoft/fluentui/blob/master/packages/react-theme-provider/README.md) for details about usage and migration. Note if you're using the new Button, it's also required to use `ThemeProvider`.

The `Fabric` and `Customizer` components have been deprecated in favor of `ThemeProvider`. (If you're using `Customizer` for purposes besides theming, please let us know.)

### `[IN PREVIEW]` Composition utilities
These "In Preview" utilities are meant for component authors to try out and give us feedback on creating new components like we did with the new Button component. Note that these APIs are subject to change as we learn and iterate with component authors.

#### Customizability and component authoring
* A set of composition utilities and guidance on how to build customizable components.
* A set of utilities to help you provide contextual theme to components and retrieve the theme to build your own styles (a better alternative for `Customizer` and `Fabric`).

### Individual components: new features and breaking changes

In addition to the larger features outlined above, we've made some smaller features additions and breaking changes in individual components. [See the migration guide for details.](Version-8%3A-Migration-guide#individual-components-new-features)
