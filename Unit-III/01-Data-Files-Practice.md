# Practice: Data Files

[← Back to README](../README.md) | [Concept Notes](./01-Data-Files-Concept.md)

## Questions
1. Create a text file and write five student records.
2. Read and display records from the file.
3. Append a record without deleting existing content.
4. Copy one text file to another.
5. Store an array of integers in binary form and read it back.
6. Seek to the third integer in a binary file and print it.

## Mini Solution
```cpp
#include <fstream>
#include <iostream>
using namespace std;

int main() {
    ofstream out("numbers.bin", ios::binary);
    int numbers[] = {10, 20, 30};
    out.write(reinterpret_cast<char*>(numbers), sizeof(numbers));
    out.close();

    ifstream in("numbers.bin", ios::binary);
    int value;
    in.seekg(1 * sizeof(int));
    in.read(reinterpret_cast<char*>(&value), sizeof(value));
    cout << value;
}
```
