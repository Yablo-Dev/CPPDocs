---
tags:
  - cpp/concept
---
# 1. Basic Program Structure
**Next:** [[Compile and Run from Terminal]]
**Key Headers:** [[iostream]]

## Core Idea
Every C++ program consists of **preprocessor directives** (lines starting with `#` that include library headers) and one or more functions, beginning execution at the mandatory `main()` function. A block enclosed in braces `{ }` groups declarations and executable statements, ending with `return 0;` to signal successful termination to the operating system.

## Syntax & Example
```cpp
#include <iostream> // Preprocessor directive

// Function heading
int main() {
    // Executable output statement
    std::cout << "Hello, C++!" << std::endl;
    
    return 0; // Return status to OS
}
```

## When to Use vs. Alternatives
* **Use `std::` prefix when:** Writing scalable or multi-file programs to avoid naming collisions.
* **Use `using namespace std;` instead when:** Writing short single-file textbook exercises where brevity is prioritized over namespace isolation.

## Common Mistakes
> [!warning] Missing Semicolons & Braces
> Every executable statement and declaration must end with a semicolon `;`, whereas preprocessor directives (`#include`) and function headings (`int main()`) never do. (See also: [[Common Beginner Mistakes]])
