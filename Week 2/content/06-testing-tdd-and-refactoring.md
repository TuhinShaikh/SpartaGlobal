# Testing, TDD, and Refactoring

## What makes a useful test?

The class used **FIRST**:

- **Fast** — runs quickly.
- **Isolated** — does not rely on another test or an external service.
- **Repeatable** — gives the same result each time.
- **Self-checking** — the test runner reports pass/fail.
- **Timely** — write tests alongside the code, not long after it.

Use Arrange, Act, Assert: set up the inputs, call the method, check the result. Pick representative cases from input groups and test around boundaries.

## TDD and refactoring

TDD cycle: **red** (new test fails), **green** (smallest change passes), **refactor** (improve the code while keeping the tests passing).

Refactoring changes the structure without changing what the code does. A bug fix changes behaviour.

## Exercise examples

- Case-insensitive password check: `PASSWORD`, `password`, and `paSswOrd` should match; `PASS`, `word`, `chicken`, and `""` should not.
- `sumNums(3, 6)` → 18; `sumNums(3, 3)` → 3; `sumNums(6, 3)` → 0.
- `sumArray([7, 2, 4, 1, 9])` → 23; empty array → 0.
- `anotherMethod(x, y)` is specified as `x * y + 1`; tests include `(3, 4) → 13`, `(-3, 5) → -14`, `(0, 5) → 1`.
- For an expected exception, test the expected type with JUnit's exception assertion; do not make a test pass for any unrelated failure.

These are exercise requirements and test cases, not a claim that the original starter implementations were finished.

```mermaid
flowchart LR
    R[Red: failing test] --> G[Green: smallest passing change]
    G --> F[Refactor: improve structure]
    F --> R
```

*Source: Week 2 testing class material and Java exercises.*
