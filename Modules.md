From the external point of view, PC2v9 consists of a collection of different _modules_.  Each module can be thought of as a separate program intended to perform a specific contest-related function (although in fact all "modules" share a common code base).  

## Modules

The PC2v9 system defines the following module types:

* [[Administrator Client]] - allows the Contest Administrator to configure and control contest 
* [[Team Client]] - allows a team to send [[submissions]] (also called [[run]]s) and [[clarification]]s to the judges
* [[Judge Client]] - judges [[submissions]] ([[run]]s) and provides for answering [[clarification]]s
* [[Server module]] - stores all contest data, handles communication between clients modules.
* [[Scoreboard Client]] - displays [[Contest Standings]] and send [[Notification]]s
* [[Event Feed Client]]- a _services_ module which provides event feed, web server, and [[shadow CCS]] functions

It is also possible for developers to create additional modules;  see [[Creating a Custom Module]] for details.

## See Also

* [[Creating a Custom Module]]
* [[PC&sup2; scripts]]
* [[PC&sup2;]] - an overview of the [[PC&sup2;]] system.
