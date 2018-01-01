# Introduction
The stolpjakten application and server model has been available for a few years and while it works it would benefit from having a better defined, more [RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer) interface between application and server.
This project is about prototyping such an interface.

## High level use-case
The API must allow for the following use-cases.
### Account management
Account management is about creating, and maintaining a stolpjakten user. There is only one type of users "stolpjakten user", but different users might have access to different resources.
* Register a stolpjakten user
* Update a stolpjakten user
* Delete a stolpjakten user

### Authentication (Oauth2)
We should use [Resource Owner Password Credentials](https://tools.ietf.org/html/rfc6749#section-1.3.3) grant flow and applications should only cache user tokens, not the user credentials.
A user might be allowed to request specific scopes. The typical user would participate in finding poles, while a few other users might have other scope rights, ie for adding poles.
* Obtain a token (aka login)
* Revoke token(s) (aka logout)
### Arrangements
An arrangement or event is is typically a city or area that has it's own map(s) and poles. It may also contain courses or other attributes specific to this area.
* Get list of arrangements
* Get details of a specific arrangement
* Add an arrangement
* update an arrangement
* delete an arrangement
### Courses
A course is an ordered selection of poles in a specific arrangement, and a participant will find, and register the poles in that order. On completion the time, and possibly other data is posted to the server to later be used in high score lists.
* create course
* update course
* delete course
* get course details
* get list of courses

### Score
* Get arrangement global highscore
* Get arrangement friends highscore
* Get arrangement personal highscore
* Post arrangement personal score
* Get course global highscore
* Get course friends highscore
* Get course personal highscore
* post course personal score

### Social
* Post friend request
* list pending friend requests
* approve pending request
* decline pending friend request
* Post global system message
* Post arrangement system message
* Post message to friend
* get messages

### Preferences
Preferences control the experience of the application, such as language settings, mute specific pole types, visibility in highscore lists etc.
* Post preferences
* Get preferences

## Cross cutting concerns
Previous chapter was about specific use cases, eg business logic. Besides the business logic other logic and aspects apply across all, or at least more than one functional area. These aspects can be strategies for logging, error handling, authentication etc.

### Boundry aspects
Boundry aspects are applied to incoming requests before endpoint business logic and also applied to responses before sent back to API clients. These aspects can be developed following the [Chain Of Responsibility pattern](https://sourcemaking.com/design_patterns/chain_of_responsibility), if this API would be developed in java a candidate would be to use servlet filters. Each boundry aspect has the possibility to end the chain by returning a result or throwing an error, or continue the execution down the chain.

#### Abuse aspect
The purpose of this aspect is to block a defined set of abusing type of requests, could be stopping requests with too big content, to many concurrent requests from one ip etc.

#### Authentication aspect
The purpose of this aspect would be to keep track of which enpoints require what authentication mechanism, and where applicable resolve the token to a user and scopes and attach this information to the request.

#### Authorization aspect
Authorization aspect require authentication aspect to have executed earlier in the chain.
It keeps track of which scopes are required for specific API actions. An API action is a combination of a HTTP verb and the enpoint. 
eg. GET /arrangement/x and PUT /arrangement/x are different API actions for the same endpoint.

#### Error response unification
This aspect will not take part in request processing, but on response processing. If an unexpected (ie not defined in REST interface) error response is coming the responsibility of this aspect is to transform this to an error response that the API client expects. The error response should contain an instance specific identifier that can correlate this error with an error log. Therefore this response aspect will also log the original error response along with an identifier, and possibly also user before transforming end emitting the error response to the client. 
If Jax-RS is used to implemenent REST interface this could be implemented using an ExceptionMapper, eg something similar to this.

```java
@Provider
public class ErrorMapper implements ExceptionMapper<RuntimeException> {

    @Override
    public Response toResponse(RuntimeException exception) {
        InternalServerError error = new InternalServerError();
        String identifier = "..";
        error.setIdentifier(identifier);
        logger.error("Unexpected exception: " + identifier, exception);
        return Response.status(Response.Status.INTERNAL_SERVER_ERROR).entity(error).build();
    }
    
}
```

#### Statistics aspect
This aspect will at least collect the response time, measured from the time request comes in, to the time request goes out. It will not modify the request or response in any way. 
Transactions per second, and concurrent requests can be calculated based on previous mentioned statistics. 
Deviations in response times can be a good indicator of load level and help to adjust resources (eg CPU or memory) to the running instance(s).

#### Client Caching aspect
Caching of resources can be done on server and/or client level. To help caching in client the server could add a HTTP response header that states if the requested resource can be cached. I do not know best practices in this area, but mentioned here as a candidate.

#### Server caching aspect
This is probably not needed, at least not as a boundry aspect - but maybe more so below business logic as a layer before DB.


### Internal aspects
Internal aspects are aspects that are used internally, and may not be that useful in this project but mentioned here anyway. 

#### Logging aspects
Logging advices could be made around specific areas in the code, for example around calling DB.

## API conventions
There are many best practices how to write RESTful APIs. This chapter lists which practices are adopted in this API. The content in this chapter has been collected from other resorces on the internet, listed below.
* [RESTful API Designing guidelines — The best practices](https://hackernoon.com/restful-api-designing-guidelines-the-best-practices-60e1d954e7c9)

### Terminologies
* Resource is an object or representation of something, which has some associated data with it and there can be set of methods to operate on it. E.g. Animals, schools and employees are resources and delete, add, update are the operations to be performed on these resources.
* Collections are set of resources, e.g Companies is the collection of Company resource.
* URL (Uniform Resource Locator) is a path through which a resource can be located and some actions can be performed on it.

### API endpoints
The enpoints contains only the resources, and always in plural. To access a specific resource (and not a list of resources) the id of the resource is used. Let's illustrate by some examples.
* Get a list of all arrangements

`GET /arrangements`
* Get arrangement with id 21

`GET /arrangements/21`

* Get course 1 on arrangement 21

`GET /arrangements/21/courses/1`

### HTTP verbs
The endpoints are built up using the resources (nouns) and the action to perform on the resources are the verbs, such as add, set, retrieve etc. 
HTTP protocol already have verbs defined, and most used are: GET, PUT, POST, DELETE which are the ones we use.

1. GET method requests data from the resource and should not produce any side effect.
E.g /companies/3/employees returns list of all employees from company 3.
2. POST method requests the server to create a resource in the database, mostly when a web form is submitted.
E.g /companies/3/employees creates a new Employee of company 3. 
POST is non-idempotent which means multiple requests will have different effects.
3. PUT method requests the server to update resource or create the resource, if it doesn’t exist.
E.g. /companies/3/employees/john will request the server to update, or create if doesn’t exist, the john resource in employees collection under company 3.
PUT is idempotent which means multiple requests will have the same effects.
4. DELETE method requests that the resources, or its instance, should be removed from the database.
E.g /companies/3/employees/john/ will request the server to delete john resource from the employees collection under the company 3.

We use POST for submitting a new score result, but PUT to create a new user as an example.

### HTTP response status codes
When the client raises a request to the server through an API, the client should know the feedback, whether it failed, passed or the request was wrong. HTTP status codes are bunch of standardized codes which has various explanations in various scenarios. The server should always return the right status code.
The following are the important categorization of HTTP codes:
**2xx (Success category)**
These status codes represent that the requested action was received and successfully processed by the server.
* **200 Ok** The standard HTTP response representing success for GET, PUT or POST.
* **201 Created** This status code should be returned whenever the new instance is created. E.g on creating a new instance, using POST method, should always return 201 status code.
* **204 No Content** represents the request is successfully processed, but has not returned any content.
DELETE can be a good example of this.
The API DELETE /companies/43/employees/2 will delete the employee 2 and in return we do not need any data in the response body of the API, as we explicitly asked the system to delete. If there is any error, like if employee 2 does not exist in the database, then the response code would be not be of 2xx Success Category but around 4xx Client Error category.
**3xx (Redirection Category)**
* **304 Not Modified** indicates that the client has the response already in its cache. And hence there is no need to transfer the same data again.
**4xx (Client Error Category)**
These status codes represent that the client has raised a faulty request.
* **400 Bad Request** indicates that the request by the client was not processed, as the server could not understand what the client is asking for.
* **401 Unauthorized** indicates that the client is not allowed to access resources, and should re-request with the required credentials.
* **403 Forbidden** indicates that the request is valid and the client is authenticated, but the client is not allowed access the page or resource for any reason. E.g sometimes the authorized client is not allowed to access the directory on the server.
* **404 Not Found** indicates that the requested resource is not available now.
**5xx (Server Error Category)**
* **500 Internal Server Error** indicates that the request is valid, but the server is totally confused and the server is asked to serve some unexpected condition.
* **503 Service Unavailable** indicates that the server is down or unavailable to receive and process the request.

### payload format
JSON with camelCase field names.
Fields that can contain collection elements should always come as collection even if collection is a single element. Example "poles" field contains only one pole but represented as a collection.
```json
{  
  "poles":[  
    {  
      "name":"Stenen",
      "number":1,
      "longitude":3.12354,
      "latitude":59.12423
    }
  ]
}
```
If there are no poles, an empty collection must be returned (and not 404).

### HTTP headers
When POST is used to create a resource a 201 response SHOULD be returned containing a Location header pointing to the newly created resource, and if server generated fields exists the response SHOULD contain the created resource. Optionally, a 204 response can be generated with no content - but still with the Location header pointing to the newly created resource.
