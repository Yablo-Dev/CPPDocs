### `for` Loop (known iteration count)

```
for (int i = 0; i < 5; ++i) {
    std::cout << i << " "; // 0 1 2 3 4
}
```
### `while` Loop (condition checked first)

```
int n = 5;
while (n > 0) {
    std::cout << n << " "; // 5 4 3 2 1
    --n;
}
```

### `do-while` Loop (runs at least once)

```
int input = 0;
do {
    std::cout << "Enter positive number: ";
    std::cin >> input;
} while (input <= 0);
```

### Range-Based `for` Loop (C++11+)

```
std::vector<int> nums = {10, 20, 30};

for (int x : nums) {         // Read-only copy (good for small types)
    std::cout << x << " ";
}
for (const auto& s : words) { // Read-only reference (no copy; best for strings/objects)
    std::cout << s << "\n";
}
for (int& x : nums) {         // Mutable reference (modifies elements in place)
    x *= 2;
}
```

### Loop Control

```
for (int i = 0; i < 10; ++i) {
    if (i == 2) continue; // Skip rest of this iteration
    if (i == 6) break;    // Exit the loop immediately
    std::cout << i << " "; // 0 1 3 4 5
}
```

[[Functions]]