###  What error page appears for exceptions?

Please read the *Error handling in web layer* wiki page first.

#### Notation
          Icon           | Meaning
-------------------------|-----------------------
:white_check_mark:       | The issue was fixed.
:x:                      | The issue was not fixed.
:heavy_exclamation_mark: | The issue was not fixed and needs further investigation. Please see *Old Response* or *Old Note*

#### Issues

Fixed? | HTTP request | Body | Controller | Exception | Old Response | New Response
-------|--------------|------|------------|-----------|--------------|--------------
:x: |`GET http://localhost:8080/atsy/secure/applications_states/` | |ApplicationStatesController | | HTTP 404, default Tomcat page | 
:white_check_mark: |`GET http://localhost:8080/atsy/secure/applications_states/asd` | | ApplicationStatesController | NumberFormatException | HTTP 400, default Tomcat page, syntactically incorrect request | HTTP 500 ErrorResponse JSON - Exception message
:heavy_exclamation_mark: |`GET http://localhost:8080/atsy/secure/application_state?applicationId=1` | | ApplicationStateController | JspTagException | HTTP 500, default Tomcat page, `javax.servlet.jsp.JspTagException: No message found under code 'application.state.title' for locale 'en'.` | 
:x: |`GET http://localhost:8080/atsy/secure/applications/` | | CandidateApplicationController | | HTTP 404, default Tomcat page |
:white_check_mark: | `GET http://localhost:8080/atsy/secure/applications/asd` |  |CandidateApplicationController | NumberFormatException | HTTP 400, default Tomcat page, syntactically incorrect request | HTTP 500 ErrorResponse JSON - Exception message
:white_check_mark: | `GET http://localhost:8080/atsy/secure/candidates/` | | CandidateController | | HTTP 400, default Tomcat page, Required String parameter `order` is not present | HTTP 500 ErrorResponse JSON - Exception message
:white_check_mark: | `GET http://localhost:8080/atsy/secure/candidates?order&sort&filter` | | CandidateController | IllegalArgumentException | HTTP 500, default Tomcat page,  No enum constant com.epam.rft.atsy.service.request.SortingRequest.Order. | HTTP 500 ErrorResponse JSON - Exception message
:white_check_mark: | `GET http://localhost:8080/atsy/secure/candidates?order=asc&sort&filter` | | CandidateController | IllegalArgumentException | HTTP 500, default Tomcat page,  Property must not null or empty! | HTTP 500 ErrorResponse JSON - Exception message
:white_check_mark: | `GET http://localhost:8080/atsy/secure/candidate/asd` |  |CandidateCreationController| NumberFormatException | HTTP 400, default Tomcat page, syntactically incorrect request | HTTP 500 error.jsp
:white_check_mark: | `GET http://localhost:8080/atsy/secure/candidate/200` |  |CandidateCreationController| IllegalArgumentException | HTTP 500, default Tomcat page,  source cannot be null | HTTP 500 error.jsp
:white_check_mark: | `POST http://localhost:8080/atsy/secure/new_application_popup` | `EMPTY`  |NewApplicationPopupController| NullPointerException | HTTP 500, default Tomcat page | HTTP 500 error.jsp
:white_check_mark: | `POST http://localhost:8080/atsy/secure/new_application_popup` | `candidateId` or `channel.id` or `position.id` is present but invalid  |NewApplicationPopupController| DataIntegrityViolationException | HTTP Status 500, default Tomcat page, Request processing failed; nested exception is org.springframework.dao.DataIntegrityViolationException: could not execute statement; SQL [n/a]; constraint [null]; nested exception is org.hibernate.exception.ConstraintViolationException: could not execute statement | HTTP 500 error.jsp
:white_check_mark: | `POST http://localhost:8080/atsy/secure/new_application_popup` | `candidateId` is missing  |NewApplicationPopupController| IllegalArgumentException | HTTP Status 500, default Tomcat page, Request processing failed; nested exception is org.springframework.dao.InvalidDataAccessApiUsageException: The given id must not be null!; nested exception is java.lang.IllegalArgumentException: The given id must not be null! | HTTP 500 error.jsp
:white_check_mark: | `POST http://localhost:8080/atsy/secure/new_application_popup` | `channel.id` is missing  |NewApplicationPopupController| NullPointerException | HTTP Status 500, default Tomcat page | HTTP 500 error.jsp
:white_check_mark: | `POST http://localhost:8080/atsy/secure/new_application_popup` | `position.id` is missing  |NewApplicationPopupController| NullPointerException | HTTP Status 500, default Tomcat page | HTTP 500 error.jsp
:heavy_exclamation_mark: | `POST http://localhost:8080/atsy/secure/new_application_popup` | `candidateId` is not a number, for example `asd` |NewApplicationPopupController|  | HTTP Status 302, redirects to `/atsy/secure/candidate/null` **NULL** |
:heavy_exclamation_mark: |`POST http://localhost:8080/atsy/secure/new_application_popup` | `channel.id` is not a number, for example `asd` |NewApplicationPopupController|  | HTTP Status 302, redirects to `/atsy/secure/candidate/id`, but **DOES NOT SAVE** |
:x: |`POST http://localhost:8080/atsy/secure/password/manage` | ANY |PasswordChangeController| ClassCastException | HTTP Status 500, default Tomcat page, `Request processing failed; nested exception is java.lang.ClassCastException: java.lang.String cannot be cast to com.epam.rft.atsy.service.security.UserDetailsAdapter`. The exception might be cause by the fact, that using Postman we are not logged in. Therefore we were unable to investigate here.

#### Plain text is returned instead of JSON

Fixed? | HTTP request | Body | Controller |   Old Note  | Current Note
-------|--------------|------|------------|-------------|----------------
:white_check_mark: | `POST http://localhost:8080/atsy/secure/channels` | `EMPTY` | ChannelController |
:white_check_mark: | `POST http://localhost:8080/atsy/secure/channels` | `{}` | ChannelController | Már létezik csatorna "null" néven ! -> How is it possible that `null` exists? | Assertion failed
:heavy_exclamation_mark: | `POST http://localhost:8080/atsy/secure/channels` | `{ "name": "" }` | ChannelController | `@Valid` is missing from the `saveOrUpdate` method | `@Valid` is still missing, but JSON is returned
:white_check_mark: | `POST http://localhost:8080/atsy/secure/channels` | Any valid but duplicated request | ChannelController | | 
:white_check_mark: | `POST http://localhost:8080/atsy/secure/positions` | `EMPTY` | PositionController | |
:heavy_exclamation_mark: | `POST http://localhost:8080/atsy/secure/positions` | `{}`| PositionController | Már létezik pozíció "null" néven ! -> How is it possible that `null` exists? | The strange `null` error is still present
:heavy_exclamation_mark: | `POST http://localhost:8080/atsy/secure/positions` | `{ "name": "" }` | PositionController | `@Valid` is missing from the `saveOrUpdate` method | `@Valid` is still missing, but JSON is returned
:white_check_mark: | `POST http://localhost:8080/atsy/secure/positions` | Any valid but duplicated request | PositionController | |
:white_check_mark: | `POST http://localhost:8080/atsy/secure/candidate` | `EMPTY` | SingleCandidateController | |
:heavy_exclamation_mark: | `POST http://localhost:8080/atsy/secure/candidate` | `{ "name": "asd", "email": "asd@asd.hu", "phone": 1, "languageSkill": 11 }` | SingleCandidateController | Missing validation message key for `CandidateDTO.languageSkill` | Message is still missing but JSON is returned
:heavy_exclamation_mark: | `POST http://localhost:8080/atsy/secure/candidate` | `{ "name": "asd", "email": "asd@asd.hu", "languageSkill": 1 }` | SingleCandidateController | Missing phone number does not cause validation error | Still no validation error but JSON is returned

When using an unsupported method on any of the controllers, HTTP 405 `Method Not Allowed` along the appropriate body (HTML/JSON) is returned.

### [OUTDATED!] There is no class with the `@ControllerAdvice` annotation as required by the AC. Why is it missing?

First let me explain my findings about the Spring Framerwork's exception handling mechanism. As seen in the `handlerExceptionResolver()` method (line *817*) and the `addDefaultHandlerExceptionResolvers(List<HandlerExceptionResolver> exceptionResolvers)` method (line *867*) of the  `org.springframework.web.servlet.config.annotation.WebMvcConfigurationSupport` class, Spring by default uses a `HandlerExceptionResolverComposite` object to handle exceptions. This object maintains an internal list of exception handlers. In case of an exception these exception handlers are called in the order as they were added to this list.

The first element in the list is an instance of `ExceptionHandlerExceptionResolver` that searches for methods annotated with the `@ExceptionHandler` annotation and classes with the `@ControllerAdvice` annotation. Then comes an instance of the `ResponseStatusExceptionResolver` that searches for the `@ResponseStatus` annotation on the thrown exception. The last one is the `DefaultHandlerExceptionResolver` that renders the default error page for all exceptions with an appropriate error code.

This composite has **0** as its `order` value. `order` determines the order in which the `HandlerExceptionResolver` instances will be called. When you're creating a new `HandlerExceptionResolver` to resolve specific exceptions it must be given an `order` value. If the `order` is less than **0** then the resolver will placed before the `HandlerExceptionResolverComposite` in the chain. 

If you take a look at the source code of the `org.springframework.web.servlet.DispatcherServlet` class' `processHandlerException` method (line *1187*) you can see how the resolver chain works.

I've struggled for more than a day with this chain and could not get the `@ControllerAdvice` and the `UncheckedExceptionResolver` (that implements `HandlerExceptionResolver`) to work together properly, because as far as I know, there's no such ordering to make possible the error handling as described in the AC.

If the `UncheckedExceptionResolver` is placed before the `HandlerExceptionResolverComposite` then it will catch all `RuntimeExceptions`, so the `@ControllerAdvice` classes will not be able to catch them. On the other hand, if `UncheckedExceptionResolver` is placed after the composite class, then it will never be called, since the `DefaultHandlerExceptionResolver` is a "catch-all" resolver.

One solution would be to give the `UncheckedExceptionResolver` the highest priority and maintain a list of runtime exceptions that should not be handled, but with Csaba we decided to remove the `@ControllerAdvice` class from the picture and introduce a new `TopLevelExceptionResolver` that precedes `UncheckedExceptionResolver` in the chain and does the job of the original `@ControllerAdvice` class. A `DefaultExceptionResolver` was added after these two classes to catch all uncaught exceptions and prevent the Spring's `DefaultHandlerExceptionResolver` from catching them. With this configuration the error handling works as requested, although it's not what's been asked for.

The custom exception handlers form a chain that looks like this:

1. `TopLevelExceptionResolver`
1. `UncheckedExceptionResolver`
1. `DefaultExceptionResolver` (not to be confused with `DefaultHandlerExceptionResolver`)
