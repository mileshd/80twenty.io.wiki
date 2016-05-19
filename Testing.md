## Test Terms

**Feature** - A component of functionality in your application that provides specific business value. Features are composed of 1 or more user stories.

**User Story** - A single step in the user's experience. Written in the form:
```
As a <type of user>,
I want <some feature>,
so I <reason why I want the feature>
```

**Specification** - A way to express requirements, they describe the underlying mechanics of a requirement. Written in the form.
```
Given <context>,
when <action>,
then <expectation>
```

**Test** - Also known as an executable example, is the codification of a specification that is run via a test driver and tells the developer if the application fulfills this requirement of the specification. 

## Purpose of Testing
 - Preventing regression
 - Confidence in refactoring
 - Improved code design
 - Code documentation
 - Scaling development teams

## Basic Steps to Testing
 - Setup - Create a controlled condition in a controlled environment
 - Execute - Perform an action that has an outcome
 - Verify - Test that the outcome was the result expected
 - Tear Down - Return system to previous state

## What to Test
1. Happy Path
2. Unhappy Path
3. Edge Case
4. Bug Fix

### Determining Number of Test Cases
 - Consider the number of potential outcomes the functionality has.
 - Examine which execution paths it may take.
 - Come up with edge cases.

## System Under Test
Smaller systems work together to create larger systems.
- `Unit` - smallest possible system in application.
- `Integration` - 2 or more units working together.
- `End-to-End` - All units working together, entire app is SUT.

## Test Doubles
Isolation is required to focus on defined SUT boundaries.

### State-based Testing
 - `stub` - object that mimics interface and state of the dependency. It has the same method signature and returns a precanned response.
 - `fake` - A stub that can be changed throughout the test. Useful for controlling unpredictability, such as timers and random generators.

### Behavior-based testing
 - `mock` - verify an SUT behavior. This is useful when you want to know if a system interacted correctly with a dependency. Test if SUT is sending correct parameters to dependency call and is processing responses correctly.
 - `spy` - wrap or replace an existing dependency. It will record both inputs and outputs so they can be verified. Mocks create a new test double, while spies wrap or replace real objects.

## X-Driven Development
 1. Turn requirements into executable expectations
 2. Write and run test, intentionally fail first time as actualizing code hasn't yet been written.
 3. Write code to make test pass and ensure outcome is as expected.
 4. Refactor and Repeat

## Acceptance Test Driven Development
Includes everyone who needs to be involved throughout define/build/deploy stages.
 1. Define acceptance criteria.
 2. Automate acceptance criteria in the form of tests.
 3. Build and test to pass acceptance criteria.
 4. Review and Repeat.

## Testing Best Practices
 - Separation of concerns - write reusable tests by separating data setup and using small methods to do specific tasks.
 - Rule of 3 - If code is copied 3 times, refactor it into its own method.
 - Reusing test code - structure tests to have reusable code between tests.