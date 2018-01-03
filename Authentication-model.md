# Concepts
Before a request can reach the REST service it needs to be properly authenticated, and authorized.
There are other aspects that needs to be taken into account before a request reach the REST service, but this chapter will only talk about authentication and authorization.
Some endpoints can be publicly available to anonymous users, for these requests no authentication is needed -but we still need authorization. 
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


