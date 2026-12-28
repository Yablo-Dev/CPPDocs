---
tags:
  - cpp/concept
---
# 6. Conditionals
**Previous:** [[Operators]] | **Next:** [[Loops]]
**Key Headers:** None (Built-in Control Structures)

## Core Idea
Selection control structures alter the sequential flow of execution based on **Boolean expressions**. Use `if-else` statements for general logical conditions and ranges, and `switch` statements when branching on discrete integral or `char` values.

## Syntax & Example
```cpp
#include <iostream>

int main() {
    int score = 84;

    // Multi-way if-else-if branch
    if (score >= 90) {
        std::cout << "Grade: A\n";
    } else if (score >= 80) {
        std::cout << "Grade: B\n";
    } else {
        std::cout << "Grade: C or below\n";
    }

    // Switch statement on discrete char value
    char choice = 'B';
    switch (choice) {
        case 'A':
            std::cout << "Selected Add\n";
            break; // Prevents fall-through
        case 'B':
            std::cout << "Selected Build\n";
            break;
        default:
            std::cout << "Invalid option\n";
    }
    return 0;
}
```

## When to Use vs. Alternatives
* **Use `if-else-if` when:** Testing ranges (`score >= 80`), floating-point comparisons, or compound conditions.
* **Use `switch` instead when:** Matching a single `int`, `char`, or `enum` expression against several constant labels.

## Common Mistakes
> [!warning] Omitting `break` & Dangling `else`
> Forgetting `break;` inside a `switch` causes execution to "fall through" into subsequent cases. In nested `if` statements, an `else` always pairs with the nearest unmatched `if` unless enclosed in braces `{ }`. (See also: [[Common Beginner Mistakes]])
