---
tags:
  - cpp/stdlib
header: <array>
---
# `<array>`
Part of [[Standard Libraries]]. Used in [[Arrays & Vectors]].

## Overview
Wraps a fixed-size C-style array in a safer modern container that knows its own size and does not decay into a raw pointer when passed to functions.

## Include Syntax
```cpp
#include <array>
```

## Most Used Functions / Methods

| Syntax | What it does |
| :--- | :--- |
| `.size()` | Returns the fixed number of elements |
| `.at(i)` | Accesses element at index `i` with bounds checking |
| `arr[i]` | Accesses element at index `i` without bounds checking |
| `.front()` / `.back()` | Accesses the first or last element |
| `.fill(val)` | Assigns `val` to every element in the array |

## Quick Copy-Paste Example
```cpp
#include <iostream>
#include <array>

int main() {
    std::array<int, 4> scores = {90, 82, 75, 98};
    scores.at(1) = 88;

    std::cout << "Size: " << scores.size() << '\n';
    for (int s : scores) {
        std::cout << s << " ";
    }
    return 0;
}
```

## Common Gotchas
> [!warning] Compile-Time Size Requirement
> The size must be a **constant expression** known at compile time (`std::array<int, n>` will not compile if `n` is a regular user-input variable—use `[[vector]]` instead).

