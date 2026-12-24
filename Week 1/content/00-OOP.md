# OOP

Object-oriented programming (OOP) is useful when a program has things with **state** (data) and **behaviour** (what they do). A class describes a kind of thing; an object is one instance of it.

## The four ideas

- **Encapsulation:** keep fields private and provide methods for the behaviour callers need.
- **Abstraction:** show the useful operations and hide implementation detail.
- **Inheritance:** make a specialized class from a more general class.
- **Polymorphism:** work with different object types through one shared type; each object can provide its own implementation.

## A small example

Save this as `OopDemo.java` if you want to try it in your own Java project. `OopDemo` is the only public class; the other two classes are in the same file for this compact example.

```java
import java.util.ArrayList;
import java.util.List;

class Member {
    private final String firstName; // Private fields keep the object's data controlled here.
    private final String lastName;

    Member(String firstName, String lastName) {
        if (firstName == null || firstName.isBlank()) {
            throw new IllegalArgumentException("First name is required");
        }
        if (lastName == null || lastName.isBlank()) {
            throw new IllegalArgumentException("Last name is required");
        }

        this.firstName = firstName; // "this" means the field belonging to this object.
        this.lastName = lastName;
    }

    String getFullName() {
        return firstName + " " + lastName; // Callers get useful behaviour, not direct field access.
    }

    String describe() {
        return getFullName(); // Subclasses can provide a more specific description.
    }
}

class BaseballMember extends Member {
    private final String position;

    BaseballMember(String firstName, String lastName, String position) {
        super(firstName, lastName); // Initialize the Member part first.
        if (position == null || position.isBlank()) {
            throw new IllegalArgumentException("Position is required");
        }
        this.position = position;
    }

    @Override
    String describe() {
        return super.describe() + " - " + position; // Add baseball-specific detail.
    }
}

public class OopDemo {
    public static void main(String[] args) {
        List<Member> members = new ArrayList<>();
        members.add(new Member("Asha", "Khan"));
        members.add(new BaseballMember("Sam", "Lee", "Pitcher"));

        for (Member member : members) {
            // Java calls the describe() version for the object's actual class.
            System.out.println(member.describe());
        }
    }
}
```

`BaseballMember` **is a** `Member`, so it can go into a `List<Member>`. The loop only needs to know that every item is a `Member`; the overridden `describe()` method supplies the right output for each object. This is polymorphism.

Invalid constructor input throws `IllegalArgumentException`. In a project, write a unit test for valid input and for each invalid-input rule.

## When OOP helps

- The program models several kinds of thing, each with its own data and behaviour.
- Objects need to keep their state consistent.
- Several related types share a contract, but behave differently.

## When to keep it simpler

- A one-off calculation with no meaningful state may just need a method.
- Do not make a class for every noun in a description.
- Do not use inheritance only to reuse a few lines. Use it when the subclass really is a kind of the parent and can be used wherever the parent is expected.
- If types share behaviour but are not the same kind of thing, an interface may fit better than a superclass.

## Abstract classes and interfaces

- An **abstract class** cannot be instantiated directly. It can hold shared fields and implemented methods; a concrete subclass must implement its inherited abstract methods.
- An **interface** describes operations a class agrees to provide. A class can implement multiple interfaces but has one direct superclass.
- Use an abstract class when related classes share state or implementation. Use an interface for a behaviour shared by different kinds of class.

## Equality and collections

- `==` on object references checks whether two variables point to the same object.
- By default, `Object.equals()` has identity behaviour. Override `equals()` when the class needs value-based equality.
- If `equals()` is overridden, override `hashCode()` too: equal objects must have equal hash codes. The reverse is not guaranteed; collisions can happen.
- A collection typed to a parent, such as `List<Member>`, can hold that type and its subclasses.

![Four OOP pillars](figures/oop-pillars.svg)

![Member and BaseballMember class relationship](figures/oop-inheritance.svg)

![Polymorphic method call](figures/oop-polymorphism.svg)

![Quick check for choosing an OOP design](figures/oop-design-check.svg)

## For the Java exercise

1. Pick a small scenario, such as a zoo, club, shop, or game.
2. Write down what each object knows (fields) and does (methods).
3. Use inheritance for a real “is a” relationship and show polymorphism by calling an overridden method through the parent type.
4. Reject invalid method input with an appropriate exception.
5. Unit-test the behaviours, including invalid input. Keep the demo runnable from `main`; no console prompts are needed.
6. Add a README with the project overview, a class diagram (UML or Mermaid), run instructions, and a short “next steps” list.

## Quick reminder

Start with the behaviour and data you need. Add classes where they make that behaviour clearer; use inheritance only when the relationship is genuine.
