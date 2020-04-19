## Overview

_WTI-API_ is a Java project, contained within the PC2v9 project, that provides the "back-end" code for the PC2v9 Web Team Interface (WTI).  The services provided by the WTI-API project are accessed by the WTI-UI project, which implements the "front-end" (browser-side) portion of the overall WTI web team interface.  

This wiki page gives some details on the implementation of the WTI-API project, which comprises several components:
* a [Swagger/OpenAPI](https://swagger.io/) API specification which is accessed by the WTI-UI front-end;
* a [Jetty](https://www.eclipse.org/jetty/) webserver which serves web pages (via the Swagger API) to the front-end WTI-UI project; 
* a set of back-end code which accesses a running PC&sup2; Server via the [[PC2v9 API]];
* a _websockets_ package which provides support for passing messages between the WTI-UI front-end and the WTI-API back-end.

The WTI project was developed by a team of students from Eastern Washington University (EWU) consisting of Josie Isaacson, Andrew Combs, Ethan Holman, and Danielle Frodge, under the direction of EWU Professor Tom Capual.  The project was ported into the Eclipse and pc2v9 GitHub environments by John Clevenger.

## Top-level Project Organization



## See Also

* [[Web Access]]
* [[Web Team Interface Implementation]]
* [[WTI Build Package Details]]
* [[WTI-UI Project Implementation Details]]