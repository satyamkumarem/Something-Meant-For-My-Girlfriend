# Practice: Polymorphism

[← Back to README](../README.md) | [Concept Notes](./02-Polymorphism-Concept.md)

## Questions
1. Create a `Shape` hierarchy with `Circle` and `Rectangle`.
2. Store derived objects in `Shape*` and call virtual `area()`.
3. Add a virtual destructor and observe cleanup.
4. Create an abstract `Payment` class with `pay()` and two derived classes.
5. Demonstrate early and late binding in separate examples.
6. Use `override` and `final` where appropriate.

## Mini Solution
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void speak() const { cout << "Unknown\n"; }
};

class Dog : public Animal {
public:
    void speak() const override { cout << "Woof\n"; }
};

int main() {
    Animal* p = new Dog;
    p->speak();
    delete p;
}
```
