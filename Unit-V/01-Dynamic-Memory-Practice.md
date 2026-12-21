# Practice: Dynamic Memory

[← Back to README](../README.md) | [Concept Notes](./01-Dynamic-Memory-Concept.md)

## Questions
1. Allocate and delete one integer.
2. Allocate an integer array using user input for size.
3. Create and delete a `Student` object by dynamic allocation.
4. Demonstrate why `delete[]` is required for arrays.
5. Implement a class that allocates memory in constructor and releases it in destructor.
6. Rewrite dynamic allocation using `unique_ptr` or `vector`.

## Mini Solution
```cpp
#include <iostream>
#include <memory>
using namespace std;

int main() {
    unique_ptr<int[]> values(new int[3]{1, 2, 3});
    cout << values[1];
}
```
