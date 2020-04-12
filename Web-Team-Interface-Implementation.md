## Overview

Prior to Version 9.7, PC&sup2; provided support for teams to use a browser for accessing the PC2 server via a project called _EWTeam_.  The EWTeam project comprised a large set of PHP pages which could be installed into an (existing) webserver and which gave access to a running PC&sup2; server using a separate component called the _JavaBridge_.  Installing and running the EWTeam required administrator access to the existing webserver along with multiple configuration/setup steps.

Since Version 9.7, PC&sup2; includes a component called the _Web Team Interface (WTI)_ which is a replacement for the EWTeam project.  The WTI component includes a self-contained webserver which can be started with a single command, requires no management or access rights to a separate webserver, and requires no special configuration (although user configuration for changing certain defaults is supported). The WTI project is also sometimes referred to as the “WebTeamClient”.

The WTI project was developed and contributed to the PC&sup2; code base by students at Eastern Washington University (EWU),  just like the older EWTeam project.    Both the EWTeam and WTI projects were done under the supervision of Professor Tom Capaul at EWU.   

Instructions for installing and using the PC&sup2; Web Team Interface are given at [[Web Access]].  The current page focuses on the WTI implementation details.


## Implementation Details

### Project Organization

The WTI project consists of two components, each of which is stored as a separate Java Project in the PC2v9 code base.  One project houses the "front-end UI" code which runs in the web browser, while the other houses the "back-end API" code which serves pages to the web browser and interfaces with the rest of the PC&sup2; system (specifically, with the PC2 Server).  The WTI project was composed into two projects like this in order to facilitate easy replacement of the front-end code while retaining the back-end API unchanged.

The first Java Project is _**EWUWebTeam**_, which houses the front-end web UI developed using Angular 7 (contained in a folder named **WTI-UI**).

The second Java Project is _**WTI-API**_, which houses the back-end API module which interfaces with the PC2v9 system.   The WTI-API project includes a [Swagger/OpenAPI](https://swagger.io/) API specification which is used by the front-end (or any replacement for it).  The WTI-API project includes a self-contained [Jetty](https://www.eclipse.org/jetty/) webserver which serves web pages (via the Swagger API) to the front-end and invokes back-end code to access the PC2 Server. 

### Architectural Overview

The front-end (WTI-UI) code communicates with the backend (WTI-API) through the Swagger/OpenAPI interface via HTTP requests and web sockets.  The back-end Jetty services in turn invoke methods in the standard [[PC2v9 API]].
Taken together, this means that using the WTI project involves starting a Jetty server which serves web pages to browser connections from teams, forwarding team requests via the “PC2 API” to a PC2 Server (which must also be started) and returning responses from the PC2 Server (again via the PC2 API) to teams’ browser sessions.
  
The Jetty server is akin to the “Java Bridge” used with the old EWTeam.  The command to start it, which must be entered in the “build/lib” folder of the WTI-API sub-project, is

`java –Djdk.crypto.KeyAgreement.legacyKDF=true –jar WebteamInterface-1.0.jar `

This command is embedded in a script named `pc2webteamserver` in the pc2v9/bin folder (the same folder where other standard PC&sup2; scripts reside).  Both Windows- and Unix-based versions of the script are provided in /bin.  Thus, to start the WTI team web server running it suffices to simply type the command `./bin/pc2webteamserver` in the PC2 home directory.

The Jetty server listens for connections on a port defined in the [server] section of a file named WebTeamInterface.ini, located in the same startup folder (build/lib).  Editing the `port=` entry in that file will change the port on which the WTI team web server listens for team browser connection.

### Building the WTI System

The complete WTI system can be rebuilt by running the [Ant](https://ant.apache.org/) file `buildWTI` located in the WTI-API project folder.  This Ant file builds both the WTI-API component and the WTI-UI component (housed in the separate EWUWebTeam project).  The build file is OS-aware and should run correctly on either a Windows system or a Unix-based system (including MacOSX).

### WTI-UI (Front-end) Details

To be documented...

### WTI-API (Back-end) Details

To be documented...


