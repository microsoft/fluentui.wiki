Documentation on slots and tokens is currently available in various PRs:
* [Slots](https://github.com/OfficeDev/office-ui-fabric-react/pull/7308)
* [Tokens](https://github.com/OfficeDev/office-ui-fabric-react/pull/7552)
* [Render Functions](https://github.com/OfficeDev/office-ui-fabric-react/pull/7831)
* State & View (TBD)

# Creating a Component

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

