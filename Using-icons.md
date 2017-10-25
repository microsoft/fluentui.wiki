By default, the Fabric icons are not included in the `office-ui-fabric-react` import, which allows partners to register either the default set of icons, a custom set of icons, or no icons at all. This is to address bundle size concerns.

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

If you would like the icons to be served from your cdn, simply xcopy the files from the package's `fonts` folder to your cdn, and in `initializeIcons`, provide the base url to access those fonts (Note that it will require a trailing slash.)

