> ⚠️  
> These features should be considered experimental. An improved version of this approach with improved perf and usability is planned for the next major release of Fabric.

A slot is a powerful prop that can take in a variety of prop types to give a wide range of customization options to a given component. A slot prop can take in a primitive, object or render function and process them automatically.

Tokens are similar to the `styles` prop in that they affect styling of a component. The difference is that tokens are props "knobs" that can be more simply used to affect the styling of the component while leaving the implementation of how tokens affect styling up to the component. This means component's styling implementation and sections can change internally without breaking consumers of the component.

Documentation will be consolidated once the API is finalized for Fabric 7. Meanwhile documentation on slots and tokens is currently available in various PRs:
* [Updated Slots API](https://github.com/OfficeDev/office-ui-fabric-react/pull/8754)
* [Slots](https://github.com/OfficeDev/office-ui-fabric-react/pull/7308)
* [Tokens](https://github.com/OfficeDev/office-ui-fabric-react/pull/7552)
* [Render Functions](https://github.com/OfficeDev/office-ui-fabric-react/pull/7831)
* State & View (TBD)

# Creating a Component

> ⚠️  
> This script creates an experimental component architecture. This output should be considered experimental. An improved version of this approach with improved perf and usability is planned for the next major release of Fabric.

There is a create component script that can be used to create a component with slots and tokens. It can be run as follows:

`npm run create-component -- --name Grid`

And the following output will be generated:
* Grid/Grid.state.test.tsx
* Grid/Grid.state.ts
* Grid/Grid.styles.ts
* Grid/Grid.test.tsx
* Grid/Grid.ts
* Grid/Grid.types.ts
* Grid/Grid.view.test.tsx
* Grid/Grid.view.tsx
* Grid/index.ts

If your component does not require React state, you can also use the `--stateless` option:

`npm run create-component -- --name Grid --stateless`

