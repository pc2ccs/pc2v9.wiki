This article describes the environment in which development on PC2 projects takes place.  It also contains descriptions of how to do certain development tasks within the development environment.

## General

All PC2 projects are stored in [Git repositories](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository). 
Before any developer can contribute to a PC2 project, they must obtain a copy of the relevant Git repository ("repo" for short). The most common (preferred) way of doing this is to go to [**GitHub**](https://github.com/), search for the [**PC2CCS**](https://github.com/pc2ccs) (<b><u>PC2</u></b> <b><u>C</u></b>ontest <b><u>C</u></b>ontrol <b><u>S</u></b>ystem) organization, and use the GitHub [**fork**](https://help.github.com/en/articles/fork-a-repo) command to create a copy of the relevant repo on GitHub.  This (forked) copy can then be [_cloned_](https://git-scm.com/docs/git-clone) onto the developer's local machine.

The majority of PC2 developers use the [Eclipse](https://www.eclipse.org/eclipse/) Integrated Development Environment (IDE) for PC2 development.  While it is certainly possible to do development in other IDEs (or even using command-line editors and similar tools), developers should be aware that most PC2 projects are organized as Eclipse projects in their respective repos; as a result, using Eclipse makes it easier to follow the project structures.

## Branch Naming Guidelines

All development for PC&sup2; projects should be done on a Git [Topic Branch](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell) (also sometimes called a _Feature Branch_).  For PC2v9, topic branches should be named according to the following scheme:
* the name should start with the characters "b_" (the letter 'b', followed by a single underscore).
* the next characters in the branch name should be the PC2v9 "issue number" (bug number) under which the branch work is being done (all branch work should relate to some previously-filed issue in [PC2V9 Issues](https://github.com/pc2ccs/pc2v9/issues)).
* the issue number should be followed by a single underscore.
* the remaining characters of the branch name should give a short, concise summary of the issue topic.

For example, a new branch being created to work on an issue named "Submit Button throws Exception" and filed as "Issue #1208" might be named:
`b_1208_Submit_Button_throws_Exception`.

See [[Development Flow]] for additional information and guidelines for working on PC2v9 branches.

## Source and Test Data locations

All source code to be deployed to production should be under `src/` or `resources/`.

All Unit Test classes/programs should be under `test/`.

All Unit Test input test data should be stored under `testdata/`.

All Unit test output should be written under `testout/`.

## Building the System

The basic executable form of PC2 comes in a file named <code>pc2.jar</code>. 
There exists in the PC2 project an Ant "build file" named <code>build.xml</code> which can be used to create a new `pc2.jar` file. 
To create a `pc2.jar` file using `build.xml` in Eclipse, do the following:

* Select the build.xml file
* Right click to bring up context menu
* Select Run As
* select "2 Ant Build..." 
* check jar, uncheck other targets/Names
* Click Run

## Distributions

While the `pc2.jar` file contains the basic executable PC2 system, it does not contain all the ancillary components (such as documentation, execution scripts, etc.) which comprise the common downloadable form of PC2.  A complete downloadable PC2 system (including all ancillary components) is referred to as a _distribution_.  To create a complete packaged distribution, execute the Ant file <code>package.xml</code>.  This file invokes various commands in `build.xml` and packages the resulting `pc2.jar` file together with all the other elements comprising a distribution.  The output of `package.xml` is a complete distribution stored in a folder named "dist" under the PC2 project. 

## Automatic building of Distributions

Any commit/push to a branch (master or otherwise) causes a distribution to automatically be created.  See [[Continuous Integration and Deployment (CI-CD)]]
for details on this process, including information on the locations where the resulting downloadable distributions
can be found.

## Testing

Every code change to a PC2 project should be accompanied by a JUnit test stored under the **test/** folder.  All JUnits should be run prior to pushing any new code changes.  See the PC2v9 Wiki page [[Unit Testing]] for details on running JUnit tests.


## See Also

* [[PC2 Developer's Notes]]
* [[Development Flow]]
* [[Development Standards]]
* [[Development Policies and Procedures]]
* [[Guidelines for contributing to PC2]]
* [[Continuous Integration and Deployment (CI-CD)]]
* [[Unit Testing]]

