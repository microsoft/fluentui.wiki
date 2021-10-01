# Component Props
## Prefer types over interfaces
Converged components are built using React Hooks and Typescript. Hooks is a functional programming approach that replaces the the object-oriented approach of React component classes. While Typescript supports object-oriented programming through interfaces and classes, it also fully supports functional programming through type declarations, type intersections, and discriminated unions. Because Typescript transpiles to JavaScript, a prototype based language, it provide type inference and [duck typing](https://en.wikipedia.org/wiki/Duck_typing).

Types and interfaces can often be used [interchangeably](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#differences-between-type-aliases-and-interfaces) in Typescript. There are a few differences that make types the preferred choice:

- Interfaces can be re-opened to add new properties through declaration merging. 

  This is something to avoid with component props. Props form the API contract of the component and should change with the component. If someone adds a required property to an interface, all extensions must implement it. It is a compile error if subsequent property declarations define the same property with a different type.

- Type aliases can rename primitives. 

  This can help to provide more meaning about a property to developer. For example an ID property could be declared as `id : string;`, but `id : Base64EncodedString` provides much more information.

- Types can declare and intersect with discriminated unions.

  Discriminated unions are helpful when using components through TSX/JSX from a component library. The various attributes on the element that control the component are strings that need to be one-of from a set of values. `position: 'before' | 'after'` for example.

## Prefer to inline small and independent discriminated unions
When a property type is a discriminated union, it is tempting to declare and export a type for it.

For example a size, `'small' | 'medium' | 'large'` would be easy to define as `export type Size = 'small' | 'medium' | 'large'` and declare `size: Size;`.

There are few pitfalls with defining and exporting types for every discriminated union:
- Tightly bound cross-component dependencies. 

  If a component A uses the Size type from component B and then component B adds a value to the union, it could break component A. Component A is also less portable. 

- Extra F12 navigation

  Developers inspecting the props have to follow the union to understand it rather than seeing the unsion right next to the property. This can lead to duplicate documentation comments on property and type declarations.

- Type explosion/collision in the type declaration files (d.ts). 

  While types are compiled away, having many types used only in one place increases declaration file size without much benefit. 

  Component authors have to be careful to distinguish their type from other component types (e.g. ButtonSize vs. ImageSize).  Otherwise tooling might auto-import the incorrect type.

  Since the practice is to place types in separate .types.ts files, these get exported for the component to use and can be inadvertently exported by index.ts `export * from ...`

There are scenarios when you should consider defining a type for a discriminated union:
- It is used across multiple components within the same package, or multiple times in the same props declaration.
- There are many union values that it clutters the props declaration.
- The type is a union of unions (e.g. color: 'brand' | 'neutral' | StatusColor)
- Callers will need to use the type in TS/JS rather than in just TSX/JSX. 
- Developers authoring variants of your component will need that type in their component props.