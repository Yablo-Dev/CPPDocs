---
tags:
  - cpp/stdlib
header: <fstream>
---
# `<fstream>`
Part of [[Standard Libraries]]. Used in [[File Input Output]].

## Overview
Provides file stream classes (`std::ifstream` and `std::ofstream`) for reading from and writing to files on disk using standard stream operators.

## Include Syntax
```cpp
#include <fstream>
```

## Most Used Functions / Methods

| Syntax | What it does |
| :--- | :--- |
| `std::ifstream inFile("name.txt")` | Opens a file for reading |
| `std::ofstream outFile("name.txt")` | Opens (or creates/overwrites) a file for writing |
| `file.is_open()` / `!file` | Checks whether the file opened successfully |
| `file.close()` | Explicitly closes the file stream and flushes buffered output |

## Quick Copy-Paste Example
```cpp
#include <iostream>
#include <fstream>
#include <string>

int main() {
    std::ofstream out("log.txt");
    if (out.is_open()) {
        out << "Line 1\nLine 2\n";
        out.close();
    }

    std::ifstream in("log.txt");
    std::string line;
    while (std::getline(in, line)) {
        std::cout << line << '\n';
    }
    return 0;
}
```

## Common Gotchas
> [!warning] Silent File-Open Failures
> If an input file is not in your program's working directory (or has a typo in its name), `std::ifstream` does **not** crash—it simply fails silently. Always check `if (!inFile)` immediately after opening.

