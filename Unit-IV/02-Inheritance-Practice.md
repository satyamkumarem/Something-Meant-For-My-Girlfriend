# Practice: Inheritance

[← Back to README](../README.md) | [Concept Notes](./02-Inheritance-Concept.md)

## Questions
1. Create `Person` and derived `Student`; show protected data access.
2. Demonstrate multilevel inheritance with `Vehicle`, `Car`, and `ElectricCar`.
3. Demonstrate multiple inheritance with `Teacher` and `Researcher`.
4. Use a virtual base class to remove duplicate base members in a diamond hierarchy.
5. Display constructor and destructor order for a derived object.

## Mini Solution
```cpp
#include <iostream>
using namespace std;

class Employee {
protected:
    double salary;
public:
    Employee(double s) : salary(s) {}
};

class Manager : public Employee {
public:
    Manager(double s) : Employee(s) {}
    void show() const { cout << "Salary: " << salary; }
};

int main() {
    Manager m(75000);
    m.show();
}
```
