## Overview

A _distribution_ in PC&sup2; terminology refers to a single package, normally either a **_.zip_** or **_.tar.gz_** file, which holds a complete self-contained PC&sup2; system.  A distribution file can be copied to a different computer (or multiple computers) and, when unzipped provides all of the code and data files necessary to run a PC&sup2; module (e.g. a Server, Team, Judge, Scoreboard, etc.) on that machine.

PC&sup2; distributions come in two types:  _local builds_ and _public releases_.  A _local build_ is a distribution which is created on a developer's machine, usually for testing purposes.  Like all distributions, a local build distribution contains the complete PC&sup2; system; it can be copied to multiple machines and will allow executing any PC&sup2; module wherever it is copied.  However, because it is built on a developer's machine, it may (likely will) contain libraries and other features which are specific to that developer's machine.  For this reason, local builds should _not_ be used for anything other than testing (typically by the developer who created it).

_Public releases_ are distributions which are automatically created by the PC&sup2; [[Continuous Integration and Deployment (CI CD)]] process. 
They are automatically posted on the PC&sup2; Web Page and are available for public download.

