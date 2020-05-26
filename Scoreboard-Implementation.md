## Overview
PC&sup2; computes the current standings in a contest by using a class named `DefaultScoringAlgorithm`.   This class implements a method `getStandings()` which returns an XML string representation of the current contest standings.
All components of the PC&sup2; system which display contest standings start by invoking `getStandings()`.

`getStandings()` ignores 
* contest problems which are marked as "hidden",
* teams which are marked as "Do not display on scoreboard", and
* submissions which have been marked by the Contest Administrator as "deleted".

Otherwise,  `getStandings()` ranks all teams according to number of problems solved, then within that category according to "penalty points" (computed by multiplying the number of "NO" runs on solved problems by the Penalty Points value specified in the contest configuration).  Ties at this point are ranked according to earliest time of last solution (with ties at that level broken alphabetically by team name). 

The `DefaultScoringAlgorithm` class can be configured via method `setObeyFreeze()` to specify whether the output produced by `getStandings()` should pay attention to any configured "scoreboard freeze".  If _obeyFreeze_ is set to true, `getStandings()` will treat any submissions which were received during the configured "freeze period" as still "Pending", and will adjust the generated XML output 