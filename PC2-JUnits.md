## Overview

An important part of the development process for adding bug fixes and improvements to PC&sup2; is creation of [JUnit](https://junit.org/junit4/) tests. A _JUnit_ is a Java class that supports executing a separate component, called the _unit under test (UUT)_, and verifying that the UUT produces the correct (expected) results when given a specific set of input data.   Currently PC&sup2; uses JUnit Version 4, although there are plans to upgrade to support JUnit 5.

It is expected that all Pull Requests submitted for incorporation into PC&sup2; include appropriate JUnit tests; failing to include appropriate JUnit tests could result in rejection of a PR regardless of the merits of the PR otherwise.

New PC&sup2; JUnit tests could be in the form of additions to existing PC&sup2; JUnit test classes (which might typically be the case when a PR modifies an existing PC&sup2; class for which there was already an existing JUnit test), and/or in the form of a completely new set of JUnit test classes.

## JUnit Organization in PC&sup2;

All PC&sup2; JUnits are stored under the folder **test** in the pc2v9 project.  Beneath the **test** folder there exists a hierarchical Java folder (package) structure that mirrors the package structure of the **src** folder of the pc2v9 project.  All JUnit tests for a given class under the **src** folder should reside at the corresponding location under the **test** folder.  

For example, there exists a class under `pc2v9/src` whose fully-qualified class name is `edu.csus.ecs.pc2.core.list.LoginList` and whose source code lives in the file `LoginList.java` in the folder `pc2v9/src/edu/csus/ecs/pc2/core/list`.  The corresponding JUnit test for the `LoginList` class is named `LoginListTest` (fully-qualified class name `edu.csus.ecs.pc2.core.list.LoginListTest`) and the source code for class `LoginListTest` lives in `pc2v9/test/edu/csus/ecs/pc2/core/list/LoginListTest.java`.

Note that the above implies that the source code file for all PC&sup2; JUnit tests must include an appropriate _package_ statement, and that package statement should be identical to the package statement in the corresponding PC&sup2; class being tested (and note in particular that the package statement in the JUnit should _not_ start with "test", just as the package statements in PC&sup2; source code files do not start with "src").

PC&sup2; JUnits are by convention named as the name of the class being tested (the UUT) followed by the word Test -- for example, the JUnit test class for the `LoginList` class is named `LoginListTest`.  PC&sup2; JUnits should include detailed comments explaining what is being tested and what the expected results are.

## JUnit Development Support

The conventional approach to defining a JUnit test class (at least, in JUnit 4) is to have the JUnit test class extend class `junit.framework.TestCase`.  This allows JUnit tools to recognize the JUnit class as a unit test.  For example, adding the JUnit plugin to Eclipse (as described for example in [this tutorial](https://www.tutorialspoint.com/junit/junit_plug_with_eclipse.htm)) allows selecting the **pc2v9/test** folder then right-clicking and selecting `Run As > Junit Test`, which will execute all of the JUnit tests in the **pc2v9/test** folder.  Similarly, selecting an individual JUnit class (for example, `LoginListTest` and then selecting `Run As > JUnit Test` will run (just) that JUnit.

Extending `junit.framework.TestCase` provides access to a variety of support facilities implemented by the JUnit library.  For example, the JUnit test class can contain a variety of test methods that will be automatically invoked by JUnit; the test methods can be grouped together in a _test suite_; the test class can invoke _setup()_ and _tearDown()_ methods to be executed prior to and following the execution of test methods;  






