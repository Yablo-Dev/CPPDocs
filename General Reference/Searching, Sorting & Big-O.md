---
tags:
  - cpp/concept
---

Related: [[algorithm]] | [[Arrays & Vectors]] | [[Loops]]

Key Headers: `<algorithm>`, `<vector>`

## Core Idea

Big-O describes how work grows as input grows. Linear search is O(n), binary search is O(log n) on sorted data, `std::sort` is O(n log n), and comparing every pair is O(n²).

## Syntax & Example

```cpp
#include <algorithm>
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v{42, 7, 19, 3};
    std::sort(v.begin(), v.end());
    bool found = std::binary_search(v.begin(), v.end(), 19);
    std::cout << std::boolalpha << found << '\n';
}
```

## When to Use vs. Alternatives

* Use standard algorithms in real programs.
* Write sorts yourself to learn them or when an assignment asks.
* `std::find` works on unsorted data.

> [!warning] ## Common Mistakes
> * Running binary search on unsorted data.
> * Optimizing before measuring.
