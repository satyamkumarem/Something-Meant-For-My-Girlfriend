# Unit VI: Exception Handling

[← Back to README](../README.md) | [Practice Questions](./01-Exception-Handling-Practice.md)

## Key Ideas
Exceptions separate error detection from error handling. `throw` raises an exception, `try` contains code that may throw, and `catch` handles a matching type.

```cpp
#include <iostream>
#include <stdexcept>
using namespace std;

double divide(double a, double b) {
    if (b == 0) throw invalid_argument("Division by zero");
    return a / b;
}

int main() {
    try {
        cout << divide(10, 0);
    } catch (const exception& ex) {
        cout << "Error: " << ex.what();
    }
}
```

## Viva Questions
1. **What is an exception?** An object or value representing an exceptional run-time condition.
2. **What does `throw` do?** Raises an exception.
3. **What does `try` do?** Starts a region in which exceptions may be handled.
4. **What does `catch` do?** Defines an exception handler.
5. **What is stack unwinding?** Destruction of local objects while propagating an exception outward.
6. **What is rethrowing?** Using `throw;` inside a catch to pass the current exception onward.
7. **What is exception safety?** A function's guarantee that state and resources remain valid under exceptions.
8. **What is a catch-all handler?** `catch(...)`.
9. **What is `std::exception`?** The standard base class for common standard exceptions.
10. **What is `bad_alloc`?** A standard exception for allocation failure.
11. **Should destructors throw?** Generally no; throwing from destructors is dangerous.
12. **What is `noexcept`?** A function specification declaring it does not propagate exceptions.
