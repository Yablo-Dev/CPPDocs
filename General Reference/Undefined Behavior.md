---
tags:
  - cpp/concept
---

Related: [[Arrays & Vectors]] | [[Pointers, References & Memory Basics]] | [[Debugging]]

Key Headers: `<vector>`

## Core Idea

Undefined behaviour (UB) is code for which the C++ standard guarantees nothing. It may crash, give wrong results or appear to work.

## Syntax & Example

```cpp
#include <iostream>
#include <vector>

int main() {
    std::vector<int> v{1, 2, 3};
    // v[3] would be UB: valid indexes are 0 to 2
    for (int x : v) {
        std::cout << x << '\n';
    }
    int count = 0;   // always initialize
    std::cout << count << '\n';
}
```

## When to Use vs. Alternatives

* Use `.at(i)` when you want an out-of-range index to throw.
* With GCC or Clang, try `-fsanitize=address,undefined` to catch many cases at run time.

> [!warning] ## Common Mistakes
> * Reading uninitialized variables.
> * Using a pointer or reference after its object is gone.
> * Signed integer overflow.
> * Assuming that working once means correct.
