# Reading and Writing Data using cin and cout

[← Unit I](../01-OOP-Basics-Concept.md) | [Practice](./02-Cin-Cout-Practice.md)

## Concept
`cin` is the standard input object. `cout` is the standard output object. `>>` extracts input and `<<` inserts output.

```cpp
#include <iostream>
using namespace std;

int main() {
    int age;
    cout << "Enter age: ";
    cin >> age;
    cout << "Age: " << age;
}
```

Use `getline(cin, text)` to read a complete line, and `cerr` for error output.

## Viva Questions
1. What is `cin`? Standard input stream.
2. What is `cout`? Standard output stream.
3. What operator reads input? `>>`.
4. What operator writes output? `<<`.
5. How is a complete line read? `getline(cin, stringVariable)`.
6. What header declares `cin` and `cout`? `<iostream>`.
