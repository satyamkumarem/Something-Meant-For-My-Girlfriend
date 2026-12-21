# Practice: Templates

[← Back to README](../README.md) | [Concept Notes](./02-Templates-Concept.md)

## Questions
1. Write a function template `swapValues`.
2. Write a generic `Array<T, N>` class with `get`, `set`, and `size`.
3. Specialize a template `describe<char>`.
4. Implement `maximum` for strings and integers.
5. Write a non-type template parameter example.

## Mini Solution
```cpp
#include <iostream>
using namespace std;

template <typename T>
void swapValues(T& a, T& b) {
    T temp = a;
    a = b;
    b = temp;
}

int main() {
    int x = 10, y = 20;
    swapValues(x, y);
    cout << x << ' ' << y;
}
```
