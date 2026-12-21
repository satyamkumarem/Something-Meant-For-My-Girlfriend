# Static Member Functions

[← Unit I](../01-OOP-Basics-Concept.md) | [Practice](./08-Static-Member-Functions-Practice.md)

## Concept
A static member function belongs to the class and can be called without an object. It has no `this` pointer and can directly access only static members.

```cpp
class Sample {
    static int count;
public:
    static int getCount() { return count; }
};
```

## Viva Questions
1. What is a static member function? A class-level function.
2. Does it have a `this` pointer? No.
3. Can it access ordinary member variables? No, unless an object is supplied.
4. How is it called? `Sample::getCount()`.
