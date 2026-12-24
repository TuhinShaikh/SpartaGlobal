# Week 2 — Testing, TDD, and Refactoring

## Learning objectives

- Describe the FIRST characteristics of a good unit test from the lecture.
- Explain the red-green-refactor cycle and the purpose of automated tests.
- Select representative and boundary test cases.

## Key concepts

**FIRST** in the transcript: Fast, Isolated, Repeatable, Self-checking, Timely.

## Detailed notes

- A good unit test runs quickly and does not depend on other tests or external systems.
- It gives the same result each time and reports pass/fail automatically.
- Write tests alongside code instead of postponing them well after implementation.
- Use Arrange, Act, Assert: prepare state, invoke the behavior, and assert the result.
- Equivalence partitioning groups inputs expected to behave alike; boundary-value analysis tests near decision limits.
- TDD iterates: red (test fails), green (smallest change passes), refactor (improve structure while preserving behavior).
- Refactoring changes internal design without changing external behavior. A bug fix changes behavior.
- JUnit's exception assertion checks that the expected exception type is thrown; a test should not pass merely because any unrelated failure occurred.

## Equations and units

Not applicable.

## Worked examples

The supplied tests use parameterized cases for case-insensitive password matching (`PASSWORD`, `password`, and `paSswOrd`), even/odd values, ticket-age boundaries, and arithmetic methods. Parameterized tests reuse a test body with different inputs and expected values.

Other supplied requirements and test cases include:

- `sumNums(3, 6) -> 18`, equal endpoints `3, 3 -> 3`, and reversed endpoints `6, 3 -> 0`.
- `sumArray([7, 2, 4, 1, 9]) -> 23`; an empty array returns `0`.
- `anotherMethod(x, y)` is specified to return `x * y + 1`; tests include `(3, 4) -> 13`, `(-3, 5) -> -14`, and `(0, 5) -> 1`.
- The operator lesson's `BODMAS` tests expect `0 -> 10.429` and `10 -> 24.714`, with tolerance `0.001`.

These are requirements/test examples, not claims that the removed starter implementations were complete.

## Diagrams

```mermaid
flowchart LR
    R[Red: failing test] --> G[Green: smallest passing change]
    G --> F[Refactor: improve structure]
    F --> R
```

Caption: Generated TDD cycle based on the red-green-refactor sequence in the course notes.

## Common mistakes / assumptions

- A printout that must be manually inspected is not a self-checking test.
- Tests that depend on the current date/time may stop being repeatable.
- Test the specified behavior, not an implementation detail unless it is part of the requirement.
- Passing tests cover only the cases exercised.

## Quick revision summary

Write focused, fast, repeatable assertions; choose cases from partitions and boundaries; keep the tests passing while refactoring.

## Self-test questions

1. What does each letter in FIRST mean in the lecture?
2. Why should a unit test be isolated?
3. What are the red, green, and refactor stages?
4. How do equivalence partitioning and boundary-value analysis differ?

## Sources

Summarized from the Week 2 testing/TDD transcripts and supplied JUnit exercises. Original `.vtt` and project source files were removed as requested.
