---
tags:
  - cpp/stdlib
header: <cstdlib>
---
# `<cstdlib>`
Part of [[Standard Libraries]]. Used in [[Common Beginner Mistakes]].

## Overview
Provides general C-inherited utilities for program termination, legacy random number generation, and string-to-number conversions.

## Include Syntax
```cpp
#include <cstdlib>
```

## Most Used Functions / Methods

| Syntax | What it does |
| :--- | :--- |
| `std::rand()` | Generates a pseudo-random integer between `0` and `RAND_MAX` |
| `std::srand(seed)` | Seeds the `std::rand()` generator (commonly paired with `[[ctime]]`) |
| `std::exit(status)` | Immediately terminates the program and returns `status` to the OS |
| `std::abs(int_val)` | Returns the integer absolute value |

## Quick Copy-Paste Example
```cpp
#include <iostream>
#include <cstdlib>
#include <ctime>

int main() {
    std::srand(static_cast<unsigned int>(std::time(nullptr)));

    // Roll a 6-sided die (1 to 6)
    int roll = (std::rand() % 6) + 1;
    std::cout << "Rolled: " << roll << '\n';

    return 0;
}
```

## Common Gotchas
> [!warning] Calling `srand()` Inside a Loop
> Only call `std::srand()` **once** at the start of `main()`. Calling it inside a loop resets the seed to the same current second every iteration, producing identical "random" numbers. (Prefer `[[random]]` for modern code.)
