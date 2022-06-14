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

# Apple M1
We've found that some of our library dependencies need special setup to support development on Apple's new M1 chip.

## Canvas
A few of our deps need canvas, which has lagging support for M1.  The workaround is to use an emulated node (Rosetta mode).  Node v14 isn't built for M1, so it only runs in emulated mode and is fine.  Node v16 and v18 are native, which causes Canvas to try and fail to use its custom build.  You'll see this in our ```yarn test``` target.

To install node v16 in emulated/Rosetta mode, you'll need to install it from a Rosetta shell; here we're using the default system Terminal, which help leave your normal shell (like iTerm) alone:

1. nvm uninstall 16
2. go to finder->applications->utilities
3. right click on terminal, go to "get info"
4. check the "open using rosetta" box
5. double click on terminal to get a shell
6. nvm install 16
7. close shell

Now ```yarn install && yarn test``` should work.
