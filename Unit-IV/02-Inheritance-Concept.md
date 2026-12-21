# Unit IV: Inheritance

[← Back to README](../README.md) | [Practice Questions](./02-Inheritance-Practice.md)

## Key Ideas
Inheritance creates derived classes from base classes. It enables code reuse and polymorphism. Common forms include single, multiple, multilevel, hierarchical, and hybrid inheritance.

```cpp
#include <iostream>
using namespace std;

class Person {
protected:
    string name;
public:
    Person(string n) : name(n) {}
};

class Student : public Person {
    int roll;
public:
    Student(string n, int r) : Person(n), roll(r) {}
    void show() const { cout << name << ' ' << roll; }
};

int main() {
    Student s("Asha", 101);
    s.show();
}
```

## Viva Questions
1. **What is inheritance?** A mechanism for creating derived types from existing types.
2. **What is a base class?** The class from which another class inherits.
3. **What is a derived class?** A class that inherits members from a base.
4. **What is public inheritance?** Public/protected base members retain public/protected visibility in the derived class.
5. **What is protected access?** Members available to derived classes but not generally outside the hierarchy.
6. **What is single inheritance?** One derived class has one direct base.
7. **What is multiple inheritance?** One derived class has multiple direct bases.
8. **What is multilevel inheritance?** A derived class becomes a base for another class.
9. **What is hierarchical inheritance?** Multiple derived classes share one base.
10. **What is a virtual base class?** A shared base included only once along a diamond inheritance path.
11. **What is constructor execution order?** Base constructors execute before derived constructors.
12. **What is destructor execution order?** Derived destructors execute before base destructors.
