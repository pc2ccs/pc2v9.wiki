## Overview

Prior to Version 9.7, PC&sup2; provided support for teams to use a browser to access the PC2 server via a project called _EWTeam_.  The EWTeam project comprised a large set of PHP pages which could be installed into an (existing) webserver and which gave access to a running PC&sup2; server using a separate component called the _JavaBridge_.  Installing and running the EWTeam required administrator access to the existing webserver along with multiple configuration/setup steps.

Since Version 9.7, PC&sup2; includes a component called the _Web Team Interface (WTI)_ which is a replacement for the EWTeam project.  The WTI includes a self-contained webserver which can be started with a single command, requires no management or access rights to a separate webserver, and requires no special configuration (although user configuration for changing certain defaults is supported). The WTI project is also sometimes referred to as the “WebTeamClient”.

The WTI project was developed and contributed to the PC&sup2; code base by students at Eastern Washington University (EWU),  just like the older EWTeam project.    Both the EWTeam and WTI projects were done under the supervision of Professor Tom Capaul at EWU.   

Instructions for installing and using the PC&sup2; Web Team Interface are given at [[Web Access]].  The current page focuses on the WTI implementation details.


## Implementation Details

### Project Organization

The WTI project consists of two components, each of which is stored as a separate Java Project in the PC2v9 code base.  One project houses the "front-end UI" code which runs in the web browser, while the other houses the "back-end API" code which serves pages to the web browser and interfaces with the rest of the PC&sup2; system (specifically, with the PC2 Server).  The WTI project was composed into two projects like this in order to facilitate easy replacement of the front-end code while retaining the back-end API unchanged.

The first Java Project comprising the WTI is named _**WTI-UI**_.  This project houses the front-end web UI, which was developed using Angular 7. The project contains not only the front-end UI code but also a collection of Angular modules for stand-alone testing of WTI-UI.

The second Java Project comprising the WTI is named _**WTI-API**_.  This project houses the back-end API module which interfaces with the PC2v9 system.   The WTI-API project includes a [Swagger/OpenAPI](https://swagger.io/) API specification which is used by the front-end (or any replacement for it).  The WTI-API project also includes a self-contained [Jetty](https://www.eclipse.org/jetty/) webserver which serves web pages (via the Swagger API) to the front-end and invokes back-end code to access the PC2 Server. 

Both WTI projects (WTI-UI and WTI-API) are housed under the **projects** directory of the **pc2v9** project.  

### Architectural Overview

The front-end (WTI-UI) code communicates with the backend (WTI-API) through the Swagger/OpenAPI interface via HTTP requests and web sockets.  The back-end Jetty services in turn invoke methods in the standard [[PC2v9 API]].
Taken together, this means that using the WTI project involves starting a Jetty server which serves web pages to browser connections from teams, forwarding team requests via the [[PC2v9 API]] to a PC2 Server (which must also be started) and returning responses from the PC2 Server (again via the PC2v9 API) to teams’ browser sessions.
  
In WTI terminology, the Jetty server is referred to as the _**web team server**_.
The web team server listens for connections on a port defined in the [server] section of a file named **WebTeamInterface.ini**, located in the web team server startup folder.  Editing the `port=` entry in that file will change the port on which the WTI web team server listens for team browser connections.

The web team server communicates with the PC&sup2; server using the IP address and port number for the PC&sup2; server specified in the **pc2v9.ini** file in the PC2 startup directory (the default is `localhost:50002`).  Note: there are development plans to merge the **WebTeamInterface.ini** file entries into the standard **pc2v9.ini** file.

### Building the WTI System

The complete WTI system can be rebuilt by running the [Ant](https://ant.apache.org/) file `buildWTI.xml` located in the WTI-API project folder.  This Ant file builds both the WTI-API component and the WTI-UI component.  The build file is OS-aware and should run correctly on either a Windows system or a Unix-based system (including Linux and MacOSX).

The WTI-API and WTI-UI projects are both automatically built whenever the overall PC2v9 project is built.  That is, running **pc2v9/build.xml** (or **pc2v9/package.xml**, which invokes **pc2v9/build.xml**) automatically also runs the  `packageWTI.xml` Ant file, which in turn invokes `buildWTI.xml`, which builds both the WTI-API and WTI-UI projects. (`packageWTI.xml` subsequently also creates **.zip** and **.tar.gz** files containing the complete WTI project; these archive files are then inserted into the packaged pc2v9 distribution by **pc2v9/package.xml**.) 

The details of the `buildWTI.xml` and `packageWTI.xml` Ant files are described at the [[WTI Build/Package Details]] wiki page.

### Running the WTI Web Team Server

In WTI terminology, the Jetty server is referred to as the _**web team server**_.  The command to start it is

`java –Djdk.crypto.KeyAgreement.legacyKDF=true –jar WebteamInterface-1.1.jar `

This command must be entered in the folder where the WTI project is unzipped.  The command is also embedded in a script named `pc2webteamserver` in the **pc2v9/bin** folder (the same folder where other standard PC&sup2; scripts reside).  Both Windows- and Unix-based versions of the script are provided in **pc2v9/bin**.  Thus, to start the WTI web team server (after unzipping it) it suffices to simply type the command `./bin/pc2webteamserver` in the PC2 home directory.

### WTI-UI (Front-end) Details

Rough notes:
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

### WTI-API (Back-end) Details

To be documented...


