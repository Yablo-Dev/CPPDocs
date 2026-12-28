---
tags:
  - cpp/stdlib
header: <cmath>
---
# `<cmath>`
Part of [[Standard Libraries]]. Used in [[Variables, Types, Constants & Casting]], [[Operators]].

## Overview
Provides standard mathematical functions including powers, square roots, rounding, absolute values, logarithms, and trigonometry.

## Include Syntax
```cpp
#include <cmath>
```

## Most Used Functions / Methods

| Syntax | What it does |
| :--- | :--- |
| `std::sqrt(x)` | Returns the square root of `x` |
| `std::pow(base, exp)` | Returns `base` raised to the power of `exp` |
| `std::abs(x)` | Returns the absolute value of `x` |
| `std::ceil(x)` / `std::floor(x)` | Rounds `x` up or down to the nearest integer value |
| `std::round(x)` | Rounds `x` to the nearest integer (halfway away from zero) |

## Quick Copy-Paste Example
```cpp
#include <iostream>
#include <cmath>

int main() {
    double sideA = 3.0;
    double sideB = 4.0;
    double hypotenuse = std::sqrt(std::pow(sideA, 2) + std::pow(sideB, 2));

    std::cout << "Hypotenuse: " << hypotenuse << '\n'; // 5
    std::cout << "Ceil(2.1): " << std::ceil(2.1) << '\n'; // 3
    return 0;
}
```

## Common Gotchas
> [!warning] Radians vs. Degrees
> Trigonometric functions (`std::sin`, `std::cos`, `std::tan`) expect angles in **radians**, not degrees (`radians = degrees * PI / 180.0`).

