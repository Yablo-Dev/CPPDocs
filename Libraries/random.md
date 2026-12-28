---
tags:
  - cpp/stdlib
header: <random>
---
# `<random>`
Part of [[Standard Libraries]]. Used in [[Loops]], [[Common Beginner Mistakes]].

## Overview
Provides modern, statistically sound pseudo-random number engines (like Mersenne Twister) and uniform probability distributions without modulo bias.

## Include Syntax
```cpp
#include <random>
```

## Most Used Functions / Methods

| Syntax | What it does |
| :--- | :--- |
| `std::random_device rd` | Non-deterministic hardware entropy source used to seed an engine |
| `std::mt19937 gen(rd())` | Standard 32-bit Mersenne Twister random number engine |
| `std::uniform_int_distribution<int>(a, b)` | Produces evenly distributed integers in the inclusive range `[a, b]` |
| `std::uniform_real_distribution<double>(a, b)` | Produces evenly distributed floating-point numbers in `[a, b)` |

## Quick Copy-Paste Example
```cpp
#include <iostream>
#include <random>

int main() {
    std::random_device rd;
    std::mt19937 gen(rd());
    std::uniform_int_distribution<int> die(1, 6); // Inclusive

    for (int i = 0; i < 5; ++i) {
        std::cout << die(gen) << " ";
    }
    return 0;
}
```

## Common Gotchas
> [!warning] Re-creating the Engine Every Call
> Initialize `std::mt19937` and the distribution **once** outside loops or as `static` variables—re-initializing them on every function call degrades both speed and randomness.
