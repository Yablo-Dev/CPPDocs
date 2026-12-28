---
tags:
  - cpp/concept
---
# 7. Loops
**Previous:** [[Conditionals]] | **Next:** [[Functions]]
**Key Headers:** None (Built-in Control Structures)

## Core Idea
Repetition structures execute a block of statements repeatedly while a loop condition remains true. Dale, Weems, & Richards categorize loops into **count-controlled** (known number of iterations) and **event-controlled** (sentinel-controlled, end-of-file-controlled, or flag-controlled).

## Syntax & Example
```cpp
#include <iostream>

int main() {
    // 1. Count-controlled loop (for)
    for (int i = 1; i <= 5; ++i) {
        std::cout << i << " ";
    }
    std::cout << '\n';

    // 2. Sentinel-controlled loop (while)
    int value = 0;
    int sum = 0;
    std::cout << "Enter numbers (-1 to quit): ";
    std::cin >> value; // Priming read
    while (value != -1) {
        sum += value;
        std::cin >> value; // Update read
    }

    // 3. Post-test loop (do-while) — runs at least once
    int menuChoice = 0;
    do {
        std::cout << "Enter 1 or 2: ";
        std::cin >> menuChoice;
    } while (menuChoice != 1 && menuChoice != 2);

    return 0;
}
```

## When to Use vs. Alternatives
* **Use `for` when:** The exact number of iterations is known in advance (e.g., iterating `0` to `n - 1`).
* **Use `while` when:** The loop might execute zero times (such as reading until a sentinel value or end-of-file).
* **Use `do-while` when:** The loop body must execute at least once (such as input validation prompts).

## Common Mistakes
> [!warning] Infinite Loops & Off-by-One Errors
> Forgetting to update the loop control variable inside a `while` loop causes an infinite loop. Using `<=` instead of `<` when indexing `0`-based arrays causes off-by-one out-of-bounds bugs. (See also: [[Common Beginner Mistakes]])
