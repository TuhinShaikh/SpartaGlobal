# Week 2 — Java Memory Model

## Learning objectives

- Explain the class demonstration's simplified stack/heap and reference model.
- Describe what happens when reference variables are assigned or become unreachable.

## Key concepts

- A primitive variable contains a primitive value in the lecture's model.
- A reference variable refers to an object.
- Multiple references can point to the same object.
- Unreachable objects can later be reclaimed; collection is not necessarily immediate.

## Detailed notes

- The classroom diagram represents active method calls as stack frames and objects/arrays as heap data.
- Assigning one reference variable to another copies the reference; both variables may now refer to the same object.
- `null` means a reference does not refer to an object.
- Returning from methods unwinds their stack frames.
- When no live reference can reach an object, it becomes eligible for garbage collection. It is not necessarily deleted at that instant.
- The lecture describes a string pool as a special area in its teaching diagram.
- **Qualification:** this is a simplified teaching model, not a guarantee of exact physical JVM storage for every variable or optimization. The Java language does not require this precise stack/heap layout.

## Equations and units

Not applicable.

## Worked examples

If `first` refers to an object and `second = first`, both variables refer to the same object in the lecture's model. Updating that object's mutable state through either reference is visible through the other reference.

## Diagrams

![Simplified stack and heap model](figures/stack-heap.svg)

Caption: Generated conceptual diagram based on the lecture; it is not a JVM memory-layout specification.

## Common mistakes / assumptions

- Assigning a reference does not copy the referenced object's full state.
- An object becoming unreachable does not mean garbage collection happens immediately.
- Do not treat the diagram as a complete description of JVM implementation details.

## Quick revision summary

Primitive values and references behave differently; references can be shared. Method frames unwind, while unreachable objects become eligible for later garbage collection.

## Self-test questions

1. What is copied by `second = first` in the reference example?
2. What does `null` mean?
3. When can an object become eligible for garbage collection?
4. Why is the course diagram called simplified?

## Sources

Summarized from the Week 2 Java memory lecture and the handwritten stack/reference note. Original transcript and source note were removed as requested.
