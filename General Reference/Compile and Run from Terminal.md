---
tags:
  - cpp/concept
---
# 2. Compile and Run from Terminal
**Previous:** [[Basic Program Structure]] | **Next:** [[Input & Output]]
**Key Headers:** None (Compiler Toolchain)

## Core Idea
Because C++ is a compiled language, human-readable **source code** (`.cpp`) must be translated into machine-executable **object code** and linked with standard libraries before running. Using strict warning flags during compilation catches subtle logic bugs before execution.

## Syntax & Example
```bash
# Compile with modern C++ standard and helpful warnings
g++ -std=c++17 -Wall -Wextra main.cpp -o program

# Run the compiled executable (Linux/macOS)
./program

# Run the compiled executable (Windows PowerShell/CMD)
program.exe
```

## When to Use vs. Alternatives
* **Use `-Wall -Wextra` when:** Compiling any assignment—these flags warn about uninitialized variables and signed/unsigned mismatches.
* **Compile multiple `.cpp` files together when:** Separating class specifications and implementations (`g++ main.cpp MyClass.cpp -o program`).

## Common Mistakes
> [!warning] Running Old Executables
> If compilation fails with an error, no new executable is produced; running `./program` afterward executes your *previous* successful build rather than your updated code. (See also: [[Common Beginner Mistakes]])
