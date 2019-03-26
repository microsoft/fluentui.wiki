### What is API Extractor?

API Extractor [(Github)](https://github.com/Microsoft/web-build-tools/blob/master/apps/api-extractor/README.md) generates an api.md file containing the public API for a package. Fabric uses API Extractor to ensure that API changes must be reviewed before being merged into master.

### Build Tasks

As part of a package's build process, the api-extractor task checks the package's public API with the package's auto-generated .api.md file. If there are inconsistencies, the api-extractor build task will fail.

### Workflow

1. Make changes to a package's API (e.g. add a property to a public interface)
2. From within the package directory, run `npm run update-api`
3. The project's .api.md file will automatically be updated and verified to include the new interface property
4. Commit the .api.md file and have it reviewed as part of the same PR that includes the new interface property

### Scripts

#### Build - API Extractor

`npm run build api-extractor` will run the api-extractor build task to check for differences between the project's existing .api.md file (e.g. office-ui-fabric-react.api.md) and the project's public API. If there is no difference, the task will pass:

```console
[office-ui-fabric-react] Starting: api-extractor
(Verbose) Writing: packages/office-ui-fabric-react/dist/office-ui-fabric-react.api.json
(Verbose) The API signature is up to date: temp/office-ui-fabric-react.api.md
[office-ui-fabric-react] Pass: api-extractor
```

If there is a difference, the task will fail:

```console
[office-ui-fabric-react] Starting: api-extractor
(Verbose) Writing: packages/office-ui-fabric-react/dist/office-ui-fabric-react.api.json
You have changed the public API signature for this project. Please overwrite etc/office-ui-fabric-react.api.md with a copy of temp/office-ui-fabric-react.api.md and then request an API review. See the Git repository README.md for more info.
[office-ui-fabric-react] Error: api-extractor (6.63s): The public API file is out of date. Please run "npm run update-api" and commit the updated API file.

============[ office-ui-fabric-react ]=[ Error ]=[ 7.658s ]============
```

Note: the api-extractor build task uses files in the package's lib directory. In order to ensure that api-extractor uses the latest versions of the package's files, make sure that the Typescript build task has been run (`npm run build ts`) before running `npm run build api-extractor`. As part of an `npm run build` command, the ts build task will run before the api-extractor build task automatically.

#### Update API

`npm run update-api` will update the project's .api.md file if necessary based on the latest project lib files, and verify that the updated .api.md file passes the api-extractor build task. The update .api.md file should be committed along with the package files that caused the API change. If the .api.md file needs to be updated, update-api outputs:

```console
- TS: 'lib' done!
- TS: 'lib-commonjs' done!
- Update API: compiled successfully, checking etc/office-ui-fabric-react.api.md...
(Verbose) Writing: packages/office-ui-fabric-react/dist/office-ui-fabric-react.api.json
You have changed the public API signature for this project. Please overwrite etc/office-ui-fabric-react.api.md with a copy of temp/office-ui-fabric-react.api.md and then request an API review. See the Git repository README.md for more info.
- Update API: etc/office-ui-fabric-react.api.md is out of date, updating...
(Verbose) Writing: packages/office-ui-fabric-react/dist/office-ui-fabric-react.api.json
You have changed the public API signature for this project. Updating etc/office-ui-fabric-react.api.md
- Update API: successfully updated etc/office-ui-fabric-react.api.md, verifying the updates...
(Verbose) Writing: packages/office-ui-fabric-react/dist/office-ui-fabric-react.api.json
(Verbose) The API signature is up to date: temp/office-ui-fabric-react.api.md
- Update API: successfully verified etc/office-ui-fabric-react.api.md. Please commit etc/office-ui-fabric-react.api.md as part of your changes.
```

If the .api.md file is already up to date, update-api outputs:

```console
- TS: 'lib' done!
- TS: 'lib-commonjs' done!
- Update API: compiled successfully, checking etc/office-ui-fabric-react.api.md...
(Verbose) Writing: packages/office-ui-fabric-react/dist/office-ui-fabric-react.api.json
(Verbose) The API signature is up to date: temp/office-ui-fabric-react.api.md
- Update API: etc/office-ui-fabric-react.api.md is already up to date, no update needed.
```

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