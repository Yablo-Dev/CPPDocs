---
tags:
  - cpp/concept
---
# 10. Arrays & Vectors
**Previous:** [[Strings]] | **Next:** [[Structs & Classes]]
**Key Headers:** [[vector]], [[array]], [[algorithm]]

## Core Idea
Both arrays and vectors store multiple elements of the same type in contiguous memory. **C-style arrays** have a fixed size determined at compile time, whereas **`std::vector`** is a dynamic array that can grow and shrink automatically at runtime—making it the preferred choice in modern C++.

## Syntax & Example

### C-Style Arrays (Fixed Size)
```cpp
int scores[4] = {90, 82, 75, 98}; // Indices: 0, 1, 2, 3
scores[1] = 88;

// 2D array: [rows][cols]
int grid[2][3] = {
    {1, 2, 3},
    {4, 5, 6}
};
int val = grid[1][2]; // 6

for (int r = 0; r < 2; ++r) {
    for (int c = 0; c < 3; ++c) {
        std::cout << grid[r][c] << " ";
    }
    std::cout << "\n";
}
```

### `std::vector` (Dynamic Size — Preferred in C++)
```cpp
#include <vector>

std::vector<int> v = {10, 20, 30};
std::vector<double> zeros(5, 0.0); // 5 elements, all 0.0

v.push_back(40);    // Append: {10, 20, 30, 40}
v.pop_back();       // Remove last: {10, 20, 30}
v.size();           // 3 (std::size_t)
v.empty();          // false
v.at(0);            // 10 (bounds-checked)
v[0];               // 10 (unchecked)
v.front();          // 10
v.back();           // 30

// Loop with range-based for (preferred)
for (int item : v) {
    std::cout << item << " ";
}

// Loop with index
for (std::size_t i = 0; i < v.size(); ++i) {
    std::cout << v.at(i) << " ";
}
```

## When to Use vs. Alternatives
* **Use `std::vector` when:** You need a flexible list whose size can change, or for almost any general-purpose collection in modern C++.
* **Use C-Style Arrays (or `[[array]]`) instead when:** The size is strictly fixed and known ahead of time, or when working with low-level/legacy C code.

## Common Mistakes
> [!warning] Out-of-Bounds Access
> Out-of-bounds access `arr[4]` on a 4-element array or `v[10]` on a 3-element vector is undefined behavior (crashes or corrupts memory). Use `.at(i)` on vectors while debugging to catch index mistakes immediately. (See also: [[Common Beginner Mistakes]])
