---
tags:
  - cpp/stdlib
header: <memory>
---
# `<memory>`
Part of [[Standard Libraries]]. Used in [[Pointers, References & Memory Basics]].

## Overview
Provides smart pointers (`std::unique_ptr`, `std::shared_ptr`) that automatically manage dynamic heap memory lifetime and prevent memory leaks using RAII.

## Include Syntax
```cpp
#include <memory>
```

## Most Used Functions / Methods

| Syntax | What it does |
| :--- | :--- |
| `std::make_unique<T>(args...)` | Safely allocates an object of type `T` on the heap owned by a single pointer |
| `std::make_shared<T>(args...)` | Safely allocates a reference-counted heap object shared across multiple owners |
| `*ptr` / `ptr->member` | Dereferences the smart pointer just like a raw pointer |
| `ptr.get()` | Returns the underlying raw pointer without transferring ownership |

## Quick Copy-Paste Example
```cpp
#include <iostream>
#include <memory>
#include <string>

int main() {
    auto namePtr = std::make_unique<std::string>("Bjarne");
    std::cout << *namePtr << " (length " << namePtr->length() << ")\n";

    // Automatically deleted when namePtr goes out of scope—no delete needed!
    return 0;
}
```

## Common Gotchas
> [!warning] Copying a `std::unique_ptr`
> A `std::unique_ptr` enforces exclusive ownership and **cannot be copied** (`auto p2 = p1;` will fail to compile). Use `std::move(p1)` to transfer ownership, or pass it to functions by reference.

