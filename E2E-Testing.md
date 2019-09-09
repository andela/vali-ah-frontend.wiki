## Why do we practice E2E testing?

* It allows us to catch errors in user flows that we can't normally catch through unit tests.
* In some cases can help catch errors from the backend (i.e an endpoint response structure may have changed).
* It allows us to test the application from the perspective of the user and this may expose pain points we may not have previously considered.
* It acts as an extra layer of assurance that new changes don't break older functionality.
* It's fun.

## Running E2E tests

TODO (Miracle): Add steps for running e2e tests

## Writing your own E2E tests

It is expected that every feature has a corresponding e2e test written for it. Good E2E tests should replicate the steps outlined in the user story and assert that the application state after the actions is correct.

A typical user story looks like this:

```
WHEN User takes action
THEN User should see this (or the application state should be this)
```

A typical e2e test should follow the same pattern:

* Query an element on the page
* Interact with the element (user taking action)
* Assert that the application state is what you expect (what the user should see)

Most e2e tests should fit the above pattern. There are cases where you may need to do something differently. That's fine. Just ensure that you're asserting the correct assertion.

