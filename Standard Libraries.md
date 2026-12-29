---
tags:
  - cpp/hub
---
# Standard Libraries

> [!note] Living Catalogue
> A practical reference of C++ Standard Library headers I have used in coursework and projects—focused on everyday syntax rather than exhaustive [cppreference](https://cppreference.com) specs.

---

## Input, Output & Formatting
* `#include <`[[iostream]]`>` — Console input/output streams (`std::cin`, `std::cout`, `std::cerr`).
* `#include <`[[iomanip]]`>` — Output formatting (`std::setprecision`, `std::setw`, `std::fixed`).
* `#include <`[[fstream]]`>` — File input and output streams (`std::ifstream`, `std::ofstream`).

## Text & Characters
* `#include <`[[string]]`>` — Dynamic text sequences (`std::string`, `std::getline`, `.substr()`).
* `#include <`[[cctype]]`>` — Character classification and case conversion (`std::isalpha`, `std::tolower`).

## Containers & Algorithms
* `#include <`[[vector]]`>` — Dynamic resizable arrays (`std::vector`, `.push_back()`, `.at()`).
* `#include <`[[array]]`>` — Fixed-size safe array wrapper (`std::array`).
* `#include <`[[algorithm]]`>` — Common data algorithms (`std::sort`, `std::find`, `std::reverse`).

## Math & Randomness
* `#include <`[[cmath]]`>` — Mathematical functions (`std::sqrt`, `std::pow`, `std::abs`, trig).
* `#include <`[[random]]`>` — Modern random number generation (`std::mt19937`, distributions).
* `#include <`[[cstdlib]]`>` — Legacy utilities and RNG (`std::rand`, `std::srand`, `std::exit`).
* `#include <`[[ctime]]`>` — Time utilities, often used to seed `rand()` (`std::time`).

## Memory Management
* `#include <`[[memory]]`>` — Smart pointers for automatic heap cleanup (`std::unique_ptr`, `std::shared_ptr`).

---

## Quick Header Lookup by Task
* **Print decimals cleanly:** [[iomanip]]
* **Read a `.txt` or `.csv` file:** [[fstream]]
* **Sort a list of numbers:** [[vector]] + [[algorithm]]
* **Read a full line with spaces:** [[iostream]] + [[string]]
