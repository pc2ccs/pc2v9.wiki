All PC2-related projects are maintained in [Git repositories](https://git-scm.com/book/en/v1/Git-Basics-Getting-a-Git-Repository).  This article describes how a fix or new feature is added to a project in PC2.

The process of making a change (a code fix or an enhancement) to a PC<sup>2</sup> project involves a series of steps, most of which are performed by the developer making the change.  In general the steps are as follows:

* Insure there is a bug report for the work filed in the [PC2V9 Git Issues](https://github.com/pc2ccs/pc2v9/issues).

* [Create a fork](https://help.github.com/en/articles/fork-a-repo) of the [PC2V9 Git Repository](https://github.com/pc2ccs/pc2v9).

* [Configure an upstream repository for your fork](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/configuring-a-remote-for-a-fork).  This sets the [PC2V9 Git Repository](https://github.com/pc2ccs/pc2v9) as the "upstream" repository for your fork, which allows you to keep your fork in sync with changes which may occur in the PC2V9 Git Repository.  

* [Sync your fork with the upstream repository](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork).  This pulls down any changes from the PC2V9 repository into your fork.  This step should be done periodically to insure that your fork remains up-to-date.  (Note however that the preceding link talks about sync'ing with the _master_ branch, which is not something you should do; PC2V9 forks should be sync'd with the _develop_ branch.)
  
* Using either an IDE or command-line Git, [clone](https://git-scm.com/docs/git-clone) your fork of the PC2V9 Git repository onto your local machine (we call this the _local Git repo_).

* Using either an IDE or command-line Git in your local Git repo , check out the _develop branch_ and then create an _issue branch_ for doing the work, and switch to that branch. See [[Development Standards]] regarding guidelines for naming PC2v9 branches; see [[Development Policies and Procedures]] for additional details on working on issue branches.

* In an IDE (such as Eclipse) develop and test the code change(s) on the branch in the local Git repo.
See [[Development Standards]] and [[Development Environment]] for guidelines on developing code for PC2v9.

* Commit the code changes on the branch to the local Git repo.

* Verify that the code changes are compatible with the current version of the _develop_ branch in the PC2V9 repo.  See [[Development Policies and Procedures]] for details on how to verify compatibility with the current PC2V9 develop branch.

* Push the _issue branch_ from your local Git repo to your GitHub fork.  (Do not merge the issue branch into either your local repo's "master" or "develop" branch; this just complicates the process.)

* In the GitHub forked repo, submit a [Pull Request (PR)](https://help.github.com/en/articles/creating-a-pull-request). See [[Guidelines for Submitting Pull Requests]] for additional details.

At this point the PC2 project maintainers will examine your PR and decide whether to accept it (i.e., to merge it into the PC2v9 code stream), or to provide feedback on the PR, or to reject it.  In any case you should at least receive some feedback from the PC2 Development Team.

If the PR is accepted and merged into PC2v9, it causes the [[Continuous Integration and Deployment (CI-CD)]] automated build system to generate a new "distribution" (also referred to as a "build").
Once a new distribution has been generated it must be downloaded from the [https://pc2.ecs.csus.edu/pc2tug/builds/v9.allbuilds.php PC2 Builds Page] and tested for correctness.


## See Also

* [[PC2 Developer's Notes]]
* [[Development Environment]]
* [[Development Standards]]
* [[Development Flow]]
* [[Development Policies and Procedures]]
* [[Guidelines for contributing to PC2]]


