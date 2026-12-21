# Creating Classes

[← Unit I](../01-OOP-Basics-Concept.md) | [Practice](./03-Creating-Classes-Practice.md)

## Concept
A class is declared with `class`, contains data members and member functions, and is instantiated to create objects.

```cpp
class Rectangle {
private:
    double length, width;
public:
    void setDimensions(double l, double w);
    double area() const;
};

void Rectangle::setDimensions(double l, double w) {
    length = l;
    width = w;
}

double Rectangle::area() const {
    return length * width;
}
```

## Viva Questions
1. What keyword defines a class? `class`.
2. What is a data member? A variable declared inside a class.
3. What is a member function? A function declared inside a class.
4. What is an object declaration? `Rectangle r;`.
5. What is out-of-class function definition? Defining a member using `ClassName::functionName`.
