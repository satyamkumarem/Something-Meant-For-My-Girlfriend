# Practice: Operator Overloading

[← Back to README](../README.md) | [Concept Notes](./01-Operator-Type-Conversion-Concept.md)

## Questions
1. Overload `+`, `-`, and `==` for a `Complex` class.
2. Overload unary `-` and prefix `++`.
3. Overload `<<` and `>>` as friend functions.
4. Add a conversion function `operator double()` to a `Distance` class.
5. Use a constructor to convert an integer to a `Weight` object.

## Hints
- Prefix `++` returns a reference to `*this`; postfix often returns an old copy.
- Return an object from `<<` if chaining is required.

## Mini Solution
```cpp
#include <iostream>
using namespace std;

class Counter {
    int n;
public:
    Counter(int n = 0) : n(n) {}
    Counter& operator++() { ++n; return *this; }
    void print() const { cout << n; }
};

int main() {
    Counter c(4);
    ++c;
    c.print();
}
```
