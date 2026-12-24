# Week 2 — Java Operators and Control Flow

## Learning objectives

- Evaluate the operator and loop examples discussed in class.
- Choose between conditional statements and loop forms based on their behavior.

## Key concepts

- Brackets group expressions; integer division discards a fractional part.
- `%` returns a remainder.
- `if`, `switch`, and ternary expressions select control paths.
- Loop conditions and updates must work together to terminate.

## Detailed notes

- Multiplication, division, and remainder take precedence over addition and subtraction; parentheses make grouping explicit.
- A remainder comparison such as `n % 2 == 0` is a boolean condition. A remainder alone is numeric.
- Prefix and postfix increment both change a variable, but the expression value differs.
- `if`/`else` is suited to ranges and conditions; `switch` selects among cases; a ternary expression returns one of two values.
- A `for` loop collects initialization, condition, and update. Use enhanced `for` to visit values when an index is unnecessary.
- `while` checks before running the body, while `do`/`while` checks after it.
- The course examples discuss BODMAS/order of operations, remainders, increment operators, and iterating over values.

## Equations and units

No physical units. Examples of Java expressions:

```java
n % 2 == 0
condition ? valueIfTrue : valueIfFalse
```

## Worked examples

The supplied control-flow exercise defines ticket categories with inclusive thresholds: ages `5–12` are Child, `13–17` Student, `18–59` Standard, and `60+` OAP; below `5` is Free. Tests check values on both sides of thresholds such as `12/13`, `17/18`, and `59/60`.

The supplied switch exercise maps levels `4 -> 20`, `3` or `2 -> 50`, `1 -> 100`, and `0 -> 200`; its default branch returns `0`. The source does not assign a broader real-world meaning to that default.

The test-first operator exercise requires squaring an integer, adding `101`, dividing by `7`, and subtracting `4`, returning a `double`. Its tests give `0 -> 10.429` and `10 -> 24.714` with tolerance `0.001`; preserve the stated order and floating-point result.

The `sumEvenFive` exercise sums values from `1` through `n` inclusive that are divisible by 2 or 5. Supplied tests include `9 -> 25`, `10 -> 35`, `22 -> 152`, and a negative input returning `0`.

## Diagrams

![Condition and loop selection overview](figures/control-flow.svg)

Caption: Generated summary of the conditional and iterative constructs discussed in the course.

## Common mistakes / assumptions

- Integer division is not floating-point division.
- A postfix increment expression yields the old value, even though the variable is incremented afterward.
- Forgetting the loop update can make the condition stay true indefinitely.
- Nested ternaries can obscure the decision logic.

## Quick revision summary

Understand expression order, select the clearest decision construct, and verify both a loop's stopping condition and update.

## Self-test questions

1. What does `%` return?
2. Which loop tests its condition after the body?
3. What must be true of a loop update?
4. Which age boundary maps to Standard in the supplied ticket exercise?

## Sources

Summarized from the Week 2 operator/control-flow transcripts and the supplied control-flow lab. Original transcripts and code files were removed as requested.
