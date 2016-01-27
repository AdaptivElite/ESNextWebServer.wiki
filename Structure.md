##ESNextWebServer library##

**Connections:**
Connections are created by the connection manager and assigned a session cookie. Each connection can be have session data stored in the connection object. (__TODO:__ Connections are not reaped currently and need to have a timeout to reap the connection for memory. )

**Content:**
Content is buffered before it is output to allow templates to be created. There is a content helper that has many short-hand accesses to common used methods.

**Routing:**
The routing system uses the following pattern for route discovery. `/module/view-or-action/additional-view-pathing;controller@event`. A default module can be set to not have the ';controller' present. These routing setup is defined this way for better visibility into what is being called at what points within your application. You can have custom routing to a degree, but it would have to go through a routing method attached to your controller and created from scratch.

* Library loading
* Web server
* Hosts
* Modules
* Headers

##Services##

