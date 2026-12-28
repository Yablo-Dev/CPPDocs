### Prototype (Declaration) vs Definition

```
// Prototypes (placed before main or in a .h file)
int add(int a, int b);
void printBanner(const std::string& title = "Welcome"); // Default parameter

int main() {
    int sum = add(3, 4);
    printBanner();          // Uses default "Welcome"
    printBanner("CS1 Lab"); // Overrides default
    return 0;
}

// Definitions (placed after main or in a .cpp file)
int add(int a, int b) {
    return a + b;
}

void printBanner(const std::string& title) { // Repeat default ONLY in prototype
    std::cout << "=== " << title << " ===\n";
}
```

### Parameter Passing Modes
| Syntax                         | Copies? | Can Modify Caller? | Best For                                              |
| ------------------------------ | ------- | ------------------ | ----------------------------------------------------- |
| `void f(int x)`                | Yes     | No                 | Small primitives (`int`, `double`, `char`, `bool`)    |
| `void f(int& x)`               | No      | Yes                | Modifying caller's variable or returning extra values |
| `void f(const std::string& s)` | No      | No                 | Read-only strings, vectors, structs, and classes      |
```
void swapValues(int& a, int& b) {
    int temp = a;
    a = b;
    b = temp;
}
```

### Function Overloading
Same function name, different parameter list (type or count). Return type alone cannot overload.

```
int maxOf(int a, int b)       { return (a > b) ? a : b; }
double maxOf(double a, double b) { return (a > b) ? a : b; }
```

[[Strings]]