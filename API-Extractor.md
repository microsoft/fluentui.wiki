### What is API Extractor?

API Extractor [(Github)](https://github.com/Microsoft/web-build-tools/blob/master/apps/api-extractor/README.md) generates an api.ts file containing the public API for a package. Fabric uses API Extractor to ensure that API changes must be reviewed before being merged into master.

### Build Tasks

As part of a package's build process, the api-extractor task checks the package's public API with the package's auto-generated .api.ts file. If there are inconsistencies, the api-extractor build task will fail.

### Workflow

1. Make changes to a package's API (e.g. add a property to a public interface)
2. From within the package directory, run `npm run build`
3. The api-extractor build task will fail, since the api changed
4. From within the package directory, run `npm run update-api`
5. The package's .api.ts file (e.g. office-ui-fabric-react.api.ts) will be updated to include the new interface property
6. Re-run `npm run build`
7. The api-extractor build task will succeed, since the .api.ts file is consistent with the package's API
8. Commit the .api.ts file and have it reviewed as part of the same PR that includes the new interface property

### API Extractor Code Requirements

API Extractor requires the package code that it analyzes to adhere to certain conventions; otherwise, the api-extractor build task will fail. The most common conventions pertaining to Fabric are:

#### `@param` tags must have no type information and include a dash
##### Good
```
/**
 * @param myParam - Description of myParam.
 */
```

##### Bad
```
/**
 * @param myParam {number} Description of myParam.
 */
```

#### `@deprecated` tags must include a deprecation message
##### Good
```
/**
 * @deprecated Use another property instead.
 */
```

##### Bad
```
/**
 * Deprecated. Use another property instead.
 * @deprecated
 */
```

#### Default values must be indicated by `@defaultvalue` tags
##### Good
```
/**
 * @defaultvalue 'hello world'
 */
```

##### Bad
```
/**
 * @default 'hello world'
 */
```

#### Special characters (e.g. @, >, {, }, etc.) must be escaped with backslashes or backticks:

##### Good
```
/**
 * Deprecated in version \>= 1.0.0.
 */
```

##### Bad
```
/**
 * Deprecated in version >= 1.0.0.
 */
```

##### Good
```
/**
 * Render a custom divider in place of the default chevron `>`.
 */
```

##### Bad
```
/**
 * Render a custom divider in place of the default chevron '>'
 */
```