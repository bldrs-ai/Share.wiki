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

Goal: Ensure our functional requirements are validated as running in prod.

Techniques:
1) Each UX story should have a cypress test file in `cypress/...`.  Each UX task should have one or more test cases. 
1) Run cypress in local headed mode to see it step through UI actions.  Very useful for complex debugging.

### Screenshot tests
We use cypress screenshot tests to record UI state to validate UX requirements after a sequence of actions.

Tests were setup in [PR 1050](https://github.com/bldrs-ai/Share/pull/1050).

To diagnose changes, first have `imagemagick` installed.

Then run `git diff <screenshot filename>` when changes are detected to generate a visual diff.

The diff will be saved in /tmp/diff.png, highlighting where changes have happened in browser display.

<img width="600" alt="image" src="https://github.com/bldrs-ai/Share/assets/2480879/ee8f3198-203f-46fc-8757-c4befc12709d">


# Devices

Current testing targets:
- Browser: Chrome, Safari, Firefox, Brave
- OS: OSX, Android, iOS

APIs we use:
- [WebGL](https://caniuse.com/?search=webgl)
- [OPFS](https://caniuse.com/?search=opfs)

From caniuse.com for "webgl" (Feb 2024):
<img width="1102" alt="image" src="https://github.com/bldrs-ai/Share/assets/2480879/9de485c7-2331-4ecd-8aa4-448447384ac1">

