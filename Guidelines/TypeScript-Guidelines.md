
### Use `undefined` instead of `null`
JavaScript has 2 bottom values: `null` and `undefined`. While they do have different semantic meanings, in most cases we recommend using undefined to represent the absence of a value. The exception to this rule is when a third party api, like the return value of React's `render` method expects null.

### Use `let` or `const` instead of `var`
Historically, the only way to create a variable in JavaScript was using the `var` keyword. The `var` keyword is function scoped, which means the following code is valid JavaScript.

```javascript
function foo() {
  if (true) {
    var x = 3;
  }
  console.log(x) // '3';
}
```
ES6 introduced `let` and `const`, which are block-scoped instead of function-scoped. The code below instead produces an error
```javascript
function foo() {
  if (true) {
    const x = 3;
  }
  console.log(x); // 'x is not defined'
}
```

### Use JavaScript plain objects instead of classes
It is often convenient to store state inside of a JavaScript object. Those coming from a C# background might be tempted to use a class for this purpose, but one can instead use JavaScript objects directly to achieve this purpose. In TypeScript, you can still achieve type safety by creating an `interface` which describes the shape of your object. Note that TypeScript interfaces are very different from interfaces in C# since TypeScript uses "[duck typing](https://en.wikipedia.org/wiki/Duck_typing)". An example of using plain objects can be seen below:

```typescript
interface Person {
  name: string;
  age: number;
}

const myPerson: Person = { name : "David", age: 70 };
```

### Use arrow functions instead of `bind`
> EXCEPT inside of React's `render` function. More information below.

The `this` keyword in JavaScript has commonly been the source of many developer frustrations, particularly when trying to call functions within a class from a callback. To make sure that you are bound to the right `this`, developers have typically written code like this:

```javascript
const onClick = this.callback.bind(this);
foo.addEventListener("click", onClick);
```

Starting with ES6, this can instead be achieved using arrow functions like this:
```javascript
foo.addEventListener("click", () => this.callback())
```

For classes, you can also declare [instance functions](https://github.com/Microsoft/TypeScript/wiki/'this'-in-TypeScript) in TypeScript
```typescript
class MyClass {
  private handleClick = (e) => {
        // code
    }
}
```

### Don't use bind or arrow functions inside a React's `render` function
Binding inside a render method will create a new instance of the function on each render, which is usually not what you want and has a performance cost. It also can also lead to wasted renders on components that do a shallow reference comparison on props in `shouldComponentUpdate`, since the onClick prop on the Foo component below would be different on ever render of the parent component.

#### Bad
```typescript
render() {
  <Foo onClick={()=>this.onClick()}/>
}
```

Instead of binding inside of the render method for a component, either bind in the constructor or use an [instance method](https://github.com/Microsoft/TypeScript/wiki/'this'-in-TypeScript).


### Avoid using `any`
Strive to provide type safety to your code by avoiding the use of the `any` keyword.

### Use `[]` instead of `Array`
TypeScript has two mechanisms for declaring an array, which are shown below. We prefer the `[]` notation over the `Array` keyword since this aligns with the open source JavaScript community.

```typescript
const list: number[] = [1, 2, 3]; // prefer this notation
const list: Array<number> = [1, 2, 3];
```

### Use [`map`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map), [`reduce`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce), [`filter`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/filter), and [`forEach`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/forEach) instead of loops
JavaScript has some great built in functions for common operations that happen in a loop, use them whenever possible.

### Use `===` and `!==` over `==` and `!=`
Use the type safe versions of the equality checks whenever possible. Remember, `8 == "8"` is true, but `8 === "8"` is false.

### Use shortcuts for booleans, but explicit comparisons for strings and numbers
```javascript
// bad
if (isValid === true) {
  // ...
}

// good
if (isValid) {
  // ...
}

// bad
if (name) {
  // ...
}

// good
if (name !== '') {
  // ...
}

// bad
if (collection.length) {
  // ...
}

// good
if (collection.length > 0) {
  // ...
}
```