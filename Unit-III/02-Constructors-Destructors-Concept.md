# Unit III: Constructors and Destructors

[← Back to README](../README.md) | [Practice Questions](./02-Constructors-Destructors-Practice.md)

## Key Ideas
A constructor initializes an object and has the class name but no return type. A destructor releases resources and runs automatically when an object's lifetime ends.

```cpp
#include <iostream>
using namespace std;

class Demo {
public:
    Demo() { cout << "Default constructor\n"; }
    Demo(int x) { cout << "Parameterized constructor: " << x << '\n'; }
    Demo(const Demo& other) { cout << "Copy constructor\n"; }
    ~Demo() { cout << "Destructor\n"; }
};

int main() {
    Demo a;
    Demo b(10);
    Demo c = b;
}
```

## Viva Questions
1. **What is a constructor?** A special member function that initializes an object.
2. **Can a constructor be overloaded?** Yes.
3. **What is a default constructor?** A constructor callable with no arguments.
4. **What is a parameterized constructor?** A constructor accepting initialization values.
5. **What is a copy constructor?** A constructor that initializes an object from another object.
6. **What is the copy constructor signature?** `ClassName(const ClassName&)`.
7. **What is a destructor?** A special member function that performs cleanup.
8. **Can there be overloaded destructors?** No.
9. **Can a destructor accept parameters?** No.
10. **What is the `~` prefix used for?** It names a destructor.
11. **What is the copy elision/return optimization?** A compiler optimization that avoids unnecessary copies.
12. **Why should dynamically allocated resources have cleanup?** To prevent memory leaks.
