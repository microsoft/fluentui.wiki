**This content only applies to the [documentation site](https://developer.microsoft.com/en-us/fluentui) for `@fluentui/react` version 7/8 (formerly `office-ui-fabric-react`) and Fluent UI Android/iOS/etc.** (`@fluentui/react-northstar` and `@fluentui/web-components` currently have separate documentation sites.)

## Overview

Pages in the documentation site can import markdown files (using Webpack's [raw-loader](https://github.com/webpack-contrib/raw-loader)) as a `string`, which can then be passed as a child to the `Markdown` component from `@uifabric/example-app-base` (`@fluentui/react-docsite-components` in version 8+). These markdown files can be edited from GitHub (using a commit and a pull request). Once merged, the changes to the MD files will render on the website.

Many of the sections on the website pages, such as component overviews and best practices, are rendered from markdown files. Since text in markdown files is much easier to read, edit, and format than text in TSX, we recommend using a markdown file for each page section unless it needs more complex content which can't be represented with built-in markdown syntax. (The [markdown renderer](https://www.npmjs.com/package/markdown-to-jsx) we use has extremely limited support for custom HTML within markdown files.)

## Usage

The pattern for where to locate markdown files and where to add references varies; the best way to figure it out is to either look for a similar existing page (and follow that pattern) or ask a team member.

The [GetStartedPage](https://github.com/microsoft/fluentui/tree/master/apps/public-docsite/src/pages/Overviews/GetStartedPage) and [LocalizationPage](https://github.com/microsoft/fluentui/tree/master/apps/public-docsite/src/pages/Styles/LocalizationPage) provide decent examples of some simple and slightly more complex scenarios.

## Images

Images on the website are hosted on a CDN. Contact a team member for more information about how to get new images added.

Once an image is on a CDN, you can reference it like this:

Example:

`![image](https://some/url/here/img.jpg)`

Outputs:

`<img alt="image" src="https://some/url/here/img.jpg">`

## Tag overrides

When using HTML in your markdown on the Fluent UI website, some tags are automatically replaced by pre-styled components by default. An incomplete list:

Tag | Component | Notes
--- | --- | ---
`h1` | `MarkdownHeader` |
`h2` | `MarkdownHeader` | as h2
`h3` | `MarkdownHeader` | as h3
`code` | `MarkdownCode` | Also works on backtick code blocks.
````tsx` | `SyntaxHighlighter` | Code fences display code blocks with syntax highlighting.
`p` | `MarkdownParagraph` |
`a` | `MarkdownLink` |
`img` | `MarkdownImage` |
Tables | `MarkdownTable` |
`button` | `DefaultButton` | You can pass `DefaultButton`'s top-level props such as `primary`

Note that [`markdown-to-jsx`](https://www.npmjs.com/package/markdown-to-jsx) which we use for rendering markdown has extremely limited support for custom HTML: for example, it can't render nested HTML tags. If you need more complex formatting, you'll need to write that section in a TSX file instead.
