# Unit II: Arrays, References and Strings

[← Back to README](../README.md) | [Practice Questions](./02-Arrays-Strings-Practice.md)

## Key Ideas
An array contains contiguous elements of one type. It decays to a pointer to its first element when passed to a function. A reference is another name for an existing object. A C++ `string` manages dynamic character storage.

```cpp
#include <iostream>
#include <string>
using namespace std;

void printArray(const int a[], int n) {
    for (int i = 0; i < n; ++i) cout << a[i] << ' ';
}

int main() {
    int a[] = {3, 1, 4, 2};
    printArray(a, 4);
    cout << '\n';

    string s = "Hello";
    s += " C++";
    cout << s << " Length=" << s.length();
}
```

Pointers can point to arrays, arrays can hold pointers, and pointer members can refer to objects. `std::array` provides bounds-aware iteration and size information.

## Viva Questions
1. **What is an array?** A contiguous sequence of elements of one type.
2. **What is array decay?** Passing an array often converts it to a pointer to the first element.
3. **Can an array be assigned to another array?** Built-in arrays cannot be assigned directly.
4. **What is a reference variable?** An alias bound to an existing object.
5. **Must a reference be initialized?** Yes.
6. **Can a reference change targets?** No; once initialized it remains an alias.
7. **How does a reference differ from a pointer?** References cannot be null or reseated and need no dereference syntax.
8. **What is `std::string`?** A standard dynamic character-string class.
9. **What is the difference between `length()` and `size()` for string?** They usually have the same value; `length()` and `size()` are aliases.
10. **How is a C-string terminated?** By a null character `'\0'`.
11. **What is an array of pointers?** An array whose elements are pointer values.
12. **What is a pointer to an array?** A pointer that denotes the address of the whole array type.
