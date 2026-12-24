# Week 2 — Strings and StringBuilder

## Learning objectives

- Explain String immutability.
- Distinguish String operations from mutable StringBuilder operations.

## Key concepts

- `String` objects are immutable.
- Methods return results; they do not change the original String.
- `StringBuilder` supports mutable construction of text.

## Detailed notes

- A String may be pictured as a sequence of characters, but Java Strings also provide methods such as trimming and splitting.
- Calling `trim()` returns a String with leading and trailing whitespace removed. Keep that result by assigning it, for example `name = name.trim()`.
- Concatenation creates a result; it does not mutate an existing String.
- The lecture introduces `StringBuilder` as an alternative when constructing a mutable character sequence and notes that it has some familiar methods.
- The transcript briefly mentions the string pool but does not explain all interning rules. Do not infer identity behavior for arbitrary String expressions from that discussion.

## Equations and units

Not applicable.

## Worked examples

If `name` contains surrounding whitespace, `name.trim()` returns the trimmed result. To use it later, assign the returned value; calling the method alone does not modify the original String.

## Diagrams

Not required for this topic.

## Common mistakes / assumptions

- String methods do not mutate the original String.
- Do not assume `StringBuilder` is itself a String; convert/use the appropriate result when a String is required.
- The source does not preserve the complete string-pool rules.

## Quick revision summary

Strings are immutable; `StringBuilder` is mutable. Store the return value of String transformations.

## Self-test questions

1. Why does calling `trim()` not change the original String?
2. When might the lecture's StringBuilder approach be useful?
3. What does the supplied transcript not establish about string-pool identity?

## Sources

Summarized from the Week 2 strings and StringBuilder transcripts. Original `.vtt` files were removed as requested.
