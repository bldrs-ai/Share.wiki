# Setup
```
> yarn install
> yarn serve
# Now open your browser to http://localhost:8080/
```

# Build & Include IFC files to publish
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

A good pull request will be:
 - Focused: one logical/wholistic change.  Less is more.
 - Clear: Well-factored, commented, no debugging, etc.
 - [Good commit messages](https://cbea.ms/git-commit/). "a commit message shows whether a developer is a good collaborator"
 - Tested: focused and clear unit tests.
 - Demonstrated: a link to a live demo of your PR.

# Live Demos
We now have this mostly automated with a GitHub action that deploys your PR to the (Bldrs Netlify instance)[https://app.netlify.com/sites/bldrs-share/deploys?filter=deploy+previews].

# Fork & Branch Strategy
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

# Merging with Upstream
Quick reference for how to merge from upstream into your fork:

```
# First time only: git remote add upstream https://github.com/bldrs-ai/Share
# After PR is accepted/merged in main, to sync you fork:
> git fetch upstream
> git merge upstream/main --no-commit
# then review the changes and proceed creating a commit and PR as usual
```

# Storybook

This project uses [Storybook](https://storybook.js.org) for the cataloging, design, and development of its React components.

Using Storybook, you will be able to view components and interact with them (through modifying available properties).

Storybook runs as a separate process from the Share application and it does not interact with Share or any running development instances.

### Launching Storybook

To launch Storybook within the project (after cloning the repository), run the following command to start the Storybook server and open a new browser tab:

```
yarn install
yarn storybook
```

If a new browser tab containing Storybook does not automatically open for you, then instead navigate to http://localhost:6006.