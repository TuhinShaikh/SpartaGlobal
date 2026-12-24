# Object-Oriented Programming

## The four pillars

| Idea | What it means |
|---|---|
| Abstraction | Show the useful operations; hide details callers do not need. |
| Encapsulation | Keep an object's state under the class's control. |
| Inheritance | A subclass reuses or extends a superclass. |
| Polymorphism | Different objects can be used through a shared type. |

These are related, but not interchangeable: abstraction is about what is exposed; encapsulation is about controlling access to state.

## Classes, objects, and types

A class defines state and behaviour. An object is one instance of a class.

- Use an abstract class when related classes share state or implementation. It cannot be instantiated directly; a concrete subclass must implement inherited abstract methods.
- Use an interface to describe behaviour that different classes can implement. A class can implement more than one interface.
- A Java class has one direct superclass.

![Four OOP pillars](figures/oop-pillars.svg)

*Diagram: Four OOP ideas from the class notes.*

*Source: Week 1 OOP notes.*
