# Week 2 — Java Exceptions

## Learning objectives

- Describe the Java throwable hierarchy shown in class.
- Distinguish checked from unchecked exceptions.
- Explain propagation, handling, and stack traces.

## Key concepts

- `Throwable` branches into `Error` and `Exception`.
- `RuntimeException` and its subclasses are unchecked.
- Checked exceptions must be caught or declared.

## Detailed notes

- The lecture characterizes `Error` conditions as generally not recoverable by application code. Exceptions may be handled or used to signal a problem.
- A checked exception must be caught or declared by a method. Unchecked exceptions have no such compiler requirement.
- The transcript briefly reverses its checked/runtime explanation, then corrects itself. These notes use the later clarification and the Java hierarchy shown.
- An exception propagates to the caller if the current method does not handle it. If it reaches the top of the call chain unhandled, the program terminates abnormally.
- A stack trace shows where an exception was raised and the chain of calls that led there. Exception information includes a message, cause, and stack trace.
- Handle exceptions where meaningful recovery or reporting is possible. The lecture warns against catching `NullPointerException` indiscriminately.
- The code-along uses `IllegalArgumentException` for invalid input and demonstrates testing an exception. Captions mention time values `-1` and `24`, but do not preserve the complete method contract.

## Equations and units

Not applicable.

## Worked examples

For an input-validation method, tests can assert that an invalid value produces the specified exception. Use the expected exception type; do not make a test pass for any arbitrary failure.

## Diagrams

![Java throwable hierarchy](figures/exception-hierarchy.svg)

Caption: Generated study diagram of the hierarchy and checked/unchecked distinction described in the lecture.

## Common mistakes / assumptions

- Checked and unchecked are compiler-handling categories, not synonyms for serious and harmless.
- Do not catch every exception if the code cannot respond meaningfully.
- The transcript does not fully preserve the time-validation code, so its example values are not a general time rule.

## Quick revision summary

Exceptions propagate through calls until handled. Checked exceptions require catch-or-declare; unchecked exceptions do not. Use stack traces to locate the failure and its call path.

## Self-test questions

1. Which classes are shown directly below `Throwable`?
2. What is the compiler requirement for checked exceptions?
3. What does a stack trace tell you?
4. Why is catching every `NullPointerException` usually not a useful strategy?

## Sources

Summarized from the Week 2 exception lecture. Its transcript source was removed as requested.
