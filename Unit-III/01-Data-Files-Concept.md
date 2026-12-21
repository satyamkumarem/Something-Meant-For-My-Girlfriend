# Unit III: Data File Operations

[← Back to README](../README.md) | [Practice Questions](./01-Data-Files-Practice.md)

## Key Ideas
Use `<fstream>` for file streams. `ifstream` reads, `ofstream` writes, and `fstream` supports both. Check whether a file opened successfully before using it.

```cpp
#include <fstream>
#include <iostream>
using namespace std;

int main() {
    ofstream out("data.txt");
    if (!out) return 1;
    out << "C++ File Handling\n";
    out.close();

    ifstream in("data.txt");
    string line;
    while (getline(in, line)) cout << line << '\n';
}
```

Text and binary files differ in representation. Sequential access uses stream position in order; random access uses `seekg`, `seekp`, `tellg`, and `tellp`. Binary I/O commonly uses `read` and `write`.

## Viva Questions
1. **Which header provides file streams?** `<fstream>`.
2. **What is `ofstream`?** An output file stream.
3. **What is `ifstream`?** An input file stream.
4. **What is `fstream`?** A stream supporting input and output.
5. **What modes does `ios::app` provide?** Append output data.
6. **How are binary files accessed?** With `ios::binary` and `read`/`write`.
7. **What is sequential access?** Reading or writing in stream order.
8. **What is random access?** Moving directly to a byte position.
9. **What does `seekg` do?** Moves the get (input) position.
10. **What does `seekp` do?** Moves the put (output) position.
11. **What does `tellg` return?** The current input position.
12. **Why close a file?** It flushes buffered output and releases the resource.
