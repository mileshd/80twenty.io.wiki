## Program Design Recipe
1. Define and Analyze the Problem Statement.
2. Identify what information we need to represent as data.
3. Define Constants for data that does not change over the lfe of the program.
4. Define a Data Representation for data that does change over the life of the program, and define variables.
5. Explore how the state should change to solve the problem, and create a function wish list
6. Kickoff / Orchestrate the application through a `main` function

## Function Wish List
- Name
- Signature
- Purpose Statement

## Function Template
```
Name
Signature
Data Definition
Purpose Statement

Examples

function definition
```

`Data Definition`: The set of possible values the data could be.

`Signature`: A function's parameter types and return types.
Ex: `String Number -> Number` describes a function that takes 2 parameteres, a String and a Number, and returns a Number.

`Purpose Statement`: One line describing what the function does. If you're using 'and/or', its probably doing too many things.

`Example`: A function under controlled conditions that you expect to achieve a specific result. "Test".

`Stub`: A function implementation that only fulfills the signature contract.

## Function Design Recipe
1. Define Purpose Statement
2. Define Signature
3. Create Data Definitions
4. Create Stub
5. Create Examples
6. Take inventory of what's given and what needs to be computed
7. Write minimal code to pass examples

## Interface Code Design Recipe
1. Prevent default action (if any)
2. Collect data
3. Perform data validation
4. Call library code
5. Communicate results to user