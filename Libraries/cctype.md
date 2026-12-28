---
tags:
  - cpp/stdlib
header: <cctype>
---
# `<cctype>`
Part of [[Standard Libraries]]. Used in [[Strings]].

## Overview
Provides functions for inspecting single characters (digits, letters, whitespace, punctuation) and converting between uppercase and lowercase.

## Include Syntax
```cpp
#include <cctype>
```

## Most Used Functions / Methods

| Syntax | What it does |
| :--- | :--- |
| `std::isalpha(ch)` | Returns non-zero (true) if `ch` is an alphabetic letter |
| `std::isdigit(ch)` | Returns non-zero (true) if `ch` is a decimal digit (`0`–`9`) |
| `std::isalnum(ch)` | Returns non-zero (true) if `ch` is a letter or digit |
| `std::isspace(ch)` | Returns non-zero (true) if `ch` is whitespace (`' '`, `'\n'`, `'\t'`) |
| `std::toupper(ch)` / `std::tolower(ch)` | Converts `ch` to uppercase or lowercase (returns an `int`) |

## Quick Copy-Paste Example
```cpp
#include <iostream>
#include <string>
#include <cctype>

int main() {
    std::string code = "Cpp101";

    for (char& ch : code) {
        if (std::isalpha(static_cast<unsigned char>(ch))) {
            ch = static_cast<char>(std::toupper(static_cast<unsigned char>(ch)));
        }
    }

    std::cout << code << '\n'; // "CPP101"
    return 0;
}
```

## Common Gotchas
> [!warning] Return Type of `toupper` and `tolower`
> `std::toupper()` and `std::tolower()` return an `int` ASCII value, not a `char`. If you pass them directly to `std::cout`, it will print a number unless you cast back with `static_cast<char>(...)`.
