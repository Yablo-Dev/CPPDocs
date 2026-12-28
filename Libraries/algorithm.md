---
tags:
  - cpp/stdlib
header: <algorithm>
---
# `<algorithm>`
Part of [[Standard Libraries]]. Used in [[Arrays & Vectors]].

## Overview
Provides general-purpose algorithms for sorting, searching, reversing, and finding minimum or maximum values across ranges and containers.

## Include Syntax
```cpp
#include <algorithm>
```

## Most Used Functions / Methods

| Syntax | What it does |
| :--- | :--- |
| `std::sort(begin, end)` | Sorts elements in ascending order in-place |
| `std::find(begin, end, val)` | Returns an iterator to the first occurrence of `val` (or `end` if not found) |
| `std::reverse(begin, end)` | Reverses the order of elements in a range |
| `std::min(a, b)` / `std::max(a, b)` | Returns the smaller or larger of two values |
| `std::count(begin, end, val)` | Counts how many times `val` appears in a range |

## Quick Copy-Paste Example
```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main() {
    std::vector<int> nums = {42, 7, 19, 3, 25};

    std::sort(nums.begin(), nums.end()); // {3, 7, 19, 25, 42}

    auto it = std::find(nums.begin(), nums.end(), 19);
    if (it != nums.end()) {
        std::cout << "Found 19!\n";
    }

    std::cout << "Max of 10 and 20: " << std::max(10, 20) << '\n';
    return 0;
}
```

## Common Gotchas
> [!warning] Passing Containers Instead of Iterators
> Standard algorithms take **iterators** (`v.begin(), v.end()`), not the container itself (`std::sort(v)` will fail to compile unless using C++20 `std::ranges::sort`).

