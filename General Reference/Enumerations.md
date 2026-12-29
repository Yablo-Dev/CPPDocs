---
tags:
  - cpp/concept
---

Related: [[Conditionals]] | [[Variables, Types, Constants & Casting]]

Key Headers: None

## Core Idea

An enumeration defines a type with a fixed set of named values.

## Syntax & Example

```cpp
#include <iostream>

enum class Color { Red, Green, Blue };

int main() {
    Color c = Color::Green;
    switch (c) {
        case Color::Red:   std::cout << "Red\n";   break;
        case Color::Green: std::cout << "Green\n"; break;
        case Color::Blue:  std::cout << "Blue\n";  break;
    }
}
```

## When to Use vs. Alternatives

* Prefer `enum class`: names stay scoped and don't silently convert to `int`.
* Use it instead of unexplained number codes.

> [!warning] ## Common Mistakes
> * Writing `Green` instead of `Color::Green`.
> * Forgetting `break` in a `switch`.
