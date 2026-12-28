---
tags:
  - cpp/stdlib
header: <string>
---
# `<string>`
Part of [[Standard Libraries]]. Used in [[Variables, Types, Constants & Casting]], [[Strings]], [[File Input Output]].

## Overview
Defines `std::string` for dynamic text storage and manipulation, along with whole-line input (`std::getline`) and numeric string conversions (`std::stoi`, `std::to_string`).

## Include Syntax
```cpp
#include <string>
```

## Most Used Functions / Methods

| Syntax | What it does |
| :--- | :--- |
| `std::getline(stream, str)` | Reads characters into `str` until a newline `'\n'` is reached |
| `.length()` / `.size()` | Returns the number of characters in the string |
| `.substr(pos, len)` | Returns a new substring starting at `pos` of length `len` |
| `.find(sub)` | Returns starting index of `sub`, or `std::string::npos` if not found |
| `std::stoi(s)` / `std::stod(s)` | Converts a string into an `int` or `double` |
| `std::to_string(num)` | Converts a numeric value into a `std::string` |

## Quick Copy-Paste Example
```cpp
#include <iostream>
#include <string>

int main() {
    std::string text = "CS101: Intro to C++";
    std::string course = text.substr(0, 5); // "CS101"

    int year = std::stoi("2026");
    std::string msg = course + " (" + std::to_string(year) + ")";

    std::cout << msg << '\n';
    return 0;
}
```

## Common Gotchas
> [!warning] Checking `find()` Against `-1`
> `.find()` returns an unsigned `std::size_t`. Always compare its result against `std::string::npos` rather than `-1` to avoid signed/unsigned compiler warnings.

