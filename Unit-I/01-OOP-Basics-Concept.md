# Unit I: Concepts and Basics of C++ and OOP

[← Back to README](../README.md) | [Practice Questions](./01-OOP-Basics-Practice.md)

## Learning Objectives
- Distinguish procedural and object-oriented programming.
- Explain classes, objects, access control, structures, unions, and enumerations.
- Use input/output streams and I/O manipulators.

## OOP Concepts
A **class** is a user-defined blueprint containing data members and member functions. An **object** is an instance of a class. Encapsulation bundles data and operations, inheritance reuses and extends behavior, polymorphism lets one interface represent multiple implementations, and abstraction hides implementation details.

```cpp
#include <iostream>
using namespace std;

class Student {
private:
    string name;
    int marks;
public:
    void setData(string n, int m) { name = n; marks = m; }
    void display() const { cout << name << " " << marks << endl; }
};

int main() {
    Student s;
    s.setData("Asha", 92);
    s.display();
}
```

Structures have public access by default; classes have private access by default. Unions store their members in the same memory location. Enumerations assign names to integer constants.

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

enum class Day { Mon, Tue, Wed };
union Number { int i; float f; };

int main() {
    Day d = Day::Wed;
    Number n;
    n.i = 65;
    cout << hex << showbase << n.i << '\n';
    cout << setw(10) << setfill('*') << "END" << endl;
}
```

## Viva Questions
1. **What is OOP?** Programming around objects that combine data and behavior.
2. **What is the difference between a class and an object?** A class is a type; an object is an instance.
3. **What are the four main pillars of OOP?** Encapsulation, inheritance, polymorphism, and abstraction.
4. **What is encapsulation?** Binding data and functions that operate on it, usually using access specifiers.
5. **What are access specifiers?** `private`, `protected`, and `public`.
6. **What is the default access in a class?** `private`.
7. **What is the default access in a struct?** `public`.
8. **When should a union be used?** When different representations should share memory, but only one is valid at a time.
9. **What is an enumeration?** A named set of integral constants.
10. **What is abstraction?** Showing essential behavior while hiding implementation details.
11. **What is `cout`?** An object of the standard output stream.
12. **What is `cin`?** An object of the standard input stream.
