This page presents a list of policies and practices that should be followed by all PC2V9 contributors.  Note that since we believe in the policy of [eating your own dog food](https://en.wikipedia.org/wiki/Eating_your_own_dog_food), these policies and practices apply equally to the PC2 Development Team (the maintainers of the PC2 Git repo) as well as to contributing developers.

## Policies

### - All development work must be done off a fork.

### - Every issue (bug fix or new feature) must be done on its own _separate_ issue branch.

### - Test issue fixes against the current develop head before submitting a PR.

### - Do not push anything other than a specific issue branch to your fork.

### - Do not use features from a Java version beyond version 1.8 [1]

***

## Typical Development Procedures

The above policies lead to a set of common procedures and practices, which are outlined below.

 * **Practice 1**:   do not merge any branch into _develop_ or _master_ on a fork, or into _develop_ or _master_ in a local repo where it can be pushed to a fork.  This can cause the situation where multiple issues in a working branch get pushed upstream, leading to PRs containing multiple issues (which will be rejected).
    
 * **Practice 2**: do not push anything up to a fork except an issue-specific "topic" ("feature") branch.  Again, this can cause the situation where multiple issues are contained in a single PR.
   
 * **Practice 3**:  Test locally against the current develop branch.  

&ensp;&ensp;This refers to testing which is done _after_ the fix or new feature is deemed "working" in its own right -- it is then necessary to insure that it is compatible with any changes which may have been made to the PC2V9 main repo in the interim.  To accomplish testing against the current PC2V9 repo, it is necessary to bring down any changes in that repo, rebase your code on top of those changes, and then verify the code still works (or fix any problems).  The steps to do this are:
  
   &ensp;&ensp;** Sync your GitHub fork with the pc2ccs/pc2v9 repo.  See [this page](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork), but note you should use "develop" instead of "master" as the branch you are sync'ing with.  Note also that the end result of performing this sync following the instructions at the previous link will be that you will be on the _develop_ branch in your local Git repo.
   
   &ensp;&ensp;** Push the updated local repo up to your PC2v9 fork:``git push``.
   
   &ensp;&ensp;** Check out your issue branch:``git checkout b_issue#_issue_description``.
   
   &ensp;&ensp;** Rebase your branch onto the tip of the develop branch:``git rebase develop``.
   
   &ensp;&ensp;** Fix any merge conflicts. See [this page](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/resolving-a-merge-conflict-using-the-command-line) for insights into resolving merge conflicts.
   
   &ensp;&ensp;** Test that the results are working correctly (including running all JUnit tests).
   
   &ensp;&ensp;** Push the _issue branch_ to your fork:``git push --force``.  (The "--force" is to deal with any rebasing that happened because of changes pulled down when the sync was done).


 * **Practice 4**: Submit an issue-specific PR for the issue  (every issue requires its own issue-specific PR).  Steps to do this include:
 
   &ensp;&ensp;** Go to the GitHub page for your fork.
   
   &ensp;&ensp;** On the "Code" tab, locate your pushed branch and click "Compare & pull request"
   
   &ensp;&ensp;** Click the "base:master" dropdown and select "develop".
   
   &ensp;&ensp;** Fill in the PR template. See [[Guidelines for Submitting Pull Requests]] for additional details.
   
   &ensp;&ensp;** Click "Create Pull Request"
   

## See Also

* [[PC2 Developer's Notes]]
* [[Development Environment]]
* [[Development Standards]]
* [[Development Flow]]
* [[Guidelines for contributing to PC2]] 

***

[1] There is a reason we restrict development to using only features supported by older versions of Java:  because it is very typical that our _users_ are running on such older versions.  We want to avoid a scenario where users have to upgrade their Java installation just to use PC2.  We regularly re-evaluate what the "supported Java version" for PC2 should be, and update it when it seems clear that it's reasonable to require ALL users to upgrade to that version.  (If you believe the Java version mentioned on this wiki page is out of date with respect to the current Java version supported by PC2, please let us know.)
   
   
 