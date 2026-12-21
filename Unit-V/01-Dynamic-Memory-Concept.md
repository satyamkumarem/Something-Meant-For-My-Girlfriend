# Unit V: Dynamic Memory Management

[← Back to README](../README.md) | [Practice Questions](./01-Dynamic-Memory-Practice.md)

## Key Ideas
Use `new` to allocate and `delete` to release a single object. Use `new[]` and `delete[]` for arrays. Never mix the corresponding forms.

```cpp
#include <iostream>
using namespace std;

int main() {
    int* p = new int(42);
    cout << *p << '\n';
    delete p;

    int* a = new int[3]{10, 20, 30};
    cout << a[2] << '\n';
    delete[] a;
}
```

## Viva Questions
1. **Where is dynamically allocated memory stored?** In the heap/free store.
2. **What returns `new`?** A pointer to the allocated object or array.
3. **How is one object released?** With `delete`.
4. **How is an array released?** With `delete[]`.
5. **What happens with mismatched delete forms?** Undefined behavior or resource corruption.
6. **What is a memory leak?** Allocated memory that is not released.
7. **What is a dangling pointer after `delete`?** A pointer still naming freed memory.
8. **Why set a deleted pointer to `nullptr`?** To avoid accidental later use.
9. **What is placement new?** Constructing an object in preallocated storage.
10. **What is an allocation failure?** `new` throwing `std::bad_alloc` or, in older forms, returning `nullptr`.
11. **What is a smart pointer?** A RAII object that manages allocated memory automatically.
12. **What does `unique_ptr` ensure?** Exclusive ownership of a dynamically allocated object.
