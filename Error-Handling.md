A good error handling strategy keeps your users informed about what's going on without scaring them.

## General Principles
1. Assume your code will fail
2. Log errors to the server
3. You, not the browser, handle errors
4. Identify where errors might occur
5. Throw your own errors
6. Distinguish between fatal and non-fatal errors
7. Provide a debug mode

## JavaScript Error Types
- **Error**: Base type.
- **EvalError**: Exception occurs while using `eval()`.
- **RangeError**: A number is outside the bounds of its range.
- **ReferenceError**: When an object is expected, it often occurs when accessing a variable that doesn't exist.
- **SyntaxError**: Syntax error in source code, program stops.
- **TypeError**: Variable is unexpected type or there was an attempt to access a nonexistent method.
- **URIError**: Occurs when using `encodeURI` or `decodeURI` functions with invalid input.

## Guidelines
- Errors should be thrown when a particular known error condition exists and will not allow the function to execute properly.
- You should catch errors if you know what to do next, and thereby prevent the environment from responding in the default manner.
- Use try-catch to ensure no errors reach the browser, as that will crash and render the client app unusable, which is unacceptable. An uncaught exception is a bug.
- The point of error handling strategies, like logging and monitoring, is to analyze error patterns in hopes of tracking down the root cause and understanding how many users the error affects.

## Identify where errors might occur
- **Type Coercion Errors**: occur as a result of using an operator or other language construct that automatically changes the data type of a value.
- **Data Type Errors**: most often occur as a result of unexpected values being passed to into a function. JavaScript is loosely typed, variables and function arguments aren't compared to ensure the correct type of data is being used. It is up to you to do an appropriate amount of data type checking to ensure that an error will not occur.
- **Communication Errors**: occur when sending a malformed request to a server or when the server response is not as expected.

## Fatal Errors
 - Application absolutely cannot continue
 - Error significantly interferes with the user's primary objective
 - Other errors will occur as a result

## Non-Fatal Errors
- Won't interfere with user's main task
- Affects only portion of the application
- Recovery is possible
- Repeating the action may result in success