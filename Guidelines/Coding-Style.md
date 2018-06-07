### Auto formatting

We use [Prettier](https://github.com/prettier/prettier) for keeping our code style consistent. You will not really have to worry about formatting your source code as prettier will take care of it for you. We ensure the code stays consistent by running Prettier as a pre-commit hook.

> If you use VSCode you can use [this plugin](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) to help you run the formatter on save. If you don't use the plugin we still format the code as part of the pre-commit hook.

### Use 2 spaces instead of tabs for indentation
This aligns with the common practice in the open source JavaScript community.

### Always surround conditionals and loops with curly braces
#### Good
```javascript
if (foo.length > 0) {
  count += 1;
}
```

#### Bad
```javascript
if (foo.length > 0)
  count += 1;
```

### Open curly braces always go on the same line as the code that requires the
#### Good
```javascript
if (foo.length > 0) {
  count += 1;
}
```

#### Bad
```javascript
if (foo.length > 0)
{
  count+=1;
}
```

### JSDoc
Use [JSDoc](http://usejsdoc.org/about-getting-started.html) style comments for function, interfaces, enums, and classes. Be sure to include comments that describes the functionality of the function, interface, enum, or class.

### Quoting
Use single quotes for strings and JSX attributes.

### Use camelCase when naming objects, functions, and instances.
#### Good
```typescript
const thisIsMyObject = {};
function thisIsMyFunction() {}
```

### Use PascalCase only when naming constructors or classes.
#### Good
```typescript
class User {
  constructor(options) {
    this.name = options.name;
  }
}

const good = new User({
  name: 'yup',
});
```
#### Bad
```typescript
function user(options) {
  this.name = options.name;
}

const bad = new user({
  name: 'nope',
});
```
### Use camelCase for functions. Your filename should be identical to your function's name (casing and all.)

```javascript
function makeStyleGuide() {
  // ...
}

export default makeStyleGuide;
```

### Use PascalCase when you export a constructor / class / singleton / function library / bare object / interface
```javascript
const AirbnbStyleGuide = {
  es6: {
  },
};

export default AirbnbStyleGuide;
```
### In modules with a single export, export both a default export and a named export.

This allows you to import a function as a default, or, as a named entity.

#### Good
```javascript
export function foo() { ... }

export default foo;
```

#### Bad
```javascript
export default function foo() {}
```
