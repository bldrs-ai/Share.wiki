## Getting Started
- [[Dev: Planning]]
- [[Dev: Contributing]], [[Dev: Pull Requests]], [[Dev: Issues]]
- [[Dev: Server]]

## Setup & Package Scripts
```
> yarn install
> NODE_ENV=development yarn serve
# Now open your browser to http://localhost:8080/
# alternatively, just 'yarn serve' to see e.g. production comments
```

## Package Scripts
- ```yarn build``` alias for yarn build of share, storybook
- ```yarn build-share``` rebuilds the docs folder and builds share into it
- ```yarn build-storybook``` assumes the docs folder is exists and just builds storybook into it (at docs/sb)
- ```yarn serve``` alias for yarn serve-share
- ```yarn serve-share``` serves Share, including with hot reloading
- ```yarn serve-storybook``` serves SB, with hot reloading
- ```yarn test``` runs unit tests (jest test runner)
- ```yarn lint``` runs lint (eslint)
- ```yarn precommit``` alias for yarn test && yarn lint, but must run without error for commits to succeed.
- ```yarn cypress``` run integration tests
- ```yarn cypress-spec``` run a single test (e.g. yarn cypress-spec cypress/e2e/home/homepage.cy.js)
- ```yarn cypress-headed``` run integration tests with browser in headed mode so you can watch and inspect
- ```yarn cypress-headed-spec``` run a single test in browser headed mode (e.g. yarn cypress-headed-spec cypress/e2e/home/homepage.cy.js)
