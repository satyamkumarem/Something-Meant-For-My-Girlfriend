# Unit V: Compile-time and Run-time Polymorphism

[← Back to README](../README.md) | [Practice Questions](./02-Polymorphism-Practice.md)

## Key Ideas
Compile-time polymorphism includes function and operator overloading and function templates. Run-time polymorphism uses virtual functions through base-class pointers or references.

```cpp
#include <iostream>
using namespace std;

class Shape {
public:
    virtual double area() const = 0;
    virtual ~Shape() = default;
};

class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) {}
    double area() const override { return 3.14159 * radius * radius; }
};

void display(const Shape& s) { cout << s.area() << '\n'; }

int main() {
    Circle c(2);
    display(c);
}
```

## Viva Questions
1. **What is polymorphism?** One interface with multiple implementations.
2. **What is compile-time polymorphism?** Binding resolved at compile time, such as overload resolution.
3. **What is run-time polymorphism?** Binding resolved at run time through virtual functions.
4. **What is a virtual function?** A member function dispatched according to dynamic object type.
5. **What is a pure virtual function?** A virtual function with no implementation in the base class.
6. **What is an abstract class?** A class containing at least one pure virtual function.
7. **What is an override?** A derived implementation replacing a virtual base function.
8. **What is early binding?** Static, compile-time resolution.
9. **What is late binding?** Dynamic virtual dispatch at run time.
10. **What is the virtual table?** Internal runtime dispatch mechanism implementation; `vtable` is implementation-specific.
11. **Why make base destructors virtual?** Derived cleanup runs when deleting through a base pointer.
12. **What is dynamic_cast?** A checked downcast for polymorphic class hierarchies.
