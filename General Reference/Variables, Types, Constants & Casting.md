---
tags:
  - cpp/concept
---
# 4. Variables, Types, Constants & Casting
**Previous:** [[Input & Output]] | **Next:** [[Operators]]
**Key Headers:** [[string]]

## Core Idea
A **variable** is a named memory location whose value can change, whereas a **named constant** (`const`) holds an unchangeable value initialized at declaration. When mixed types appear in an expression, C++ performs implicit **type coercion**, though explicit **type casting** (`static_cast`) should be used to make conversions intentional and safe.

## Syntax & Example
```cpp
#include <iostream>

int main() {
    const double TAX_RATE = 0.0825; // Named constant (ALL_CAPS convention)
    int totalPoints = 17;
    int numTests = 2;

    // Explicit type cast prevents integer division truncation
    double average = static_cast<double>(totalPoints) / numTests; // 8.5
    double totalWithTax = average * (1.0 + TAX_RATE);

    char grade = 'A';
    bool isPassing = true;

    std::cout << "Average: " << average << " (" << grade << ")\n";
    return 0;
}
```

## When to Use vs. Alternatives
* **Use `int` and `double` when:** Performing standard whole-number counting or floating-point arithmetic (`double` offers greater precision than `float`).
* **Use `const` when:** Representing fixed values (conversion factors, array capacities) to avoid "magic numbers" in code.

## Common Mistakes
> [!warning] Uninitialized Variables
> Declaring a local variable without initializing it (e.g., `int count;`) leaves unpredictable garbage data in memory. Always initialize variables upon declaration. (See also: [[Common Beginner Mistakes]])
