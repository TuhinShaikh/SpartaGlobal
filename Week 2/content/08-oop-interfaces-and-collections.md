# OOP, Interfaces, and Collections

## Inheritance and constructors

In the member example, `BaseballMember` extends `Member`. Its constructor calls `super(...)`, it adds a `position`, and it overrides `toString()` while reusing the superclass version.

The fields in `Member` are private; the subclass uses the public methods instead of reaching into those fields directly.

## Polymorphism in a list

An `ArrayList<Member>` can hold both `Member` and subclass objects such as `BaseballMember`. The loop can use a `Member` reference for each item; an overridden method runs the version belonging to the actual object.

## Interfaces

An interface is a shared set of operations. Different classes can implement the same interface, and code can use them through that shared type. A class can implement multiple interfaces but has one direct superclass.

Use an abstract class when related classes share state or implementation. Use an interface to describe behaviour that different classes can provide.

![Four OOP pillars](../../Week%201/content/figures/oop-pillars.svg)

*Source: Week 2 OOP class material; the Week 1 diagram is a short reminder of the four pillars.*
