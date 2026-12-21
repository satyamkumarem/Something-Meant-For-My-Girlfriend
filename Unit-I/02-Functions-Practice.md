# Practice: Functions

[← Back to README](../README.md) | [Concept Notes](./02-Functions-Concept.md)

## Questions
1. Overload `maximum` for two integers and three doubles.
2. Write an inline function `cube`.
3. Use call by value, address, and reference; print and explain the original value after each call.
4. Write a recursive function for Fibonacci for `n >= 0`.
5. Create a class `Box` and a friend function `compareVolume(Box, Box)`.
6. Write a default-argument function that calculates simple interest.

## Expected Output Example
```text
Value after call by value: 10
Value after call by address: 20
Value after call by reference: 40
```

## Mini Solution
```cpp
#include <iostream>
using namespace std;

int maximum(int a, int b) { return a > b ? a : b; }
double maximum(double a, double b, double c) {
    double m = a > b ? a : b;
    return m > c ? m : c;
}

int main() {
    cout << maximum(10, 20) << '\n';
    cout << maximum(2.5, 8.2, 4.1) << '\n';
}
```
