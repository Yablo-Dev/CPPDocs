```
#include <string>

std::string s = "Hello, C++";

// Size & emptiness
s.length();           // 10 (same as s.size())
s.empty();            // false

// Concatenation
std::string greeting = "Hi, " + std::string("Ada") + '!';

// Indexing
char first = s[0];    // 'H' (no bounds check — faster, riskier)
char safe  = s.at(1); // 'e' (throws std::out_of_range if invalid)

// Substring: substr(startIndex, count)
std::string sub = s.substr(7, 3); // "C++"

// Searching
std::size_t pos = s.find("C++");  // 7 (or std::string::npos if not found)
if (pos != std::string::npos) {
    std::cout << "Found at index " << pos << "\n";
}

// Modification
s.push_back('!');     // "Hello, C++!"
s.pop_back();         // "Hello, C++"
```
[!tip] Check `find()` against `std::string::npos` Never assume `find()` returns `-1` as an `int`. Compare against `std::string::npos` using `std::size_t` (or `auto`).

[[Arrays & Vectors]]

Related Libraries:
[[string]]
