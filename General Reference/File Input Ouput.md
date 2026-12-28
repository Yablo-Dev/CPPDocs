```
#include <fstream>
#include <iostream>
#include <string>

// Writing to a file
std::ofstream outFile("output.txt");
if (!outFile.is_open()) {
    std::cerr << "Error: could not open output.txt\n";
    return 1;
}
outFile << "Line 1\n" << 42 << "\n";
outFile.close();

// Reading line-by-line
std::ifstream inFile("input.txt");
if (!inFile.is_open()) {
    std::cerr << "Error: could not open input.txt\n";
    return 1;
}
std::string line;
while (std::getline(inFile, line)) {
    std::cout << line << "\n";
}
inFile.close();

// Reading whitespace-separated tokens (words or numbers)
std::ifstream numFile("numbers.txt");
int num = 0;
while (numFile >> num) {
    std::cout << num << " ";
}
```
[!warning] Never write `while (!file.eof())` `eof()` only turns `true` _after_ a failed read, which causes the last value to be processed twice. Use `while (std::getline(file, line))` or `while (file >> x)` instead.

[[Common Beginner Mistakes]]

Related libraries:
[[fstream]]
