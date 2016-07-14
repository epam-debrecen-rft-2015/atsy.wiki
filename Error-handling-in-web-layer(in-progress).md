### Read this page: 
https://spring.io/blog/2013/11/01/exception-handling-in-spring-mvc

--------------------------------------------------
###  Which controllers have error handling?

   * NewApplicationPopupController

   * PasswordChangeController

   * ChannelController *(REST)*

   * PositionController *(REST)*

   * SingleCandidateController *(REST)*

   * (CandidateController) *(REST)*

--------------------------------------------------
### Which exceptions are handled?
  
|Controller                | Handling        |Exception                          |  
|--------------------------|-----------------|-----------------------------------|  
|PasswordChangeController  | try-catch       |PasswordValidationException        |  
| CandidateController      |   try-catch     |IOException                        |  
|ChannelController         |@ExceptionHandler|DuplicateRecordException, Exception|  
|PositionController        |@ExceptionHandler|DuplicateRecordException, Exception|  
|SingleCandidateController |@ExceptionHandler|DuplicateRecordException, Exception|

--------------------------------------------------
###  Can the exception handler be shared?

Exception handling can be shared using a class annotated with the `@ControllerAdvice` annotation. This approach might be usable here, but the message keys related to the exceptions must be passed to the shared exception handler somehow.

--------------------------------------------------
###  What error page appears for exceptions?

HTTP request | Body | Controller | Exception | Response
-------------|------|------|-----------|----------------
`GET http://localhost:8080/atsy/secure/applications_states/` | |ApplicationStatesController | | HTTP 404, default Tomcat page
`GET http://localhost:8080/atsy/secure/applications_states/asd` | | ApplicationStatesController | NumberFormatException | HTTP 400, default Tomcat page, syntactically incorrect request 
`GET http://localhost:8080/atsy/secure/applications/` | | CandidateApplicationController | | HTTP 404, default Tomcat page
`GET http://localhost:8080/atsy/secure/applications/asd` |  |CandidateApplicationController | NumberFormatException | HTTP 400, default Tomcat page, syntactically incorrect request
`GET http://localhost:8080/atsy/secure/candidates/` | | CandidateController | | HTTP 400, default Tomcat page, Required String parameter `order` is not present
`GET http://localhost:8080/atsy/secure/candidates?order&sort&filter` | | CandidateController | IllegalArgumentException | HTTP 500, default Tomcat page,  No enum constant com.epam.rft.atsy.service.request.SortingRequest.Order.
`GET http://localhost:8080/atsy/secure/candidates?order=asc&sort&filter` | | CandidateController | IllegalArgumentException | HTTP 500, default Tomcat page,  Property must not null or empty!
`GET ht1tp://localhost:8080/atsy/secure/candidates?order=asc&sort&filter` | | CandidateController | IllegalArgumentException | HTTP 500, default Tomcat page,  Property must not null or empty!
`GET http://localhost:8080/atsy/secure/candidate/asd` |  |CandidateCreationController| NumberFormatException | HTTP 400, default Tomcat page, syntactically incorrect request
`GET http://localhost:8080/atsy/secure/candidate/200` |  |CandidateCreationController| IllegalArgumentException | HTTP 500, default Tomcat page,  source cannot be null
`POST http://localhost:8080/atsy/secure/new_application_popup` | `EMPTY`  |NewApplicationPopupController| NullPointerException | HTTP 500, default Tomcat page

Plain text is returned instead of JSON

HTTP request | Body |Controller | Notice
-------------|------|-----------|---------
`POST http://localhost:8080/atsy/secure/channels` | `EMPTY` | ChannelController |
`POST http://localhost:8080/atsy/secure/channels` | `{}` | ChannelController | Már létezik csatorna "null" néven ! -> How is it possible that `null` exists?
`POST http://localhost:8080/atsy/secure/channels` | `{ "name": "" }` | ChannelController | `@Valid` is missing from the `saveOrUpdate` method
`POST http://localhost:8080/atsy/secure/channels` | Any valid but duplicated request | ChannelController |
`POST http://localhost:8080/atsy/secure/positions` | `EMPTY` | PositionController |
`POST http://localhost:8080/atsy/secure/positions` | `{}`| PositionController | Már létezik pozíció "null" néven ! -> How is it possible that `null` exists?
`POST http://localhost:8080/atsy/secure/positions` | `{ "name": "" }` | PositionController | `@Valid` is missing from the `saveOrUpdate` method
`POST http://localhost:8080/atsy/secure/positions` | Any valid but duplicated request | PositionController |
`POST http://localhost:8080/atsy/secure/candidates` | `EMPTY` | SingleCandidateController |
`POST http://localhost:8080/atsy/secure/candidates` | `{ "name": "asd", "email": "asd@asd.hu", "phone": 1, "languageSkill": 11 }` | SingleCandidateController | Missing validation message key for `CandidateDTO.languageSkill`
`POST http://localhost:8080/atsy/secure/candidates` | `{ "name": "asd", "email": "asd@asd.hu", "languageSkill": 1 }` | SingleCandidateController | Missing phone number does not cause validation error

HTTP Status 405 `Unsupported method` is returned for every request that uses an unmapped method.

Miscellaneous errors:

*  The regexp for candidate phone numbers permits phone number without leading plus sign in contrast to the error message, e.g. `^\+?[0-9]+` and `A jelentkező telefonszáma egy plusz jellel kezdődhet és utánna számjegyekből állhat!`

Notes:

* The various Candidate-related controllers are very confusing.

--------------------------------------------------
### How restful controllers react to unhandled excpetions?
When an exception is thrown and it's not handled by the controller then the standard Tomcat error page (in HTML) is sent back instead of a JSON response containing the exception description. This might be an undesired behaviour.

   * IllegalArgumentException - when the id is not exist

   * NumberFormatException - when the id is a text(not a number)
