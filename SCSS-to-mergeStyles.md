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

