### Accessing PC&sup2; via a Web Browser

PC&sup2; supports two different methods of allowing teams to connect to the server.  The first is the _Application Team Client_ method.  To use this approach, the PC&sup2; system must installed on each team's computer.

An alternative is to have teams use a _web browser_ to connect to the PC&sup2; server.  Older PC&sup2; versions used a component called the _EWTeam_ to support such web access.  Using the EWTeam required the Contest Administrator to configure and install a set of services into an existing webserver (the mechanism used to do this is discussed in the _PC&sup2; Contest Administrator's Guide_).

Starting with Version 9.7, PC&sup2; provides a much simpler method of supporting team access via a web browser.  A new component called the _Web Team Interface (WTI)_ was added to the system.  The WTI provides a fully self-contained webserver which knows how to communicate with a running PC&sup2; server; all the Contest Administrator has to do is start the WTI "web team server" and teams can immediately connect to PC&sup2; using a browser.

To start the WTI web team server, go to the PC&sup2; installation folder, navigate to the ``projects`` folder, and unzip the **WebTeamInterface-xx.zip** (or **.tar.gz**) file found there to any convenient location.  In the resulting **WebTeamInterface-xx** folder, type the command `./bin/pc2webteamserver`.  This starts the web team server listening on a default port of 8080; teams can connect to the web team server (and thus to PC&sup2;) using a URL like `http://<ip>:8080`, where `<ip>` is the IP address of the machine on which the web team server is running.

The port used by the web team server to listen for browser (team) connections is configurable; it can be changed from the default (8080) by editing the **wtiport=** property in the `pc2v9.ini` file found in the WTI startup folder, followed by restarting the web team server.

The WTI web team server is effectively a _client_ of the PC&sup2; server; as such it communicates with the PC&sup2; server via the [[PC2v9 API]], using the PC&sup2; server port specified in the **server=** property of the **[client]** section of the **pc2v9.ini** file in the WTI startup directory (or using the default of 50002).   Thus, if the PC&sup2; server is started listening for client connections on a different port than the 50002 default, that port number must be entered in the **pc2v9.ini** file in the WTI startup folder.  

## See Also
* [[Web Team Interface Implementation]]
* [[WTI Build Package Details]]
* [[WTI-UI Project Implementation Details]]
* [[WTI-API Project Implementation Details]]

