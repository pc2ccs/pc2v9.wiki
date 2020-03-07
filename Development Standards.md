This page presents a list of coding standards and practices that apply to PC2V9.
While we know that there are likely portions of the PC2v9 system which currently might not
meet all these standards fully, we're working toward this goal.  Most certainly, any new
[Pull Requests](https://help.github.com/en/articles/about-pull-requests) considered by the
PC&sup2; maintainers would be expected to comply with the following.

## Pull Requests
 * All pull requests must be targeted against the "develop" branch in the pc2ccs/pc2v9 repository.
 
## General Coding Rules
 * Follow the coding style rules described in our [Coding Style](./CodingStyle.md) document.

## JUnits

All code fixes and enhancements to the PC2v9 code base should be accompanied by appropriate [JUnit](https://junit.org/junit4/) tests, using JUnit 4 or greater.
PC2v9 JUnits should extend class `edu.csus.ecs.pc2.core.util.AbstractTestCase`, should reside in the appropriate subpackage under the **test/** folder, and should conform to the following guidelines:

* Unit tests should not output to _stdout_ or _stderr_.
* Unit tests should output only to _files_ created under the **testout/** directory.
* Unit tests should use method `fail()` in try/catch clauses when an Exception occurs.

See the PC2v9 Wiki page [[Unit Testing]] for additional details on using JUnits for unit testing in PC2v9.

## Java Code

* Use logging to record the context where problems/exceptions occur.  

* No empty _catch_ clauses.  If there is not code to handle the exception, add a comment saying why there is no code.
  * Rationale: the _catch_ is there to handle exceptional conditions (that is one major part of its power).  Each exception should be reviewed/analyzed and handled; otherwise, silent failures occur and root causes may not be easily apparent.
  
* For adapters and other utility classes, do not create logged output; instead, throw an Exception with good context information and let the higher level code log/handle any problem.
  * Rationale: higher level code should handle errors.  Avoid logging errors in utility methods; either throw exceptions or return a value that clearly indicates what happened.  This helps avoid unnecessary log dependencies.
  
* Very very rarely output to System.out or System.err; use a Log instead.
  * To log to the console, add a ConsoleHandler.
  
* If no log is available be written to, output to System.err indicating that the log is not available and also output the intended log message.
  * Rationale: for debugging and other purposes if problems are only output to stdout and stderr, that effectively is a silent failure.
  
## See Also

* [[Unit Testing]]
