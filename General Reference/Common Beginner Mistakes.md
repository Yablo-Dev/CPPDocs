---
tags:
  - cpp/vulnerabilities
---
# 14. Common Beginner Mistakes
**Previous:** [[File Input Output]]
**Key Headers:** [[iostream]], [[vector]], [[fstream]], [[string]]

## Core Idea
Most introductory C++ bugs fall into **syntax errors** (caught by the compiler), **runtime errors** (crashes during execution), and **logic errors** (the program runs but produces wrong answers). Reviewing this checklist when debugging isolates the most frequent causes of all three.

## Syntax & Example
```cpp
// 1. Integer division -> cast at least one operand
double half = static_cast<double>(1) / 2;   // 0.5 (not 0)

// 2. Comparing equality -> use == instead of =
int x = 5;
if (x == 5) { /* ... */ }

// 3. Mixing >> and getline() -> clear leftover newline
int id = 0;
std::string name;
std::cin >> id;
std::cin.ignore();
std::getline(std::cin, name);

// 4. Bounds-checked vector access while debugging
std::vector<int> nums = {10, 20, 30};
int val = nums.at(2);                       // Safe; throws if out of range
```

## Quick Debugging Checklist
* **[[Variables, Types, Constants & Casting]] & [[Operators]]:** Are all variables initialized before use? Did `int / int` silently truncate decimals?
* **[[Conditionals]] & [[Loops]]:** Is there an accidental semicolon after `if (...)` or `for (...)`? Does every `switch` case end with `break;`?
* **[[Functions]]:** Did you pass by reference (`&`) when the function needs to modify the caller's variable?
* **[[Strings]] & [[File Input Output]]:** Did you check `if (!inFile)` after opening a file? Did you loop on `while (inFile >> x)` instead of `!inFile.eof()`?
* **[[Arrays & Vectors]] & [[Pointers, References & Memory Basics]]:** Are all indices within `0` to `size - 1`? Is every `new` matched with `delete`?
