# Maven and Project Structure

## `pom.xml`

The POM describes the Maven project: settings such as the Java version and the libraries it depends on.

A dependency is a library outside the Java standard library. The dependency details include a group ID and artifact ID. JUnit was added as a Maven dependency because it is not built into Java; the class material only clearly captured the group ID `org.junit.jupiter`.

After changing the POM, sync Maven in the IDE so it resolves the new dependency.

## Project folders

- Main source code, test code, and resources are kept separately.
- `target` contains generated/compiled output. It can be regenerated, so it is not the source to commit.

*Source: Week 2 Maven class material.*
