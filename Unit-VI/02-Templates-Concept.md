# Unit VI: Class and Function Templates

[← Back to README](../README.md) | [Practice Questions](./02-Templates-Practice.md)

## Key Ideas
Templates define generic code parameterized by types or values. Function templates infer arguments; class templates require explicit type arguments, unless deduction applies.

```cpp
#include <iostream>
using namespace std;

template <typename T>
T maximum(T a, T b) {
    return a > b ? a : b;
}

template <typename T>
class Box {
    T value;
public:
    Box(T v) : value(v) {}
    T get() const { return value; }
};

int main() {
    cout << maximum(10, 20) << '\n';
    Box<string> b("Template");
    cout << b.get();
}
```

## Viva Questions
1. **What is a template?** A pattern for generating functions or classes for multiple types.
2. **What is a function template?** A generic function definition.
3. **What is a class template?** A generic class definition.
4. **What is template instantiation?** Generating a concrete function or class from template arguments.
5. **What is explicit specialization?** A custom implementation for a specific template argument.
6. **What is template argument deduction?** Compiler inference of template arguments.
7. **What is generic programming?** Writing reusable algorithms independent of specific types.
8. **What does `typename` declare?** A template type parameter or disambiguated dependent type.
9. **What is `template <int N>`?** A non-type template parameter.
10. **Can templates overload?** Yes, template functions can be overloaded.
11. **Can templates be declared in `.cpp` only?** Template definitions may need to be visible at instantiation, so header definitions are common.
12. **What is compile-time polymorphism?** Polymorphism selected during compilation, including templates and overloads.
