For those contributing to the website for whatever reason.

For the most part, the following rules apply:
1) New features require new branches
2) Never push directly to production
3) Test all features in master

## Branches
Each new feature that you make should be on its own descriptive branch.  Whether or not changes have already been made, get this branch with `git checkout -b my-branch-name`.  Then, make changes on this page with as many commits.  To push the branch, use `git push --set-upstream origin production`.  

When development is done (or you want help/review), switch to your branch and submit a pull request in Github using the new pull request button next to the branch dropdown.  This pull request should have master as the base and your branch as the compare.  **Always ask for the webmaster's review.**  

If all goes well, your pull request will be accepted by the webmaster.  Should this happen, merge it with master and then production, then your changes will be automatically deployed.

**TODO:** Add commands to rebase with master for pretty logs.