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
- Error: Base type.
- EvalError: Exception occurs while using `eval()`.
- RangeError: A number is outside the bounds of its range.
- ReferenceError: When an object is expected, it often occurs when accessing a variable that doesn't exist.
- SyntaxError: Syntax error in source code, program stops.
- TypeError: Variable is unexpected type or there was an attempt to access a nonexistent method.
- URIError: Occurs when using `encodeURI` or `decodeURI` functions with invalid input.