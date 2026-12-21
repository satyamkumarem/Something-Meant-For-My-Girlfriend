# Practice: OOP Basics

[← Back to README](../README.md) | [Concept Notes](./01-OOP-Basics-Concept.md)

## Questions
1. Create a `Rectangle` class with private length and width. Add setters and methods for area and perimeter.
2. Define an `enum class Operation` and read two numbers plus an operation to perform.
3. Create a `UnionDemo` union that stores an integer or float and explain the output for both assignments.
4. Write a program that formats a table using `setw`, `setprecision`, and `fixed`.
5. Convert the following procedural structure to a class: a bank record containing account number, name, and balance.

## Hints
- Keep data private and expose operations through public methods.
- Rebuild the union for each assignment and never read the other member as a valid value.
- Use `#include <iomanip>` for manipulators.

## Mini Solution
```cpp
#include <iostream>
using namespace std;

class Rectangle {
private:
    double length, width;
public:
    void set(double l, double w) { length = l; width = w; }
    double area() const { return length * width; }
};

int main() {
    Rectangle r;
    r.set(5, 3);
    cout << "Area = " << r.area() << endl;
}
```
