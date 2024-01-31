# Development Process

Bldrs is developing Share mostly in the open.  We're following a lifecycle like this:

User feedback -> summarized requirements -> Requirements -> UX (epics, stories, tasks) -> UX-to-GitHub issue mapping -> code and deployment

## Workflow Tools: Discord, GDocs, Figma&Shortcut, Github
  - Discussions in [Discord](https://discord.gg/apWHfDtkJs)
  - General docs incl Requirements in Google Docs
  - UX is in Figma & Shortcut
  - High-level dev projects in Github [projects](https://github.com/orgs/bldrs-ai/projects?query=is%3Aopen&type=new)
  - Dev tasks & bugs in Github [issues](https://github.com/bldrs-ai/Share/issues)

## Planning
Our main Planning project is [here](https://github.com/orgs/bldrs-ai/projects/50/views/1)

We define our company's long-term, annual and quarterly goals using the [OKR](https://en.wikipedia.org/wiki/Objectives_and_key_results) system.

We further break down long-term goals into product goals defined in terms of product Epics, Stories & Tasks and then develop at the Story & Task level during 2-week Sprints.

## UX: Epics, Stories, Tasks

### Epic
An Epic is a clearly defined value proposition to a user, e.g. "Bldrs Share can now open IFC" and comprises a major development effort to support that UX.

### Story
Epics are broken into UX stories, that tell how a user accomplishes a significant step related to the Epic, e.g. "In Share, I got to the Open dialog, choose an IFC file, and click Open.  Then it displays."

### Task
Tasks are the fine-grained steps within Stories that represent atomic UI actions and responses, e.g. clicking on a button, after which a dialog is displayed.

## Sprints

We turn UX Stories into GitHub Milestones and further map our planning to GH like this:

We maintain a leveled mapping from UX ↔ GitHub like this:
- Shortcut Epics/Stories & Figma ↔ High-level Requirements in Google Docs 
- Shortcut Epic ↔ GitHub Project (Title = $EpicName - $Stage)
  - Shortcut Story ↔ GitHub Milestone (Title = $EpicName: $StoryName)
    - Shortcut UX Task ↔ GitHub UX Tracking Issue (Title = "UX: $TaskTitle", Body = List of Dev Task Issue Numbers)***
      - Dev Tasks ↔ GitHub Dev Issue
        - Pull Request(s), and cross-linked, Issues ↔ PRs

### Example: Open (100)

One of our Epics is the Minimum Viable Feature for opening files.  "100" is our shorthand for MVF, similar to a sketch or schematic capture in Architectural design.  We'll revisit Open again at 200, 300 and 400 detail levels later.

- Shortcut Epic: Open (100) ↔ GitHub Project: [Open (100)](https://github.com/orgs/bldrs-ai/projects/45)
  - Shortcut Story: First time user - Open sample project ↔ GitHub Milestone: [First time user - Open sample project](https://github.com/bldrs-ai/Share/milestone/6)
    - Shortcut UX Task #1 ↔ GitHub Issue: [UX: Click Open Project #757](https://github.com/bldrs-ai/Share/issues/757)
      - Dev Tasks #1 ↔ GitHub Issue: [Add and wire up 'Open Project' button to About component](https://github.com/bldrs-ai/Share/issues/755)
        - Pull Request(s)...
      - Dev Tasks #2 ↔ GitHub Issue...
        - Pull Request(s)...
      - Dev Tasks #3 ↔ GitHub Issue...
        - Pull Request(s)...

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

# Contributing Code

Please find an issue from our issue queue and ask to work on it in our Discord under #share.  If you'd like to do new work that's not in issues, please create an issue and triage it also in #share with one of the project developers.

## Fork & Branch Strategy
To contribute, we suggest a variant of [fork and and branch](https://blog.scottlowe.org/2015/01/27/using-fork-branch-git-workflow/).

We work in branches on our own forks and then send PRs to this repo on the [main] branch.  This repo's main branch is referred to as "upstream/main" when you're working from up a fork.  If you forked on GitHub, this naming should be done automatically.  Otherwise, you'll need to setup your clone to track this repo as "upstream".

When creating your new feature branch in your fork, it's important to create your branch from the most up-to-date version from upstream/main.  In your client workspace, this is accomplished with:

```
git checkout -b <name of your feature> upstream/main
```

You can then compare the local log with this repo's changes to verify you're up-to-date:

```
# Compare to https://github.com/bldrs-ai/Share/commits/main
> git log
commit 770465e8922be1c0e27460da6cd1fb4b7494b0c6 (HEAD -> upgrade, upstream/main)
Author: Pablo Mayrgundter <pablo.mayrgundter@gmail.com>
Date:   Tue May 24 05:27:44 2022 -0500
...
```

At the time of posting, this was in sync with:

<img width="681" alt="image" src="https://user-images.githubusercontent.com/2480879/170032473-e82ae8db-41af-43c8-8196-9118bd5c99ae.png">

# Setup & Package Scripts
```
> yarn install
> NODE_ENV=development yarn serve
# Now open your browser to http://localhost:8080/
# alternatively, just 'yarn serve' to see e.g. production comments
```

## Local Dev Server environment variables
A full listing of environment variables is in [tools/esbuild/common.js#buildConfig](https://github.com/bldrs-ai/Share/blob/main/tools/esbuild/common.js)
|Name|Expected Value|Description|
|----|--------------|-----------|
|DISABLE_MOCK_SERVICE_WORKER|false|By default use MSW; `true` disables MSW to connect you directly to GH prod|
|`AUTH0_DOMAIN`|`bldrs.us.auth0.com`|Auth0 security domain|
|`OAUTH2_REDIRECT_URI`|`http://localhost:8080/share`|URL where you are running your application|
|`GITHUB_BASE_URL`|`https://git.bldrs.dev/p/gh`|URL to Share OAuth Proxy that permits your local application URL|
|`RAW_GIT_PROXY_URL`|`https://rawgit.bldrs.dev/r` OR 'https://raw.githubusercontent.com'|See [Raw-GitHub-User-Content-and-Ratelimits](https://github.com/bldrs-ai/Share/wiki/Raw-GitHub-User-Content-and-Ratelimits)|
|`SENTRY_ENVIRONMENT`|(production OR staging OR development)|Exception reporting|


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


# Pull Requests

_**A good pull request will be:**_
 - _**Focused: one logical/holistic change.  Less is more.**_
 - _**Clear: Well-factored, commented, no debugging, etc.**_
 - _**[Good commit messages](https://cbea.ms/git-commit/). "a commit message shows whether a developer is a good collaborator"**_
 - _**Tested: focused and clear unit tests that exercise the key changes in your PR.**_
 - _**Demonstrated: a link to a live demo of your PR.**_

## PR Lifecycle
![image](https://user-images.githubusercontent.com/2480879/227029782-10021474-6ea0-4222-ab41-7368d4053def.png)

 1) PR Creator is responsible for status throughout the PR lifecycle
 2) PR Assignee is who is being asked to do the review.  Other reviewers may be added as cc's.
 3) Always set **labels** and **Project** (Project should be bldrs.ai - March 2023).
 4) Request a review from one or two of the editors of the files you're editing. Prefer recent editors.  Include at least one Project Lead or 
Admin, see [Teams](https://github.com/orgs/bldrs-ai/teams).
 5) The Reviewer should quickly evaluate the overall status and functionality of the PR and request any major changes.
 6) If the PR isn't ready yet (it doesn't meet the criteria above), please ask the Creator to switch it to a Draft PR
   - Draft PRs can stay in the review queue for up to 3 weeks, then we'll ask the Creator to close it and come back with a new approach later.
 7) Please use review comments to track status of changes
   - Say "PTAL" (please take another look) to signal new changes are ready for review
     - Check that all prior comments are addressed
     - Comment creator closes the comment when it's addressed
   - Please check  minimize PR discussion on Discord, preferring to have all status in the PR comments.
 8) After Review Approval, Merges will happen by the PR creator if they're an Admin, they should merge or close the PR
   - Outside collaborators should feel free to submit or close their own PR, and Admins will merge.

## Draft PRs
If the PR is a work-in-progress, open it as a Draft.  Drafts may have debugging code enabled, tests disabled, etc..

Please keep PRs in draft until code is ready to be committed.  This means debugging code removed, tests re-enabled, etc..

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