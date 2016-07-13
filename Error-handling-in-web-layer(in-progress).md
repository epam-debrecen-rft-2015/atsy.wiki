### Read this page: 
https://spring.io/blog/2013/11/01/exception-handling-in-spring-mvc

--------------------------------------------------
 *  Which controllers have error handling?

   * NewApplicationPopupController

   * PasswordChangeController

   * ChannelController

   * PositionController

   * SingleCandidateController

   * (CandidateController)

--------------------------------------------------
 *  Which exceptions are handled?
  
   * Controller - Handling - Exception:

   * PasswordChangeController - try-catch - PasswordValidationException

   * CandidateController - try-catch - IOException

   * ChannelController - @ExceptionHandler - DuplicateRecordException, Exception

   * PositionController - @ExceptionHandler - DuplicateRecordException, Exception

   * SingleCandidateController - @ExceptionHandler - DuplicateRecordException, Exception


--------------------------------------------------
 *  Can the exception handler be shared?

   * @ControllerAdvice

--------------------------------------------------
 *  What error page appears for exceptions?


   * IllegalArgumentException - HTTP Status 500

   * NumberFormatException - HTTP Status 400

   * DefaultHandlerExceptionResolver - HTTP Status 400 (required parameter is not present)
 

--------------------------------------------------
 *  How restful controllers react to unhandled excpetions?

   * IllegalArgumentException - when the id is not exist

   * NumberFormatException - when the id is a text(not a number)
