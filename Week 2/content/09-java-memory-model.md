# Java Memory Model

The class used a simplified picture of the **stack** and **heap**:

- A primitive variable holds its value.
- A reference variable points to an object.
- Assigning one reference to another copies the reference, not the whole object. Both variables can point to the same object.
- `null` means a reference points to no object.
- Method calls add stack frames; returning unwinds them.
- An object that can no longer be reached becomes eligible for garbage collection, but it is not necessarily removed immediately.

![Simplified stack and heap](figures/stack-heap.svg)

This is a teaching model, not a promise about the JVM's exact physical storage for every variable or optimization.

*Source: Week 2 Java memory class material and the brief stack/reference note.*
