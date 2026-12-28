
```
#include <string>

int count = 42;                 // Whole number (typically 32-bit)
double gpa = 3.85;              // Floating-point decimal (64-bit)
char grade = 'A';               // Single character (single quotes)
bool isPassed = true;           // true or false
std::string name = "Ada";       // Text string (double quotes)

const double PI = 3.14159265;   // Cannot be modified after initialization
auto rate = 0.075;              // Compiler deduces double
```

|Type|Typical Use|Example Literal|
|---|---|---|
|`int`|Counts, loop indices, whole numbers|`0`, `-7`, `100`|
|`double`|Decimals, measurements, averages|`3.14`, `-0.5`, `2.0`|
|`char`|Single character or ASCII symbol|`'a'`, `'7'`, `'\n'`|
|`bool`|Conditions and flags|`true`, `false`|
|`std::string`|Words, sentences, text|`"hello"`|

```
int total = 7;
int n = 2;

double wrong = total / n;                      // 3.0 (integer division happens first!)
double right = static_cast<double>(total) / n; // 3.5 (safe, explicit C++ cast)

int truncated = static_cast<int>(3.99);        // 3 (drops decimal, does  NOT round)
```
[!warning] Always initialize variables Writing `int x;` without a value leaves garbage memory in `x`. Reading it causes undefined behavior. Prefer `int x = 0;` or `int x{0};`.

[[Operators]]