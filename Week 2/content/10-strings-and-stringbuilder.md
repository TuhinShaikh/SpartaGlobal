# Strings and StringBuilder

## String

Strings are immutable. Calling a method does not change the original String; it returns a result.

For example, `name.trim()` returns the name with leading and trailing spaces removed. To keep it, assign the result:

```java
name = name.trim();
```

The lesson also demonstrates splitting and concatenating strings. It briefly mentions the string pool, but does not explain all of its identity/interning rules.

## StringBuilder

`StringBuilder` is mutable and can be used to build up text. The class compared it with constructing text using ordinary Strings.

*Source: Week 2 strings class material.*
