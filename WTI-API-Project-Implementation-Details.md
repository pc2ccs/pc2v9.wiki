## Overview

_WTI-API_ is a Java project, contained within the PC2v9 project, that provides the "back-end" code for the PC2v9 Web Team Interface (WTI).  The services provided by the WTI-API project are accessed by the WTI-UI project, which implements the "front-end" (browser-side) portion of the overall WTI web team interface.  

The WTI project was developed by a team of students from Eastern Washington University (EWU) consisting of Josie Isaacson, Andrew Combs, Ethan Holman, and Danielle Frodge, under the direction of EWU Professor Tom Capual.  The project was ported into the Eclipse and pc2v9 GitHub environments by John Clevenger.

This wiki page gives some details on the implementation of the WTI-API project, which comprises several components:
* a [Swagger/OpenAPI](https://swagger.io/) API specification which is accessed by the WTI-UI front-end;
* a [Jetty](https://www.eclipse.org/jetty/) webserver which serves web pages (via the Swagger API) to the front-end WTI-UI project; 
* a set of back-end code which accesses a running PC&sup2; Server via the [[PC2v9 API]];
* a _websockets_ package which provides support for passing messages between the WTI-UI front-end and the WTI-API back-end.

## Top-level Project Organization

The WTI-API project is organized into three primary "source code" packages:
* **src**, which contains folders housing source for the major WTI-API components, including:
  * **config**, holding the classes used for configuring and managing the Jetty server, as well as for providing the project logging facilities
  * **controllers**, containing ...
  * **jerseyConfig**, which holds...
  * **models**, containing...
  * **services**, which holds...
* **websockets**, which houses types and classes used to support websocket communications between the WTI-UI front-end and this WTI-API back-end
* **tests**, a collection of JUnit tests for various WTI-API components.

The top-level project also contains the following:

* a set of libraries holding library packages used by both the WTI-API front-end and the WTI-UI back-end projects.
* **build** and **dist** folders used during the WTI-API build process for creating distributable versions of the project.  (Note that **build** and/or **dist** may be empty, depending on whether and how the WTI-API project has been _built_ on the current system.  See [[WTI Build Package Details]] for additional information).
* **demo**, a folder holding the final "demo" version of the WTI project by the EWU student team (which may still be relevant because it may include efforts at demoing the not-completed support for _Test Runs_ in the WTI system).
* **doc**, a folder containing both the current WTI project documentation and the set of documentation developed by the EWU students during their project.
* **scripts**, holding the Windows and Unix scripts used to start the WTI web team server.
* 


## See Also

* [[Web Access]]
* [[Web Team Interface Implementation]]
* [[WTI Build Package Details]]
* [[WTI-UI Project Implementation Details]]