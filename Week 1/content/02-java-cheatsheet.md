# Week 1 — Java Cheat Sheet

## Learning objectives

- Recall the Java expressions and control-flow forms covered in the supplied notes.
- Recognize the main loop forms and their stopping-condition differences.

## Key concepts

| Need | Syntax / reminder |
|---|---|
| Conditional value | `condition ? valueIfTrue : valueIfFalse` |
| Even number | `number % 2 == 0` |
| Boolean AND / OR | `&&` / `||` short-circuit |
| Counted loop | `for (initialization; condition; update)` |
| Iterate values | Enhanced `for` loop |
| Pre-test loop | `while (condition)` |
| Post-test loop | `do { ... } while (condition);` |

## Detailed notes

### Operators

- Parentheses make intended grouping clear.
- Multiplication, division, and remainder are evaluated before addition and subtraction.
- Integer division discards the fractional portion. Use a floating-point operand, such as `7.0`, when a decimal result is needed.
- `%` produces the remainder.
- `++x` evaluates to the incremented value; `x++` evaluates to the old value and increments afterward. `--` follows the same distinction.
- `&&` skips its right-hand condition when the left side is false. `||` skips its right side when the left side is true.

### Decisions

- `if`/`else` handles conditional paths.
- `switch` selects among discrete cases.
- Ternary expressions choose one of two values; avoid nesting them when that harms readability.

### Loops

- A `for` loop keeps initialisation, continuation test, and update together.
- An enhanced `for` loop is useful when each element is needed but its index is not.
- `while` tests before executing, so the body may not run.
- `do`/`while` tests afterward, so the body runs at least once.
- Make sure the loop update can reach the stopping condition. Initialise a running total before the loop.

## Equations and units

No physical units are present. Key expressions:

```java
number % 2 == 0
condition ? valueIfTrue : valueIfFalse
```

## Worked examples

The supplied forecast example uses `temp < 15 ? "It's cold" : "It's hot"`. Because the condition is strict, `15` takes the `"It's hot"` branch.

## Diagrams

See the Mermaid control-flow example in [the Week 2 Java practice note](../../Week%202/content/05-java-operators-and-control-flow.md).

## Common mistakes / assumptions

- Integer division does not retain a fractional remainder.
- Prefix and postfix increment differ in the expression's value.
- A `while` loop can run zero times; a `do`/`while` loop cannot.
- A loop with no effective update may not terminate.

## Quick revision summary

Use explicit grouping, understand the value and type of each expression, and pick a loop whose condition and update are easy to verify.

## Self-test questions

1. What is the difference between `++x` and `x++` in an expression?
2. Which loop guarantees at least one iteration?
3. What happens when integer division discards a fractional part?
4. Which part of a ternary expression is selected when its condition is false?

## Sources

Summarized from the original Week 1 Java notes. The Week 2 operator and control-flow transcripts are summarized separately. Original source files were removed from this workspace as requested.
