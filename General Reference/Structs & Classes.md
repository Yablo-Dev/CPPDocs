---
tags:
  - cpp/concept
---
# 11. Structs & Classes
**Previous:** [[Arrays & Vectors]] | **Next:** [[Pointers, References & Memory Basics]]
**Key Headers:** None (User-Defined Data Types)

## Core Idea
Both `struct` and `class` bundle heterogeneous data members and member functions into a single **Abstract Data Type (ADT)**. By default, `struct` members are `public` (ideal for passive data records), whereas `class` members are `private` (enforcing **encapsulation** and **information hiding** through a public interface and constructors).

## Syntax & Example
```cpp
#include <iostream>
#include <string>

// Passive data record (public by default)
struct Point {
    double x;
    double y;
};

// Encapsulated class (private by default)
class BankAccount {
private:
    std::string owner;
    double balance;

public:
    // Constructor
    BankAccount(std::string name, double initial)
        : owner(name), balance(initial) {}

    void deposit(double amount) {
        if (amount > 0) balance += amount;
    }

    double getBalance() const { // const observer method
        return balance;
    }
};

int main() {
    Point origin{0.0, 0.0};
    BankAccount acct("Grace", 250.0);
    acct.deposit(50.0);
    std::cout << acct.getBalance() << '\n'; // 300
    return 0;
}
```

## When to Use vs. Alternatives
* **Use `struct` when:** Grouping plain data fields together without invariants or private state.
* **Use `class` when:** Enforcing validation rules on data via private fields, constructors, and public member functions.

## Common Mistakes
> [!warning] Missing Trailing Semicolon
> Both `struct { ... };` and `class { ... };` definitions **must** end with a semicolon after the closing brace, or the compiler will produce confusing errors on the following lines. (See also: [[Common Beginner Mistakes]])
