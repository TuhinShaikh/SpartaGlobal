# Week 1 — Object-Oriented Programming

## Learning objectives

- Define the four OOP pillars without conflating them.
- Explain the relationship between a class, an object, and an interface.

## Key concepts

- **Abstraction:** expose essential operations and hide irrelevant detail.
- **Encapsulation:** control access to an object's state.
- **Inheritance:** specialize or reuse behavior through a superclass and subclass.
- **Polymorphism:** use different concrete objects through a shared type.

## Detailed notes

### Classes and objects

A class defines a type's state and behavior. An object is an instance of that class.

### The four pillars

| Pillar | Focus |
|---|---|
| Abstraction | Which details and operations are exposed |
| Encapsulation | How state is protected and accessed |
| Inheritance | How a subclass reuses or extends a superclass |
| Polymorphism | How different implementations are used through a shared type |

### Abstract classes and interfaces

- An abstract class cannot be instantiated directly. It can contain fields, constructors, implemented methods, and abstract methods.
- A concrete subclass must implement inherited abstract methods.
- An interface specifies behavior that implementing classes provide. A class can implement multiple interfaces.
- Use an abstract class when related classes need shared state or implementation; use an interface to express behavior shared across potentially unrelated classes.

## Equations and units

Not applicable; this topic defines software design concepts.

## Worked examples

The supplied member example has a `Member` superclass and a `BaseballMember` subclass. The subclass adds a position and reuses superclass behavior. The fuller code example appears in the Week 2 OOP lecture notes.

## Diagrams

![Four OOP pillars](figures/oop-pillars.svg)

Caption: A generated study diagram distinguishing the four concepts described in the course notes.

## Common mistakes / assumptions

- Abstraction and encapsulation are related but not interchangeable.
- Inheritance is not the same as polymorphism: inheritance defines a type relationship; polymorphism describes using concrete instances through a shared type.
- An abstract class does not have to declare an abstract method.

## Quick revision summary

Remember the different question each pillar answers: what to expose, how to control state, how types relate, and how shared types can dispatch to different implementations.

## Self-test questions

1. Which pillar is primarily about controlling access to state?
2. How is an interface different from an abstract class?
3. What does polymorphism allow a caller to do?

## Sources

Summarized from the original Week 1 notes and the supplied member/subclass code example. Original source files were removed from this workspace as requested.
