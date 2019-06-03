# Fabric 7.0 Update

Work is underway on the next major release of Fabric, which will be
released as Fabric 7 on June 11th 2019.
_On June 11th, the `fabric-7` and `master` branch will be "locked" in order to ensure a thorough and well-tested merge from `master` one last time._

:exclamation: **In order to prepare for the upcoming release, please consider building your application today against `React >= 16.8.1` using `TypeScript >= 3.5.1`.**

Fabric 7 will contain several improvements. The list below highlights changes that will require attention by consumers of Fabric in the coming months.

## Fluent theme by default

https://github.com/OfficeDev/office-ui-fabric-react/issues/8038

For the 7.0 release, we'll be switching the default styling for Fabric
React from MDL2 to Fluent, using the `@uifabric/fluent-theme` as the
base. We will strive to keep the delta between `@uifabric/fluent-theme`
and the default 7.0 Fluent styles as minimal as possible.

At a high level, this effort will be covered by two projects:
-   Applying Fluent styles to the default styles in `@uifabric/styling`.
-   Applying Fluent styles to all office-ui-fabric-react components.

A log will be kept at
https://github.com/OfficeDev/office-ui-fabric-react/issues/8038 of any
issues to watch out for when upgrading from Fabric 6, whether or not
you're using the Fluent theme. Note that the existing MDL2 styles will
only be available on Fabric 6.x and will not be retained in Fabric 7.

### [Beta Builds!](https://www.npmjs.com/package/office-ui-fabric-react?activeTab=versions)

There are [beta builds of Fabric 7](https://www.npmjs.com/package/office-ui-fabric-react?activeTab=versions) being published that you can try. As of writing, the most current release is `alpha030`: 

`npm i --save 'office-ui-fabric-react@7.0.0-alpha030`


### [Try Fluent on Fabric 6!](https://codepen.io/jasongore/pen/pYpZqX)
You can temporarily use `Customizer` to test Fluent styling on your components using Fabric 6 now!

To make sure your app will be ready for the new Fluent styles, we strongly encourage you to start using `@uifabric/fluent-theme` now. You can either use `FluentCustomizations` or create your own targeted customizations to slowly test and migrate your components to Fluent styling one at a time. 

[**This CodePen**](https://codepen.io/jasongore/pen/pYpZqX) shows examples of both.

To target all components with Fluent styling, you can use `Customizer` and `FluentCustomizations`:

```tsx
import { Customizer } from 'office-ui-fabric-react';
import { FluentCustomizations } from '@uifabric/fluent-theme';

render() {
  return (
    <Customizer {...FluentCustomizations}>
      ...
    </Customizer>
  );
}
```

You can also target components and slowly migrate them over to Fluent styling by constructing your own customizations based on `FluentCustomizations`:

```tsx
import { Customizer } from 'office-ui-fabric-react';
import { FluentCustomizations, FluentStyles } from '@uifabric/fluent-theme';

// You can add more components as needed here. A full list of components styled by Fluent can be found here:
// https://github.com/OfficeDev/office-ui-fabric-react/blob/master/packages/fluent-theme/src/fluent/FluentStyles.ts
const TargetedStyles = (({ Breadcrumb, Label, Toggle }) => ({ Breadcrumb, Label, Toggle }))(FluentCustomizations.scopedSettings);

const TargetedCustomizations = {
  // Fluent Theme is pulled in here. This may affect coloring on all components within Customizer, even those not targeted by scopedSettings.
  settings: FluentCustomizations.settings,
  scopedSettings: TargetedStyles
};

render() {
  return (
    <Customizer {...TargetedCustomizations}>
      ...
    </Customizer>
  );
};
```

## Migration

Fabric 7 is shipping the package `@uifabric/migration` which will ease the transition from Fabric 6 to Fabric 7.

Consider running the below in your source code directory. Beware that when run with the `-w` option it will modify files in-place, so ensure that files are committed to source control beforehand.

    npx '@uifabric/migration@7.0.0-alpha030' 7.0.0

## Dependencies

Additionally, two specific dependency upgrades are important, as they
will potentially have an impact on your projects going forward:

### React 16.8.x set as minimum version

https://github.com/OfficeDev/office-ui-fabric-react/issues/8041

This version of React unlocks the next generation of lifecycle events in
React (hooks), and lets us remove redundant state management code,
ultimately resulting in smaller bundle sizes. 16.8.x is still compatible
with deprecated lifecycle methods available in older versions of react
(such as componentWillMount, componentWillRecieveProps,
componentWillUpdate), but provides the opportunity to use the next
generation methods as well.

### TypeScript 3.5.x set as minimum version

https://github.com/OfficeDev/office-ui-fabric-react/issues/8040

As we continue to iterate Fabric and add features (such as Slots and
Tokens -
https://github.com/OfficeDev/office-ui-fabric-react/wiki/Slots-&-Tokens
), we intend to provide the best available story around type checking.
TypeScript 3.5 builds on the success 3.x releases and adds more
intelligent checks that let us reduce the use of "any" in types and
instead use accurate types.

## What's next?

:exclamation: **In order to prepare for the upcoming release, please consider building your application today against `React >= 16.8.1` using `TypeScript >= 3.5.1`.**

:exclamation: **While on Fabric 6, you can also individually migrate components to Fluent styling as shown below.**

We expect to have pre-release builds of Fabric 7 available early April 2019.
These pre-release builds will contain dependency upgrades and will also see
several deprecated APIs from Fabric 6 removed entirely. We would love
feedback on these builds so that we can continue to iterate towards the
release of Fabric 7 around May 1st.

Issues and work in progress can be seen at
https://github.com/OfficeDev/office-ui-fabric-react/projects/29