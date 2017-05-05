Flow for GitHub:

1. On master branch, "git pull"
2. Make a new branch and switch to it, "git checkout -b BRANCH_NAME"
3. Add commits...
4. If master branch is ahead of your local branch,
   1. "git checkout master" - switch to master branch
   2. "git pull" - get latest master branch changes
   3. "git checkout BRANCH_NAME" - switch back to your local branch
   4. "git merge master" - merges masters recent changes to your local branch
   5. Resolve any conflicts that may have come up
5. Else, "git push origin BRANCH_NAME"
6. Open a pull request with base: master and compare: BRANCH_NAME
7. make sure code looks sound and then merge