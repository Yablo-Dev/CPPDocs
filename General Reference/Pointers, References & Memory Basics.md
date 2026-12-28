```
int value = 42;

// Reference: alias to an existing variable (cannot be null or rebound)
int& ref = value;
ref = 100; // value is now 100

// Pointer: stores a memory address (can be nullptr or reassigned)
int* ptr = &value; // & = address-of operator
*ptr = 200;        // * = dereference operator; value is now 200

int* empty = nullptr; // Always initialize unused pointers to nullptr
if (empty != nullptr) {
    std::cout << *empty << "\n"; // Check before dereferencing
}
```

### Dynamic Memory (Heap Allocation)

```
// Single object
int* p = new int(25);
delete p;        // Free memory
p = nullptr;     // Avoid dangling pointer

// Dynamic array
int n = 5;
int* arr = new int[n]{};
arr[0] = 10;
delete[] arr;    // MUST use delete[] for new[]
arr = nullptr;
```
[!tip] Prefer `std::vector` over raw `new[]`/`delete[]` Manual `new`/`delete` is easy to leak or double-free. In real C++ code, use `std::vector` (or smart pointers like `std::unique_ptr` once covered) to manage memory automatically.

[[File Input Ouput]]

Related Libraries:
[[memory]]