For those contributing to the website for whatever reason.

For the most part, the following rules apply:
1) New features require new branches
2) Never push directly to production
3) Test all features in master

## Branches
Each new feature that you make should be on its own descriptive branch.  Whether or not changes have already been made, get this branch with the following:

```
git checkout master
git pull
git checkout -b my-branch-name
```

Then, make changes on this page with as many commits.  To push the branch, use `git push --set-upstream origin my-branch-name`.  This command is shown if you just run `git push` as well.

When development is done (or you want help/review), switch to your branch and submit a pull request in Github using the new pull request button next to the branch dropdown.  This pull request should have master as the base and your branch as the compare.  **Always ask for the webmaster's review.** 

You *can* make another branch your base branch, not master, but that is not ideal.  This makes that branch your dependency, so if that branch gets changes that you did not account for, it can make nastier code conflicts. 

If all goes well, your pull request will be accepted by the webmaster.  Once this happens, first rebase your branch with `master` to make sure it works fine:

```
git checkout master
git pull
git checkout my-feature-branch
git rebase -i master
# Settle merge conflicts
git push -f  # This force pushes, since commits were (probably) changed
```

Make absolutely certain that the website still works after this locally!!

Once this is done, merge the pull request with master.  You should probably pull the master branch locally after this and check to see it works.  Finally, submit a pull request with production as the base and master as compare and merge that.  This should be automatically deployed within 5 minutes!