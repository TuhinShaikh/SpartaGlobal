# Week 2 — OOP, Interfaces, and Collections

## Learning objectives

- Explain constructors, inheritance, overriding, and polymorphic calls.
- Describe how an interface and a collection type support programming to a shared contract.

## Key concepts

- A constructor initializes a new object.
- `extends` establishes a class inheritance relationship.
- `implements` declares that a class provides an interface's behavior.
- A collection typed to a superclass can hold subclass instances.

## Detailed notes

- The member example keeps fields private and provides methods for reading or changing selected state.
- `BaseballMember` extends `Member`, calls `super(...)` from its constructor, adds a `position`, and overrides `toString()` while reusing the superclass result.
- An `ArrayList<Member>` can store `Member` instances and subclass instances. Iterating through the list using the shared `Member` type lets overridden behavior vary with the concrete object.
- An interface defines operations that implementing classes provide. Different classes can implement the same interface, and code can use them through that interface type.
- A class has one direct superclass but may implement multiple interfaces.
- An abstract class is useful for related types that share state or implementation; an interface expresses a behavior contract.

## Equations and units

Not applicable.

## Worked examples

In the supplied code-along, a `BaseballMember` is added to a list declared for `Member`. The loop uses a `Member` reference and invokes `toString()`; the overridden subclass version contributes the position detail.

## Diagrams

![Four OOP pillars](../../Week%201/content/figures/oop-pillars.svg)

Caption: Week 1 diagram used as a reminder; this note focuses on the Week 2 code-along and interfaces.

## Common mistakes / assumptions

- Do not confuse an object's declared reference type with its concrete class.
- Subclasses can use accessible superclass behavior; private fields are not directly accessible from the subclass.
- A class may implement many interfaces but has only one direct superclass.

## Quick revision summary

Use a shared superclass or interface where appropriate; polymorphic calls dispatch to the behavior of the actual object.

## Self-test questions

1. What does `super(...)` do in a subclass constructor?
2. Why can a list typed as `ArrayList<Member>` contain a `BaseballMember`?
3. What is the difference between extending a class and implementing an interface?

## Sources

Summarized from the Week 2 OOP/interface transcripts and the supplied Member/BaseballMember code-along. Original transcripts and code files were removed as requested.
