Maintainers of PC2 code -- meaning, those people who have full access rights to the master pc2ccs/pc2v9 repo --
have a special responsibility to establish and conform to a well-defined set of policies and procedures both 
for adding code/modifications to the system themselves as well as for handling Pull Requests from outside developers
in a uniform way.  This page presents a list of policies and practices that should be followed by all PC2V9 maintainers.

## (1) Maintainer-supplied Updates

### Policy 1 - The only change to the develop/master branch is via a PR/merge.

### Policy 2 - Test issue fixes against the current develop head before submitting a PR.

### Policy 3 - Do not push anything other than a specific issue branches to your fork.

  Note that this conflicts with the above statement to push develop to origin (after having pulled from upstream).  
  
  However, if develop is NOT pushed up to the fork, the fork won't be in sync with the master authoritative repo.
  
  What is the correct policy on this?
  
 * **Practice 1A**:   do not merge any branch into develop on a fork,
    or into develop on a local repo where it can be pushed to a fork.  
    
   This can cause the situation where multiple issues in
    a working branch get pushed upstream, leading to PRs containing multiple issues.
    
    
 * **Practice 1B**: do not push anything up to a fork except an issue-specific "topic" ("feature") branch.
 
   Again, this can cause the situation where multiple issues are contained in a single PR.
   
   
 * **Practice 1C**: Submit an issue-specific PR for every issue.
 
   Every change to the system should be developed on a branch, tested against develop (see below), and pushed up to the developer's local fork.  A PR should then be submitted requesting review/acceptance of the change.  Another maintainer should review the PR and then either accept it (and merge it to develop in the pc2ccs/pc2v9 master repo), or comment indicating why it shouldn't be accepted.
   
 * **Practice 2A**:  Test locally against the current develop branch [1]
 
   ** Switch to the "develop" branch in the local repo:``git checkout develop``.
 
   ** Pull from the "upstream" repo (i.e. from the pc2ccs/pc2v9 master repo):``git pull upstream develop``.
 
   ** Push the updated local repo up to your PC2v9 fork:``git push origin``.

   ** Create a local "test" branch:``git checkout -b test``.
   
   ** Merge your issue branch into the test branch (which has the current version of "develop" on it):``git merge b_issue#_issue_description``.
   
   ** Fix any merge conflicts.
   
   ** Test that the results are working correctly (including running all JUnit tests).
   
 * **Practice 2B**: Push the _issue branch_ to your fork.
 
   ** Switch to the issue branch:``git checkout b_issue#_issue_description``
   
   ** Push the issue branch:``git push origin``
   
 * **Practice 2C**: Submit a PR for the issue.
 
   ** Go to the GitHub page for your fork of pc2ccs/pc2v9
   
   ** On the "Code" tab, locate your pushed branch and click "Compare & pull request"
   
    



  
## (2) Handling PRs from Non-maintainers

  
### Policy A... wherein we merge a new developer's issue, it merges cleanly, we like it, and we want to keep it as-is.

 * Practice A1...
 
### Policy B... wherein we merge a new developer's issue, it merges cleanly, but we don't like something about it.

 * Practice B1...
 
### Policy C... wherein we merge a new developer's issue but it fails to merge cleanly.

 * Practice C1...   are we going to expect/require new developers to verify that things merge cleanly?
 
 
 [1] The steps listed are based on the assumption that your local repo was cloned from a GitHub fork of the pc2ccs/pc2v9 repo, and that you have "sync'd" your fork as described [here](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork).