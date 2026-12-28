---
tags:
  - cpp/concept
---
# 3. Input & Output
**Previous:** [[Compile and Run from Terminal]] | **Next:** [[Variables, Types, Constants & Casting]]
**Key Headers:** [[iostream]], [[iomanip]]

## Core Idea
C++ treats input and output as continuous **streams** of characters. The standard input stream (`std::cin`) uses the **extraction operator (`>>`)**—which skips leading whitespace—to store values into variables, while `std::cout` uses the **insertion operator (`<<`)** to display data.

## Syntax & Example
```cpp
#include <iostream>
#include <iomanip>

int main() {
    int age = 0;
    double gpa = 0.0;

    std::cout << "Enter age and GPA: ";
    std::cin >> age >> gpa;

    // Format floating-point output to 2 decimal places
    std::cout << std::fixed << std::showpoint << std::setprecision(2);
    std::cout << "Age: " << std::setw(4) << age << " | GPA: " << gpa << '\n';

    return 0;
}
```

## When to Use vs. Alternatives
* **Use `std::cin >> var` when:** Reading single tokens (numbers, single words, or single non-whitespace characters).
* **Use `std::getline(std::cin, str)` instead when:** Reading an entire line of text that contains spaces (see [[Strings]]).

## Common Mistakes
> [!warning] Stream Fail State
> Entering non-numeric text (like `"abc"`) when `std::cin` expects an `int` places the input stream into a **fail state**, causing all subsequent `std::cin` statements to be skipped until `std::cin.clear()` and `std::cin.ignore()` are called. (See also: [[Common Beginner Mistakes]])
