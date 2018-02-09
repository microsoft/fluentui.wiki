## Conversion Process

Placeholder Page for just now

## Common Roadblocks

### Scope with use of OnRender functions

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

