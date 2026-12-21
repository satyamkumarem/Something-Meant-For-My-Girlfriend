# Inline and Non-inline Member Functions

[← Unit I](../01-OOP-Basics-Concept.md) | [Practice](./06-Inline-Functions-Practice.md)

## Concept
An inline member function places the function call in a request for compiler substitution. Short definitions inside a class are implicitly inline. Non-inline functions are normally defined outside the class.

```cpp
class Sample {
public:
    int square(int x) const { return x * x; } // implicit inline
    int cube(int x) const;
};

inline int Sample::cube(int x) const {
    return x * x * x;
}
```

`inline` is a hint, not a guarantee.

## Viva Questions
1. What is an inline function? A function suggested for call-site expansion.
2. Is inline a guarantee? No.
3. What short functions are implicitly inline? Member functions defined inside a class.
4. Why avoid large inline functions? They may increase executable size.
