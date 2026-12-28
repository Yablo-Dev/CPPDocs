---
tags:
  - cpp/concept
---
# 5. Operators
**Previous:** [[Variables, Types, Constants & Casting]] | **Next:** [[Conditionals]]
**Key Headers:** [[cmath]]

## Core Idea
C++ groups operators into **arithmetic** (`+`, `-`, `*`, `/`, `%`), **relational** (`==`, `!=`, `<`, `<=`, `>`, `>=`), and **logical** (`!`, `&&`, `||`) categories, evaluated according to strict **operator precedence** rules. C++ has no built-in exponentiation operator (`^` is bitwise XOR); powers require `std::pow()` from `[[cmath]]`.

## Syntax & Example
```cpp
#include <iostream>
#include <cmath>

int main() {
    int quotient = 17 / 5;   // 3 (integer division truncates remainder)
    int remainder = 17 % 5;  // 2 (modulus operator; integers only)

    int x = 5;
    x += 3;                  // Combined assignment: x becomes 8
    ++x;                     // Prefix increment: x becomes 9

    double area = 3.14159 * std::pow(4.0, 2); // 4.0 squared
    bool inRange = (x >= 1) && (x <= 10);     // Short-circuit logical AND

    std::cout << quotient << " r" << remainder << " | Area: " << area << '\n';
    return 0;
}
```

## When to Use vs. Alternatives
* **Use `%` (modulus) when:** Testing divisibility (`n % 2 == 0`), wrapping indices, or extracting digits.
* **Use parentheses `( )` when:** Combining multiple logical or arithmetic operators so precedence is unmistakable.

## Common Mistakes
> [!warning] Assignment `=` vs. Equality `==`
> Writing `if (x = 5)` assigns `5` to `x` and evaluates as `true` instead of testing whether `x` equals `5`. Also avoid chaining inequalities like `1 < x < 10` (use `(1 < x) && (x < 10)`). (See also: [[Common Beginner Mistakes]])
