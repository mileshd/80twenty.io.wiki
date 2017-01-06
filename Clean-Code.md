# Clean Code

Don't beat yourself up for first drafts that need improvement. Beat up the code instead!

## Variables

### Use meaningful and pronounceable variable names

**Bad:**
```javascript
var yyyymmdstr = moment().format('YYYY/MM/DD');
```

**Good**:
```javascript
var yearMonthDay = moment().format('YYYY/MM/DD');
```

### Use ES6 constants when variable values do not change

**Bad:**
```javascript
var FIRST_US_PRESIDENT = "George Washington";
```

**Good**:
```javascript
const FIRST_US_PRESIDENT = "George Washington";
```

### Use the same vocabulary for the same type of variable

**Bad:**
```javascript
getUserInfo();
getClientData();
getCustomerRecord();
```

**Good**:
```javascript
getUser();
```

### Use searchable names
 - We will read more code than we will ever write. It is important that our code is readable and searchable.

**Bad:**
```javascript
// What the heck is 525600 for?
for (var i = 0; i < 525600; i++) {
  runCronJob();
}
```

**Good**:
```javascript
// Declare them as capitalized `var` globals.
var MINUTES_IN_A_YEAR = 525600;
for (var i = 0; i < MINUTES_IN_A_YEAR; i++) {
  runCronJob();
}
```

### Use explanatory variables

**Bad:**
```javascript
let cityStateRegex = /^(.+)[,\\s]+(.+?)\s*(\d{5})?$/;
saveCityState(cityStateRegex.match(cityStateRegex)[1], cityStateRegex.match(cityStateRegex)[2]);
```

**Good**:
```javascript
let cityStateRegex = /^(.+)[,\\s]+(.+?)\s*(\d{5})?$/;
let match = cityStateRegex.match(cityStateRegex)
let city = match[1];
let state = match[2];
saveCityState(city, state);
```

### Avoid mental mapping
 - explicit is always better than implicit.

**Bad:**
```javascript
var locations = ['Austin', 'New York', 'San Francisco'];
locations.forEach((l) => {
  doStuff();
  doSomeOtherStuff();
  ...
  ...
  ...
  // Wait, what is `l` for again?
  dispatch(l);
});
```

**Good**:
```javascript
var locations = ['Austin', 'New York', 'San Francisco'];
locations.forEach((location) => {
  doStuff();
  doSomeOtherStuff();
  ...
  ...
  ...
  dispatch(location);
});
```

### Don't add unneeded context

**Bad:**
```javascript
var Car = {
  carMake: 'Honda',
  carModel: 'Accord',
  carColor: 'Blue'
};

function paintCar(car) {
  car.carColor = 'Red';
}
```

**Good**:
```javascript
var Car = {
  make: 'Honda',
  model: 'Accord',
  color: 'Blue'
};

function paintCar(car) {
  car.color = 'Red';
}
```

### Short-circuiting is cleaner than conditionals: Using ternary expressions

**Bad:**
```javascript
function createMicrobrewery(name) {
  var breweryName;
  if (name) {
    breweryName = name;
  } else {
    breweryName = 'Hipster Brew Co.';
  }
}
```

**Good**:
```javascript
function createMicrobrewery(name) {
  var breweryName = name || 'Hipster Brew Co.'
}
```

## Functions

### Function parameters, 2 or less ideally
 - Limiting the amount of function parameters is important because it makes testing your function easier. Having more than 3 leads to a combinatorial explosion where you have to test tons of different cases with each separate argument. Since JavaScript allows us to make objects on the fly, use a object if you find yourself needing lots of arguments. Usually, if you have more than 2 arguments, your function is trying to do too much.

### Functions should do 1 thing
 - When functions do more than 1 thing, they are harder to compose, test, and reason about. When you can isolate a function to just one action, they can be refactored easily and your code will read much cleaner.

**Bad:**
```javascript
function emailClients(clients) {
  clients.forEach(client => {
    let clientRecord = database.lookup(client);
    if (clientRecord.isActive()) {
      email(client);
    }
  });
}
```

**Good**:
```javascript
function emailClients(clients) {
  clients.forEach(client => {
    emailClientIfNeeded(client);
  });
}

function emailClientIfNeeded(client) {
  if (isClientActive(client)) {
    email(client);
  }
}

function isClientActive(client) {
  let clientRecord = database.lookup(client);
  return clientRecord.isActive();
}
```

### Function names should say what they do

**Bad:**
```javascript
function dateAdd(date, month) {
  // ...
}

let date = new Date();

// It's hard to to tell from the function name what is added
dateAdd(date, 1);
```

**Good**:
```javascript
function dateAddMonth(date, month) {
  // ...
}

let date = new Date();
dateAddMonth(date, 1);
```

### Functions should only be one level of abstraction
 - When you have more than one level of abstraction your function is usually doing too much. Splitting up functions leads to reusability and easier testing.

### Use default arguments instead of short circuiting
### Set default objects with Object.assign instead of short circuiting
### Don't use flags as function parameters.
 - Flags tell the user that this function does more than 1 thing. Functions should do 1 thing. Split your functions if they are following different code paths based on a boolean.

### Avoid Side Effects, and centralize them when you need them
 - A function produces a side effect if it does anything other than take a value in and return another value or values. A side effect could be writing to a file, modifying a global variable, etc. You want to centralize
 where you are performing side effects. The main point is to avoid common pitfalls like sharing state between objects without any structure, using mutable data types that can be written to by anything, and not centralizing where your side effects occur.

### Don't write to global functions
 - Polluting globals is bad practice because you could experience a collision with another dependency.

### Favor functional programming over imperative programming
 - Functional programming produces code that is cleaner and easier to test.

### Encapsulate conditionals
 - Wrap them in functions

### Avoid negative conditionals

### Avoid conditionals
 - You can use polymorphism as a substitute for conditionals in many cases. This is to abide by the clean code principle: a function should only do 1 thing.

### Don't over optimize
### Remove dead code

## Objects and Data Structures

### Use Getters and Setters
 - Using getters and setters to access data on objects is far better than simply looking for a property on an object because:
  1) When you want to do more beyond getting an object property, you don't have to look up and change every accessor in your code base.
  2) Makes adding validation simple when doing a `set`
  3) Encapsulates the internal representation
  4) Easy to add logging and error handling when getting and setting
  5) Inheriting this class, you can override default functionality
  6) You can lazy load your object's properties, let's say getting it from a server

### Make objects have private members
 - This can be accomplished through closures

## Classes

### Single Responsibility Principle
 - There should never be more than one reason for a class to change. Putting too much functionality in a class will make it difficult to integrate and give it many reasons to change. If too much functionality is in one class and you modify a piece of it, it can be difficult to understand how that will affect other dependent modules in your code base.

### Open/Closed Principle (OCP)
 - Software entities (classes, modules, functions, etc.) should be open for extension, but closed for modification. You should allow users to extend the functionality of your module without having to open the `.js` source file and manually manipulate it.

### Liskov Substitution Principle (LSP)
- "If S is a subtype of T, then objects of type T may be replaced with objects of type S without altering any of the desirable properties of the program. If you have a parent class and a child class, then the parent class and child class can be used interchangeably with correct results.

### Interface Segregation Principle
- Clients should not be forced to depend upon interfaces that they do not use. Interfaces are implicit contracts in JavaScript.

### Dependency Inversion Principle
 1. High-level modules should not depend on low-level modules. Both should depend on abstractions.
 2. Abstractions should not depend on details. Details should depend on abstractions.

 - A huge benefit of this principle is that it reduces coupling between modules. Coupling is a bad development pattern because it makes your code hard to refactor.

### Prefer ES6 classes over ES5 Pseudoclassical Pattern

### Prefer composition over inheritance

There are some situations where inheritance makes more sense:
 1. Your inheritance represents an "is-a" relationship and not a "has-a" relationship (Animal -> Human vs. User -> User Details)
 2. You can reuse code from the base classes
 3. You want to make global changes to a derived class by changing a base class.

## Testing

Testing is more important than shipping. Deciding on what constitutes adequate coverage is up to your team, but having 100% coverage (all statements and branches) is how you achieve high confidence. In addition to needing a great testing framework, you need a good coverage tool.

### Single concept per test

## Concurrency

### Prefer Promises over callbacks

## Formatting

Formatting is subjective. The goal is not to argue, but to pick a standard and be consistent.

### Use consistent capitalization

### Function callers and callees should be close
 - If a function calls another, keep those functions vertically close in the source file. Ideally, keep the caller right above the callee. We tend to read code top-to-bottom.

## Comments

### Only comment things that have business logic complexity.
 - Comments are an apology, not a requirement. Good code *mostly* documents itself.

### Don't leave commented out code in your codebase.

### Don't have journal comments.

### Avoid positional markers
 - They usually just add noise. Let the functions and variable names along with the proper indentation and formatting give the visual structure to your code.

### Avoid legal comments in source files
 - That's what your `LICENSE` file at the top of your source tree is for.