### Accessing PC&sup2; via a Web Browser

PC&sup2; supports two different methods of allowing teams to connect to the server.  The first is the _Application Team Client_ method.  To use this approach, the PC&sup2; system must installed on each team's computer.

An alternative is to have teams use a _web browser_ to connect to the PC&sup2; server.  Older PC&sup2; versions used a component called the _EWTeam_ to support such web access.  Using the EWTeam required the Contest Administrator to configure and install a set of services into an existing webserver (the mechanism used to do this is discussed in the _PC&sup2; Contest Administrator's Guide_).

Starting with Version 9.7, PC&sup2; provides a much simpler method of supporting team access via a web browser.  A new component called the _Web Team Interface (WTI)_ was added to the system.  The WTI provides a fully self-contained webserver which knows how to communicate with a running PC&sup2; server; all the Contest Administrator has to do is start the WTI "web team server" and teams can immediately connect to PC&sup2; using a browser.

To start the WTI web team server, go to the PC&sup2; installation folder, navigate to the ``projects`` folder, and unzip the **WebTeamInterface-xx.zip** (or **.tar.gz**) file found there to any convenient location.  In the resulting **WebTeamInterface-xx** folder, type the command `./bin/pc2wti`.  This starts the web team server listening on a default port of 8080; teams can connect to the web team server (and thus to PC&sup2;) using a URL like `http://<ip>:8080`, where `<ip>` is the IP address of the machine on which the web team server is running.

There are two "port numbers" relevant when using the WTI web team server.  The first is _the port on which the WTI server listens for browser connections from teams_.  The default for this port is 8080, but is configurable; it can be changed by editing the **wtiport=** property in the **[server]** section of the `pc2v9.ini` file found in the WTI startup folder, followed by restarting the web team server.

The other relevant port is _the port through which the WTI server connects to the PC&sup2; server_.  The WTI web team server is effectively a _client_ of the PC&sup2; server; as such it communicates with the PC&sup2; server just like all other PC&sup2; clients -- by using the PC&sup2; server IP and port specified in the **server=** property of the **[client]** section of the **pc2v9.ini** file in the WTI startup directory.   The default value for this property is **server=localhost:50002**, which is where the WTI web team server will by default attempt to connect to the PC&sup2; server.  

If however the PC&sup2; server is started listening for client connections on a different port than the 50002 default, that port number must be entered in the **server=** entry in the **pc2v9.ini** file _in the WTI startup folder_.  

Note also that if the PC&sup2; server is running on a different _machine_ than the web team server, the IP address of the PC2&sup2; server machine must also be entered in the same **server=** entry in the **[client]** section _of the web team server's_ **pc2v9.ini** file.

One additional consideration arises if the WTI server is running behind a Network Address Translation (NAT) service.  In this case it is possible that the WTI server will not communicate properly with a browser client that has contacted it through the public-facing IP address provided by NAT (that is, the IP address through which team browser clients connect to the WTI server).  To circumvent this communication problem, the **pc2v9.ini** file in the WTI startup folder should have an entry like the following added to it: `wtiOverridePublicIP=w.x.y.z`, where `w.x.y.z` is the PUBLIC-facing IP of the WTI server.  This will override the WTI's default behavior of returning its local IP address to the client, causing it to instead return the specified public IP address.


## See Also
* [[Web Team Interface Implementation]]
* [[WTI Build Package Details]]
* [[WTI-UI Project Implementation Details]]
* [[WTI-API Project Implementation Details]]

