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
