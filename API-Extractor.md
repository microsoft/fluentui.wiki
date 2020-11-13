### What is API Extractor?

[API Extractor](https://github.com/Microsoft/web-build-tools/blob/master/apps/api-extractor/README.md) generates an api.md file containing the public API for a package. `@fluentui/react` and related packages as well as `@fluentui/web-components` use API Extractor to ensure that API changes must be reviewed before being merged into master. (`@fluentui/react-northstar` and related packages do not use API Extractor as of writing.)

### Build Tasks

As part of a package's build process, the api-extractor task checks the package's public API with the package's auto-generated .api.md file.

If building locally, the API file will be updated automatically (in `7.0` and `master`). Be sure to commit the updates with your other changes!

In PR builds, the task will fail if it detects missing API file updates.

(Previously it was necessary to run a separate command `yarn update-api` to update the API files, but we decided to streamline this and do the update automatically as part of the build instead.)

### API Extractor code requirements

API Extractor requires the package code that it analyzes to adhere to certain conventions; otherwise, the api-extractor build task will fail. The most common conventions pertaining to Fluent UI are:

#### `@param` tags must have no type information and include a dash
**Good**
```
/**
 * @param myParam - Description of myParam.
 */
```

**Bad**
```
/**
 * @param myParam {number} Description of myParam.
 */
```

#### `@deprecated` tags must include a deprecation message
**Good**
```
/**
 * @deprecated Use another property instead.
 */
```

**Bad**
```
/**
 * Deprecated. Use another property instead.
 * @deprecated
 */
```

#### Default values must be indicated by `@defaultvalue` tags

**Good**
```
/**
 * @defaultvalue 'hello world'
 */
```
(You can also use `@default` or `@defaultValue`.)

**Bad**
```
/**
 * @default 'hello world'
 */
```

#### Special characters (e.g. @, >, {, }, etc.) must be escaped with backslashes or backticks

**Good**
```
/**
 * Deprecated in version \>= 1.0.0.
 */
```

**Bad**
```
/**
 * Deprecated in version >= 1.0.0.
 */
```

**Good**
```
/**
 * Render a custom divider in place of the default chevron `>`.
 */
```

**Bad**
```
/**
 * Render a custom divider in place of the default chevron '>'
 */
```