## Overview

_WTI-UI_ is a Java project, contained within the PC2v9 project, that serves as the "front-end" code for the PC2v9 Web Team interface.  WTI-UI is implemented in [Angular](https://angular.io/) and contains the browser-side code which displays the PC&sup2; web-based team interface.  This wiki page gives some details on the implementation of the WTI-UI project.

## Rough notes:
* WTI-UI is an "Angular app"; most of the code for WTI-UI is written in [_**TypeScript**_](https://www.typescriptlang.org/).

* The traditional "main" for an Angular TypeScript app is **app.module.ts**; for the WTI-UI project this is found under **pc2v9/projects/WTI-UI/src/app**.

* Under **src/app** is also a **modules** folder containing "application features" in separate subfolders:
  * **clarifications**
  * **login**
  * **options**
  * **runs**

Each of these essentially defines an Angular "submodule" (**NgModule**) of the application.

* Also under **src/app/modules** are **core** and **shared**, which contain application-wide modules.  
  * **core** is where all the services and models which are used to communicate with the WTI-API back-end are stored.
  * **shared** contains components which are shared between multiple application pages.  Examples include:
    * The "About WTI" information dialog visible via a link on every WTI page
    * The application page header containing banners/logos and links to other pages
    * The application page footer containing the copyright notice and link to the "About" dialog
    * Selector panes for displaying things like language- a problem-selection dialogs

* In **core/services** are found services which send requests to the back-end API to get things like lists of clarifications or to submit a new clarification. Examples include:
  * **contest.service.ts**,  which defines `class ContestService extends IContestService` that provides service methods such as
    * _getLanguages()_
    * _getProblems()_
    * _getJudgements()_
    * _getClarifications()_
    * _getIsContestRunning()_
  * **team.service.ts**, which defines `class TeamsService extends ITeamsService` that provides service methods such as
    * _login(LoginCredentials)_
    * _logout()_
    * _submitRun(Submission)_
    * _getRuns()_
    * postClarification(NewClarification)_
  * **websocket.service.ts**, which defines `class WebsocketService extends IWebsocketService` that provided service methods such as 
    * _startWebsocket()_
    * _stopWebsocket()_

* All the above services are coded as implementations of abstractions.  Specifically, package **app/modules/core/abstract-services** contains definitions of abstract classes (e.g. `IContestService`) defining the interface required by implementations of the corresponding service.   (It's not known at this writing whether this is just a poor mixing of the Java notions of "Interface" and "Abstract Class", or whether there is something about TypeScript rules that requires it to be done this way... Said another way, research is needed to determine whether TypeScript would support an equivalent to the Java `interface` type.)

* The above services all have _two_ implementations:  the actual service (which communicates with the WTI-AIP back-end) and a _mock implementation_.  The mock implementations are stored in the **core/services** directory alongside their actual-service counterparts.  using a mock service eliminates the need to have a back-end connected to a PC2 server.


Addition details to be documented...


## See Also
* [[Web Team Interface Implementation]]
* [[WTI Build Package Details]]
* [[Web Access]]
* [[WTI-API Project Implementation Details]]

