# Practice: STL Containers and Algorithms

[← Back to README](../README.md) | [Concept Notes](./03-STL-Concept.md)

## Questions
1. Insert values into `vector`, sort, and search with binary search.
2. Demonstrate insert and erase in `list`.
3. Store student roll numbers and names in `map`.
4. Remove duplicate values using `set`.
5. Count word frequencies using `map<string, int>`.
6. Use `find`, `for_each`, and `accumulate` on a `vector`.

## Mini Solution
```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <numeric>
using namespace std;

int main() {
    vector<int> v = {5, 2, 8, 1};
    sort(v.begin(), v.end());
    cout << "Sum: " << accumulate(v.begin(), v.end(), 0) << '\n';
    cout << "Values:";
    for (int x : v) cout << ' ' << x;
}
```
