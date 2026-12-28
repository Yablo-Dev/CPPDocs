
| Gotcha                      | Buggy Code                                                        | Fix                                                   |
| --------------------------- | ----------------------------------------------------------------- | ----------------------------------------------------- |
| Assignment vs equality      | `if (x = 5)`                                                      | `if (x == 5)`                                         |
| Integer division            | `double avg = sum / count;`                                       | `double avg = static_cast<double>(sum) / count;`      |
| Missing semicolon           | `int x = 5` or `class A {}`                                       | Add `;` after statements and class/struct definitions |
| Missing header              | Using `std::string` / `std::vector` / `std::setw` without include | Add `<string>`, `<vector>`, `<iomanip>`, `<fstream>`  |
| Out-of-bounds index         | `for (int i = 0; i <= v.size(); ++i)`                             | Use `<` instead of `<=`; prefer range-based `for`     |
| Uninitialized variable      | `int sum; sum += x;`                                              | `int sum = 0; sum += x;`                              |
| `cin >>` before `getline`   | `getline` reads an empty string                                   | Call `std::cin.ignore(...)` before `std::getline`     |
| Missing `break` in `switch` | Next `case` runs unexpectedly                                     | End each `case` with `break;`                         |
| Comparing floats with `==`  | `if (0.1 + 0.2 == 0.3)`                                           | `if (std::abs(a - b) < 1e-9)` (`#include <cmath>`)    |
| Calling `delete` on `new[]` | `int* a = new int[5]; delete a;`                                  | Use `delete[] a;` (or prefer `std::vector`)           |
