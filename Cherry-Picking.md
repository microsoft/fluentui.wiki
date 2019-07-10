### What is cherry picking?
https://git-scm.com/docs/git-cherry-pick

### How can I cherry pick?

Say there is a bug fix made in Fabric 7.0 that you need in Fabric 6.0. Here are the steps you can take to cherry pick that commit into Fabric 6.0.

1. Open up the PR that made the bug fix and copy the commit hash.
2. In your forked repo, check out a branch off of the `6.0` branch.
``` 
git fetch upstream 6.0
git checkout upstream/6.0
git checkout -b myBranch
```
3. Cherry pick the changes into this branch by passing in the commit hash you saved earlier in step 1
```  
git cherry-pick <commit-hash>
```
4. Push your changes and open a PR against the `6.0` branch.