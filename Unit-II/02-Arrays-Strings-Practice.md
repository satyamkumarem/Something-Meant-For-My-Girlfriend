# Practice: Arrays and Strings

[← Back to README](../README.md) | [Concept Notes](./02-Arrays-Strings-Concept.md)

## Questions
1. Read 10 integers, find maximum, minimum, and average.
2. Reverse an array in place.
3. Create an array of 5 strings and sort it lexicographically.
4. Count vowels, words, and characters in a `std::string`.
5. Demonstrate pointer decay by passing an array to a function.
6. Create a `const int&` alias to a variable and explain why it cannot modify the variable.

## Mini Solution
```cpp
#include <iostream>
#include <string>
using namespace std;

int main() {
    string text;
    getline(cin, text);

    int vowels = 0;
    for (char ch : text) {
        ch = tolower(static_cast<unsigned char>(ch));
        if (string("aeiou").find(ch) != string::npos) ++vowels;
    }
    cout << "Vowels: " << vowels;
}
```
