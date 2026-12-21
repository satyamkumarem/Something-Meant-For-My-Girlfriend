# Differences between Structures, Unions, Enumerations and Classes

[← Unit I](../01-OOP-Basics-Concept.md) | [Practice](./05-Structures-Unions-Enums-Classes-Practice.md)

## Concept
A **structure** groups related variables and public access is the default. A **union** provides one shared memory location for its members. An **enumeration** names integral constants. A **class** groups data and functions and private access is the default.

```cpp
struct Point { int x; int y; };

union Value {
    int number;
    float decimal;
};

enum class Direction { North, South, East, West };

class Counter {
private:
    int value;
public:
    Counter() : value(0) {}
};
```

## Viva Questions
1. What is the default structure access? Public.
2. What is the default class access? Private.
3. How does union memory differ from structure memory? Union members share memory; structure members have separate storage.
4. What is an enum? A set of named integer constants.
