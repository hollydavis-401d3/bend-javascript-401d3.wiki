Functional Programming
- seek to write functions that have no side effects meaning that the function results in the same outcome each time (the output doesn't mutate)
- higher order functions allow for passing other functions as arguments

Inheritance and Classes
- prototype-based inheritance means that an object's properties and methods are able to be shared
- classes are a cleaner way of using inheritance and "extends" allows for the sharing of the properties and methods of a different class to be then available to the current class you are declaring (e.g. "class Thing2 extends Thing1" will make Thing1's properties and methods available to Thing2)

Error Handling
- in addition to JavaScript's error messages you can define your own which makes it easier to target specific issues quickly
- best practice for custom error messages is that it should include a timestamp, error description, error cause, and severity level, and should follow a consistent format
- it's also important to put in catch's to handle if an error happens so that a program can continue running otherwise even if it encounters an error