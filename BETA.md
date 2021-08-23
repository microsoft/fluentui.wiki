# React Component - BETA Release 2021

### Beta quality controls required (in @fluentui/react-components)
(Phase 1 & 2)
*  Accordion
*  Avatar
*  Badge
*  Button (and variants MenuButton , ToggleButton`)
*  Icon
*  Link
*  Divider
*  `FluentProvider
*  Menu
*  Popover
*  Text
*  Tooltip

### Additional to include in the BETA release if ready before release.
(Phase 3 - Control candidates to consider by the team)
*  Label
*  Checkbox



## Definition of Done for BETA

1. **Design Spec:**
	- [X]  a) Signed Off.
2. Engineering Spec: 
	- [X]  a) Signed Off
3. **Individual component package is tagged:**
	- [X]  a) Has the "beta" tag on it (or the correct semver thing on it)
4. **Component must be in the suite package:**
	- [X]  a) i.e.  @fluentui/react-components  
5. **Component must have a Storybook story that includes at least the following:** 
	- [X]  a) Component name and description
	- [X]  b) At least one code example - Code example should include all a11y/aria props if needed. In the past, our fluent examples  didn't set things like aria-label etc. So, if there are a11y patterns, we would want folks to copy and paste from our examples that should be in.
	- [X]  c) Output of the API - Should be easily done with the Control Add-in
	- [X]  b) [Optional] A link that points to known issues or bugs with the component on GitHub.
6. **Passes all conformance tests:** 
	- [X]  a) Passes all the current/required testing: i.e. Regression, bundling, unit tests, ..
7. Component has been tested. against our Browser Matrix: 
	- [X]  a) See issue #19117
8. **Supports a11y:** 
	- [X]  a) High Contrast Mode 
	- [X]  b) Narrator - As defined by our AT/Browser Matrix (#19117)
	- [X]  c) Keyboarding
9. **Supports Design Tokens/Theming:** 
	- [X]  a) Light Mode
	- [X]  b) Dark Mode
	- [X]  c) Supports all current out of the box Themes
10. **Supports Build-time CSS optimizations:**
	- [X] a) What re the current CSS optimizations we have in Fluent 
11. **Supports SSR:** 
	- [X] a)  Support the current SSR test we have in place.