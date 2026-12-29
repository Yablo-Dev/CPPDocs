---
tags:
  - cpp/concept
---

Related: [[Compiler & Linker Errors]] | [[Testing]] | [[Undefined Behavior]]

Key Headers: `<cassert>`, `<iostream>`

## Core Idea

Debugging is finding where the program's real behaviour first differs from what you expected. Reproduce the problem, narrow it down, form one guess, test it, then fix the cause.

## Syntax & Example

```cpp
#include <cassert>
#include <iostream>

double average(int sum, int count) {
    assert(count > 0);   // stops here in debug builds if violated
    return static_cast<double>(sum) / count;
}

int main() {
    std::cerr << "DEBUG: calling average\n";
    std::cout << average(10, 4) << '\n';
    return 0;
}
```

## When to Use vs. Alternatives

* Use a debugger (`gdb`, `lldb`, Visual Studio) to step through code and inspect variables. Compile with `-g`.
* Use temporary `std::cerr` output for a quick check.
* Use `assert` for conditions that should be impossible to break, not for checking user input.

> [!warning] ## Common Mistakes
> * Changing several things at once, so you can't tell which one mattered.
> * Putting needed work inside `assert`, which disappears when `NDEBUG` is defined.
