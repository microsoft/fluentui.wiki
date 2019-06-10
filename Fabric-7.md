Work is underway on the next major release of Fabric, which will be
released as Fabric 7 on June 11th 2019.
_On June 11th, the `fabric-7` and `master` branch will be "locked" in order to ensure a thorough and well-tested merge from `master` one last time._

## Dependencies

**React >= 16.8.1** - Required

**TypeScript >= 3.3** - Required. (`TypeScript >= 3.5` recommended as it catches more type issues with JSX)


## Changelog

_Only `major` and `minor` changes included in this list; several more `patch` level changes exist in package's own changelog._

|Package|Type|Description|Commit|Migration|
|:-|:-|:-|:-|:-|
|@uifabric/file-type-icons|major|Update file type icons to use new Fluent assets by default|[`5e46b40`](https://github.com/OfficeDev/office-ui-fabric-react/commit/5e46b402ec5ecc8326451b06cf07a0ab95246f45)|n/a|
|@uifabric/utilities|major|createRef: removed (use React.createRef instead)|[`d7dff28`](https://github.com/OfficeDev/office-ui-fabric-react/commit/d7dff286902cc947fceba7048150e76927143fdb)|[✅ ](https://github.com/OfficeDev/office-ui-fabric-react/blob/fabric-7/packages/migration/src/mods/7.0.0/createRefFromReact.ts)|
|@uifabric/utilities|major|Remove deprecated `autobind` decorator.|[`d7dd099`](https://github.com/OfficeDev/office-ui-fabric-react/commit/d7dd09998172855cfd005aa2ec901a575b838619)|[✅ ](https://github.com/OfficeDev/office-ui-fabric-react/blob/fabric-7/packages/migration/src/mods/7.0.0/warnAutobindRemoved.ts)|
|office-ui-fabric-react|major|SearchBox: pass event to onChange|[`a41bd00`](https://github.com/OfficeDev/office-ui-fabric-react/commit/a41bd0018eb07f1713a2a533ef16f8219cba00ed)|[✅ ](https://github.com/OfficeDev/office-ui-fabric-react/blob/fabric-7/packages/migration/src/mods/7.0.0/searchBoxPropsArgs.ts)|
|office-ui-fabric-react|major|ComboBox: *Breaking Change* deprecated props `value` and `onChanged` removed|[`ff16255`](https://github.com/OfficeDev/office-ui-fabric-react/commit/ff162559fc3d8e8a7eedc3101ae6f9f2eb283b68)|[✅ ](https://github.com/OfficeDev/office-ui-fabric-react/blob/fabric-7/packages/migration/src/mods/7.0.0/comboboxValuePropChange.ts)|
|office-ui-fabric-react|major|Remove use of deprecated @autobind decorator|[`d7dd099`](https://github.com/OfficeDev/office-ui-fabric-react/commit/d7dd09998172855cfd005aa2ec901a575b838619)|[✅ ](https://github.com/OfficeDev/office-ui-fabric-react/blob/fabric-7/packages/migration/src/mods/7.0.0/warnAutobindRemoved.ts)|
|office-ui-fabric-react|major|Rating: *Breaking change* is `rating` prop is passed, control will reflect value always.|[`2ffdd29`](https://github.com/OfficeDev/office-ui-fabric-react/commit/2ffdd290a40c70017cb23cea55818c266720c2ec)||
|office-ui-fabric-react|major|Dropdown: className should be applied to the root|||
|office-ui-fabric-react|major|DetailsList, DetailsRow, DetailsRowFields: remove deprecated props, logic and styles related to `Shimmer`.|[`e3080da`](https://github.com/OfficeDev/office-ui-fabric-react/commit/e3980da346f82e29100462934bfc0cee25600d42)||
|office-ui-fabric-react|major|ShimmerDetailsList: remove deprecated props and style props.|[`baa1060`](https://github.com/OfficeDev/office-ui-fabric-react/commit/baa1060c5d3579d3bb51fcd77a00126ce51629e8)||
|@uifabric/experiments|major|Remove `Shimmer` control.|[`615c8a6`](https://github.com/OfficeDev/office-ui-fabric-react/commit/615c8a68a2ce6cb866974aca07b06f808f2e5798)||
|@uifabric/experiments|minor|SplitButton: Improving screenreader narration for secondary action and fixing styling in fabric 7 branch.|[`f815723`](https://github.com/OfficeDev/office-ui-fabric-react/commit/f81572376bc29b57a53a34f359b799e1be519844)||
|@uifabric/experiments|minor|SplitButton: Adding ability to use Alt+Down key combination from first focus stop and cleaning up API.|[`3e3bc89`](https://github.com/OfficeDev/office-ui-fabric-react/commit/3e3bc89d8de0580dce51dc285c54010635ba1710)||
|@uifabric/experiments|minor|Button: Adding toggle/checked functionality to Button.|[`65d3dec`](https://github.com/OfficeDev/office-ui-fabric-react/commit/65d3dece099cf1ae247de1d761992f8265e23294)||
|@uifabric/experiments|minor|Add FloatingSuggestions (FloatingPeoplePicker without inheritence)|[`4717372`](https://github.com/OfficeDev/office-ui-fabric-react/commit/47173727698850e1a13820d3ad14a0ac40203f20)||
|@uifabric/experiments|minor|SelectedItemsList: Add reworked Selected Items (no inheritence + hooks)|[`69ea4ba`](https://github.com/OfficeDev/office-ui-fabric-react/commit/69ea4ba3a0a3f50ad54e3b187be4dbc7014d7353)||
|@uifabric/experiments|minor|Button: Adding allowDisabledFocus prop and adding @docCategory tags on exports.|[`44be390`](https://github.com/OfficeDev/office-ui-fabric-react/commit/44be390505c024b84f6031eb9f564102736b9fa0)||
|@uifabric/experiments|minor|Button: Changing style of all variants to be Fluent by default and removing use of palette in favor of semantic slots.|[`2faffcc`](https://github.com/OfficeDev/office-ui-fabric-react/commit/2faffcc51ec77341b3f1d796ea8d9e7440ecf0f7)||
|@uifabric/experiments|minor|Button: Making all MenuButton props optional.|[`8d6c7c4`](https://github.com/OfficeDev/office-ui-fabric-react/commit/8d6c7c460cf9f9fa5e7985205fc9b602a678dd7f)||
|@uifabric/experiments|minor|Button: Adding keytips to new Button.|[`c4507e4`](https://github.com/OfficeDev/office-ui-fabric-react/commit/c4507e4bfb50076f51febafb4c6d238465b4c8b6)||
|@uifabric/experiments|minor|Button: Adding uniqueId prop.|[`8815262`](https://github.com/OfficeDev/office-ui-fabric-react/commit/88152626b21e2f8c5ebf3f1c0750fbc6ac6917b8)||
|@uifabric/experiments|minor|Convert foundation components that have state to hooks.|[`5f4051f`](https://github.com/OfficeDev/office-ui-fabric-react/commit/5f4051fd8cad5ebd5f5b88c418093b879efbec9a)||
|@uifabric/experiments|minor|Support slots API changes.|[`37a5246`](https://github.com/OfficeDev/office-ui-fabric-react/commit/37a52465422d2622d52b7339ac2f9b2f234300da)||
|@uifabric/experiments|minor|Changes to support slots API refactoring.|[`14b1d77`](https://github.com/OfficeDev/office-ui-fabric-react/commit/14b1d77fc97fffb1c333a3601d62c3e30c4cf3b0)||
|@uifabric/fabric-website|minor|Changes to support slots API refactoring|[`14b1d77`](https://github.com/OfficeDev/office-ui-fabric-react/commit/14b1d77fc97fffb1c333a3601d62c3e30c4cf3b0)||
|@uifabric/foundation|minor|Evolve create component API to separate out view and make options bag optional.|[`20b09cc`](https://github.com/OfficeDev/office-ui-fabric-react/commit/20b09cc417500b205e6007538cb6f04ffee208eb)||
|@uifabric/foundation|minor|Updating IComponent typings for ease of use in tests.|[`f97b56f`](https://github.com/OfficeDev/office-ui-fabric-react/commit/f97b56f0a62e4c99e4ed26b8df588e5fc8d5e9bb)||
|@uifabric/foundation|minor|Slots: Refactor API and add slot options object.|[`14b1d77`](https://github.com/OfficeDev/office-ui-fabric-react/commit/14b1d77fc97fffb1c333a3601d62c3e30c4cf3b0)||
|@uifabric/foundation|minor|Slots: Move slot options from individual props to new slots prop object.|[`37a5246`](https://github.com/OfficeDev/office-ui-fabric-react/commit/37a52465422d2622d52b7339ac2f9b2f234300da)||
|@uifabric/foundation|minor|Foundation: Convert state components to hooks.|[`5f4051f`](https://github.com/OfficeDev/office-ui-fabric-react/commit/5f4051fd8cad5ebd5f5b88c418093b879efbec9a)||
|@uifabric/foundation|minor|Enable API verification and export legacy styled.|[`5cfbccb`](https://github.com/OfficeDev/office-ui-fabric-react/commit/5cfbccb1d6a8f130b4c40c5ceeb20d2e7490a201)||
|@uifabric/merge-styles|minor|Changin borderBottomLeftRadius, borderBottomRightRadius, borderTopLeftRadius and borderTopRightRadius to be of type ICSSPixelUnitRule, like borderRadius, instead of type string.|[`2faffcc`](https://github.com/OfficeDev/office-ui-fabric-react/commit/2faffcc51ec77341b3f1d796ea8d9e7440ecf0f7)||
|@uifabric/migration|minor|Non-destructive run by default, show affected files.|[`9dd16b5`](https://github.com/OfficeDev/office-ui-fabric-react/commit/9dd16b5d5317ca28df279ef7c5fbfa0392370291)||
|@uifabric/react-cards|minor|Card: Improving CardItem and adding CardSection to allow Card children to fill the Card's margins.|[`77a9195`](https://github.com/OfficeDev/office-ui-fabric-react/commit/77a91958ee5e37fb6c2991fd22275ec379f4c914)||
|@uifabric/styling|minor|Extend `getFocusStyle` to include named parameters.|[`73f2ff2`](https://github.com/OfficeDev/office-ui-fabric-react/commit/73f2ff26c052d1833fe49590660edf78a4cdf634)||
|@uifabric/styling|minor|Remap existing font variables and add new ones.|[`31d3fd9`](https://github.com/OfficeDev/office-ui-fabric-react/commit/31d3fd9455c8ba205ef775461463175a78ff6f92)||
|office-ui-fabric-react|minor|Stack: Adding relevant Stack and StackItem tokens.|[`77a9195`](https://github.com/OfficeDev/office-ui-fabric-react/commit/77a91958ee5e37fb6c2991fd22275ec379f4c914)||
|office-ui-fabric-react|minor|Do not export Foundation package.|[`5cfbccb`](https://github.com/OfficeDev/office-ui-fabric-react/commit/5cfbccb1d6a8f130b4c40c5ceeb20d2e7490a201)||
|office-ui-fabric-react|minor|Support slots API changes.|[`37a5246`](https://github.com/OfficeDev/office-ui-fabric-react/commit/37a52465422d2622d52b7339ac2f9b2f234300da)||
|office-ui-fabric-react|minor|Changes to support slots API refactoring.|[`14b1d77`](https://github.com/OfficeDev/office-ui-fabric-react/commit/14b1d77fc97fffb1c333a3601d62c3e30c4cf3b0)||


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


### Font size and weight changes

As part of fluent by default strategy, a new type ramp variable to value mapping is proposed. The main change that will affect text content on a page that was styled using `FontSizes` from `@uifabric.styling` package or `theme.fonts` object provided by the default theme, is the replacement of all odd pixel values with even values one step down or up. For maximum backwards compatibility when upgrading from `Fabric` **6** to **7**, some of the font variables will end up having the same values and some variables are new. Along with the font sizes change, font weight changed with the most significant changes in the upper half of the variables from `light` to `semibold`. Below is a comparison table to get an idea of how these changes will affect your app in regards to font usage:

|Variable name|Current (pre-Fluent) font size/weight|Fluent font size/weight|
|:-|:-|:-|
|`tiny`|10px / **semibold**|10px / **regular**|
|`xSmall`|**11px** / regular|**10px** / regular|
|`small`|12px / regular|12px / regular|
|`smallPlus`|**13px** / regular|**12px** / regular|
|`medium`|14px / regular|14px / regular|
|`mediumPlus`|**15px** / regular|**16px** / regular|
|`large`|**17px** / **semilight**|**18px** / **regular**|
|`xLarge`|**21px** / **light**|**20px** / **semibold**|
|`xLargePlus` ***new**|24px / **light** (back-ported)|24px / **semibold**|
|`xxLarge`|28px / **light**|28px / **semibold**|
|`xxLargePlus` ***new**|32px / **light** (back-ported)|32px / **semibold**|
|`superLarge`|42px / **light**|42px / **semibold**|
|`mega`|**72px** / **light**|**68px** / **semibold**|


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

### TypeScript 3.x

https://github.com/OfficeDev/office-ui-fabric-react/issues/8040

As we continue to iterate Fabric and add features (such as Slots and
Tokens -
https://github.com/OfficeDev/office-ui-fabric-react/wiki/Slots-&-Tokens
), we intend to provide the best available story around type checking.
TypeScript 3.5 builds on the success 3.x releases and adds more
intelligent checks that let us reduce the use of "any" in types and
instead use accurate types.