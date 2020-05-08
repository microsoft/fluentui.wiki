[This page documents an upcoming feature that has not yet been checked in.]

The disabledFeatures switches allow us to disable specific portions of code. This gives consumers a method of addressing code regressions through existing infrastructure, without needing to go through the expensive and risky process of patching a live build.

The interface for this can be found in IFabricConfig [todo: link to file], and is a map of [GUID](https://docs.microsoft.com/en-us/dotnet/api/system.guid)s to a boolean that indicates whether that switch is active or not. Code that is associated with GUIDs that are not in the list of disabledFeatures will run as usual.

Example:
```@typescript
{
  "F9168C5E-CEB2-4faa-B6BF-329BF39FA1E4": true, // the code associated with this switch will be disabled
  "936DA01F-9ABD-4d9d-80C7-02AF85C822A8": false // the code associated with this switch will be enabled
}
```

[todo: example of consumption using utility functions]