### Functional testing

In cases where you need to automate a component and validate it performs correctly, you can use [React Testing Library](https://testing-library.com/docs/react-testing-library/intro) to mount components, evaluate DOM structure, and simulate events.

Testing Library emphasizes testing the UI in the way your users would interact with it, rather than relying on and testing implementation details. Even if you've tested React components before, it's worth reading the [getting started guide](https://testing-library.com/docs/react-testing-library/intro), as well as the [guide on migrating from Enzyme](https://testing-library.com/docs/react-testing-library/migrate-from-enzyme/).

Here are a few examples of how this philosophical difference plays out (especially keep in mind if you're porting an old Enzyme test):

- Prefer getting elements like a user would (by text, label, or role) rather than querying classNames or IDs
- Rather than manually calling `.focus()` on an element, you should typically click or tab to it like a user would

They also have a [cheatsheet](https://testing-library.com/docs/react-testing-library/cheatsheet/)

Here's a small sample test:

```tsx
import * as React from 'react';
import { render } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { Button } from './Button';

describe('Button', () => {
  it('calls a function on click', () => {
    const onClick = jest.fn();
    // render() returns a variety of get/query methods
    const { getByRole } = render(<Button onClick={onClick}>This is a button</Button>);

    userEvent.click(getByRole('button'));
    expect(onClick).toHaveBeenCalled();
  });
});
```

cleanup

#### Philosophy of testing with Testing Library

React Testing Library emphasizes testing the UI in the way your users would interact with it, rather than relying on and testing implementation details. Even if you've tested React components before, it's worth reading the getting started guide linked above, as well as the [guide on migrating from Enzyme](https://testing-library.com/docs/react-testing-library/migrate-from-enzyme/).

The linked guide goes into much more detail, but here are a few examples of how this philosophical difference plays out (especially keep in mind if you're porting an old Enzyme test to Testing Library):

- Prefer getting elements like a user would (by text, label, or role) rather than querying classNames or IDs
- Rather than manually calling `.focus()` on an element, you should typically click or tab to it like a user would

#### Tips for interaction testing

When testing interactions, generally use [`@testing-library/user-event`](https://testing-library.com/docs/ecosystem-user-event/) instead of [`fireEvent`](https://testing-library.com/docs/dom-testing-library/api-events) to simulate the full _sequence_ of events triggered by user interaction in the browser. (See also [considerations for `fireEvent`](https://testing-library.com/docs/guide-events/).)

If you're having trouble getting an interaction test working, see [My event isn't working properly](#my-event-isnt-working-properly) below.
