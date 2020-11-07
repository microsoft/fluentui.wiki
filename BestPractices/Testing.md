(This page is generally up to date for `@fluentui/react` and related version 7/8 packages as of October 2020.)

## Overview

Our tests are built using [Jest](https://facebook.github.io/jest/). This allows us to run tests in a node environment, and simulates the browser using jsdom.

For snapshot testing, we use `react-test-renderer` and Jest APIs.

For creating React functional tests, we use [Enzyme](http://airbnb.io/enzyme/) to automate rendering. This gives us helpers for mounting a component, accessing elements rendered by it, and simulating clicks and keypresses.

Visual regression testing uses [Storybook](https://storybook.js.org/basics/introduction/) to document various UI states of components.

## Running tests

Our Jest setup generally require that packages be built before testing, so before running tests the first time, you should run `yarn buildto my-package` from the repo root.

To run the tests for one package, `cd` to that package and then run `yarn test`.

(You can also run tests for the whole repo by running `yarn test` at the repo root. This will also build beforehand if needed.)

## Running tests in watch mode

When you are developing tests, use the watch mode to run the tests as you write them!

1. Go to the package folder where you want to run the tests.
2. Type `yarn start-test`.
3. Edit and saving tests should now cause the console to re-run the tests you have added/modified.

### Debugging

To debug tests, you can use Visual Studio Code.
1. Set breakpoints in the test file (`*.test.ts` or `*.test.tsx`)
2. Open the **Run** (debugger) pane in the sidebar and choose the configuration you want: usually "Debug current open test" to run only the current open test, or "Debug test" to run all tests for the package the current file is in
3. Start debugging

(As of fall 2020, if the debugger isn't hitting breakpoints or otherwise is not working properly, try opening VS Code user settings and setting `debug.javascript.usePreview` to false.)

## Writing tests

### Simple unit testing

Tests in Jest are written similar to mocha tests, though Jest includes a number of assertions that work similar to chai. A basic test example:

```ts
describe('thing', () => {
  it('does something', () => {
    expect(thing.something()).toEqual(aValue);
  });
});
```

Note that you do not need to import the assertions or the Jest APIs; they should be available automatically through the included typings.

### Snapshot testing

Jest enables you to create snapshot tests. Snapshots simply compare a JSON object with an expected output. The assertion `toMatchSnapshot` api will abstract loading a .snap file for the test to compare, or will create one if none exists.

```tsx
import * as React from 'react';
import { CommandBar } from './CommandBar';
import * as renderer from 'react-test-renderer';

describe('CommandBar', () => {
  it('renders commands correctly', () => {
    expect(renderer.create(
      <CommandBar
        items={ [
          { key: '1', name: 'name 1' },
          { key: '2', name: 'name 2' }
        ] }
      />
    ).toJSON()).toMatchSnapshot();
  });
});
```

If you ever break a snapshot, you can update all baselines either manually, or using the `yarn update-snapshots` command within a given package folder.

### Functional testing

In cases where you need to automate a component and validate it performs correctly, you can use [Enzyme](http://airbnb.io/enzyme/) apis to mount components, evaluate dom structure, and simulate events.

```tsx
  it('opens a menu with IContextualMenuItem.subMenuProps.items property', () => {
    const commandBar = mount<CommandBar>(
      <CommandBar
        items={ [
          {
            name: 'TestText 1',
            key: 'TestKey1',
            className: 'MenuItem',
            subMenuProps: {
              items: [
                {
                  name: 'SubmenuText 1',
                  key: 'SubmenuKey1',
                  className: 'SubMenuClass'
                }
              ]
            }
          },
        ] }
      />
    );

    const menuItem = commandBar.find('.MenuItem button');
    expect(menuItem.length).toEqual(1);
    menuItem.simulate('click');
    expect(document.querySelector('.SubMenuClass')).toBeDefined();
  });
```

### Visual regression testing

[Storybook](https://storybook.js.org/basics/introduction/) is a dev environment for UI components. We write "stories" to capture different states of components. With every pull request, the stories are rendered by [Screener](https://screener.io/) to check for any visual changes. Screener posts a status to Github PRs where you can view the visual test report. If changes are found, the status will fail on Github until the regressions are fixed or an admin approves the changes. You can also validate with Screener locally by running `yarn screener:local` from `./apps/vr-tests`.

NOTE: running screener in Windows Subsystem for Linux (WSL) requires installing the following packages:
```
sudo apt-get install libxcursor1 libnss3 libcups2 libxss1 libasound2 libatk1.0-0 libatk-bridge2.0-0 libpangocairo-1.0-0 libgtk-3-0
```

Stories are found at `./apps/vr-tests/src/stories`. Most stories are written with a `FabricDecorator` that wraps the components with consistent padding. [Screener](https://github.com/screener-io/screener-storybook) steps are added to crop to a specific CSS class (most stories should crop to the `.testWrapper` class of the `FabricDecorator`) and to simulate different events, such as `hover` and `click`.

```tsx
import * as React from 'react';
import Screener, { Steps } from 'screener-storybook/src/screener';
import { storiesOf } from '@storybook/react';
import { FabricDecorator } from '../utilities';
import { Link, ILinkProps } from 'office-ui-fabric-react';

storiesOf('Link', module)
  .addDecorator(FabricDecorator)
  .addDecorator(story => (
    <Screener
      steps={ new Steps()
        .snapshot('default', { cropTo: '.testWrapper' })
        .hover('.ms-Link')
        .snapshot('hover', { cropTo: '.testWrapper' })
        .click('.ms-Link')
        .hover('.ms-Link') // Always add a 'hover' step after 'click'
        .snapshot('click', { cropTo: '.testWrapper' })
        .end() // Every set of Screener steps should finish with 'end()'
      }
    >
      { story() }
    </Screener>
  ))
  .add('Root', () => (<Link href='#'>I'm a link</Link>))
  .add('Disabled', () => (<Link href='#' disabled>I'm a disabled link</Link>))
  .add('No Href', () => (<Link>I'm rendered as a button because I have no href</Link>));
```

Certain components may be written with a custom decorator/wrapper, and you may crop to a different CSS class or omit the `cropTo` option altogether. Components that render outside its container, require specific styles on its parent, or render on a different layer, such as Callout, are cases where you would customize the decorators.

```tsx
storiesOf('Slider', module)
  .addDecorator(story => (
    // Vertical slider requires its parent to have a height specified
    <div style={ { width: '300px', height: '200px', display: 'flex' } }>
      { story() } // Render story (component) inside this container
    </div>
  ))
  .addDecorator(FabricDecorator)
  .addDecorator(story => (
    <Screener
      steps={ new Screener.Steps()
        .snapshot('default', { cropTo: '.testWrapper' })
        .hover('.ms-Slider-line')
        .snapshot('hover', { cropTo: '.testWrapper' })
        .end()
      }
    >
      { story() }
    </Screener>
  )).add('Vertical', () => (
    <Slider
      label='Basic example:'
      min={ 1 }
      max={ 3 }
      step={ 1 }
      defaultValue={ 2 }
      showValue={ true }
      vertical={ true }
    />
  ));
```

The `addStory` method can be used to add stories with additional configuration options. Currently, `addStory` supports an optional flag that allows the story to run twice: once in left-to-right mode and once in right-to-left mode (using Fabric's `setRTL` method to render the story in the correct mode).
```tsx
storiesOf('Panel', module)
  .addDecorator(FabricDecorator)
  .addDecorator(story => <Screener steps={new Screener.Steps().snapshot('default').end()}>{story()}</Screener>)
  .addStory('Small left w/ close button', () => (
    <Panel {...defaultProps} hasCloseButton type={PanelType.smallFixedNear} headerText="Small" />
  ), { rtl: true })
  .addStory('Small fixed right w/ close button', () => (
    <Panel {...defaultProps} hasCloseButton type={PanelType.smallFixedFar} headerText="Small fixed" />
  ), { rtl: true })
```

### Test Utilities & Helpers

#### shallowUntilTarget Function

Enzyme has a method called Shallow Rendering that allows you to constrain yourself to testing a component as a unit, and to ensure that your tests aren't indirectly asserting on behavior of child components. If you would like to know more about Shallow Rendering in general then you can view the main Enzyme documentation [here](http://airbnb.io/enzyme/docs/api/shallow.html).

The `shallowUntilTarget()` function is a work around due to a conflict with decorated components, and considering at the time of writing this we are planning to use the **@customizable** decorater on all Fabric components it is likely that the built into Enzyme `shallow()` function will not yield the correct results because it's being applied to the customized component.

```tsx
it('renders the result of onRenderData', () => {
    const initialData = { content: 5 };
    const renderedDataId = 'onRenderDataId';
    const onRenderData = (data: any) => <div id={ renderedDataId }> Rendered data: { data.content }</div >;

    const wrapper = shallow<IResizeGroupProps, IResizeGroupState>(
      <ResizeGroup
        data={ initialData }
        onReduceData={ onReduceScalingData }
        onRenderData={ onRenderData }
      />
    );

    expect(wrapper.containsMatchingElement(onRenderData(initialData))).toEqual(true);
  });
```
For example above you expect shallow to return a ShallowWrapper of **ResizeGroup** but actually it will return a ShallowWrapper of **ComponentWithInjectedProps** - the customized component returned from the **@customizable** decorator function. **ResizeGroup** is a child of the customized component.  `shallowUntilTarget()` will allow you so specify which component you want to target for your test using a string - in this case we want **'ResizeGroupBase'** because the same effect happens to components using the `styled` function.

We just need to import the function from the common folder.
```tsx
import { shallowUntilTarget } from '../../common/shallowUntilTarget';
```
Usage is exactly the same as shallow with an added argument containing a string name of target component.
```tsx
it('renders the result of onRenderData', () => {
    const initialData = { content: 5 };
    const renderedDataId = 'onRenderDataId';
    const onRenderData = (data: any) => <div id={ renderedDataId }> Rendered data: { data.content }</div >;

    const wrapper = shallowUntilTarget<IResizeGroupProps, IResizeGroupState>(
      <ResizeGroup
        data={ initialData }
        onReduceData={ onReduceScalingData }
        onRenderData={ onRenderData }
      />
      , 'ResizeGroupBase');

    expect(wrapper.containsMatchingElement(onRenderData(initialData))).toEqual(true);
  });
```

## FAQ

*Q. Browser methods aren't working.*

A. Using browser methods like `getBoundingClientRect` won't work when using enzyme to render a document fragment. It's possible to mock this method out if needed; see the `FocusZone` unit tests as an example.

*Q. My event isn't being triggered.*

A. Make sure to use Enzyme `simulate` api to simulate React events. For example: `menuItem.simulate('click');`
