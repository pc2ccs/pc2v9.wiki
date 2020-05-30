## Overview

As described at [[Scoreboard Viewing]], PC&sup2; supports generation of two sets of HTML scoreboard pages:  a _public_ set which shows the current standings _taking into account any configured "scoreboard freeze period"_, and a _private_ set which show the _current, actual standings_ ignoring any scoreboard freeze period.

The two most common places where these HTML pages are generated are in classes `ScoreboardModule` and `ScoreboardView`.  As described at [[Scoreboard Implementation]], these two classes use method `ScoreboardCommon.generateOutput()` to produce the desired output HTML pages.  This method receives an XML document string describing the standings to be displayed (either containing frozen or unfrozen data as determined by the caller), a pointer to a folder containing [XSL Transformations (XSLT)](https://www.w3schools.com/xml/xsl_intro.asp) to be applied to the XML to produce HTML, and a pointer to a folder where the resulting XML should be stored.

The XSL Transformations which PC&sup2; uses to control the mapping from XML standings to formatted HTML are contained in the folder `data.xsl` under the PC&sup2; installation directory.  There is one `.xsl` file in the folder for each of the types of HTML files which PC&sup2; generates:
* **full**, which contains the full standings including rank, team name, number of problems solved, and penalty time, listed in team rank order.
* **fullnums**, same as **full** but also includes the team number in the "name" column.
* **summary**, which in addition to the data shown in **full** also shows per-problem details of attempts and solutions by team.
* **sumatt**, a summary of problem attempts and whether or not the problem was solved, ordered by team name (instead of by rank).
* **sumtime**, a summary like **sumatt** but also showing (for solved problems) the time of solution.

There is a default `.xsl` file in `./data/xsl` defining how each of these HTML pages should be formatted.  These files can be replaced by the user with XSLT files specified different transformations.

##









## See Also
* [[Scoreboard Viewing]]
* [[Scoreboard Implementation]]
* [[Scoreboard HTML Transformations]]