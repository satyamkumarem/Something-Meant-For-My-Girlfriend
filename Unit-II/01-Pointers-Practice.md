# Practice: Pointers

[← Back to README](../README.md) | [Concept Notes](./01-Pointers-Concept.md)

## Questions
1. Swap two integers using pointers.
2. Traverse an integer array using pointer arithmetic.
3. Demonstrate a dangling pointer and then fix it with `nullptr` initialization/assignment.
4. Implement pointer-to-pointer to modify an integer.
5. Declare a pointer to an object and access a public member using `->`.

## Hints
- Never dereference `nullptr`, a wild pointer, or a dangling pointer.
- Pass addresses to functions that need to modify caller variables.

## Mini Solution
```cpp
#include <iostream>
using namespace std;

void swapValues(int* a, int* b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main() {
    int x = 7, y = 12;
    swapValues(&x, &y);
    cout << x << ' ' << y;
}
```
