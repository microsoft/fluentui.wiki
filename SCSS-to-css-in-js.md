

## Common Roadblocks

### Applying a Style Set to a Sub-component That Already Has a Root Style Set

When applying style sets in a component (e.g. Nav) to a sub-component (e.g. ActionButton) which already has a root style set you will run into an issue using a `$` selector on the item like:

```js
'$link:hover &': {
     color: blue
}
```
The conflict happens because it's root style set would normally be applied to a class like **root-###**, but being applied as `link` inside the Nav component applies that style set to **link-###** class name. Styles applied using this `$` selector syntax do not render out. This is an open bug [here](https://github.com/OfficeDev/office-ui-fabric-react/issues/4138).

Until then the only option is to use semantic classNames to target these elements.

```js
'.ms-Link:hover &': {
     color: blue
}
```

# Guidelines

## Component.types.ts

### IComponentProps

```js
styles?: IStyleFunctionOrObject<IComponentStyleProps, IComponentStyles>;
theme?: ITheme; 
```
### IComponentStyleProps
```js
theme: ITheme; // note that this is required
className?: string;
hasCertainState: boolean;
somePropThatDrivesDesign: IComponentVariants;
```

Props that are common with the IComponentProps interface can also be Picked from the interface
```
Pick< IComponentProps, 'className' | 'disabled' | 'required'>
```

### IComponentStyles interface

* All IComponentStyles are required, but when using `styled` prop you will be able to pass a partial

```js
root: IStyle;
text: IStyle;
someContainer: IStyle;
subComponentStyles: {
  label: IStyleFunctionOrObject<any, any>; // these any's will go away once we're able to start using TS2.9.2 features
  button: IStyleFunctionOrObject<any, any>;
}
```

## ClassNames logic

Any logic for determining a component or element's classNames should reside in the Component.styles.ts file. This may mean getting rid of a few utility/state classNames in favor of props to add styles in conditionally.

Example - This sass block has a few syntax specifics and a state className to change styles, and the component combined it with the className `ms-Check`. We need the component to only call one className `className={ classNames.root }`:

```scss
.root {
  line-height: 1;
  height: $checkBoxHeight;

  &:before {
    content: '';
    background: $bodyBackgroundColor;
  }

  &.rootIsChecked:before {
    background: $ms-color-themePrimary;
    @include high-contrast {
      background: Window;
    }
  }
}
```

Here is what the resulting conversion should look like:

```js
root: [
      'ms-Check', // Add in the className you want as a string

      { // Open your styles block
        lineHeight: '1',
        height: checkBoxHeight, // checkBoxHeight comes from IComponentStyleProps but is set to a default value in the prop deconstructor.

        selectors: {
          '&:before': {
            content: '""',
            background: semanticColors.bodyBackground, // semanticColors comes from theme prop.
          }
        }
      },

      checked && [ // checked comes from IComponentStyleProps as a boolean.
        'is-checked',
        {
          selectors: {
            '&:before': {
              background: palette.themePrimary, // palette comes from theme prop.
              selectors: {
                [HighContrastSelector]: { // Styling library contains many useful replacements for old mixins.
                  background: 'Window'
                }
              }
            }
          }
        },
      ],
      className // className comes from props and allows developers to add their own className to the root element.
    ],
```

## [Common Fabric Snippets](https://marketplace.visualstudio.com/items?itemName=jordanjanzen.office-ui-fabric-react-snippets)

There is a help VSCode extension containing snippets of commonly used Fabric and mergeStyles code here:
https://marketplace.visualstudio.com/items?itemName=jordanjanzen.office-ui-fabric-react-snippets.

You can also install it from the Extensions panel in VSCode.

The extension readme has instructions on how to use it, but the snippets do assume a few things so it's best to review after use and make sure to remove any unnecessary code or move it into the appropriate places.

## Exports

As we want the end result to be entirely themeable, it's best to export all your created component.base components so developers can create their own styles.

# Styling best practices

## Put selectors last

While the order of properties generally doesn't matter (alphabetical is a fair default if you have no other preference), the `selectors` property should come last. This improves readability by preventing a single property from 'hiding' below a large `selectors` property.

```js
element: {
  color: 'blue',
  margin: 0,
  overflow: 'inherit',
  padding: 0,
  textOverflow: 'inherit',
  selectors: {
    '&:hover': {
      color: 'red',
      margin: 10
    }
  }
}
```

