---
tags:
  - cpp/concept
---
# 9. Strings
**Previous:** [[Functions]] | **Next:** [[Arrays & Vectors]]
**Key Headers:** [[string]], [[cctype]]

## Core Idea
The `std::string` class represents a sequence of characters with dynamic length and built-in operations for concatenation (`+`), comparison (`==`, `<`), substring extraction, and searching—eliminating manual null-terminator (`'\0'`) management required by C-style strings.

## Syntax & Example
```cpp
#include <iostream>
#include <string>
#include <cctype>

int main() {
    std::string first = "Ada";
    std::string last = "Lovelace";
    std::string full = first + " " + last; // Concatenation

    std::cout << "Length: " << full.length() << '\n';      // 12
    std::cout << "First char: " << full << '\n';        // 'A'
    std::cout << "Substr: " << full.substr(0, 3) << '\n';  // "Ada"

    std::size_t pos = full.find("Love");
    if (pos != std::string::npos) {
        std::cout << "Found at index: " << pos << '\n';
    }

    // Character inspection via <cctype>
    if (std::isupper(full)) {
        full = static_cast<char>(std::tolower(full));
    }
    return 0;
}
```

## When to Use vs. Alternatives
* **Use `std::string` when:** Storing or manipulating text in C++.
* **Use `std::getline(std::cin, line)` instead of `std::cin >> line` when:** Input may contain spaces.

## Common Mistakes
> [!warning] Mixing `std::cin >>` and `std::getline()`
> Using `std::cin >> num` leaves a trailing newline `'\n'` in the input buffer, causing an immediately following `std::getline()` to read an empty line. Call `std::cin.ignore()` in between. (See also: [[Common Beginner Mistakes]])
