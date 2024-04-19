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

## End-to-End/Integration Tests - Cypress

Goal: Ensure our functional requirements are validated as running in prod.

Techniques:
1) Each UX story should have a cypress test file in `cypress/...`.  Each UX task should have one or more test cases. 
1) Run cypress in local headed mode to see it step through UI actions.  Very useful for complex debugging.

### Cypress Parallel
Cypress tests are slow.  To speed up running them, we run many in parallel in subprocesses using a bash script, with an alias in our pkg scripts.

This should speed up tests from many minutes to less than a minute.
```
yarn cy-parallel
```
![image](https://github.com/bldrs-ai/Share/assets/2480879/8f0e7b4e-69bc-42d3-be53-343ae3f34582)

### Snapshots - Percy
We use the Percy extension for cypress to record UI state to validate UX requirements after a sequence of actions.

Running percy tests is currently restricted to Bldrs staff as it's a paid service.  Please ask if you'd like quota to run them.

Results look like this, from a PR that yielded a new cypress percy snapshot:

<img width="1470" alt="image" src="https://github.com/bldrs-ai/Share/assets/2480879/ef20e633-7dd0-43e7-b023-6ccc7ef1b83b">

# Devices

Current testing targets:
- Browser: Chrome, Safari, Firefox, Brave
- OS: OSX, Android, iOS

APIs we use:
- [WebGL](https://caniuse.com/?search=webgl)
- [OPFS](https://caniuse.com/?search=opfs)

From caniuse.com for "webgl" (Feb 2024):
<img width="1102" alt="image" src="https://github.com/bldrs-ai/Share/assets/2480879/9de485c7-2331-4ecd-8aa4-448447384ac1">

