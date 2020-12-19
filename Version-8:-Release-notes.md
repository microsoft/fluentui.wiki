**These notes are a work in progress and will not be final until we approach release.**

## Summary

Fluent UI React version 8 (v8) is a little different than previous releases: we view it as an incremental release that will set up customers, partners, and contributors for the team's collective vision of improving the baseline components used in all Microsoft 365 experiences. Going forward we will be making smaller, easier to consume releases of Fluent UI.

Prior to the official release, you can start testing version 8 by installing the `beta` npm tag: `npm install @fluentui/react@beta`.

For a more detailed list of changes and features included in this release, see the [migration guide](Version-8%3A-Migration-guide).

Highlights:

* **No major visual changes**
* **[Package restructuring](#package-restructuring)** paves the way for smoother updates in the future
* **[React strict mode support](#react-strict-mode-support)**
  * Most components converted to function components with hooks
  * Unblocks use of [React strict mode](https://reactjs.org/docs/strict-mode.html) while developing applications
  * Unblocks adoption of [React concurrent mode](https://reactjs.org/docs/concurrent-mode-intro.html) once it's released
* **[Theming improvements](#theming-changes)**: providing a unified way to apply and access themes
* Enhancements and smaller breaking changes to individual components, including deprecated API surface removal -- see [migration guide](Version-8%3A-Migration-guide#individual-components-new-features) for details
* **Previews** of what's up next:
  * [Improved Button](#in-preview-improved-button) with smaller bundle size and better performance
  * [Composition utilities](#in-preview-composition-utilities)

*Note: "v8" here refers to "version 8," not the v8 JavaScript engine.*

## Timeline

The version 8 beta is available now. Try it out with `npm install @fluentui/react@beta`.

Due to delays in working with partner teams to validate the new version (compounded by holidays), we're now hoping to release in January but don't have a set date yet.

## What's in v8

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
- The `ref` prop now consistently returns the root element of the component (or for portaled components, returns the root element within the portal)
- `ReactDOM.findDOMNode` is not supported for function components
- Directly accessing components' `state` is no longer supported
- More components properly implement controlled/uncontrolled behavior and standard onChange signatures

### Theming changes

We know that the number of possible theming approaches and lack of clear guidance has been confusing to Fabric/Fluent UI React users in the past, so for version 8 we've added `ThemeProvider` as a unified approach to applying and accessing themes.

Please see [this wiki page](How-to-apply-theme-to-Fluent-UI-React-components) and/or the [`@fluentui/react-theme-provider` package README](https://github.com/microsoft/fluentui/blob/master/packages/react-theme-provider/README.md) for details about usage and migration.

The `Fabric` and `Customizer` components have been deprecated in favor of `ThemeProvider`. (If you're using `Customizer` for purposes besides theming, please let us know.)

### Individual components: new features and breaking changes

In addition to the larger features outlined above, we've made some smaller features additions and breaking changes in individual components. [See the migration guide for details.](Version-8%3A-Migration-guide#individual-components-new-features)

## What's in preview

### `[IN PREVIEW]` Improved Button

As part of cleaning up the library, many of the components are being reworked. Each reworked component will be built out of a separate sub-package which will have its own versioning, allowing major releases of the suite package to further scope code changes to smaller units.

The first reworked set of components is the buttons, which were overdue for cleanup. The new versions are available in the `@fluentui/react-button` package as a pre-release. They're not exported from `@fluentui/react` in version 8 since we're not yet ready to update all old Button references to the new one, but customers are welcome to migrate to the new Button and provide feedback before we release.

Please see the [`@fluentui/react-button` package README](https://github.com/microsoft/fluentui/blob/master/packages/react-button/README.md) for details about improvements.

*(Note: when the beta was announced, we planned to officially release the new buttons with version 8 and export them by default from `@fluentui/react`. However, it became apparent that a bit more time was needed to ensure that we're using the right patterns to provide a good foundation for building components moving forward.)*

### `[IN PREVIEW]` Composition utilities
These "In Preview" utilities are meant for component authors to try out and give us feedback on creating new components like we did with the new Button component. Note that these APIs are subject to change as we learn and iterate with component authors, so it's not recommended to use them in production yet.

See the `@fluentui/react-compose` ["next" version readme](https://github.com/microsoft/fluentui/tree/master/packages/react-compose/src/next) for information about the latest version of the utilities.

## Migration guide

[See this page](Version-8%3A-Migration-guide#individual-components-new-features) for details on migrating to version 8, including a full list of breaking changes.
