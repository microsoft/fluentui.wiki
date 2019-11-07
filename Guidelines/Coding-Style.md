## Auto formatting

We use [Prettier](https://github.com/prettier/prettier) to keep our code style consistent. You do not have to worry about formatting your source code as Prettier will take care of it for you. We ensure the code stays consistent by running Prettier as a pre-commit hook.

> If you use VS Code, you can use [this plugin](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) to help you run the formatter on save. If you don't use the plugin, we still format the code as part of the pre-commit hook.

Prettier handles elements of formatting including:
- Single quotes
- 2 spaces for indentation
- Semicolons
- Curly braces around conditionals and loops
- Open curly braces don't go on a separate line

In addition, we use TSLint rules to enforce certain other formatting guidelines. TSLint is run while building and as a pre-commit hook.

## Other guidelines

**See the [TypeScript guidelines page](TypeScript-Guidelines) for more about recommended patterns.**

Some of these guidelines are enforced by TSLint rules, while others are just considered good practice.

### JSDoc
Use [JSDoc](http://usejsdoc.org/about-getting-started.html) style comments for function, interfaces, enums, and classes. Be sure to include comments that describes the functionality of the function, interface, enum, or class.

### Use camelCase when naming objects, functions, and instances.

This applies regardless of whether the function is internal or exported.

**Good**
```ts
const thisIsMyObject = {};
function thisIsMyFunction() {}
```

For utility files exporting a single function, the filename should be identical to the function's name (casing and all).

### Use PascalCase for classes / components / interfaces
**Good**
```tsx
class User {
  constructor(options) {
    this.name = options.name;
  }
}

// React component
const MyComponent = props => <div>{props.name}</div>;

interface ISampleInterface {
  name: string;
}
```

**Bad**
```ts
class user {
  constructor(options) {
    this.name = options.name;
  }
}

// React component
const myComponent = props => <div>{props.name}</div>;

interface sampleInterface {
  name: string;
}
```

### Avoid default exports

We typically don't use default exports in Fabric. If you do want to export something as default, you should also export it as a named entity.

```js
// Good
export function foo() { ... }

// Acceptable
export default foo;
```

```js
// Bad
export default function foo() {}
```
