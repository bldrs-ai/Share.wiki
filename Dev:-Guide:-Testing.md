We use 2 main kinds of tests:

## Unit Tests

Goal: test the code in a PR in isolation.

Techniques:
1) For new files, or files without a unit test, setup `.test.js` or `.test.jsx` files even if you don't add any unit tests.  But you should add some unit tests ;). I.e. just always do unit tests.. we need a place to put test fixes when we find them.
1) Test input/output pairs for pure functions.
1) For code with complex dependencies, mock the environment, and then test using the same approaches as above.

Key Mock files using Jest (our testing framework):

- any directory can have mocks for sub-dirs by defining them in __mocks__ directory.  See e.g.:
  - Share/__mocks__/web-ifc-viewer.js where we mock the entire three + IFCjs stack
  - Share/src/__mocks__ where we mock:
    - Auth
    - Network APIs, e.g. GitHub with Mock Service Workers (msw)

## End-to-End/Integration Tests

Goal: test the system as a whole.

Techniques:
1) Each UX story should have a cypress test, so our functional requirements are validated as running in prod.
1) Run cypress in local headed mode to see it step through UI actions.. Very useful for complex debugging.
