
```
#include <iostream>
#include <iomanip> // std::fixed, std::setprecision, std::setw
#include <string>
#include <limits>  // std::numeric_limits

int age = 0;
std::string fullName;

std::cout << "Enter age: ";
std::cin >> age; // Stops at whitespace; leaves '\n' in buffer

// Clear leftover newline before calling std::getline
std::cin.ignore(std::numeric_limits<std::streamsize>::max(), '\n');

std::cout << "Enter full name: ";
std::getline(std::cin, fullName); // Reads entire line including spaces

std::cout << fullName << " is " << age << " years old.\n";
```

### Formatting with `<iomanip>`

```
double price = 12.5;
std::cout << std::fixed << std::setprecision(2);
std::cout << "$" << price << "\n";                 // $12.50

// setw applies ONLY to the very next output item
std::cout << std::left << std::setw(10) << "Item"
          << std::right << std::setw(8) << "Price" << "\n";
std::cout << std::left << std::setw(10) << "Coffee"
          << std::right << std::setw(8) << 4.25 << "\n";
```
[!tip] `'\n'` vs `std::endl` Both start a new line, but `std::endl` also forces an output buffer flush. Use `'\n'` for normal printing; it is faster.

[[Variables, Types, Constants & Casting]]

Related Libraries:
[[iostream]]
[[iomanip]]