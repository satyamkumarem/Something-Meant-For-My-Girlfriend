# Unit VI: Standard Template Library

[← Back to README](../README.md) | [Practice Questions](./03-STL-Practice.md)

## Key Ideas
STL containers store objects, algorithms process ranges, and iterators connect containers to algorithms. Use RAII containers such as `vector`, `list`, and `deque` rather than manual arrays.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main() {
    vector<int> v = {3, 1, 4, 2};
    sort(v.begin(), v.end());
    for (int x : v) cout << x << ' ';
}
```

`vector` supports random access and contiguous storage. `list` is linked and efficient for insertion/removal in the middle using iterators. `map` stores key/value pairs in sorted key order.

## Viva Questions
1. **What are the three STL components?** Containers, algorithms, and iterators.
2. **What is a container?** An object that stores and manages a collection.
3. **What is an iterator?** An object used to traverse container elements.
4. **What is `vector`?** A dynamic contiguous sequence container.
5. **What is `list`?** A doubly linked-list container.
6. **What is `deque`?** A double-ended queue supporting insertion/removal at both ends.
7. **What is `map`?** A sorted associative container of unique key/value pairs.
8. **What is `set`?** A sorted container of unique values.
9. **What is `unordered_map`?** A hash-based key/value container.
10. **What is an STL algorithm?** A reusable operation applied through iterators.
11. **What is a range?** A pair of iterators defining `[begin, end)`.
12. **What is `[begin, end)` notation?** The range includes `begin` and excludes `end`.
