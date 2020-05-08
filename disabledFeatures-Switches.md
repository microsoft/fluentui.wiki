[This page documents an upcoming feature that has not yet been checked in.]

`disabledFeatures` is a list of switches allow us to disable specific portions of code. This gives consumers a method of addressing code regressions through existing infrastructure, without needing to go through the expensive and risky process of patching a live build.

This is to be used to protect new portions of code until we are sure the code is stable. Thus, any usage of a `disabledFeatures` switch should be cleaned up after x [todo: determine policy] months of being shipped.

The interface for this can be found in IFabricConfig [todo: link to file], and is a map of [GUID](https://docs.microsoft.com/en-us/dotnet/api/system.guid)s to a boolean that indicates whether that switch is active or not. Code that is associated with GUIDs that are not in the list of disabledFeatures will run as usual.

[todo: link to isFeatureDisabled utility]

Example of `disabledFeatures`:
```@typescript
{
  'F9168C5E-CEB2-4faa-B6BF-329BF39FA1E4': true, // the code associated with this switch will be disabled
  '936DA01F-9ABD-4d9d-80C7-02AF85C822A8': false // the code associated with this switch will be enabled
}
```

Example of usage: [todo: verify]
```@typescript
import { isFeatureDisabled } from '@uifabric/utilities`;
if (!isFeatureDisabled('F9168C5E-CEB2-4faa-B6BF-329BF39FA1E4', 'myName', '01/01/20') {
  // ... new code here
} else {
  // original unmodified code here, if applicable
}
```