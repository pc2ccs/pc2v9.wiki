## Overview

_WTI-API_ is a Java project, contained within the PC2v9 project, that provides the "back-end" code for the PC2v9 Web Team Interface (WTI).  The services provided by the WTI-API project are accessed by the WTI-UI project, which implements the "front-end" (browser-side) portion of the overall WTI web team interface.  

The WTI project was developed by a team of students from Eastern Washington University (EWU) consisting of Josie Isaacson, Andrew Combs, Ethan Holman, and Danielle Frodge, under the direction of EWU Professor Tom Capual.  The project was ported into the Eclipse and pc2v9 GitHub environments by John Clevenger.

This wiki page gives some details on the implementation of the WTI-API project, which comprises several components:
* a [Swagger/OpenAPI](https://swagger.io/) API specification which is accessed by the WTI-UI front-end;
* a [Jetty](https://www.eclipse.org/jetty/) webserver which serves web pages (via the Swagger API) to the front-end WTI-UI project; 
* [Jersey](https://eclipse-ee4j.github.io/jersey/), an implementation of the [JAX-RS specification](https://en.wikipedia.org/wiki/Java_API_for_RESTful_Web_Services), for handling HTTP requests made to the Jetty webserver;  
* a set of back-end code which accesses a running PC&sup2; Server via the [[PC2v9 API]];
* a _websockets_ package which provides support for passing messages between the WTI-UI front-end and the WTI-API back-end.

## Project Environment

WTI-API is implemented as a [Java EE dynamic web application](https://help.eclipse.org/2020-03/index.jsp?topic=%2Forg.eclipse.stardust.docs.wst%2Fhtml%2Fwst-integration%2Fdynamic-web-proj.html) project.  The original WTI project included the Apache Tomcat server as one of the server runtimes for the Dynamic Web Module; however, this runtime was removed after the project was completed and ported to GitHub. 

Eclipse Java EE (Enterprise Edition) is recommended when developing code for the WTI-API project.

## Top-level Project Organization

The WTI-API project is organized into three primary "source code" packages:
* **src**, which contains a folder **main** housing source for the major WTI-API components, including:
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
* **testfiles**, which contains a collection of "HelloWorld" programs in several languages used for testing the WTI system.
* **WebContent**, a folder holding the "dynamic web content" for the WTI project. This includes the following sub-folders:
  * **WEB_INF**, containing a **lib** folder holding the **.jar** libraries used by the web application.
  * **webapp**, containing the resources (such as the Swagger definition files) defining the external view of the web application.

In addition, the top level of the WTI-API project contains standard Eclipse/Git files such as **.classpath**, **.project**, and **.gitignore**.  It also contains the **buildWTI.xml** and **packageWTI.xml** files used for building the project, along with the **pc2v9.ini** file used to initialize the project at runtime.  The **readme.md** file that accompanied the original EWU project is also included, although it is likely out of date.


## Code Details

### Startup Sequence
The main entry point for the WTI-API web application is `config.JettyConfig.main(String[] args)`; this entry point (herein after referred to as just `main()`) is the entry point which is configured into the **WebTeamInterface-1.1.jar** manifest (and hence is what it executed when **WebTeamInterface-1.1.jar** is executed as a runnable **jar**).

The `main()` method creates a `ServerInit` object, which instantiates a `Logging` object for handling logging and then reads the **pc2v9.ini** file to obtain configuration parameters (such as the port number on which the Jetty server should listen for browser connections).  These logging and configuration parameter values are saved in the `ServerInit` object.

Next, `main()` invokes `ServerInit` static method `updateUIAppConfig()`.  This method obtains the IP address for the machine on which it is running and then constructs URLs for HTTP and WebSocket (**ws**) connections to the machine using the local IP address along with the port and websocket name values read from the **pc2v9.ini** file.  It then saves these URLs in a file **WebContent/WTI-UI/assets/appconfig.json** where is is subsequently used by the WTI-UI project (see [[WTI-UI-Project-Implementation-Details#environments]]).

Finally, `main()` invokes `WebServer.startServer()`, passing it the `ServerInit` object created above. This method creates a list of Jetty server [handlers](https://www.eclipse.org/jetty/javadoc/current/org/eclipse/jetty/server/handler/AbstractHandler.html), including
* a `ServletContextHandler` _websocket handler_ which is initialized with WTI class `communication.WTIWebsocketMediator` as the class to which websocket connections at `ServerEndpoint("/WTISocket/{team_id}")` should be routed.
* a `ContextHandler` _swagger handler_ which is initialized with the Web resource information found in **./WebContent/webapp**, which includes the WTI-API project Swagger interface definition JavaScript files.
* a `ContextHandler` _webapp handler_ which is initialized with the Web resource information found in **./WebContent/WTI-UI**, which contains the assets and resources of the WTI-UI front-end project.  (Note that there is no **./WebContent/WTI-UI** folder in the WTI-API Java project; this folder structure is put into the runtime distribution by the WTI-API build process -- see [[WTI Build Package Details]] for additional information.)
* a `ServeletContextHandler` _jersey api handler_ which 

### Websocket Message Handling
See class `WTIWebsocketMediator`...



 


## See Also

* [[Web Access]]
* [[Web Team Interface Implementation]]
* [[WTI Build Package Details]]
* [[WTI-UI Project Implementation Details]]