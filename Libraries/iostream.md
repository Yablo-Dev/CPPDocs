---
tags:
  - cpp/stdlib
header: <vector>
---
# `<vector>`
Part of [[Standard Libraries]]. Used in [[Arrays & Vectors]], [[Common Beginner Mistakes]].

## Overview
Provides `std::vector<T>`, a dynamic contiguous array container that automatically resizes as elements are added or removed.

## Include Syntax
```cpp
#include <vector>
```

## Most Used Functions / Methods

| Syntax                 | What it does                                                         |
| :--------------------- | :------------------------------------------------------------------- |
| `.push_back(val)`      | Appends `val` to the end of the vector                               |
| `.pop_back()`          | Removes the last element (does not return it)                        |
| `.size()` / `.empty()` | Returns element count (`std::size_t`) or `true` if size is `0`       |
| `.at(i)`               | Accesses index `i` with bounds checking (throws `std::out_of_range`) |
| `v[i]`                 | Accesses index `i` without bounds checking                           |
| `.front()` / `.back()` | Accesses the first or last element                                   |
| `.clear()`             | Removes all elements, setting size to `0`                            |

## Quick Copy-Paste Example
```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> scores = {85, 92};
    scores.push_back(97);

    for (int score : scores) {
        std::cout << score << " ";
    }
    std::cout << "\nCount: " << scores.size() << '\n';
    return 0;
}
```

## Common Gotchas
> [!warning] Signed vs. Unsigned Loop Counters
> `.size()` returns an unsigned `std::size_t`. Comparing `int i < v.size()` triggers compiler warnings with `-Wall -Wextra`—use a range-based `for (auto x : v)` loop or `std::size_t i`.

