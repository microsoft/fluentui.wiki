## General Troubleshooting Guidelines 

1. Find a reference example implementing the same [ARIA `role`](https://www.w3.org/TR/wai-aria-1.1/#role_definitions) and see if the reference exhibits the same behavior. 
    * Determine what `role` the component is using. This is most often accomplished by looking for `role` attribute value either in the source code or by inspecting the element's `role` attribute in a browser.
    * The easiest way to find a reference is to search for `aria role x` or `aria attribute y` where `x` is the component role and `y` is the attribute name. For example searching `aria grid role` brings up some reference implementations for various grid implementations.

2. Cross-test across browsers and between JAWS / NVDA / Narrator to narrow down issue between Fabric, Narrator and Microsoft Edge. 
    * If the issue does not occur in all browsers for a given screen reader, the issue may be browser-related.
    * If the issue does not occur for all screen readers, the issue may be screen reader-related.

3. Use auditing tools to validate implementation.
    * Lighthouse (Chrome Dev Tools)
        * Accessible via `Chrome Dev Tools` -> `Audits` tab -> `Peform an audit...` -> `Accessibility` check option -> `Run audit`.
        * Reports can be saved locally and viewed using [Lighthouse Viewer](https://googlechrome.github.io/lighthouse/viewer2x/). 

## References
* [ARIA Role Definitions](https://www.w3.org/TR/wai-aria-1.1/#role_definitions) for determining component attribute behavior by component's `role` definition.
* [ARIA Design Patterns](https://www.w3.org/TR/wai-aria-practices-1.1/#aria_ex) for specifying component behavior, such as navigation behavior.

## Issue Reporting 

### Microsoft Edge 
1. Sign into https://issues.microsoftedge.com with your account.
1. Check for a pre-existing issue, hit `Me too` under `Reports` on the issue if it exists. Otherwise, `Open new issue`. 
1. Please provide the Windows build number (`Settings` > `System` > `About`), which screen readers replicate the issue, detailed steps to reproduce the issue, and a simplified test case, such as a JS Fiddle. 

### Narrator 

The best way to file feedback is via the feedback hub built into Windows. Put `Accessibility` and `Narrator` in the feedback item for increased visibility.  