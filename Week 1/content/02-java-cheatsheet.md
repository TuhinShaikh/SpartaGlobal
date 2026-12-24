# Java Cheat Sheet

## Operators

- `*`, `/`, and `%` are evaluated before `+` and `-`. Use parentheses when grouping is not obvious.
- Integer division drops the fractional part. Use a decimal operand, e.g. `7.0`, when you need a decimal result.
- `%` gives the remainder. `number % 2 == 0` is an even-number check.
- `++x` evaluates to the new value; `x++` evaluates to the old value and increments afterward. Same idea for `--`.
- `&&` and `||` short-circuit: Java skips the second condition if the result is already determined.

## Decisions

```java
if (condition) {
    // ...
} else {
    // ...
}
```

Use `switch` for a choice among cases. For a short choice between two values:

```java
condition ? valueIfTrue : valueIfFalse
```

## Loops

```java
for (int i = 0; i < limit; i++) {
    // ...
}
```

- Enhanced `for`: visit each item when you do not need its index.
- `while`: checks first; the body may run zero times.
- `do { ... } while (condition);`: checks after; the body runs at least once.
- Make sure the loop update can reach the stopping condition. Set totals to zero before adding to them.

*Source: Week 1 Java notes.*
