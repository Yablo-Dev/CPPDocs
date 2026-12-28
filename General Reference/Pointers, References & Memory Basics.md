---
tags:
  - cpp/concept
---
# 12. Pointers, References & Memory Basics
**Previous:** [[Structs & Classes]] | **Next:** [[File Input Output]]
**Key Headers:** [[memory]]

## Core Idea
A **pointer** (`Type*`) is a variable that stores the memory address of another object (`&var`) and accesses its value via **dereferencing** (`*ptr`), whereas a **reference** (`Type&`) is a permanent alias to an existing variable. Dynamic memory allocated on the **free store (heap)** with `new` persists until explicitly freed with `delete`—or automatically via smart pointers like `std::unique_ptr`.

## Syntax & Example
```cpp
#include <iostream>
#include <memory>

int main() {
    int count = 42;
    int* ptr = &count;      // ptr holds address of count
    int& ref = count;       // ref is an alias for count

    *ptr = 50;              // Modifies count via pointer dereference
    ref = 60;               // Modifies count via reference

    // Raw dynamic memory (manual cleanup required)
    int* dynInt = new int(100);
    std::cout << *dynInt << '\n';
    delete dynInt;
    dynInt = nullptr;       // Prevent dangling pointer

    // Modern smart pointer (automatic cleanup)
    std::unique_ptr<int> smartInt = std::make_unique<int>(200);
    std::cout << *smartInt << '\n';

    return 0;
}
```

## When to Use vs. Alternatives
* **Use references (`&`) when:** Passing parameters to functions or aliasing objects that always exist and cannot be null.
* **Use smart pointers (`[[memory]]`) when:** Dynamic heap allocation is needed, preventing memory leaks automatically.

## Common Mistakes
> [!warning] Dangling Pointers, Null Dereferences & Memory Leaks
> Dereferencing an uninitialized or `nullptr` pointer crashes the program. Every `new` must be paired with `delete` (and `new[]` with `delete[]`), or memory leaks occur. (See also: [[Common Beginner Mistakes]])
