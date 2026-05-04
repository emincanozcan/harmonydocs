# What are the differences between object assignment and deep/shallow copy?

Shallow copy

-   A memory space is re-created in the heap to store a new object.
-   The values of basic data types are directly copied without affecting each other.
-   The memory address of the reference type is copied. Therefore, the objects before and after the copy share the same reference type data.
-   Modifying data of a shared reference type affects all objects that point to the data.

Deep copy

-   An object is completely copied from the memory, including all its properties and nested objects.
-   A new memory space is created in the heap to store a new object, ensuring that the new object is completely independent of the original object.
-   Modifying a new object does not affect the original object, and vice versa.

Object assignment

-   When an object is assigned to a new variable, what is copied is the memory address of the object in the stack, not the data in the heap.

-   Both variables point to the same heap memory space, so modifications to one variable will affect the other, as they share the same storage space.
