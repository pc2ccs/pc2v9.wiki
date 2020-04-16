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

The `buildWTI.xml` Ant file has a default target of `build`.  The `build` target depends on (executes) additional targets in the following order (the term `${name}` refers to a _property_ defined at the top of `buildWTI.xml`):

* `clean`, which removes any previously-existing `${bin}` and `${build.dir}` directories .

* `init`, which creates a _timestamp_ for the build process.

* `compile`, which creates a directory `${bin}` and then compiles the Java source code in `${src}` and `${websockets}` into `${bin}`.

* `mergelibs`, which depends on a separate target `unzip` which unzips all of the **.jar** files in the WTI library (defined by `${liblocation}`) into a temp directory in `${build.dir}`.  Once `unzip` is finished, `mergelibs` then invokes a locally-defined Ant task named `merge-services` which merges all the services defined in the extracted library **.jar**s into a single set of services, stored in the same temp directory.

* `collect`, which depends on a target `ngbuild` to build the WTI-UI Angular front-end code.
  * `ngbuild` depends on (executes) target `npminstall`, which executes an OS platform-specific command (Windows or Unix) to run the command `npm install`, which installs the [_**Node**_](https://nodejs.org/en/) modules required by the WTI-UI front-end code.  Once `npminstall` is finished, `ngbuild` executes an OS platform-specific command to run `npm run-script build`, which builds the WTI-UI Angular front-end code in the directory `${frontendlocation}`.
  * Once `ngbuild` is finished, `collect` does the following:
    * _moves_ the contents of `${frontendlocation}/dist` (which is where `ngbuild` puts the results of building the Angular front-end) to `${build.dir}/WebContent`. This puts a directory `WTI-UI` in the `WebContent` folder.
    * _copies_ the contents of `WebContent/webapp` (which is the Swagger API for the WTI-API project) to `${build.dir}/WebContent/webapp`.
    * _copies_ the file `WebTeamInterface.ini` to `${build.dir}`.

The end result of the above `build` dependencies is a collection of the following things:  
* in `${bin}`, the compiled Java class files for the WTI project; 
* in `${build.dir}`, a directory `WebContent` containing both the front-end and back-end web application code (in sub-directories `WTI-UI` and `webapp`, respectively), plus a copy of the `WebTeamInterface.ini` file;
* in `${build.dir}/temp`, a collection of the (merged) services provided by the libraries referenced by the WTI project.

At this point, `build` creates a **jar** file containing all of the **.class** files from `${bin}` plus all the (merged) library services in `${build.dir}/temp`, and stores this jar file in `${build.dir}`.  The jar file includes a _manifest_ specifying `${main-class}` as the main class to be executed.  The value of property `${main-class}` as of this writing is `config.JettyConfig`, which is the entry point in the Java code which constructs and starts the Jetty web team server. (Thus, running the runnable jar file starts the Jetty web team server).

When `build` completes, it deletes the `${build.dir}/temp` directory, leaving in `${build.dir}` a complete self-contained build of the WTI project, consisting of:
* the `WebTeamInterface-x.y.jar` file.
* the `WebTeamInterface.ini` file.
* the `WebContent` folder containing the front- and back-end services provide by the Web Team Interface.

Note that the above comprises (as of this writing) approximately **50MB**.  This includes the following:
* 12.7MB of `com` libraries (Jackson, Google, and Sun)
* 18.8MB of `org` libraries (aopalliance, apache, eclipse, glassfish, hamcrest, jvnet, mockito, objenesis, osgi, pescuma, and slf4j)
* 7.9MB of `net` libraries (bytebuddy)
* 6.8MB of PC2 code (the entire PC2 system is included, as a result of the `merge` step which merges all the libraries listed under WebContent/WEB-INF/lib, which includes pc2.jar).

It seems likely that at least some of the above could be removed in order to reduce the 50MB size of the project.

### Running the WTI Web Team Server

In WTI terminology, the Jetty server is referred to as the _**web team server**_.  The command to start it is

`java –Djdk.crypto.KeyAgreement.legacyKDF=true –jar WebteamInterface-1.1.jar `

This command must be entered in the folder where the WTI project is unzipped.  The command is also embedded in a script named `pc2webteamserver` in the **pc2v9/bin** folder (the same folder where other standard PC&sup2; scripts reside).  Both Windows- and Unix-based versions of the script are provided in **pc2v9/bin**.  Thus, to start the WTI web team server (after unzipping it) it suffices to simply type the command `./bin/pc2webteamserver` in the PC2 home directory.

### WTI-UI (Front-end) Details

To be documented...

### WTI-API (Back-end) Details

To be documented...


