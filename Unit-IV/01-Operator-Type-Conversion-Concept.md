# Unit IV: Operator Overloading and Type Conversion

[← Back to README](../README.md) | [Practice Questions](./01-Operator-Type-Conversion-Practice.md)

## Key Ideas
Operator overloading gives existing operators new behavior for user-defined types. Unary operators use one operand; binary operators use two. A conversion function converts a class object to a basic type, while a constructor can convert a basic type to a class type.

```cpp
#include <iostream>
using namespace std;

class Complex {
    int r, i;
public:
    Complex(int r = 0, int i = 0) : r(r), i(i) {}
    Complex operator+(const Complex& c) const {
        return Complex(r + c.r, i + c.i);
    }
    void print() const { cout << r << "+" << i << "i\n"; }
};

int main() {
    Complex a(2, 3), b(4, 5);
    (a + b).print();
}
```

## Viva Questions
1. **What is operator overloading?** Defining an operator's meaning for a user-defined type.
2. **Which operators cannot be overloaded?** Scope resolution `::`, member access `.`, conditional `?:`, size `sizeof`, member pointer `.*`, and pointer-to-member? (`::`, `.`, `.*`, `?:`, `sizeof`, `typeid`).
3. **Can precedence change?** No.
4. **Can arity change?** No.
5. **What is unary operator overloading?** Overloading an operator with one operand.
6. **What is binary operator overloading?** Overloading an operator with two operands.
7. **What is a friend operator function?** A non-member function used as operator implementation.
8. **What is a conversion constructor?** A constructor usable to convert another type into the class.
9. **What is a conversion function?** A member `operator Target() const` converting a class object.
10. **What is basic-to-class conversion?** Converting built-in data into a class object.
11. **What is class-to-basic conversion?** Converting a class object to a built-in type.
12. **Why use `const` after an operator?** To prevent the operator from modifying the left object.
