---
tags:
  - cpp/stdlib
header: <ctime>
---
# `<ctime>`
Part of [[Standard Libraries]]. Used in [[Common Beginner Mistakes]].

## Overview
Provides C-style date and time utilities, most commonly used in introductory courses to get the current system timestamp as a seed for `std::rand()`.

## Include Syntax
```cpp
#include <ctime>
```

## Most Used Functions / Methods

| Syntax | What it does |
| :--- | :--- |
| `std::time(nullptr)` | Returns the current calendar time in seconds since Jan 1, 1970 (Unix epoch) |
| `std::clock()` | Returns processor clock ticks elapsed since the program started |
| `std::difftime(t1, t0)` | Computes the difference in seconds between two `std::time_t` values |

## Quick Copy-Paste Example
```cpp
#include <iostream>
#include <ctime>

int main() {
    std::time_t now = std::time(nullptr);
    std::cout << "Seconds since epoch: " << now << '\n';
    return 0;
}
```

## Common Gotchas
> [!warning] Second-Level Resolution
> `std::time(nullptr)` only changes once per second, which makes it unsuitable for sub-second benchmarking (use `<chrono>` for high-resolution timing).

