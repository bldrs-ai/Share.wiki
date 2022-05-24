# Pull Requests

A good pull request will be:
 - Focused: one logical/wholistic change.  Less is more.
 - Clear: Well-factored, commented, no debugging, etc.
 - [Good commit messages](https://cbea.ms/git-commit/). "a commit message shows whether a developer is a good collaborator"
 - Tested: focused and clear unit tests.
 - Demonstrated: a link to a live demo of your PR hosted at your fork's GitHub pages.

# Live Demos

For GitHub Pages demos, see [choosing-a-publishing-source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site#choosing-a-publishing-source).  Point your Pages to the fork's /docs directory, which is where yarn build outputs to.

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