---
tags:
  - cpp/concept
---

Related: [[Functions]] | [[Loops]] | [[Searching, Sorting & Big-O]]

Key Headers: None

## Core Idea

A recursive function calls itself on a smaller version of the problem. It needs a base case that stops it.

## Syntax & Example

```cpp
#include <iostream>

long long factorial(int n) {   // assumes 0 <= n <= 20
    if (n <= 1) return 1;      // base case
    return n * factorial(n - 1);
}

int main() {
    std::cout << factorial(5) << '\n';   // 120
}
```

## When to Use vs. Alternatives

* Fits naturally nested data such as trees and folders.
* A loop is often simpler and uses less stack memory for counting tasks.

> [!warning] ## Common Mistakes
> * Missing or unreachable base case, leading to stack overflow.
> * Solving the same subproblem repeatedly, as in naive Fibonacci.
> 