# Static Data Members

[← Unit I](../01-OOP-Basics-Concept.md) | [Practice](./07-Static-Data-Members-Practice.md)

## Concept
A static data member belongs to the class rather than one object. It has one shared copy and must be defined outside the class in namespace scope.

```cpp
class Student {
public:
    static int count;
    Student() { ++count; }
};

int Student::count = 0;
```

## Viva Questions
1. Which keyword declares a static data member? `static`.
2. How many copies exist per class? One shared copy.
3. Is static member storage initialized automatically? It is usually zero-initialized but should be explicitly defined and initialized.
4. How is it accessed? By class name or object, preferably by class name.
