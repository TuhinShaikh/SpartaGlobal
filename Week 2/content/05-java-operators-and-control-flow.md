# Java Operators and Control Flow

## Operators

- Brackets first; multiplication, division, and remainder before addition and subtraction.
- Integer division drops the fractional part. `%` gives the remainder.
- A check like `n % 2 == 0` is true when `n` is even.
- Prefix and postfix increment both change the variable, but the expression value is different.

## Choosing a path

- `if`/`else` works well for conditions and ranges.
- `switch` selects among cases.
- A ternary expression is a compact choice between two values. Avoid nesting them if it makes the logic hard to read.

## Repeating work

- `for` keeps the start, condition, and update together.
- Enhanced `for` visits each item when the index is not needed.
- `while` checks before the body; `do`/`while` checks afterward.
- Check that the update changes the variable used by the condition, or the loop may never stop.

## Examples from the exercises

- Ticket ages: below 5 = Free; 5–12 = Child; 13–17 = Student; 18–59 = Standard; 60+ = OAP. Tests check the edges, including 12/13 and 59/60.
- Switch exercise: level 4 → 20; levels 3 and 2 → 50; 1 → 100; 0 → 200; default → 0.
- BODMAS exercise: square the input, add 101, divide by 7, then subtract 4. Return a `double`. Tests: `0 → 10.429`, `10 → 24.714` (tolerance `0.001`).
- `sumEvenFive` adds values from 1 through `n` divisible by 2 or 5. Tests include `9 → 25`, `10 → 35`, `22 → 152`; a negative input returns 0.

![Control-flow choices](figures/control-flow.svg)

*Source: Week 2 Java class material and exercises.*
