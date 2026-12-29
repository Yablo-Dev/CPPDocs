---
tags:
  - cpp/stdlib
header: <iomanip>
---
# `<iomanip>`
Part of [[Standard Libraries]]. Used in [[Input & Output]].

## Overview
Provides parameterized stream manipulators to control decimal precision, field width, alignment, and fill characters in `std::cout` and `std::ofstream`.

## Include Syntax
```cpp
#include <iomanip>
```

## Most Used Functions / Methods

| Syntax                     | What it does                                                                    |
| :------------------------- | :------------------------------------------------------------------------------ |
| `std::fixed`               | Forces floating-point numbers to print in fixed-point notation (not scientific) |
| `std::setprecision(n)`     | Sets total digits (or digits after decimal point when paired with `std::fixed`) |
| `std::setw(n)`             | Sets minimum character width for the **very next** output item only             |
| `std::left` / `std::right` | Aligns text left or right within a `std::setw(n)` column                        |
| `std::setfill(ch)`         | Sets the padding character used by `std::setw(n)` (default is `' '`)            |

## Quick Copy-Paste Example
```cpp
#include <iostream>
#include <iomanip>

int main() {
    double price = 19.5;
    std::cout << std::fixed << std::setprecision(2);
    std::cout << std::left << std::setw(10) << "Total:" 
              << "\$" << std::right << std::setw(6) << price << '\n';
    // Output: Total:    \$ 19.50
    return 0;
}
```

## Common Gotchas
> [!warning] `setw` Is Non-Sticky
> Unlike `std::fixed` and `std::setprecision()`, which stay active for the rest of the stream, `std::setw(n)` resets immediately after formatting **one** item.

