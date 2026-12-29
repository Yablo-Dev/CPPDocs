---
tags:
  - cpp/concept
---

Related: [[Variables, Types, Constants & Casting]] | [[Functions]] | [[Common Beginner Mistakes]]

Key Headers: None

## Core Idea

Consistent code is easier to read and fix. Follow your course's or team's rules first; these are sensible defaults.

## Syntax & Example

```cpp
#include <iostream>

constexpr double kTaxRate = 0.13;   // named constant, not a magic number

double totalWithTax(double subtotal) {
    return subtotal * (1.0 + kTaxRate);
}

int main() {
    const double total = totalWithTax(20.0);
    std::cout << total << '\n';
}
```

## When to Use vs. Alternatives

* Use descriptive names (`studentCount`, not `sc`).
* Give each function one job.
* Comment on *why*; the code already shows what.
* Make things `const` when they shouldn't change.

> [!warning] ## Common Mistakes
> * Mixing naming styles in one project.
> * Leaving comments that no longer match the code.
