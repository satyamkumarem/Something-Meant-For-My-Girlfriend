# Practice: Exception Handling

[← Back to README](../README.md) | [Concept Notes](./01-Exception-Handling-Concept.md)

## Questions
1. Reject negative age with `invalid_argument`.
2. Catch division by zero separately from other `runtime_error` exceptions.
3. Demonstrate stack unwinding with destructors.
4. Create a custom `InsufficientBalanceException`.
5. Rethrow an exception after logging.
6. Explain output for a nested `try/catch`.

## Mini Solution
```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

void setAge(int age) {
    if (age < 0) throw invalid_argument("Age cannot be negative");
    cout << "Age = " << age;
}

int main() {
    try {
        setAge(-5);
    } catch (const invalid_argument& ex) {
        cout << ex.what();
    }
}
```
