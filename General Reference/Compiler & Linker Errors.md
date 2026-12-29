---
tags:
  - cpp/tooling
---

Related: [[Compile and Run from Terminal]] | [[Header Files & Multi-File Programs]] | [[Debugging]]

Key Headers: None

## Core Idea

A compiler error means one source file couldn't be translated. A linker error means the pieces couldn't be joined, usually because something is declared but never defined. Fix the **first** error first, since later ones often follow from it.

## Syntax & Example

```bash
# Turn on warnings and read them
g++ -std=c++17 -Wall -Wextra -pedantic -g main.cpp -o app
```

## When to Use vs. Alternatives

* `expected ';'`: check that line and the one before it.
* `was not declared in this scope`: check spelling, scope, `std::` and `#include`s.
* `no matching function`: compare your argument types with the parameters.
* `undefined reference` or `unresolved external symbol`: a definition or `.cpp` file is missing from the build.

> [!warning] ## Common Mistakes
> * Ignoring warnings. Many of them are real bugs.
> * Reading only the last line of a long error message.
