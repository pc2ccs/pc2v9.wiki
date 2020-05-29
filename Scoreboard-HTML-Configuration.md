## Overview

As described at [[Scoreboard Viewing]], PC&sup2; supports generation of two sets of HTML scoreboard pages:  a _public_ set which shows the current standings _taking into account any configured "scoreboard freeze period"_, and a _private_ set which show the _current, actual standings_ ignoring any scoreboard freeze period.

The two most-used places where these HTML pages are generated are in classes `ScoreboardModule` and `ScoreboardView`.  As described at [[Scoreboard Implementation]], these two classes use method `ScoreboardCommon.generateOutput()` to produce the desired output HTML pages.  This method receives an XML document string describing the standings to be displayed (either containing frozen or unfrozen data as determined by the caller), a pointer to a folder containing [XSL Transformations (XSLT)](https://www.w3schools.com/xml/xsl_intro.asp) to be applied to the XML to produce HTML, and a pointer to a folder where the resulting XML should be stored.









## See Also
* [[Scoreboard Viewing]]
* [[Scoreboard Implementation]]
* [[Scoreboard HTML Transformations]]