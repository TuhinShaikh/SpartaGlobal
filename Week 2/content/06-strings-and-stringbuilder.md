# Strings and StringBuilder

## String

Strings are immutable. Calling a method does not change the original String; it returns a result.

For example, `name.trim()` returns the name with leading and trailing spaces removed. To keep it, assign the result:

```java
name = name.trim();
```

Useful String methods include `trim()` and `split()`. Java also has a string pool, but you do not need its full identity/interning rules for these basics.

## StringBuilder

`StringBuilder` is mutable and can be used to build up text, unlike an immutable String.

