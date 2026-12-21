# Unit II: Pointer Concepts

[← Back to README](../README.md) | [Practice Questions](./01-Pointers-Practice.md)

## Key Ideas
A pointer stores the memory address of a variable. `*` dereferences a pointer and `&` obtains an address.

```cpp
#include <iostream>
using namespace std;

int main() {
    int x = 10;
    int* p = &x;
    cout << "Address: " << p << " Value: " << *p << '\n';
    *p = 25;
    cout << x;
}
```

Pointer arithmetic depends on the pointed-to type. `p++` moves to the next element, not necessarily one byte. Null pointers point nowhere. Dangling pointers refer to released memory. Wild pointers are uninitialized pointers.

```cpp
int a[] = {10, 20, 30};
int* p = a;
cout << *p << ' ' << *(p + 2); // 10 30
```

## Viva Questions
1. **What is a pointer?** A variable that stores an address.
2. **What does `&` mean?** Address-of.
3. **What does `*` mean in a pointer declaration?** It declares a pointer variable.
4. **What does `*p` mean in an expression?** Dereference `p`.
5. **What is a null pointer?** A pointer known not to point to a valid object.
6. **What is a dangling pointer?** A pointer whose target object is no longer valid.
7. **What is a wild pointer?** An uninitialized pointer.
8. **How is pointer arithmetic scaled?** By `sizeof(*pointer)`.
9. **Can pointers be compared?** Pointers to elements of the same array can be ordered; otherwise comparison semantics are limited.
10. **What is a void pointer?** An address-only pointer that needs a cast before dereferencing.
11. **What is pointer to pointer?** A pointer that stores the address of another pointer.
12. **What is this pointer?** The implicit pointer to the current class object inside a member function.
