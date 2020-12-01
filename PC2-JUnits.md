## Overview

An important part of the development process for adding bug fixes and improvements to PC&sup2; is creation of [JUnit](https://junit.org/junit4/) tests. A _JUnit_ is a Java class that supports executing a separate component, called the _unit under test (UUT)_, and verifying that the UUT produces the correct (expected) results when given a specific set of input data.   Currently PC&sup2; uses JUnit Version 4, although there are plans to upgrade to support JUnit 5.

It is expected that all Pull Requests submitted for incorporation into PC&sup2; include appropriate JUnit tests; failing to include appropriate JUnit tests could result in rejection of a PR regardless of the merits of the PR otherwise.

New PC&sup2; JUnit tests could be in the form of additions to existing PC&sup2; JUnit test classes (which might typically be the case when a PR modifies an existing PC&sup2; class for which there was already an existing JUnit test), and/or in the form of a completely new set of JUnit test classes.

## JUnit Organization in PC&sup2;

### JUnit Source Code

All PC&sup2; JUnits are stored under the folder **test** in the pc2v9 project.  Beneath the **test** folder there exists a hierarchical Java folder (package) structure that mirrors the package structure of the **src** folder of the pc2v9 project.  All JUnit tests for a given class under the **src** folder should reside at the corresponding location under the **test** folder.  

For example, there exists a class under `pc2v9/src` whose fully-qualified class name is `edu.csus.ecs.pc2.core.list.LoginList` and whose source code lives in the file `LoginList.java` in the folder `pc2v9/src/edu/csus/ecs/pc2/core/list`.  The corresponding JUnit test for the `LoginList` class is named `LoginListTest` (fully-qualified class name `edu.csus.ecs.pc2.core.list.LoginListTest`) and the source code for class `LoginListTest` lives in `pc2v9/test/edu/csus/ecs/pc2/core/list/LoginListTest.java`.

Note that the above implies that the source code file for all PC&sup2; JUnit tests must include an appropriate _package_ statement, and that package statement should be identical to the package statement in the corresponding PC&sup2; class being tested (and note in particular that the package statement in the JUnit should _not_ start with "test", just as the package statements in PC&sup2; source code files do not start with "src").

PC&sup2; JUnits are by convention named as the name of the class being tested (the UUT) followed by the word Test -- for example, the JUnit test class for the `LoginList` class is named `LoginListTest`.  PC&sup2; JUnits should include detailed comments explaining what is being tested and what the expected results are.

### JUnit Test Data and Output

PC&sup2; JUnits frequently need _external input data_ to perform their tests.  Test data files for PC&sup2; JUnits should be stored beneath the **pc2v9/testdata** folder, in a subfolder whose name corresponds to the JUnit test class.

For example, there exists a JUnit test class `VivaAdapterTest` which performs a variety of tests to insure that the VIVA Input Validator Adapter works correctly; in order to perform these tests the `VivaAdapterTest` class needs to read a variety of input data files and corresponding VIVA pattern files.   The test data files for the `VivaAdapterTest` JUnit are stored in **pc2v9/testdata/VivaAdapterTest**.   Any newly-developed JUnits which require input data should similarly have their input data files stored in a correspondingly-named folder beneath **pc2v9/testdata**.

PC&sup2; JUnits sometimes also need to _produce output files_ -- for example, so that the JUnit can subsequently read back the produced output files to verify their correctness.  All output produced by PC&sup2; JUnits should be stored under the folder **pc2v9/testout**, in a subfolder whose name corresponds to the JUnit test class.  (For example, if a new JUnit named `MyNewTest` creates an output file, that output file should be written to folder **pc2v9/testout/MyNewTest**.)

See the section below on _Additional PC&sup2; JUnit Development Support_ for details on conveniently accessing the PC&sup2; **testdata** and **testout** folders corresponding to a JUnit test class.

## JUnit Development Support

### Standard JUnit 4 Development

The conventional approach to defining a JUnit test class (at least, in JUnit 4) is to have the JUnit test class extend class `junit.framework.TestCase`.  This allows JUnit tools to recognize the JUnit class as a unit test.  For example, adding the JUnit plugin to Eclipse (as described for example in [this tutorial](https://www.tutorialspoint.com/junit/junit_plug_with_eclipse.htm)) allows selecting the **pc2v9/test** folder then right-clicking and selecting `Run As > Junit Test`, which will execute all of the JUnit tests in the **pc2v9/test** folder.  Similarly, selecting an individual JUnit class (for example, `LoginListTest`) and then selecting `Run As > JUnit Test` will run (just) that JUnit.

Individual test methods in a JUnit test class should have method names starting with the word `test` (this is how JUnit recognizes the methods it should invoke when the JUnit test class is executed).  The remainder of the method name should provide insight to what the method is intended to test -- for example, `testResultIsNotNull()`.

Implementing a JUnit test class by extending `junit.framework.TestCase` provides access to a variety of support facilities implemented by the JUnit library.  For example, the test methods in a JUnit can be grouped together in _test suites_; the test class can invoke _setup()_ and _tearDown()_ methods to be executed prior to and following the execution of test methods; and the test class can invoke a wide variety of JUnit-provided _assert()_ methods to verify that expected conditions hold (for example, _assertEquals()_, _assertTrue()_, _assertNotNull()_, _assertSame()_, etc.)  The `LoginListTest` JUnit mentioned above is an example of a JUnit which extends `junit.framework.TestCase` and uses a variety of these techniques.

### Additional PC&sup2; JUnit Development Support

PC&sup2; defines a special JUnit development support class named `AbstractTestCase`.  This class directly extends `junit.framework.TestCase`, so a PC&sup2; JUnit test class can be created by extending `AbstractTestCase`.  The advantage of extending `AbstractTestCase` is that it provides numerous additional PC&sup2;-specific support methods.

For example, `AbstractTestCase` provides method `ensureOutputDirectory()`, which checks for the existence of a folder in the **testout** folder corresponding to the name of the current JUnit, and creates the appropriately-named folder if it does not exist. This allows the JUnit developer to avoid having to explicitly create the appropriate output data folder name.

As another example, `AbstractTestCase` provides method `getOutputDataDirectory()`, which returns the path to the appropriately-named output folder for the current JUnit.  `getOutputDataDirectory()` _automatically_ includes the name of the current JUnit test class in the returned value.  

`AbstractTestCase` also contains a variety of additional assertion methods and other utilities, such as:
- _assertDirectoryExists(String)_ -- verifies that a folder of the specified name exists.
- _assertFileExists(String)_ -- verifies that a file by the specified name exists.
- _assertFileContentsEquals(File,File)_ -- verifies that the contents of two files are identical.
- _countString(String, String)_ -- returns the number of occurrences of a given string in another string.
- _assertCount(String, int, String, String)_ -- verifies that a specific number of occurrences of a given string appears in another string.
- many other useful utilities.

PC&sup2; contains a number of _sample contests_ which can be used for testing, including testing in JUnits (these sample contests are stored in the **samps/contests** folder in the pc2v9 project).  `AbstractTestCase` provides a variety of "contest-specific" utilities, some of which are generic and some of which utilize the preexisting sample contests.  These contest-related methods include, for example:
- _createSampleDataFile(String)_ -- creates a test data file from a specified string.
- _createSerializedFiles(String [])_ -- creates a set of PC&sup2; `SerializedFiles` from a list of file names.
- _getAdministratorAccounts(IInternalContest)_ -- given a PC&sup2; `IInternalContest` (the "model" for a contest), returns an array of all the Administrator accounts defined in the contest (variations also exist for other types of accounts).
- _getSampleContestsDirectory()_ -- returns the path to the _samps/contests_ folder (the place in the PC&sup2; distribution where sample contests are stored).
- _getSampleContestYaml(String)_ -- returns the name of the [[YAML Contest Configuration]] file for the specified sample contest.

These methods and many others are available in `AbstractTestCase` to help simplify the development of PC&sup2; JUnits; see the `AbstractTestCase` Javadoc for additional details and method names.





