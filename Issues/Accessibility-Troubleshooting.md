## General Troubleshooting Guidelines 

1. Find a reference example and see if the reference exhibits the same behavior. 
    * The easiest way to find a reference is to search for `aria role x` or `aria attribute y` where `x` is the component role and `y` is the attribute name. For example searching `aria grid role` brings up some reference implementations for various grid implementations.

2. Cross-test across browsers and between JAWS / NVDA / Narrator to narrow down issue between Fabric, Narrator and Edge. 
    * If the issue does not occur in all browsers for a given screen reader, the issue may be browser-related.
    * If the issue does not occur for all screen readers, the issue may be screen-reader related.

3. Use auditing tools to validate implementation.
    * [Keros Accessibility Tools](https://microsoft.sharepoint.com/teams/msenable/Pages/accessibility-tools.aspx)
    * Lighthouse (Chrome Dev Tools)
        * Accessibile via Chrome Dev Tools -> Audits Tab -> Accessibility 
        * Reports can be saved locally and viewed using https://googlechrome.github.io/lighthouse/viewer2x/ 

## Issue Reporting 

### Edge 
1. Verify that the issue is only happening in Microsoft Edge, as it may be a web dev issue or a Narrator issue.  
1. If it’s only happening in MS Edge, sign into https://issues.microsoftedge.com with their Microsoft account (referring to public accounts, not Microsoft employee accounts) 
1. Check for a pre-existing issue, hit “Me too” under “Reports” on the issue if it exists. Otherwise, “Open new issue” 
1. Please provide the Windows build number (Settings > System > About) and branch if known, which screen readers replicate the issue, detailed steps to reproduce the issue, and a simplified test case, such as a JS Fiddle. 

### Narrator 

The best way to file feedback is via the feedback hub built into Windows. Put `Accessibility` and `Narrator` in the feedback item for increased visibility.  