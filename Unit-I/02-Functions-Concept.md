# Unit I: Functions

[← Back to README](../README.md) | [Practice Questions](./02-Functions-Practice.md)

## Key Ideas
- Default parameters appear at the end of a parameter list.
- Inline functions request expansion into the call site.
- Function overloading uses parameter signatures, not return type.
- `friend` is a non-member function or class that has private-access permission.
- Manipulator functions change stream formatting.
- Call by value copies; call by address passes a pointer; call by reference passes an alias.
- Recursion calls the function itself and needs a base case.

```cpp
#include <iostream>
using namespace std;

inline int square(int x) { return x * x; }

int add(int a, int b = 10) { return a + b; }
void byReference(int &x) { x *= 2; }
int factorial(int n) {
    if (n <= 1) return 1;
    return n * factorial(n - 1);
}

int main() {
    int x = 5;
    byReference(x);
    cout << square(x) << ' ' << add(4) << ' ' << factorial(5);
}
```

## Viva Questions
1. **What is a default argument?** An argument automatically supplied when a call omits it.
2. **Can default arguments precede required arguments?** No; defaulted parameters must follow all required parameters.
3. **What is inline function?** A function whose small body may be expanded in the call site.
4. **Does `inline` guarantee expansion?** No, it is a compiler optimization request.
5. **What is function overloading?** Multiple functions with the same name and different parameter signatures.
6. **Can overloaded functions differ only by return type?** No.
7. **What is call by value?** Passing a copy of the argument.
8. **What is call by address?** Passing the argument's address through a pointer.
9. **What is call by reference?** Passing an alias for the argument.
10. **What is a friend function?** A non-member function granted private/protected access.
11. **What is recursion?** A function invoking itself.
12. **Why is a base case necessary?** It stops recursive calls and begins unwinding.
