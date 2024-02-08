# Development Process

Bldrs is developing Share mostly in the open.  We're following a lifecycle like this:

User feedback -> summarized requirements -> Requirements -> UX (epics, stories, tasks) -> UX-to-GitHub issue mapping -> code and deployment

## Workflow Tools: Discord, GDocs, Figma&Shortcut, Github
  - Discussions in [Discord](https://discord.gg/apWHfDtkJs)
  - General docs incl Requirements in Google Docs
  - UX is in Figma & Shortcut
  - High-level dev projects in Github [projects](https://github.com/orgs/bldrs-ai/projects?query=is%3Aopen&type=new)
  - Dev tasks & bugs in Github [issues](https://github.com/bldrs-ai/Share/issues)

# Issues

_**A good issue will be:**_
 - _**Focused: one logical/holistic change.  Less is more.**_
 - _**Clear: Write a good description that describes the context, goal and next steps.**_
 - _**Demonstrated: Screens or examples for comparison help a lot.**_

## Issue Lifecycle
 1) Creator is responsible for status, unless there's an assignee.  Creator closes issue, just like PR.
 2) Leave assignee open unless you self-assign or have checked with the assignee that they're ready for new work.
 3) Always set **labels** and **Projects**.
 4) Prefer issues to ask about or update status.  Discord and email comms are lower priority.
 5) Creator closes issue, just like PR.  Include a good description for why the issue was closed, including PR # or duplicate issue #.

# Setup & Package Scripts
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

## Build & Include IFC files to publish
Build the static serving directory, including any of your IFC files

```
> cp $IFC_FILES ./public # Optional if you have IFC files to publish
> yarn build # copies static assets from ./public
> yarn serve # to test IFC files
# IFC files now hosted at http://localhost:8080/
```

Your files will now serve from the path ```/share/v/p/...```. E.g. the _index.ifc_ in the build directory is linked as:

https://localhost:8080/share/v/p/index.ifc

or on localhost as:

https://&lt;your site&gt;/share/v/p/index.ifc

## Code Reviews
The author should consider the code fully ready to be committed when a review is requested.

Once you send your PR or switch from draft to in Review, we'll get back to you with suggestions or approval.

Please address all open comments and let the reviewer close them as resolved.  Then let us know the PR is ready for another look with a new comment like "Everything addressed.  Please take another look" or simply "PTAL".

Once approval is given, the author should merge if they have rights on the repo.  If not, the reviewer will merge.

Changes after Approval are not allowed.  There is an exception for removing debug logging or cleaning up comments.

## Live Demos
We now have this mostly automated with a GitHub action that deploys your PR to the [Bldrs Netlify instance](https://app.netlify.com/sites/bldrs-share/deploys?filter=deploy+previews).


## Merging with Upstream
Quick reference for how to merge from upstream into your fork:

```
# First time only: git remote add upstream https://github.com/bldrs-ai/Share
# After PR is accepted/merged in main, to sync you fork:
> git fetch upstream
> git merge upstream/main --no-commit
# then review the changes and proceed creating a commit and PR as usual
```

# Error Tracking

[Sentry](https://sentry.io) is an open-source tool that helps developers track errors in real-time as they occur in production environments.

Share uses the Sentry SDK for its error tracking. As exceptions are raised within the application, the SDK will send the events to Sentry's platform where they can be reviewed.

Access to Sentry is limited to BLDRS employees and contractors. If you don't have access, reach out to @pablo for an invite.