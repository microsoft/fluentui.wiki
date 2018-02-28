## Conversion Process

As we are converting components over to mergeStyles we have come to the realization that it's just too much work to do the entire conversion in one PR. After working with a few folks on our team it's clear that when we are working on the conversion we should follow the below process. 

### Pull Requests 

To make life easier to folks reviewing our pull requests we need to break up the conversion into three separate parts. 

#### Part One 

We want to build out the mergeStyles scaffolding for each component, move the main component logic and sytles to ComponentName.base.tsx and open a pull request for review before even worrying about converting the scss to mergeStyles.  

#### Part Two 

This part is a bit optional but if the component has either deeply nested styles or misuse of global styles, it should be cleaned up in this step and a PR should be opened. 

#### Part Three 

Convert all styles to mergeStyles and open a PR. At this point the component accepts mergeStyles and scss and now we need to convert over styles and remove the old scss file. 

## Common Roadblocks

### Applying a Style Set to a Sub-component That Already Has a Root Style Set

When applying style sets in a component (e.g. Nav) to a sub-component (e.g. ActionButton) which already has a root style set you will run into an issue using a `$` selector on the item like:
```
'$link:hover &': {
     color: blue
}
```
The conflict happens because it's root style set would normally be applied to a class like **root-###**, but being applied as `link` inside the Nav component applies that style set to **link-###** class name. Styles applied using this `$` selector syntax do not render out. This is an open bug [here](https://github.com/OfficeDev/office-ui-fabric-react/issues/4138).

Until then the only option is to use semantic classnames to target these elements.
```
'.ms-Link:hover &': {
     color: blue
}
```
### Static Functions Do Not Work in a Decorated Class
Part of the process of converting a component to MergeStyles is to add the @customizable decorator to the ComponentBase class to allow theming to work.  This will unfortunately break any usage of static functions.

For example, the Layer component has a sibling component, LayerHost, that uses a static function from LayerBase.
```
LayerBase.notifyHostChanged(this.props.id);
```
When LayerBase is using the @customizable decorator then the Class is no longer `LayerBase` but the outputted Class of `ComponentWithInjectedProps` which itself does not possess the static class **notifyHostChanged**, so you will get a *Not a Function* error.  There is a bug open [here](https://github.com/OfficeDev/office-ui-fabric-react/issues/3988).

In the meantime there are two possible options:

1. **Don't apply @customizable decorator** - This is not a good choice as we want to achieve global theme application.  However, in the example case of Layer there are not actually any themeable styles - colors, fonts, etc - the component is just structural with a little bit of css to determine layout. In this case the @customizable decorator was skipped.

2. **Convert static class functions to regular exported functions** - The difference between static class functions and regular exported functions is minimal with the big difference being how you handle the Class data so this should be possible to do, but could still be problematic.  Hopefully this issue on Github will eliminate this soon.

### Tests Fail
The change in file structure and the @customizable decorator will make certain types of test fail that might need tweaking to make sure the tests are still looking for the right Class.  Especially tests that don't fully mount the component to test a very specific case will likely fail. 

For example using enzyme's `shallow()` function will no longer find the right class with **ComponentBase** nested inside or **Component** nested inside Customizable's **ComponentWithInjectedProps**. The common folder now contains a new helper function `shallowUntilTarget()` you can use instead. You can find the documentation on how to use `shallowUntilTarget()` [here](Testing#test-utilities--helpers).

# Guidelines

## Component.types.ts
### IComponentStyles interface
* The properties in this interface should all be required. E.g. `root: IStyle;` and not `root?: IStyle;`

# Styling best practices
## Put selectors last
While the order of properties generally doesn't matter (alphabetical is a fair default if you have no other preference), the `selectors` property should come last. This improves readability by preventing a single property from 'hiding' below a large `selectors` property.
```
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

