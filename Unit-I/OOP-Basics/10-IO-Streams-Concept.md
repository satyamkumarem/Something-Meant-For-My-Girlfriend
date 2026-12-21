# Features of Input/Output Streams

[← Unit I](../01-OOP-Basics-Concept.md) | [Practice](./10-IO-Streams-Practice.md)

## Concept
C++ I/O streams provide type-safe input and output through objects such as `cin`, `cout`, `cerr`, and `clog`.

`>>` and `<<` are overloaded for built-in and user-defined types. Formatting can use `iomanip` manipulators.

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    cout << fixed << setprecision(2) << 3.14159;
}
```

## Viva Questions
1. What is a stream? A sequence of bytes or characters flowing into or out of a program.
2. Name standard I/O objects. `cin`, `cout`, `cerr`, and `clog`.
3. What header supports basic streams? `<iostream>`.
4. What header supports formatting manipulators? `<iomanip>`.
5. What is a manipulator? An object or function that modifies stream formatting or behavior.
