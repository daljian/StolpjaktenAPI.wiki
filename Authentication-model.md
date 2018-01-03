# Concepts
Before a request can reach the REST service it needs to be properly authenticated, and authorized.
There are other aspects that needs to be taken into account before a request reach the REST service, but this chapter will only talk about authentication and authorization.
Some endpoints can be publicly available to anonymous users, for these requests no authentication or authorization (implicitly always authorized) is needed.
A non-anonymous request is always authenticated before it is authorized.

To limit the need for storing username and password in API clients there will be two types of authentication mechanisms in play: Basic authentication and Oauth2 Bearer token authentication. 
Basic authentication is used to retrive the Bearer token, and once this token is retrived it can be saved in API clients.
[[https://github.com/daljian/StolpjaktenAPI/blob/master/docs/diagrams/AuthenticationModel.png|alt=Authentication model]]

## Authentication details
The authentication logic needs to know for which requests it should authenticate, and which authentication method to use.
For example these three actions will all require different authentication:
* Create User
* Login (Retrieve Bearer Token)
* Get User Information

While prototyping (JAX-RS) the REST actions (endpoint + HTTP Verb) have been annotated to indicate which authentication metod to use, examples:

**Create User**

This one requires no authentication.
Don't mind I call them _Humans_ at the moment.
```java
@Stateless
@Path("/humans")
public class HumansFacadeREST extends AbstractFacade<Humans> {
/*
...
*/
    @POST
    @Override
    @Consumes({MediaType.APPLICATION_JSON})
    public void create(Humans entity) {
```
**Login (Retrieve Bearer Token)**

This one requires username and password authentication.
```java
@Stateless
@Path("/token")
public class TokenFacadeREST {
/*
...
*/
    @GET
    @Produces({MediaType.APPLICATION_JSON})
    @BasicSecured
    public Token getToken(@Context ContainerRequestContext context) 
```
**Get User Information**

This one, and most others, require token authentication.
```java
@Stateless
@Path("/humans")
public class HumansFacadeREST extends AbstractFacade<Humans> {
/*
...
*/
    @GET
    @TokenSecured
    @Path("{id}")
    @Produces({MediaType.APPLICATION_JSON})
    public Humans find(@PathParam("id") String id,
            @Context ContainerRequestContext context) {
```
The actual authentication is handled by two ContainerRequestFilters:
* BasicAuthenticationFilter
* TokenAuthenticationFilter

Both of these filters will authenticate the user, and create user principals and store that as SecurityContext (read-only) which is later available in the REST service.
The Token filter will additionally also store to the SecurityContext which scopes are associated to the passed in token. This is what the authorization logic will look at.

## Authorization details
An anonymous request has no need for authorization (it could still need other protective mechanisms, such as DOS protection, captcha etc - but this is not covered here).

**Beyond this point is NOT implemented and likely to change to some extent**

Same way authentication is annotated there is another annotation for authorization which also carries the required scope for the particular API action. eg
```java
@Authorization(scope = "arr-admin")
```
One API action could require same scope, eg arr-admin which would mean arrangement admin - but two requests carry this scope could still be treated differently (one denided, one accepted). 

For example; Joe Doe is admin for the arrangement "Florida", but not "San Francisco".
One solution to this would be to have different scopes for arr-admins, eg sf-admin & florida-admin. 

A second challenge is to give the authorization logic - which should be REST service agnostic - the needed information to decide if request should be authorized or not.

Example; arr/florida and arr/san-francisco carry arr id in URI, while other endpoints might carry similar information in payload (for example POST). 
Potentially POST could be banned and instead PUT could be used - but that require API users to know (and implicitly create) the path parameters, ie /arr/**florida** and /arr/**san-fransisco**. 

These type of problems might not be that common for the first iteration of the API - but good to keep in mind during the design.

## Sample requests
### Create User
```http
POST http://localhost:8080/stolpjaktenAPI/api/humans/ HTTP/1.1
Content-Type: application/json
Content-Length: xxx
Host: localhost:8080
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.1.1 (java 1.5)

 {
      "email": "bosse@stoljakten.se",
      "userName": "bosse",
      "passWord" : "smygehuk123"
   }


HTTP/1.1 204 No Content
Server: GlassFish Server Open Source Edition  5.0
X-Powered-By: Servlet/3.1 JSP/2.3 (GlassFish Server Open Source Edition  5.0  Java/Oracle Corporation/1.8)

```
### Login
```http
GET http://localhost:8080/stolpjaktenAPI/api/token HTTP/1.1
Authorization: Basic Ym9zc2U6c215Z2VodWsxMjM=
Host: localhost:8080
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.1.1 (java 1.5)

HTTP/1.1 200 OK
Server: GlassFish Server Open Source Edition  5.0
X-Powered-By: Servlet/3.1 JSP/2.3 (GlassFish Server Open Source Edition  5.0  Java/Oracle Corporation/1.8)
Content-Type: application/json
Content-Length: 84

{"accessToken":"232b006b-1f29-45e5-aa0e-3cbf4a34d95a","expire":3593,"type":"Bearer"}
```

### Get User Details
```http
GET http://localhost:8080/stolpjaktenAPI/api/humans/bosse HTTP/1.1
Authorization: Bearer 232b006b-1f29-45e5-aa0e-3cbf4a34d95a
Accept: application/json
Host: localhost:8080
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.1.1 (java 1.5)


HTTP/1.1 200 OK
Server: GlassFish Server Open Source Edition  5.0
X-Powered-By: Servlet/3.1 JSP/2.3 (GlassFish Server Open Source Edition  5.0  Java/Oracle Corporation/1.8)
Content-Type: application/json
Content-Length: 50

{"email":"bosse@stoljakten.se","userName":"bosse"}
```
### Authentication failures

**Basic auth failure**
The BasicAuthenticationFilter currently generate an ugly 500 error for authentication failures, will be changed to REST friendly 401 error.

```http
GET http://localhost:8080/stolpjaktenAPI/api/token HTTP/1.1
Authorization: Basic Ym9zc2U6c215Z2VodWsxMg==
Host: localhost:8080
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.1.1 (java 1.5)

HTTP/1.1 500 Internal Server Error
Server: GlassFish Server Open Source Edition  5.0
X-Powered-By: Servlet/3.1 JSP/2.3 (GlassFish Server Open Source Edition  5.0  Java/Oracle Corporation/1.8)
Content-Type: application/json
Connection: close
Content-Length: 19

{"identifier":".."}
```

**Invalid Token** Subject to change to a REST friendly 401 (ie not HTML).
```http
GET http://localhost:8080/stolpjaktenAPI/api/humans/mosse HTTP/1.1
Authorization: Bearer 232b006b-1f29-45e5-aa0e-3cbf4a34d95b
Accept: application/json
Host: localhost:8080
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.1.1 (java 1.5)


HTTP/1.1 401 Unauthorized
Server: GlassFish Server Open Source Edition  5.0
X-Powered-By: Servlet/3.1 JSP/2.3 (GlassFish Server Open Source Edition  5.0  Java/Oracle Corporation/1.8)
WWW-Authenticate: Bearer realm="stolpjakten.se"
Content-Language: 
Content-Type: text/html
Content-Length: 1090

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd"><html xmlns="http://www.w3.org/1999/xhtml"><head><title>GlassFish Server Open Source Edition  5.0  - Error report</title><style type="text/css"><!--H1 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:22px;} H2 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:16px;} H3 {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;font-size:14px;} BODY {font-family:Tahoma,Arial,sans-serif;color:black;background-color:white;} B {font-family:Tahoma,Arial,sans-serif;color:white;background-color:#525D76;} P {font-family:Tahoma,Arial,sans-serif;background:white;color:black;font-size:12px;}A {color : black;}HR {color : #525D76;}--></style> </head><body><h1>HTTP Status 401 - Unauthorized</h1><hr/><p><b>type</b> Status report</p><p><b>message</b>Unauthorized</p><p><b>description</b>This request requires HTTP authentication.</p><hr/><h3>GlassFish Server Open Source Edition  5.0 </h3></body></html>
```

### Authorization failures
**Attempt to get another user (authorization fail)**

This case is currently implemented in REST service logic, and is just throwing a RunTimeException - but once authorization piece is in place a 403 would be generated for these types of violations.
```http
GET http://localhost:8080/stolpjaktenAPI/api/humans/mosse HTTP/1.1
Authorization: Bearer 232b006b-1f29-45e5-aa0e-3cbf4a34d95a
Accept: application/json
Host: localhost:8080
Connection: Keep-Alive
User-Agent: Apache-HttpClient/4.1.1 (java 1.5)


HTTP/1.1 500 Internal Server Error
Server: GlassFish Server Open Source Edition  5.0
X-Powered-By: Servlet/3.1 JSP/2.3 (GlassFish Server Open Source Edition  5.0  Java/Oracle Corporation/1.8)
Content-Type: application/json
Connection: close
Content-Length: 19

{"identifier":".."}
```
