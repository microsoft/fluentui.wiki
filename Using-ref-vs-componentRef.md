In some cases, components provide a public contract for which you can proactively execute actions or read state. A common scenario is to focus a button after a reset button has been pressed.

The React documentation suggests to use the `ref` prop for accessing a component. Instead use `componentRef` on Fabric components.

Only use `ref` on raw html elements, like `div` and `span`.

## Reasoning

When using decorators, or HOC wrappers, a component may be wrapped within another. Using `ref` will return the wrapper, rather than the internal component you're trying to access.

To address this, we added code in the `BaseComponent`, which Fabric components subclass, to allow componentRefs to be resolved at the BaseComponent perspective. This allows the prop to pass through decorator code and HOCs which have nothing to do with the interface you're trying to access.

## Resolving

If your component subclasses `BaseComponent`, there is also a helper available to make it easy to resolve the ref without using lambda functions which mutate on every render. Using `this._resolveRef('memberName')` for the `componentRef` value will result in a function which will return a memoized function responsible for assigning the value to this.memberName.

## Example

```tsx
class Foo extends BaseComponent {
  private _button: IButton;

  public render() {
    return (
     <FabricButton componentRef={ this._resolveRef('_button') } text='hello' />
    );
  }

  public componentDidMount() {
    this._button.focus();
  }
}
```
