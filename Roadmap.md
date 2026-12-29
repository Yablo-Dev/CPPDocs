---
tags: [meta, roadmap]
---
A running checklist of structural, content, and workflow upgrades to evolve this vault from student notes into a production ready C++ reference.
## 1. Vault Architecture & Graph Hygiene
- [ ] **Split `General Reference` by domain** as note volume grows:
  - `01_Core_Syntax` (basics to eventually archive/collapse)
  - `02_Memory_and_Ownership`
  - `03_OOP_and_Templates`
  - `04_Tooling_and_Build_Systems`

- [ ] **Break broad notes into atomic concepts:**
  - Split `Pointers, References & Memory Basics` into *Raw Pointers vs. References*, *Smart Pointers (`unique_ptr`, `shared_ptr`, `weak_ptr`)*, *Value Categories & Move Semantics*, and *Stack vs. Heap*.
  - Split `Structs & Classes` into *Class Lifecycle (Rule of 0/3/5)*, *Polymorphism & Vtables*, and *Templates & Concepts*.
- [ ] **Prune broad hub links:** Remove unnecessary backlinks to wide meta-notes (like `Common Beginner Mistakes`) so the graph reflects genuine conceptual dependencies rather than visual clutter.
- [ ] **Split `Personal Notes`:** Separate reusable boilerplate (`Snippets`) from real-world debugging write-ups (`Post-Mortems`).

## 2. Missing C++ Topics to Add
- [ ] **Modern STL Headers (`Libraries`):**
  - Non-owning views: `<span>`, `<string_view>`
  - Associative containers: `<map>`, `<unordered_map>`, `<set>` (include time complexity & custom hash examples)
  - Modern error/state handling: `<optional>`, `<variant>`, `<expected>`
- [ ] **Concurrency & Multithreading:**
  - `<thread>`, `<jthread>`, `<mutex>`, `<lock_guard>` / `<unique_lock>`, `<atomic>`, `<future>`
- [ ] **Footguns & Undefined Behavior (UB):**
  - Evolve `Common Beginner Mistakes` into a dedicated UB & Edge-Case tracker (dangling references, iterator invalidation, signed overflow, object slicing).
- [ ] **Design Patterns & Idioms:**
  - RAII, PIMPL, CRTP, and Type Erasure.
- [ ] **Tooling & Build Pipeline:**
  - Expand `Compile and Run from Terminal` to cover CMake basics, warning flags (`-Wall -Wextra -Werror`), sanitizers (ASan/UBSan), and debugging with GDB/LLDB.

## 3. Formatting & Retrieval Upgrades
- [ ] **Standardize note layout:** Enforce a consistent structure across library/concept notes (*TL;DR Mental Model* $\rightarrow$ *Core Syntax* $\rightarrow$ *Complexity* $\rightarrow$ *`> [!warning]` Footguns*).
- [ ] **Add YAML `aliases`:** Populate frontmatter aliases (e.g., `aliases: [dynamic array]` on `vector`) so `Ctrl+O` Quick Switcher finds notes by concept, not just header name.