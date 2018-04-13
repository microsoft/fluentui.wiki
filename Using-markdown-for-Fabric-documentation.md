# Fabric markdown documentation

Use markdown syntax to create jsx, that can be edited in GitHub (Link to edit in doc sections coming soon).

## Overview

Component example pages can import markdown files (using Webpack's [raw-loader](https://github.com/webpack-contrib/raw-loader)) as a `string`, which can then be used as a child to the component `PageMarkdown`. These markdown files can then be edited from GitHub. This requires a commit and a Pull Request to master. Once merged, the changes to the MD files will render on the docs.

Currently, these are the sections that use markdown on each example page:

- Overview
- Best Practices
- Best Practices - Do
- Best Practices - Don't

All other sections are currently generated with React code.

## Usage

Make your markdown file, preferably inside a docs folder. Then you can use that in the example page.

```tsx
import * as React from 'react';
import {
  ComponentPage,
  PageMarkdown
} from '@uifabric/example-app-base';

export class YourComponentPage {
  render() {
    return (
      <ComponentPage
        title='YourComponent'
        componentName='YourComponent'
        // Link to the component root on GitHub
        componentUrl='https://github.com/OfficeDev/office-ui-fabric-react/tree/master/packages/office-ui-fabric-react/src/components/YourComponent'
        overview={
          <PageMarkdown>
            {/* Import your markdown file with raw-loader like so: */}
            { require<string>('!raw-loader!office-ui-fabric-react/src/components/YourComponent/docs/YourComponentOverview.md') }
          </PageMarkdown>
        }
      />
    );
  }
}
```

## Images

### Hosted images

The easiest way to inline an image is to host your image and get the URL. Then you can use standard markdown to render an image inline. The image uses Fabric's Image component. 👍

Example:

`![image](https://media.giphy.com/media/111ebonMs90YLu/giphy.gif)`

Outputs:

`<img alt="image" src="https://media.giphy.com/media/111ebonMs90YLu/giphy.gif" class="foo-Image-generatedClassNames">`

Rendered:

![image](https://media.giphy.com/media/111ebonMs90YLu/giphy.gif)

### Local images

Internal images (hosted within the repository) need specific syntax to render, and have to be defined within the `<PageMarkdown>` component `resources` prop. The `resources` prop accepts an object of `images`. Specify your image import in the `src` attribute.

```tsx
<PageMarkdown
  resources={{
    images: {
      // [key: string]: IImageProps;
      ImageInParagraph: { src: require('./images/YourComponentImageFoo.png'), width: 800 },
      Image1: { src: require('./images/YourComponentImage1.png'), width: 500 },
      Image2: { src: require('./images/YourComponentImage2.png'), width: 500 },
    }
  }}
>
  { YourComponentOverview }
</PageMarkdown>
```

Images can then be used in a paragraph or an unordered list like so:

```md
image: ImageInParagraph

* image: Image1
* image: Image2
```

## Default overrides

When using HTML in your markdown, some tags are automatically replaced by pre-styled components by default:

Tag | Component | Notes
--- | --- | ---
h1 | PageHeader |
h2 | PageHeader | as h2
h3 | PageHeader | as h3
code | PageTag | Also works on backtick code blocks.
````tsx` | SyntaxHighlighter | Code fences display code blocks with syntax highlighting.
p | PageParagraph |
a | Link |
ul | | Renders list of internal images if `image:` is found
img | Image |
button | DefaultButton | You can pass DefaultButton's top level props such as `primary`


## Roadblocks

- GitHub doesn't allow you to paste an image from the clipboard to upload to the GitHub CDN from an MD edit page, unlike the comment box.
- Comments in markdown need to have HTML syntax
  - Multiline comments not currently possible, use HTML comment tags on each new line of your comments


## What's to come

- Investigate using Cloudinary or similar API to enable simple image hosting.
- Investigate adding WYSIWYG to fabric documentation.