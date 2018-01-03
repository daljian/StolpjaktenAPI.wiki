# Concepts
Before a request can reach the REST service it needs to be properly authenticated, and authorized.
There are other aspects that needs to be taken into account before a request reach the REST service, but this chapter will only talk about authentication and authorization.
Some endpoints can be publicly available to anonymous users, for these requests no authentication is needed -but we still need authorization. 
A non-anonymous request is always authenticated before it is authorized.

To limit the need for storing username and password in API clients there will be two types of authentication mechanisms in play: Basic authentication and Oauth2 Bearer token authentication. 
Basic authentication is used to retrive the Bearer token, and once this token is retrived it can be saved in API clients.
[[https://github.com/daljian/StolpjaktenAPI/blob/master/docs/diagrams/AuthenticationModel.png|alt=Authentication model]]

## Authentication details
