# Creating styles for Fabric components

When a consumer uses a component, providing style overrides for the component should not be a fragile guessing game. We should be able to easily tweak component styling and also create variants for subcomponents without a lot of complex effort that's bound to break later on.

## `styles` prop

A component consists of dom elements, or "areas". Each of the areas should be targetable for styling.

```tsx
// Define styling, spit out styles for each area.
const styles: IComponentStyles {
  root: { /* styles */ },
  child1: { /* styles */ },
  child2: { /* styles */ }
}
```

The styling applied to each area may depend on the state of the component as well as the contextual theme settings. So you should also be able to define styles as a function of these inputs:

```tsx
// Take in styling input, spit out styles for each area.
function styles(props: IComponentStyleProps): IComponentStyles {
  return {
    root: { /* styles */ },
    child1: { /* styles */ },
    child2: { /* styles */ }
  };
}
```

With this in mind, let's make `styles` an optional prop to the component. Now style overrides can be applied as an object of targeting styles:

```tsx
const theme = getTheme();
const styles = {
  root: [
    {
      background: theme.palette.themePrimary,
      display: 'none',
      selectors: {
        ':hover': {
          background: theme.palette.themeSecondary,
        }
        '&.isExpanded': {
            display: 'block'
        }
      }
    }
  ]
};
```

Or in a functional way that can be conditionalized depending on the component state

```tsx
const styles = props => ({
  root: [
    {
      background: props.theme.palette.themePrimary,
      selectors: {
        ':hover': {
          background: props.theme.palette.themeSecondary,
        }
      }
    },
    props.isExpanded
    ? { display: 'block' }
    : { display: 'none' }
  ]
});

```

## `styled` Higher-Order Component
Quite often, variants of a component which use the style must be created to abstract some customizations. A `styled` HOC is provided which can make creating variants simple:

```tsx
import { styled } from 'office-ui-fabric-react/lib/Styling';
import { styles } from './MyComponentVariant.styles';

const MyComponentVariant = styled(
  MyComponent,
  styles
  })
);
```

Within the component implementation, when we need to convert these styles into class names, we will use a helper called `classNameFunction` to create a memoized function which can translate the style objects into strings:

```tsx
const getClassNames = classNameFunction<ICompStyleProps, ICompStyles>();

class Comp extends React.Component {
  public render(): JSX.Element {
    const { styles, theme } = this.props;
    const classNames = getClassNames(styles, { /* style props */ });

    return (
      <div className={ classNames.root }>...</div>
    );
  }
}
```

## Customizable sub-component styling

The component may also intend to provide customized styling for nested components. For example, a `CommandBar` component may want to render `CommandBarButton` components, which may take in their own styles.

The recommended approach is to avoid exposing the individual `CommandBarButton` props at the `CommandBar` layer. Instead, expose a way to provide an alternative component for the `CommandBarButton` using the `as` prop convention. This lets the caller create their own `CommandBarButton` variant and use it within the `CommandBar`. It also opens up other scenarios such as providing additional default props on the sub-component, or replacing it completely.

In the `CommandBar` case, we would expose an optional `buttonAs` prop. This would allow the consumer to make a `CommandBar` variant which renders red `CommandBarButton` components:

```
const RedButton = styled(CommandBarButton, { root: background: 'red' });

render() {
  return <CommandBar buttonAs={ RedButton } ... />
```

Additionally this "CommandBar with red buttons" scenario could be abstracted as its own component, by passing in the 3rd optional param to `styled`, which lets the caller provide new default prop values:

```
const RedCommandBar = styled(CommandBar, undefined, { buttonAs: RedCrumb });

render() {
  return <RedCommandBar ... />
}
```

[To top](#component-anatomy)

### ComponentName.test.tsx

The test file should include:

1. A snapshot test locking the component DOM structure down for the important states.
1. Tests which simulate clicking on things, changing the state of the component, and validating things still work.

[To top](#component-anatomy)

## Moving styles from scss to ts

Basic conversion just means copying styles from scss into ts, making prop names camelCased instead of kebab-cased, and stringifying everything except for pixel values.

In addition, all static classnames embedded within the tsx file inside of the `css` helper function calls can now move into the styles file.

Styles in scss:
```css
.list {
  white-space: nowrap;
  padding: 0;
  margin: 0;
  display: flex;
  align-items: stretch;
}
```

Converted to ts:
```ts
list: [
  'ms-Breadcrumb-list',
  {
    whiteSpace: 'nowrap',
    padding: 0,
    margin: 0,
    display: 'flex',
    alignItems: 'stretch'
  }
],
```

Some scss special cases:

### mixins and includes

Sass mixins are simply an informal way of using functions. Translating them into actual javascript, where you can reuse and import/export them, is really easy.

If you find some fabric-core mixins are missing, consider adding them to the `@uifabric/styling` package if they are highly reusable. However keep in mind that the PLT1 bundle size WILL be affected, so do this sparingly only for very common things.

## font-size-x variables

Use typesafe enums instead of the sass variables:

```ts
import {
  FontSizes,
  FontWeights,
} from 'office-ui-fabric-react/lib/Styling';

return ({
  root: [
    'ms-ComponentName',
    {
      fontSize: FontSizes.small,
      fontWeight: FontWeights.medium,
    }
  ]
})
```

Or, use the fonts from the `theme` so theme overrides work on fonts as well:

```ts
const { theme } = this.props;
const { palette, semanticColors, fonts } = theme;
const font = fonts.large;

return ({
  root: [
    'ms-ComponentName',
    {
      fontFamily: font.fontFamily,
      fontSize: font.fontSize,
      fontWeight: font.fontWeight,
    }
  ]
})
```

### Focus rectangles

The `styling` package has a helper to provide consistent focus rectangles.

```ts
import { getFocusStyle } from '../../Styling';

return ({
  root: [
    getFocusStyle(/* theme, inset, position, highContrastStyle */),
    {}
  ]
})
```


# Footnotes: Motivations for moving away from SCSS

SCSS a build time process of expanding a high level css-like language into raw css. Our pipeline to load the raw css goes through a javascript conversion process and gets loaded on the page via a javascript library called `load-themed-styles`. Effectively, we have a complex build process which takes rules, converts them into JavaScript, and loads them dynamically.

This process is complicated and adds a number of limitations.

## We can't register classes dynamically

Scenarios like "make this area of the screen use a different theme" become really complicated if build time is the only time for evaluations.

## Bundle size and css loading heft with scss

If a button has 20 different possible states, using scss you must load the css for all 20 of the states pre-emptively, so you end up loading way more rules than you will ever actually use. There is no "plt1 styles vs delay loaded styles". The best you can do is to partition your css to specific modules, and delay load the modules. But in this model, you will still preempt loading a lot of rules that aren't used.

Sass also encourages "mixins" as a way to have one definition of styles that can be used in multiple places. This completely fights against bundle size, since mixins simply stamp duplicates copies of the same rules wherever they're used, resulting in bloated (but highly compressible) style definitions. The compression helps but all of this could be avoided by using a different approach to defining our styling.

## Constant battle with specificity

Perhaps the most difficult thing to resolve is css specificity. Countless hacks have been implemented to "slightly tweak" styling of a thing in a particular context. If your rule is equally specific as an existing rule, you have a race condition; last one to register wins, resulting in hacks that only work sometimes. And even if your rule is more specific than an existing rule, there are no gates that can catch an existing rule being changed to be more specific later, resulting in breaking the workarounds.

We want a system which allows users to pass in their overrides, which can create new permutations of classes which are only 1 level of specificity deep, providing a consistent safe way to override the defaults.
