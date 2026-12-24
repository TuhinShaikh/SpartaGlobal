# Week 2 — Maven and Project Structure

## Learning objectives

- Explain what the supplied Maven `pom.xml` configures.
- Describe how Maven dependencies are resolved and how the project is organized.

## Key concepts

- `pom.xml` describes the Maven project.
- A dependency identifies an external library.
- Maven synchronisation/building resolves configured dependencies.

## Detailed notes

- The lecture's POM includes project/build configuration such as Java version settings and dependency declarations.
- A dependency is a library outside the Java standard library. The transcript names group ID and artifact ID as dependency coordinates.
- After editing the POM, synchronise Maven if the IDE has not yet recognized the changes.
- The demonstrated project has source code, tests, resources, and a POM.
- Maven's `target` directory contains generated/compiled output. It can be regenerated and should not be treated as source.
- The class adds JUnit as a dependency because it is not part of the Java standard library. The caption identifies `org.junit.jupiter` as a group ID but does not reliably preserve the complete dependency block.

## Equations and units

Not applicable.

## Worked examples

When a test library is missing, add its dependency declaration to `pom.xml`, then synchronize Maven so the dependency becomes available to the project. The exact complete XML is not reproduced because the transcript captions do not preserve it reliably.

## Diagrams

See the Git workflow in [Git and GitHub](04-git-and-github.md); this note does not add Maven lifecycle stages that were not shown in the material.

## Common mistakes / assumptions

- Editing `pom.xml` does not guarantee the IDE has refreshed its dependency model.
- Do not commit generated `target` output as if it were source.
- The source does not preserve the full JUnit dependency declaration.

## Quick revision summary

The POM is shared project configuration; Maven uses it to resolve libraries and build the project.

## Self-test questions

1. What information does `pom.xml` describe?
2. What is a dependency?
3. Why might Maven need to be synchronized after a POM edit?
4. Why is `target` different from source code?

## Sources

Summarized from the Week 2 Maven/project setup transcripts. The `.vtt` and `pom.xml` files were removed as requested.
