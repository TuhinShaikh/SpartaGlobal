# Week 2 — equals and hashCode

## Learning objectives

- Distinguish reference identity from value equality.
- State the equality/hash-code contract.

## Key concepts

- `==` on references tests whether both references identify the same object.
- `Object.equals()` has identity semantics by default.
- Equal objects must have equal hash codes; equal hash codes do not prove equality.

## Detailed notes

- The lecture compares two separately constructed member objects with the same field values to a third reference pointing to one of them.
- Override `equals()` when the class should define value-based equality.
- Choose the fields used for equality according to the class's intended notion of identity.
- If `equals()` is overridden, override `hashCode()` consistently. This matters when instances are used in hash-based collections.
- Hash codes are finite; collisions can occur. Therefore, equal hash codes do not imply that two objects are equal.

## Equations and units

Contract:

```text
a.equals(b) == true  =>  a.hashCode() == b.hashCode()
```

The converse does not hold.

## Worked examples

Two separately created `Member` objects can have matching names and dates but different references. A value-based `equals()` may consider them equal if those fields define equality; their `hashCode()` must then match.

## Diagrams

Not required for this topic.

## Common mistakes / assumptions

- `==` does not compare the fields of arbitrary objects.
- Do not override `equals()` without a compatible `hashCode()`.
- A hash collision is possible.

## Quick revision summary

Use reference identity when asking whether two variables point to the same object; use a well-defined `equals()` for value equality, with a matching `hashCode()`.

## Self-test questions

1. What does `==` compare for reference variables?
2. What must be true when two objects are equal according to `equals()`?
3. Can two unequal objects have the same hash code?

## Sources

Summarized from the Week 2 `Object`, `equals()`, and `hashCode()` lecture. Its transcript was removed as requested.
