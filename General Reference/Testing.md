---
tags:
  - cpp/concept
---

Related: [[Debugging]] | [[Functions]] | [[Git Basics]]

Key Headers: `<cassert>`

## Core Idea

A test runs code with a known input and checks the result. Cover normal values, boundaries and invalid cases.

## Syntax & Example

```cpp
#include <cassert>

int clampScore(int score) {
    if (score < 0) return 0;
    if (score > 100) return 100;
    return score;
}

int main() {
    assert(clampScore(50) == 50);
    assert(clampScore(0) == 0);
    assert(clampScore(100) == 100);
    assert(clampScore(-1) == 0);
    assert(clampScore(101) == 100);
}
```

## When to Use vs. Alternatives

* Use `assert` for small assignments.
* Use a framework such as GoogleTest or Catch2 for larger projects.
* Add a test when you fix a bug, so it doesn't come back.

> [!warning] ## Common Mistakes
> * Testing only the input you expect.
> * Comparing floating-point results with `==` instead of allowing a small tolerance.
