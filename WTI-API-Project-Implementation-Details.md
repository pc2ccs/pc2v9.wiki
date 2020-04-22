## Overview

_**WTI-API**_ is an Eclipse Java EE (Enterprise Edition) project which provides the "back-end" code for the PC2v9 [Web Team Interface (WTI)](https://github.com/pc2ccs/pc2v9/wiki/Web-Team-Interface-Implementation).  The WTI-API project provides a _webserver_ which exposes an API which contest teams can invoke from a browser and use to access a running PC&sup2; contest system.  For this reason, the WTI-API project is also referred to as the PC2v9 _web team server_.

The services provided by the WTI-API project are typically accessed by the [WTI-UI](https://github.com/pc2ccs/pc2v9/wiki/WTI-UI-Project-Implementation-Details) project, which implements the "front-end" (browser-side) portion of the overall WTI web team interface.  Like the WTI-UI project, the WTI-API Java Project is housed in the **projects** folder of the **pc2v9** project.

The WTI project (both the front-end **-UI** component and the back-end **-API** component) was developed by a team of students from Eastern Washington University (EWU) consisting of Josie Isaacson, Andrew Combs, Ethan Holman, and Danielle Frodge, under the direction of EWU Professor Tom Capaul.  The project was ported into the Eclipse and pc2v9 GitHub environments by John Clevenger.

The WTI-API project comprises several components, including:
* a [Swagger/OpenAPI](https://swagger.io/) API specification which defines the [REST API](https://en.wikipedia.org/wiki/Representational_state_transfer) accessible by the WTI-UI front-end;
* a [Jetty](https://www.eclipse.org/jetty/) webserver which serves web pages (via the Swagger API) to the front-end WTI-UI project; 
* [Jersey](https://eclipse-ee4j.github.io/jersey/), an implementation of the [JAX-RS specification](https://en.wikipedia.org/wiki/Java_API_for_RESTful_Web_Services), for handling HTTP requests made to the Jetty webserver;
* [Jackson](https://www.baeldung.com/jackson), a set of tools for parsing and processing [JSON](https://en.wikipedia.org/wiki/JSON);  
* a set of back-end [_services_](#services) which listen via the [[PC2v9 API]] to a running PC&sup2; Server and forward messages via websockets from the PC&sup2; Server to the WTI-UI front-end code running in team browsers;
* a [_websockets_](#websocket-message-handling) package which provides support for passing messages between the WTI-API back-end and the WTI-UI front-end.

## Project Environment

WTI-API is implemented as a [Java EE dynamic web application](https://help.eclipse.org/2020-03/index.jsp?topic=%2Forg.eclipse.stardust.docs.wst%2Fhtml%2Fwst-integration%2Fdynamic-web-proj.html) project.  Eclipse with support for Java EE (Enterprise Edition) Version 8 or higher is recommended when developing code for the WTI-API project. 

The following tool versions are contained in the WTI-API project libraries:
* Jetty - version 9.4.14 - 9.4.15
* Swagger - version 1.5.21
* Jackson - version 2.9.8
* Jersey - version 2.28

## Swagger/OAS API 

The WTI-API project creates an Application Program Interface (API) which is accessed by the WTI-UI front-end project.  The API is documented using Swagger.  Specifically, [starting the WTI-API web team server](https://github.com/pc2ccs/pc2v9/wiki/Web-Access) (using the default settings) and then opening `http://localhost:8080/swagger` will return a Swagger web page showing the definition of the WTI-API project API endpoints.  This documents the API which the WTI-UI front-end (or any client of WTI-API) can access.  

The Swagger API documentation is dynamically generated at runtime by the Swagger libraries which are attached to the project's Jetty server (see below).  Conceptually, the API is described by a file **swagger.json** (meaning, this is the file which specifies the content of the API web page displayed by opening the `http://localhost:8080/swagger` URL).  The actual **swagger.json** text can be viewed by opening `http://localhost:8080/api/swagger.json`.  

Note that there is not actually any **swagger.json** file anywhere in the project.  Rather, when the Jetty server Swagger endpoints are referenced, the associated Swagger library routines scan the web app code for JAX-RS and Swagger annotations and use the resulting information to dynamically construct the Swagger API documentation.  An important characteristic of this approach is that the Swagger documentation will always be "up to date"; any changes to API endpoint code in the project will be automatically reflected in the dynamically-generated documentation.


## WTI-API Architecture Overview

The WTI-API project is organized using a [_Model-View-Controller (MVC)_](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) architecture. The WTI-API startup sequence (see below) arranges that when an external client (such as the WTI-UI project) references the **/teams/login** endpoint in the WTI web team server, the server transfers control to the `login()` method of a new instance of the `TeamsController` class (thus, there is one `TeamsController` for each team login; perhaps the class would have been better named as "TeamController").  

TODO:  figure out whether it's true that there is a separate controller for each team login (and if not, update the preceding paragraph).  The real question is:  how does Jersey handle the mapping to the `login()` method -- does it instantiate a new TeamController on each connection, or not?

Constructing a `TeamsController` includes creation of a new websocket connection between the team client and the WTI server. The controller's `login()` method then creates a connection to a running PC&sup2; server and logs in to the PC&sup2; system via the [[PC2V9 API]], using the credentials provided by the team. The controller saves the websocket and PC2 Server connection information for subsequent use.

The controller registers _listeners_ for _run judgements_, _clarification responses_, and _contest configuration updates_ with the contest being managed by the PC&sup2; server.  Each listener is a new instance of a WTI-API _service_ which is given a unique _key_ (id) for the team, along with the websocket for the team, when it is constructed. 

Once the login sequence has completed, the controller returns a response to the browser; the response includes the unique team key,  which subsequent browser API references are expected to provide when making connections regarding this team's session.

The startup sequence (again, see below) also arranges that when a team subsequently makes a POST to an API endpoint such as **/teams/run** (to submit a run) or to **/teams/clarification** (to submit a clarification request), such references transfer to the appropriate `TeamsController` method (e.g. `submitRun()` or `submitClarification()`). These methods use the provided key to look up the team's connection to the PC&sup2; server and then invoke the corresponding PC&sup2; server method via the PC2v9 API. 

When one of the WTI-API _service classes_ registered as a contest listener with the PC&sup2; server receives a callback from the PC&sup2; server, it constructs a message identifying the type of callback (e.g. "run XX has been judged" or "clarification YY has been answered") and sends that message to the team client via the corresponding websocket.  

Note that how the client deals with the message is up to the client code, but typically (for example in the case of the WTI-UI client code) it examines the message data then makes a call to the appropriate WTI-API endpoint to obtain additional information related to the message.  For example, a "run XX has been judged" message sent to the client's websocket will cause the WTI-UI client code to request runs from the WTI-API **/teams/run** endpoint, search through the returned runs for the specified run XX, and display the updated status of run XX to the team.  (See [WTI-UI Websocket Messages](https://github.com/pc2ccs/pc2v9/wiki/WTI-UI-Project-Implementation-Details#websocket-messages) for further details.)


## Top-level Project Organization

The WTI-API project is organized into three primary "source code" packages:
* **src**, which contains a folder **main** housing source for the major WTI-API components, organized into the following subfolders:
  * **config**, holding the classes used for configuring and managing the Jetty server, as well as for providing the project logging facilities
  * **controllers**, containing an abstract `MainController` class and its two concrete subclasses `TeamsController` and `ContestController`.  
  * **emptyObjs**, comprised of empty "template" classes for `IProblem` and `ILanguage` implementations.
  * **jerseyConfig**, which holds classes to handle exceptions which occur in Jersey when using Jackson to perform JSON mapping.
  * **models**, containing descriptions of the model objects (the data types) which make up the model components manipulated by the controllers in the MVC architecture.
  * **services**, which holds _callback service routines_ which are invoked by the PC&sup2; server (via the [[PC2v9 API]] and which send messages via websockets to the team clients.
* **websockets**, which houses types and classes used to support websocket communications between the WTI-UI front-end and this WTI-API back-end
* **tests**, a collection of JUnit tests for various WTI-API components.

The top-level project also contains the following:

* a set of libraries holding library packages used by both the WTI-API front-end and the WTI-UI back-end projects.
* **build** and **dist** folders used during the WTI-API build process for creating distributable versions of the project.  (Note that **build** and/or **dist** may be empty, depending on whether and how the WTI-API project has been _built_ on the current system.  See [[WTI Build Package Details]] for additional information).
* **demo**, a folder holding the final "demo" version of the WTI project by the EWU student team (which may still be relevant because it may include efforts at demoing the not-completed support for _Test Runs_ in the WTI system).
* **doc**, a folder containing both the current WTI project documentation and the set of documentation developed by the EWU students during their project.  The **doc/User Manual** folder contains current user-level documentation.  Note however that the content in the **doc/Tech Docs** folder is (mostly) documentation from the original EWU student project and is out of date with respect to the current state of the project.
* **scripts**, holding the Windows and Unix scripts used to start the WTI web team server.
* **testfiles**, which contains a collection of "HelloWorld" programs in several languages used for testing the WTI system.
* **WebContent**, a folder holding the "dynamic web content" for the WTI project. This includes the following sub-folders:
  * **WEB_INF**, containing a **lib** folder holding the **.jar** libraries used by the web application.
  * **webapp**, containing the resources (such as the Swagger definition files) defining the external view of the web application.

In addition, the top level of the WTI-API project contains standard Eclipse/Git files such as **.classpath**, **.project**, and **.gitignore**.  It also contains the **buildWTI.xml** and **packageWTI.xml** files used for building the project, along with the **pc2v9.ini** file used to initialize the project at runtime.  The **readme.md** file that accompanied the original EWU project is also included, although it is likely out of date.


 
## Code Details

### Startup Sequence
The main entry point for the WTI-API web application is `config.JettyConfig.main(String[] args)`; this entry point (herein after referred to as just `main()`) is the entry point which is configured into the **WebTeamInterface-1.1.jar** manifest (and hence is what gets executed when **WebTeamInterface-1.1.jar** is invoked as a runnable **jar**).

The `main()` method creates a `ServerInit` object, which instantiates a `Logging` object for handling logging and then reads the **pc2v9.ini** file to obtain configuration parameters (such as the port number on which the Jetty server should listen for browser connections and the base name to be used for naming websockets).  These logging and configuration parameter values are saved in the `ServerInit` object.

Next, `main()` invokes `ServerInit` static method `updateUIAppConfig()`.  This method obtains the IP address for the machine on which it is running and then constructs URLs for HTTP and WebSocket (**ws**) connections to the machine using the local IP address along with the port and websocket name values read from the **pc2v9.ini** file.  It then saves these URLs in a file **WebContent/WTI-UI/assets/appconfig.json** where is is subsequently used by the WTI-UI project (see [[WTI-UI-Project-Implementation-Details#environments]]).

Finally, `main()` invokes `WebServer.startServer()`, passing it the `ServerInit` object created above. This method creates a list of Jetty [handlers](https://www.eclipse.org/jetty/documentation/current/embedding-jetty.html#_using_handlers), including
* a `ServletContextHandler` _websocket handler_ which is initialized with WTI class `communication.WTIWebsocketMediator` as the class to which websocket requests at `ServerEndpoint("/WTISocket/{team_id}")` should be routed.
* a `ContextHandler` _swagger handler_ which is initialized with the Web resource information found in **./WebContent/webapp**, which includes the WTI-API project Swagger interface definition JavaScript files.
* a `ContextHandler` _webapp handler_ which is initialized with the Web resource information found in **./WebContent/WTI-UI**, which contains the assets and resources of the WTI-UI front-end project.  (Note that there is no **./WebContent/WTI-UI** folder in the WTI-API Java project; this folder structure is put into the runtime distribution by the WTI-API build process -- see [[WTI Build Package Details]] for additional information.)
* a `ServletContextHandler` _jersey api handler_ which is initialized with a _Context Path_ of **/api** and with a set of `Servlets` including:
  * a `ServletContainer` holding a variety of service provider class names (places where Jersey should look for resources implementing path endpoints).  The service providers in the `ServletContainer` include the following classes which map to the path **/***:
    * `org.glassfish.jersey.jackson.internal.jackson.jaxrs.json.JacksonJaxbJsonProvider`
    * `org.glassfish.jersey.jackson.JacksonFeature`
    * the WTI `TeamsController`
    * the WTI `ContestController`
  * a `Servlet` containing the Swagger class `DefaultJaxrsConfig` which maps to the path **/swagger-core**
  * a `jetty.servlet.FilterHolder` containing filtering support for [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS).

The net effect of the above is to define a list of handlers for the various WTI end-points.

`startServer()` then instantiates a Jetty Server listening on the specified port, sets the handler list into the Server, and starts the Server running.  The overall effect is that the Jetty server listens at the specified port for requests having the **/api/** context path and routes all such requests to the appropriate Jersey, Swagger, or websocket servlet.  

The final step in `startServer()` is to execute `server.join()`, which has the effect of blocking until the Jetty server is terminated. 

### Controllers

#### Controller Organization
_Controllers_ are classes which implement the "controller" function in the MVC architecture.  Conceptually the top-level controller is the class `MainController`.  However, `MainController` is abstract; it has two concrete subclasses `TeamsController` and `ContestController`.

`TeamsController` acts as the MVC controller for functions related to individual teams, such as login/logout, run submission, and clarification submission.  `ContestController` is the MVC controller for operations related to fetching information about the contest itself, such as languages, problems, judgement types, and contest state. 
`MainController` contains the features shared between the two types of concrete controllers -- for example, a HashMap mapping team ids to their PC&sup2; server connection sessions.  "Team ids" are `UUID`s which are unique for each team.
Because this HashMap is static it is shared between all instances of the (concrete subclasses of) `MainController`.

`MainController` also contains two other static fields: `client` and `logger`.  Both of these are initialized by `MainController`'s constructor (meaning, whenever a concrete subclass is instantiated).  `logger`is initialized with a new `config.Logging` object (which uses a `java.util.logging.Logger` object to handle logging). `client` is initialized with with a new `WTIWebsocket`, which is the server-side websocket connection point accessed by clients when they construct websocket connections to the WTI-API web team server.

(Note: it appears that a **new** `logger` is created each time a `MainController` is instantiated (meaning, each time a `TeamsController` or `ContestController` is instantiated).  Since `logger` is static, this appears to mean each new controller is overwriting the previous logger instance if `TeamsController` or `ContestController` is instantiated more than once.  This needs to be investigated further in the code...)

The `TeamsController` class is annotated with `@Path("teams")`, which means that HTTP references to paths beginning with **/api/teams** are routed to a `TeamsController` object.  Similarly,  the `@Path("contest")` annotation on the `ContestController` class causes references to paths beginning with **/api/contest** to be routed to a `ContestController` object.  (Note:  the more conventional notation for these annotations would be `@Path("/teams")` and `@Path("/contest")`; the existing code works because the Jersey _context path_ is initialized to **/api/** -- i.e., with a trailing slash.)

Certain _methods_ within `TeamsController` and `ContestController` are also annotated with `@GET` or `@POST` annotations and with `@Path` annotations (for example method `TeamsController.login()` has the annotations `@POST` and `@Path("/login")`; method `ContestController.languages()` has the annotations `@GET` and `@Path("/languages")`).  These annotations make these methods what are sometimes called _"sub-resources"_, and they act as expected:  an HTTP reference to a path with the corresponding value transfers to the corresponding method (for example, an HTTP POST specifying path **/api/teams/login** transfers to the `TeamsController.login()` method; an HTTP GET specifying path **/api/contest/languages** transfers to the `ContestController.languages()` method).

Certain controller methods also have additional annotations.  For example, the `TeamsController.login()` method is annotated thusly:

``` java
	@ApiOperation(value = "User login",
	notes = "Creates a new session to WTI API. Once successfully created, users have access to all of WTI featues available within system.",
	response = LoginRequestModel.class,  //should this be LoginResponseModel ??
	responseContainer = "List")
	@ApiResponses({
		@ApiResponse(code = 200, message = "Returned if the login is valid", response = LoginResponseModel.class), 
		@ApiResponse(code = 401, message = "Returned if invalid credentials are supplied", response = ServerErrorResponseModel.class)
	})
```

Annotations of this type are [Swagger annotations](https://github.com/swagger-api/swagger-core/wiki/Annotations-1.5.X).  They allow the Swagger libraries embedded within the WIT-API project to detect the methods that constitute the _Swagger API_ defined by the project.

#### Controller Details

The process of instantiating a `TeamsController` includes executing the abstract superclass (`MainController`) constructor, which creates a new `WTIWebsocket` connection between the team client and the WTI server.  This websocket is subsequently stored in each of the service objects (found in the **services** package) which is created during execution of the `login()` method in the `TeamsController`.  

TeamsController registers _listeners_ with the PC&sup2; server using the following method (found in the `MainController` parent class).  Parameter _teamCon_ is the `IContest` object representing the PC2 contest, while _teamId_ is the unique UUID associated by the `login()` method with each logged-in team.  _client_ is the websocket connection which each service used to send messages to the team client.

```java
	protected void subscription(Contest teamCon, String teamId) {
		teamCon.addRunListener(new RunsService(teamId, client));
		teamCon.addTestRunListener(new TestRunService(teamId, client));
		teamCon.addClarificationListener(new ClarificationService(teamId, client));
		teamCon.addContestConfigurationUpdateListener(new ConfigurationService(teamId, client));
	}
```
The effect of this is to connect a listener for each kind of service to the PC&sup2; server; when the PC&sup2; server calls back to the service listener that service uses the "client" websocket to forward a corresponding message to the team client.

### Services

The **services** package primarily contains classes for handling callbacks received from the PC&sup2; server. Each of these service classes (`ClarificationService`, `ConfigurationService`, `RunsService`, and `TestRunService`) essentially does the same thing:  construct a JSON message containing information received from the PC&sup2; server and send that message to the client via the client websocket.

The **services** package also contains a utility class `FileService` which is used by the `TeamsController` to map files between the WTI-API data model `File` type and the file representations used in PC&sup2;.

### Websocket Message Handling
Websocket connections between the WTI-UI front-end and the WTI-API back-end are initiated during the _login_ process invoked by the WTI-UI front-end (see [WTI-UI websockets](https://github.com/pc2ccs/pc2v9/wiki/WTI-UI-Project-Implementation-Details#websockets)).

Incoming websocket requests received by Jetty are routed to the `WTIWebsocketMediator` class.  This class defines four methods, each with a [Java EE Annotation](https://docs.oracle.com/javaee/7/api/javax/websocket/package-summary.html#package.description) indicating the conditions under which it is invoked:
* **@OnOpen connect()**: this method receives the `javax.websocket.Session` and the _team-id_ associated with the newly-opened websocket and saves them in a global (static) table (actually, a `Set`) named `sessions`.
* **@OnMessage message()**: this method receives a `Session`, a String _message_, and a _teamId_; it formats the message as a JSON object, looks in the `sessions` table for a websocket session associated with the specified team, and sends the message to the team's websocket.
* **@OnClose close()**: this method receives a `Session` and a _teamId_; it searches the current _sessions_ table for a `Session` associated with the specified _teamId_ and if such a session is found it is removed from the table.
* **@OnWebsocketError onError()**: this method is invoked when a websocket error has occurred.  It currently just displays an error message on the console; this should be changed so that errors are logged.


## See Also

* [[Web Access]]
* [[Web Team Interface Implementation]]
* [[WTI Build Package Details]]
* [[WTI-UI Project Implementation Details]]