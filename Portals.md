`Layer` previously (< OUFR v6.66.0) used React's `unstable_renderSubtreeIntoContainer`, which will [soon be removed](https://github.com/facebook/react/issues/10143). Additionally, it's incompatible with React 16 Context and has hampered our efforts to evolve theming with Layered components. As a result, we've had to prioritize reintroducing React portals use in `Layer`.

[React Portals](https://reactjs.org/docs/portals.html) introduced in [OUFR v6.66.0](https://github.com/OfficeDev/office-ui-fabric-react/releases/tag/office-ui-fabric-react_v6.66.0) more accurately respect virtual hierarchy in allowing events to bubble up and trickle down as well as in processing mouse behavior. `Layer`'s use of React portals has been implement with event blocking added to more closely simulate `Layer`'s previous behavior. Event bubbling is controlled via a new `Layer` prop `eventBubblingEnabled` and is disabled by default for backwards compatibility. 

However, React portals do introduce a couple of known behavior changes regarding the following events. These behavioral changes will affect both app code and components that have any portals as part of their hierarchy.
 * Capture events
 * `onMouseEnter` / `onMouseLeave`

## Capture Events Events

## onMouseEnter / onMouseLeave Events

![image](https://user-images.githubusercontent.com/26070760/45056057-a3f8f000-b046-11e8-8d3d-bfeef864f51b.png)

These events cannot be blocked without breaking backwards compatibility and invasive and hacky changes to how React operates. With portals, when Layered components are moused over, [every `onMouseEnter` handler along the subtree from the common ancestor of the component left down to the Layered component will be triggered](https://reactjs.org/docs/events.html#mouse-events). (This didn't happen with old Layer because these events just traversed directly to the Layer subtree attached to root.) 

For example, if a `Tooltip` contains a `Modal` and the `Modal` is open, the `Tooltip` will appear over the Modal when the mouse enters the browser window. This happens because `Tooltip`'s `onMouseEnter` handler is now triggered with portals where it wasn't before. For these types of cases, a `utilities` helper `portalContainsElement` was added to help work around this specific example:

```
  private _onTooltipMouseEnter = (ev): void => {
    ...
	
    if (ev.target && portalContainsElement(ev.target as HTMLElement, this._getTargetElement())) {
      // Do not show tooltip when target is inside a portal relative to TooltipHost.
      return;
    }

    ...
  };
```
If both `TooltipHost` and `ev.target` are contained within the same portal, the `Tooltip` will continue to appear as expected.

![portals](https://user-images.githubusercontent.com/26070760/45122148-e5a59b80-b117-11e8-8cde-fe11d1f5e190.gif)

Likewise, `onMouseLeave` used to be generated when Layered components rendered. Now that Layered components are more accurately viewed as part of the hierarchy, `onMouseLeave` events may not get generated when rendering Layered content. Additionally, `onMouseLeave` events will now get generated for the entire root->content->Layer->Layered component subtree when the mouse leaves the browser window or any point in that subtree.