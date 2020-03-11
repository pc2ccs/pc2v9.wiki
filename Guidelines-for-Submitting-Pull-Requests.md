Submitting a [Pull Request (PR)](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request-from-a-fork) is the method by which a developer notifies the PC2V9 maintainers that they have developed a bug fix or new feature that they would like included into the PC2 code stream.  It is typically the last thing done while following the [[Development Flow]].

Before submitting a Pull Request, please make sure you have done the following:

- [ ] Read the [[Guidelines for contributing to PC2]].
- [ ] Tested your code using the latest development version from the PC2V9 repo (See [[Development Policies and Procedures]] for details on how to verify compatibility with the current PC2V9 develop branch.) 
- [ ] Created JUnit (or similar) tests to demonstrate that your code works as intended.
- [ ] Verified that all existing JUnit tests continue to succeed.
- [ ] Provided appropriate *documentation* for your code.

When creating a Pull Request, you will be presented with a template asking for the following sets of information:

* **Description**

Please enter a complete description of what your Pull Request (code) does -- what it is intended to add to PC^2 and/or what it fixes.

* **Issue**

Please enter the existing PC2V9 GitHub Issue number, using a format such as `fixes #x`, where 'x' is the issue number.

* **Environment**

Please enter a complete description of the environment in which your code was developed and tested, including
 - OS name and version number
 - IDE or other development tool(s) which were used in developing your code
 - Java version number under which your code was developed and tested
 - Target platform(s) on which your code was developed and has been tested.

Failing to include any of the above information could easily result in your PR being rejected.
