---
tags:
  - cpp/concept
---

Related: [[Functions]] | [[Structs & Classes]] | [[Compiler & Linker Errors]]

Key Headers: Your own `.h` files

## Core Idea

Declarations go in a header (`.h`), definitions go in a source file (`.cpp`). Other files include the header to use the code.

## Syntax & Example

```cpp
// ---- math_utils.h ----
#ifndef MATH_UTILS_H
#define MATH_UTILS_H

int square(int n);

#endif

// ---- math_utils.cpp ----
#include "math_utils.h"

int square(int n) { return n * n; }

// ---- main.cpp ----
#include <iostream>
#include "math_utils.h"

int main() {
    std::cout << square(4) << '\n';
}

// Build: g++ main.cpp math_utils.cpp -o app
```

## When to Use vs. Alternatives

* Split a program once a group of functions or a class has its own purpose.
* `#pragma once` is a shorter, widely supported alternative to include guards, though not standard.

> [!warning] ## Common Mistakes
> * `#include`-ing a `.cpp` file.
> * Defining ordinary functions or global variables in a header, causing multiple-definition errors.
> * Writing `using namespace std;` in a header, which forces it on every file that includes it.
