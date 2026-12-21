# Class Accessing Class Members

[← Unit I](../01-OOP-Basics-Concept.md) | [Practice](./04-Class-Access-Practice.md)

## Concept
Public members use the dot operator with an object. Private members are normally accessed through public member functions.

```cpp
class Student {
private:
    int marks;
public:
    void setMarks(int m) { marks = m; }
    int getMarks() const { return marks; }
};

int main() {
    Student s;
    s.setMarks(90);
}
```

## Viva Questions
1. What are the access specifiers? `private`, `protected`, and `public`.
2. Which members are default-private in a class? All declared before an access specifier.
3. Can a private member be accessed directly outside the class? No.
4. What is the dot operator used for? Accessing public members through an object.
5. What is the arrow operator used for? Accessing members through an object pointer.
