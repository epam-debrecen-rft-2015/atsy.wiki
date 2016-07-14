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

HTTP request | Controller | Exception | Response
-------------|------------|-----------|----------
`GET http://localhost:8080/atsy/secure/applications_states/` | ApplicationStatesController | | HTTP 404, default Tomcat page
`GET http://localhost:8080/atsy/secure/applications_states/asd` | ApplicationStatesController | NumberFormatException | HTTP 400, default Tomcat page, syntactically incorrect request 
`GET http://localhost:8080/atsy/secure/applications/` | CandidateApplicationController | | HTTP 404, default Tomcat page
`GET http://localhost:8080/atsy/secure/applications/asd` | CandidateApplicationController | NumberFormatException | HTTP 400, default Tomcat page, syntactically incorrect request
`GET http://localhost:8080/atsy/secure/candidates/` | CandidateController | | HTTP 400, default Tomcat page, Required String parameter `order` is not present
`GET http://localhost:8080/atsy/secure/candidates?order&sort&filter` | CandidateController | IllegalArgumentException | HTTP 500, default Tomcat page,  No enum constant com.epam.rft.atsy.service.request.SortingRequest.Order.
`GET http://localhost:8080/atsy/secure/candidates?order=asc&sort&filter` | CandidateController | IllegalArgumentException | HTTP 500, default Tomcat page,  Property must not null or empty!

--------------------------------------------------
### How restful controllers react to unhandled excpetions?
When an exception is thrown and it's not handled by the controller then the standard Tomcat error page (in HTML) is sent back instead of a JSON response containing the exception description. This might be an undesired behaviour.

   * IllegalArgumentException - when the id is not exist

   * NumberFormatException - when the id is a text(not a number)
