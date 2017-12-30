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
Boundry aspects are applied to incoming requests before endpoint business logic and also applied to responses before sent back to API clients. These aspects can be developed following the [Chain Of Responsibility pattern](https://sourcemaking.com/design_patterns/chain_of_responsibility).









