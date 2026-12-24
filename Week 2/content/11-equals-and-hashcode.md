# equals and hashCode

`==` on object references asks whether both variables point to the same object. Two different objects can have the same field values and still be different references.

By default, `Object.equals()` has identity behaviour. Override it when the class should compare values instead. Choose fields that match the class's intended notion of equality.

If `equals()` is overridden, override `hashCode()` too:

```text
a.equals(b) == true  =>  a.hashCode() == b.hashCode()
```

The reverse is not guaranteed. Different objects can have the same hash code (a collision).

*Source: Week 2 `Object`, equals, and hashCode class material.*
