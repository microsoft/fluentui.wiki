By default, the Fabric icons are not included in the `office-ui-fabric-react` import, which allows partners to register either the default set of icons, a custom set of icons, or no icons at all. This is to address bundle size concerns.

NOTE: If you are creating a library or a webpart which uses `office-ui-fabric-react`, please do NOT initialize icons. Only applications (not libraries) should be doing this.

1. Add the package `@uifabric/icons` to your app.

```bash
npm install --save @uifabric/icons
```

2. In your source code, import the `initializeIcons` function and call it:

```tsx
import { initializeIcons } from '@uifabric/icons';

initializeIcons(/* optional base url */);
```

### Alternative CDN options

By default, the icon font will be pulled from the SharePoint CDN.

If you would like the icons to be served from your cdn, simply copy the files from the package's `fonts` folder to your cdn, and in `initializeIcons`, provide the base url to access those fonts (Note that it will require a trailing slash.)

### What does `initializeIcons` do?

It registers a map of icon names, which define how to render icons. Icons can be rendered either through JSX components, or as a font character. The icon code will register the font-face definition only when a given icon from a subset is referenced.

What we're trying to optimize here is download size. We define a map of icon codes which map to a font-face. When the `Icon` component renders the `Upload` icon, we determine if the font-face has yet been registered, an if not, we add it to the page, causing the subset containing the `Upload` icon to be downloaded.

The `@uifabric/icons` packages can resolve over 1000 different icons, and will download from the 10+ font partitions, minimizing download overhead. We also include the most common icons in the first partition, optimizing for the basic scenarios. If there are commonly used icons missing in there, please file an issue so that we can evaluate adjusting the primary partition.


