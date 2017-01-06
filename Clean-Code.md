# Clean Code

Don't beat yourself up for first drafts that need improvement. Beat up the code instead!

## Variables

- Use meaningful and pronounceable variable names
- Use ES6 constants when variable values do not change
- Use the same vocabulary for the same type of variable
- Use searchable names
- Use explanatory variables
- Avoid mental mapping: explicit is always better than implicit.
- Don't add unneeded context
- Short-circuiting is cleaner than conditionals: Using ternary expressions

## Functions

- Function parameters, 2 or less ideally
 - Limiting the amount of function parameters is important because it makes testing your function easier. Having more than 3 leads to a combinatorial explosion where you have to test tons of different cases with each separate argument. Since JavaScript allows us to make objects on the fly, use a object if you find yourself needing lots of arguments. Usually, if you have more than 2 arguments, your function is trying to do too much.

- Functions should do 1 thing
 - When functions do more than 1 thing, they are harder to compose, test, and reason about. When you can isolate a function to just one action, they can be refactored easily and your code will read much cleaner.

- Function names should say what they do
- Functions should only be one level of abstraction
 - When you have more than one level of abstraction your function is usually doing too much. Splitting up functions leads to reusability and easier testing.

- Use default arguments instead of short circuiting
- Set default objects with Object.assign instead of short circuiting
- Don't use flags as function parameters.
 - Flags tell the user that this function does more than 1 thing. Functions should do 1 thing. Split your functions if they are following different code paths based on a boolean.

- Avoid Side Effects, and centralize them when you need them
 - A function produces a side effect if it does anything other than take a value in and return another value or values. A side effect could be writing to a file, modifying a global variable, etc. You want to centralize
 where you are performing side effects. The main point is to avoid common pitfalls like sharing state between objects without any structure, using mutable data types that can be written to by anything, and not centralizing where your side effects occur.

- Don't write to global functions
 - Polluting globals is bad practice because you could experience a collision with another dependency.

- Favor functional programming over imperative programming
 - Functional programming produces code that is cleaner and easier to test.

- Encapsulate conditionals
 - Wrap them in functions

- Avoid negative conditionals

- Avoid conditionals
 - You can use polymorphism as a substitute for conditionals in many cases. This is to abide by the clean code principle: a function should only do 1 thing.

- Don't over optimize
- Remove dead code