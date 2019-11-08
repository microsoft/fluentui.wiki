## Favor composition over inheritance

Even as the ES6 Javascript standard is giving us the "class" keyword, we should stay away from inheritance as a model for extending functionality. Inheritance forces a single linear path within which to extend functionality. Functionality from different aspects or domains are added in arbitrary nodes along this path. Eventually, the functionality of the subclasses is muddied with multiple responsibilities. Rather, given a composition model, each composed type can focus on its own purpose without compromising on flexibility. Further, it is easier to test each of these composed units rather than subclasses that are mixed in purpose.

Inheritance also doesn't work with the new hooks-based function components.

## Prefer function components in new code

React 16.8 added support for [hooks in function components](https://reactjs.org/docs/hooks-intro.html). Hooks allow using state and most other React features without writing a class. They allow for much greater reusability and composability of behavior. Therefore, we recommend using function components in new code (but using classes is still allowed as well).

## Ref usage

React exposes a special `ref` prop for components. If you use `ref` on an intrinsic elements such as divs or spans, React will give you a reference to the element, allowing you access to the public API for the elements.

Using `ref` to access component public methods is more error prone:

1. If the component wraps itself in a higher order component or decorator, the `ref` will return the wrapper component rather than what you intended to access.

2. Accessing the full component's public methods is probably not desirable. It isn't exactly intended to access `public render` or to allow the consumer to call `componentWillUnmount`, despite these being publicly exposed to React.

### Consuming a component's public API

There ARE limited cases where a component should expose a public API contract. Usually, things can be more declarative in React, but some scenarios which are perhaps easier to do imperatively are:

1. Exposing a `focus` method.
2. Accessing current values of uncontrolled prop values (such as the current value of a `TextField`.)

In Fabric, we do the following for components which expose an imperative API surface:

1. Define an `I{ComponentName}` interface which only exposes the methods intended to be supported.
2. Every component supports a `componentRef` prop, which will return the `I{ComponentName}` interface if provided.

So, use `componentRef` as a drop-in replacement for `ref`.

Example usage of `componentRef` to access the `IButton` interface:

```tsx
private _primaryButton: IButton = React.createRef<IButton>();

public render() {
  return <PrimaryButton componentRef={ this._primaryButton } ... />;
}

public componentDidMount() {
  this._primaryButton.value.focus();
}
```

### Abstract resolving the componentRef

Current recommended approach to automatically set up the componentRef is using `initializeComponentRef`.

```ts
import { initializeComponentRef } from 'office-ui-fabric-react/lib/Utilities';

// inside the constructor
initializeComponentRef(this);
```

**We no longer recommend using BaseComponent due to its negative performance and bundle size implications.**