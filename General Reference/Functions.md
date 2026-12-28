---
tags:
  - cpp/concept
---
# 8. Functions
**Previous:** [[Loops]] | **Next:** [[Strings]]
**Key Headers:** None (Built-in Language Feature)

## Core Idea
Functions support **functional decomposition** (divide and conquer) by breaking large problems into self-contained modules. C++ distinguishes between **value-returning functions** (which compute and return a single result) and **`void` functions** (which perform an action), using **pass-by-value** (copies the argument) or **pass-by-reference** (`&`, modifies the caller's variable).

## Syntax & Example
```cpp
#include <iostream>

// Function prototypes (declarations)
double calcArea(double width, double height);
void swapValues(int& a, int& b);

int main() {
    double area = calcArea(4.5, 2.0); // Arguments passed by value
    int x = 10, y = 20;
    swapValues(x, y);                 // Arguments passed by reference

    std::cout << "Area: " << area << " | x=" << x << ", y=" << y << '\n';
    return 0;
}

// Value-returning function definition
double calcArea(double width, double height) {
    return width * height;
}

// Void function definition with reference parameters
void swapValues(int& a, int& b) {
    int temp = a;
    a = b;
    b = temp;
}
```

## When to Use vs. Alternatives
* **Use pass-by-value when:** Passing small primitive types (`int`, `double`, `char`) that the function should not modify.
* **Use `const Type&` (const reference) when:** Passing large objects like `[[string]]` or `[[vector]]` to avoid expensive copies while preventing accidental modification.

## Common Mistakes
> [!warning] Missing Prototypes & Return Paths
> Every function must be declared (via a prototype above `main()`) before it is called. Every execution path in a value-returning function must hit a `return` statement. (See also: [[Common Beginner Mistakes]])
