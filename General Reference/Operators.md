### Arithmetic & Assignment

```
int a = 10, b = 3;
int sum  = a + b;  // 13
int diff = a - b;  // 7
int prod = a * b;  // 30
int quot = a / b;  // 3   (integer division truncates remainder)
int rem  = a % b;  // 1   (modulo / remainder; integers only)

a += 5;            // Same as a = a + 5 (also -=, *=, /=, %=)
int x = 5;
++x;               // Pre-increment: x becomes 6
x++;               // Post-increment: x becomes 7 (also --x, x--)
```

### Relational & Logical

```
// Relational (evaluate to bool)
a == b   // equal to (NOT single =)
a != b   // not equal to
a < b    // less than        | a <= b  less or equal
a > b    // greater than     | a >= b  greater or equal

// Logical (short-circuit evaluation)
(a > 0) && (b > 0)   // AND: true if both are true
(a > 0) || (b > 0)   // OR:  true if at least one is true
!(a == b)            // NOT: flips true/false
```

### Precedence Quick Note (High to Low)

1. `()` (parentheses — use them whenever unsure)
    
2. `!`, unary `-`, `++`, `--`
    
3. `*`, `/`, `%`
    
4. `+`, `-`
    
5. `<`, `<=`, `>`, `>=`
    
6. `==`, `!=`
    
7. `&&`
    
8. `||`
    
9. `=`, `+=`, `-=`, etc.

[[Conditionals]]