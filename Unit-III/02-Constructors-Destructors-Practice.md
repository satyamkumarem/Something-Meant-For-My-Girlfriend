# Practice: Constructors and Destructors

[← Back to README](../README.md) | [Concept Notes](./02-Constructors-Destructors-Concept.md)

## Questions
1. Create a `Time` class with default and parameterized constructors.
2. Add a copy constructor that prints an observation line.
3. Create a `StringBuffer` class that allocates memory and releases it in the destructor.
4. Demonstrate constructor and destructor execution order for local objects.
5. Write a `Student` class and initialize it using an initializer list.

## Mini Solution
```cpp
#include <iostream>
using namespace std;

class Number {
    int value;
public:
    Number(int v = 0) : value(v) {}
    Number(const Number& other) : value(other.value) {
        cout << "Copy constructor\n";
    }
    ~Number() { cout << "Destroying " << value << '\n'; }
};

int main() {
    Number a(5);
    Number b = a;
}
```
