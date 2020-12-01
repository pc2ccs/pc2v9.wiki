## Overview

An important part of the development process for adding bug fixes and improvements to PC2 is creation of [JUnit](https://junit.org/junit4/) tests. A _JUnit_ is a Java class that supports executing a separate component, called the _unit under test (UUT)_, and verifying that the UUT produces the correct (expected) results when given a specific set of input data.   Currently PC2 uses JUnit Version 4, although there are plans to upgrade to support JUnit 5.

It is expected that all Pull Requests submitted for incorporation into PC2 include appropriate JUnit tests; failing to include appropriate JUnit tests could result in rejection of a PR regardless of the merits of the PR otherwise.

New PC2 JUnit tests could be in the form of additions to existing PC2 JUnit test classes (which might typically be the case when a PR modifies an existing PC2 class for which there was already an existing JUnit test), and/or in the form of a completely new set of JUnit test classes.

## JUnit Organization in PC2
 