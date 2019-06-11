The `migration` package provides code modifications and notes in order to ease upgrades between fabric versions.

Can be run with `npx` inside your project without being an explicit dependency.

# Usage

```
Usage:
  migration [-w] VERSION

Options:
  -h --help   Display this message
  -w --write  Write changes directly to files
```

## Examples

**Run in notify-only mode:**

```
$ npx @uifabric/migration@7.0.0 7
```

*outputs:*
```
Apply migration steps:
- warn ColorPicker-related onChanged props removed

- warn ComboBox.onChanged removed
  src/tsx/combocontrol.tsx:13:11 - onChanged is removed; please use onChange instead (NOTE: the arguments have changed from onChanged to onChange; please update accordingly)

- remove use of deprecated ComboBox props

- createRef should come from React.createRef, not from office-ui-fabric-react
  src/tsx/combocontrol.tsx
- rename componentWillReceiveProps with UNSAFE_componentWillReceiveProps
  src/tsx/file1.tsx
- warn SearchBox.onChange args changed

- warn autobind decorator removed

- Deprecated DetailsRowCheck.isSelected has been removed. Use DetailsRowCheck.selected instead.

- warn Slider.ValuePosition removed
  src/ts/file0.ts:4:9 - ValuePosition no longer available
  src/ts/file0.ts:5:9 - ValuePosition no longer available
```

**Run in write mode:**

**Important: Before running with `-w`, ensure all files are backed up or checked in to version control.** 

```
$ npx @uifabric/migration@7.0.0 -w 7
```

# Supported versions

The migration package currently supports migrations to the following versions:

## 7.0.0

- ColorPicker - onChanged props removed *(Notify only)*
- ComboBox - onChanged removed *(Notify only)*
- ComboBox - remove use of deprecated props
- DetailsRowCheck - isSelected has been removed. Use DetailsRowCheck.selected instead.
- React - createRef should come from React.createRef, not from office-ui-fabric-react
- React - rename componentWillReceiveProps with UNSAFE_componentWillReceiveProps
- SearchBox - onChange args changed  *(Notify only)*
- Slider - ValuePosition removed  *(Notify only)*
- Util - autobind decorator removed  *(Notify only)*