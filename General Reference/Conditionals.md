### `if` / `else if` / `else`

```
int score = 84;

if (score >= 90) {
    grade = 'A';
} else if (score >= 80) {
    grade = 'B';
} else if (score >= 70) {
    grade = 'C';
} else {
    grade = 'F';
}
```

### Ternary Operator

```
// condition ? valueIfTrue : valueIfFalse
std::string status = (score >= 50) ? "Pass" : "Fail";
```

### `switch` Statement

Works with integral types (`int`, `char`, `enum`), not `std::string` or `double`.

```
char choice = 'b';

switch (choice) {
    case 'a':
    case 'A':
        std::cout << "Add item\n";
        break; // Prevents fall-through
    case 'b':
    case 'B':
        std::cout << "Remove item\n";
        break;
    default:
        std::cout << "Invalid choice\n";
        break;
}
```
[!warning] Missing `break` in `switch` Without `break;`, execution falls straight into the next `case` block until it hits a `break` or the closing brace.

[[Loops]]