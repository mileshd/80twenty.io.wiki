## Design Pattern

A design pattern is a reusable solution that can be applied to commonly occurring problems in software design.

Design patterns have three main benefits:

1. Patterns are proven solutions. They provide solid approaches to solving issues in software development using proven techniques that reflect the experience and insights the developers that helped define them bring to the pattern.

2. Patterns can be easily reused. A pattern usually reflects an out of the box solution that can be adapted to suit our own needs. This feature makes them quite robust.

3. Patterns can be expressive. When we look at a pattern there's generally a set structure and vocabulary to the solution presented that can help express rather large solutions quite elegantly.

A pattern is initially presented in the form of a rule that establishes a relationship between:
- A context: defines the problem
- A system of forces that arises in that context
- A configuration that allows these forces to resolve themselves in context

The form is the solution to the problem, the context defines the problem.

### Anti-Patterns

An anti-pattern is a bad design that is worthy of documenting.

Examples include: 
- Polluting the global namespace with global variables
- Modifying the `Object` class prototype
- The use of `document.write`

## Creational Design Patterns

Focus on handling object creation mechanisms where objects are created in a manner suitable for the situation in which we're working. The basic approach to object creation might otherwise lead to added complexity in a project whilst these patterns aim to solve this problem by controlling the creation process.

### Constructor

Object constructors are used to create specific types of objects - both preparing the object for use and accepting arguments which a constructor can use to set the values of member properties and methods when the object is first created.

Calling a function with the `new` keyword returns a new object. We can set values on properties of the constructor function's `prototype` property that will be set in the object's prototype chain.

```
// Definition
function Car(model, year, miles) {
  this.model = model;
  this.year = year;
  this.miles = miles;
}

Car.prototpye.toString = function () {
  return this.model + ' has been driven ' + this.miles + ' miles';
};

// Usage
var civic = new Car("Honda Civic", 2009, 20000);
console.log(civic.toString()); // Honda Civic has been driven 20000 miles
```

### Module

Provides both private and public encapsulation of variables and methods, thus shielding parts from the global scope. What this results in is a reduction in the likelihood of our function names conflicting with other functions defined in additional scripts on the page.

The module pattern encapsulates "privacy", state and organization using closures. The pattern is similar to the IIFE (Immediately invoked function expression) except that an object is returned rather than a function.

In our example, the `counter` variable is fully shielded from our global scope just like a private variable.

```
// Definition
var testModule = (function () {
  var counter = 0;

  return {
    incrementCounter: function () {
      return counter += 1;
    },

    resetCounter: function () {
      counter = 0;
    }
  }
}());

// Usage
testModule.incrementCounter(); //1
testModule.resetCounter(); //0
```

Disadvantages of Module pattern include:
- We access both public and private members differently, when we wish to change visibility, we actually have to make changes to each place the member was used. It's worth remembering that privates are not as flexible as they may initially appear.
- We can't access private members in methods that are added to the object at a later point.
- The inability to create automated unit tests for private members and the additional complexity when bugs require hot fixes.

### Revealing Module Pattern

Came about from frustration that you need to repeat the name of the main object when we want to call on public methods or access public variables from a module object, and the requirement of the module pattern for having to switch to object literal notation for things he wished to make public.

```
var myRevealingModule = (function () {
  var privateVar = 'Ben';
  var publicVar = 'Hey There';

  function privateFunction() {
    console.log('Name: ' + privateVar);
  }

  function publicSetName(name) {
    privateVar = name;
  }

  function publicGetName() {
    privateFunction();
  }

  // Reveal public pointers to 
  // private functions and properties
  return {
    setName: publicSetName,
    greeting: publicVar,
    getName: publicGetName,
  }
}());
```

### Advantages
- This pattern allows the syntax of our scripts to be more consistent. It also makes it more clear which functions and variables may be accessed publicly which eases readability.

### Disadvantages
- If a private function refers to a public function, that public function can't be overridden if a patch is necessary. This is because the private function will continue to refer to the private implementation and the pattern doesn't apply to public members, only to functions. As a result, modules created with the Revealing Module Pattern may be more fragile than those created with the original Module pattern, so care should be taken during usage.

### Factory

### Prototype

### Singleton

Restricts instantiation of a class to a single object. It creates a new instance of the class if one doesn't exist, and in the event of an instance already existing, it simply returns a reference to that object. In JavaScript, Singletons serve as a shared resource namespace which isolate implementation code from the global namespace so as to provide a single point of access for functions.

```
var mySingleton = (function () {
  //stores a reference to the Singleton
  var instance;

  function init() {
    // Singleton
 
    // Private methods and variables
    function privateMethod() {
      console.log('I am private');
    }
    
    var privateVariable = 'Im also private';
    
    var privateRandomNumber = Math.random();

    return {
      // Public methods and variables
      publicMethod: function () {
        console.log('The public can see me!');
      },
      publicProperty: 'I am also public',
      getRandomNumber: function () {
        return privateRandomNumber;
      }
    };
  };

  return {
    getInstance: function () {
      if (!instance) {
        instance = init();
      }
      
      return instance;
    }
  };
}());

// Usage
var singleA = mySingleton.getInstance();
var singleB = mySingleton.getInstance();
console.log(singleA.getRandomNumber() === singleB.getRandomNumber());
```

### Applicability
- There must be exactly one instance of a class, and it must be accessible to clients from a well-known access point.
- When the sole instance should be extensible by subclassing, and clients should be able to use an extended instance without modifying their code.

Whilst the singleton has valid uses, often when we find ourselves needing it in JavaScript it's a sing that we may need to re-evaluate our design. They're often an indication that modules in a system are either tightly coupled or that logic is overly spread across multiple parts of a codebase. Further, singletons can be more difficult to test due to issues ranging from hidden dependencies, the difficulty in creating multiple instances, difficulty stubbing dependencies and so on.

## Structural Design Patterns

Concerned with object composition and typically identify simple ways to realize relationships between different objects. This helps ensure that when one part of a system changes, the entire structure of the system doesn't need to do the same. They also assist in recasting parts of the system which don't fit a particular purpose into those that do.

### Decorator

### Facade

### Flyweight

### Adapter

### Proxy

## Behavioral Design Patterns

Focus on improving or streamlining the communication between disparate objects in a system.

### Iterator

### Observer

An object (known as a subject) maintains a list of objects depending on it (observers), automatically notifying them of any changes to state. When a subject needs to notify observers about something interesting happening, it broadcasts a notification to the observers (which can include specific data related to the topic of the notification). When we no longer wish for a particular observer to be notified of changes by the subject they are registered with, the subject can remove them from the list of observers.

#### Components
- Subject: maintains a list of observers, facilitates adding or removing observers.
- Observer: provides a update interface for objects that need to be notified of a Subject's changes of state.
- ConcreteSubject: broadcasts notifications to observers on changes of state, stores the state of ConcreteObservers.
- ConcreteObserver: stores a reference to the ConcreteSubject, implements an update interface for the Observer to ensure state is consistent with the Subject's.

```
function ObserverList() {
  this.observerList = [];
}

ObserverList.prototype.add = function add(obj) {
  return this.observerList.push(obj);
};

ObserverList.prototype.count = function count() {
  return this.observerList.length;
};

ObserverList.prototype.get = function get(index) {
  if (index > -1 && index < this.observerList.length) {
    return this.observerList[index];
  }
};

ObserverList.prototype.indexOf = function indexOf(obj, startIndex) {
  var i = startIndex;

  while (i < this.observerList.length) {
    if (this.observerList[i] === obj) {
      return i;
    }
    i += 1;
  }

  return -1;
};

ObserverList.prototype.removeAt = function removeAt(index) {
  this.observerList.splice(index, 1);
};
```

```
function Subject() {
  this.observers = new ObserverList();
}

Subject.prototype.addObserver = function addObserver(observer) {
  this.observers.add(observer);
}

Subject.prototype.removeObserver = function removeObserver(observer) {
  this.observers.removeAt(this.observers.indexOf(observer, 0));
};

Subject.prototype.notify = function notify(context) {
  var observerCount = this.observers.count();

  for (var i=0; i < observerCount; i++) {
    this.observers.get(i).update(context);
  }
};
```
### Mediator

### Visitor
