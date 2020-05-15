[This page documents an upcoming feature that has not yet been checked in.]

`enabledFeatures` is a list of switches allow you to enable specific portions of code. This means new features can be checked in dark, so that consumers that don't opt-in aren't affected.

Use this for large, risky features, or for new functionality that we'd want to test with a limited set of partners before fully releasing.

After a feature has been checked in behind an enabledFeatures switch for a sufficient amount of time, it should be graduated to be default behavior instead of opt-in. An enabledFeature switch is NOT meant to be permanent.

The interface for this can be found in IFabricConfig [todo: link to file], and is a map of [GUID](https://docs.microsoft.com/en-us/dotnet/api/system.guid)s to a boolean that indicates whether that switch is active or not. Code that is associated with GUIDs that are not in the list of enabledFeatures will not run.

[todo: link to isFeatureEnabled utility file]

Example of `enabledFeatures`:
```@typescript
{
  'F9168C5E-CEB2-4faa-B6BF-329BF39FA1E4': true, // the code associated with this switch will be run
  '936DA01F-9ABD-4d9d-80C7-02AF85C822A8': false // the code associated with this switch will not run
}
```

Example of usage:
```@typescript
import { isFeatureEnabled } from '@uifabric/utilities`;
if (isFeatureEnabled('F9168C5E-CEB2-4faa-B6BF-329BF39FA1E4', 'myName', '01/01/20') {
  // ... new code here
}
```